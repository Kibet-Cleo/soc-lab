# 04 - Endpoints and Sysmon

## Purpose

Build **Analema**, the lab's fictional IT services and IT consulting company, as the monitored "company": an Active Directory domain with Windows and Linux endpoints, instrumented so that attacker behaviour produces rich, searchable telemetry in Wazuh. Default operating system logs miss most attacker activity, so this stage adds **Sysmon**, **PowerShell logging**, **command-line auditing** and **auditd**.

This stage ends with a domain controller, a Windows workstation and an Ubuntu server, all reporting to Wazuh with the logging needed to detect the attacks in [08 - Attack Simulations](08-attack-simulations.md).

## Endpoints in the lab

| Host | Zone | IP | Role | Telemetry |
|---|---|---|---|---|
| `DC01` | CORP | `10.10.20.10` | Domain controller, DNS (`analema.internal`) | Windows Security, Sysmon, PowerShell, Wazuh agent |
| `WS01` | CORP | `10.10.20.21` | Windows 10 workstation (domain-joined) | Windows Security, Sysmon, PowerShell, Wazuh agent |
| `LNX01` | CORP | `10.10.20.31` | Ubuntu server (SSH, web app) | auth logs, auditd, Wazuh agent |
| `MAIL01` | CORP | `10.10.20.40` | Mail server (iRedMail: Postfix, Dovecot, Roundcube) | mail and Dovecot logs, Wazuh agent |

## Prerequisites

- [ ] Wazuh running and reachable on `10.10.10.10` ([03](03-wazuh-setup.md))
- [ ] CORP → MGMT firewall rule for ports `1514/tcp` and `1515/tcp` ([02](02-network-design.md))
- [ ] ISOs uploaded: Windows Server (evaluation), Windows 10 (evaluation), Ubuntu Server
- [ ] VirtIO driver ISO uploaded for the Windows VMs
- [ ] Agent groups planned in Wazuh: `windows`, `linux`, `domain-controllers`

## Steps

### 1. Build the VMs in Proxmox

| VM | vCPU | RAM | Disk | Notes |
|---|---|---|---|---|
| `DC01` | 2 | 3-4 GB | 60 GB | Windows Server 2025 Standard (evaluation), bridge `vmbr2` |
| `WS01` | 2 | 3-4 GB | 60 GB | Windows 10 Enterprise (evaluation), bridge `vmbr2` |
| `LNX01` | 1 | 2 GB | 30 GB | Ubuntu Server, bridge `vmbr2` |
| `MAIL01` | 2 | 6 GB | 60 GB | Ubuntu Server, bridge `vmbr2` (built in step 14) |

- Use VirtIO disk and network devices and load the VirtIO drivers during the Windows install.
- **Windows 10:** download the Windows 10 Enterprise evaluation from Microsoft's Evaluation Center (check the edition and licence terms on the page). Standard Windows 10 editions have passed their end-of-support date and no longer get regular security updates. That is acceptable in an isolated lab, but the VM must never be exposed to the internet. A Windows 11 workstation (`WS02`) can be added later as an extra endpoint.
- Install the **QEMU guest agent** in each guest.
- Take a snapshot of each VM after the clean OS install.

### 2. Create the Active Directory domain

On `DC01` (elevated PowerShell), set the static address first:
```powershell
New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 10.10.20.10 -PrefixLength 24 -DefaultGateway 10.10.20.1
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 127.0.0.1
Rename-Computer -NewName DC01 -Restart
```
Then install AD DS and promote the server:
```powershell
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
Install-ADDSForest -DomainName "analema.internal" -DomainNetbiosName "ANALEMA" -InstallDns
```
The server restarts when finished.

Set the DNS forwarder so the domain can resolve internet names through OPNsense:
```powershell
Add-DnsServerForwarder -IPAddress 10.10.20.1
```

### 3. Create the Analema directory

**Analema** is a fictional IT services and IT consulting company with **15 staff**. A realistic directory gives detections and investigations something to find: departments, managers, executives, separate admin accounts and a few risky service accounts.

| Department (OU) | Staff | Job titles |
|---|---|---|
| Executive | James Kariuki, Rose Atieno | CEO, CFO |
| Finance | Alice Mwangi, Grace Wanjiru | Accountant, Finance Manager |
| HR | Mary Achieng, Peter Kamau | HR Manager, HR Officer |
| Sales | Lucy Chebet, Kevin Mutua | Sales Director, Business Development Manager |
| Consulting | Daniel Omondi, Esther Wambui, Samuel Kiptoo, Hassan Abdi | Principal Consultant, Senior Consultant, Consultant, Project Manager |
| ITServices | Brian Otieno, Faith Njeri, Collins Onyango | IT Services Manager, Helpdesk Analyst, Systems Engineer |

Beyond the 15 staff, the lab adds: **separate admin accounts** for IT staff, **service accounts**, and one **stale disabled account**.

Run on `DC01` (elevated PowerShell). Use a **lab-only password** and never reuse a real one:
```powershell
$base = "DC=analema,DC=internal"
$pw   = ConvertTo-SecureString "<STRONG_LAB_PASSWORD>" -AsPlainText -Force

# Organisational units and one security group per department
"Executive","Finance","HR","Sales","Consulting","ITServices","Admins","ServiceAccounts" | ForEach-Object {
    New-ADOrganizationalUnit -Name $_ -Path $base -ErrorAction SilentlyContinue
}
"Executive","Finance","HR","Sales","Consulting","ITServices" | ForEach-Object {
    New-ADGroup -Name "GRP-$_" -GroupScope Global -Path "OU=$_,$base" -ErrorAction SilentlyContinue
}

# The 15 staff
$staff = @(
 @{N="James Kariuki";  S="james.kariuki";  D="Executive";  T="CEO"},
 @{N="Rose Atieno";    S="rose.atieno";    D="Executive";  T="CFO"},
 @{N="Alice Mwangi";   S="alice.mwangi";   D="Finance";    T="Accountant"},
 @{N="Grace Wanjiru";  S="grace.wanjiru";  D="Finance";    T="Finance Manager"},
 @{N="Mary Achieng";   S="mary.achieng";   D="HR";         T="HR Manager"},
 @{N="Peter Kamau";    S="peter.kamau";    D="HR";         T="HR Officer"},
 @{N="Lucy Chebet";    S="lucy.chebet";    D="Sales";      T="Sales Director"},
 @{N="Kevin Mutua";    S="kevin.mutua";    D="Sales";      T="Business Development Manager"},
 @{N="Daniel Omondi";  S="daniel.omondi";  D="Consulting"; T="Principal Consultant"},
 @{N="Esther Wambui";  S="esther.wambui";  D="Consulting"; T="Senior Consultant"},
 @{N="Samuel Kiptoo";  S="samuel.kiptoo";  D="Consulting"; T="Consultant"},
 @{N="Hassan Abdi";    S="hassan.abdi";    D="Consulting"; T="Project Manager"},
 @{N="Brian Otieno";   S="brian.otieno";   D="ITServices"; T="IT Services Manager"},
 @{N="Faith Njeri";    S="faith.njeri";    D="ITServices"; T="Helpdesk Analyst"},
 @{N="Collins Onyango";S="collins.onyango";D="ITServices"; T="Systems Engineer"}
)
foreach ($u in $staff) {
    New-ADUser -Name $u.N -SamAccountName $u.S -UserPrincipalName "$($u.S)@analema.internal" `
      -EmailAddress "$($u.S)@analema.internal" -Title $u.T -Department $u.D -Company "Analema" `
      -AccountPassword $pw -Enabled $true -Path "OU=$($u.D),$base"
    Add-ADGroupMember -Identity "GRP-$($u.D)" -Members $u.S
}

# Separate admin accounts for IT staff, as real companies do
New-ADUser -Name "Brian Otieno (Admin)"  -SamAccountName "adm-brian"   -AccountPassword $pw -Enabled $true -Path "OU=Admins,$base"
New-ADUser -Name "Collins Onyango (Admin)" -SamAccountName "adm-collins" -AccountPassword $pw -Enabled $true -Path "OU=Admins,$base"
Add-ADGroupMember -Identity "Domain Admins" -Members "adm-brian","adm-collins"

# Helpdesk can manage workstations
New-ADGroup -Name "GRP-Helpdesk" -GroupScope Global -Path "OU=ITServices,$base"
Add-ADGroupMember -Identity "GRP-Helpdesk" -Members "faith.njeri"

# Stale account for hunting practice (never used, disabled)
New-ADUser -Name "Old Contractor" -SamAccountName "old.contractor" -AccountPassword $pw -Enabled $false -Path "OU=Consulting,$base"
```

**Service accounts.** Create these in `ServiceAccounts`. For Kerberoasting practice, `svc-sql` gets an **SPN** and a deliberately weak password. This is an **intentional lab weakness** and must be labelled as one:
```powershell
$weak = ConvertTo-SecureString "<WEAK_LAB_PASSWORD>" -AsPlainText -Force
New-ADUser -Name "svc-sql"    -SamAccountName svc-sql    -AccountPassword $weak -Enabled $true -Path "OU=ServiceAccounts,$base"
New-ADUser -Name "svc-backup" -SamAccountName svc-backup -AccountPassword $pw   -Enabled $true -Path "OU=ServiceAccounts,$base"
setspn -S MSSQLSvc/ws01.analema.internal:1433 svc-sql
```
- Use different **roles**, so privilege-escalation and phishing-impact scenarios make sense: an executive and finance staff are higher-value targets than a consultant.
- Never reuse a real password.

### 4. Join the workstation to the domain

On `WS01`, point DNS at the domain controller, then join:
```powershell
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 10.10.20.10
Add-Computer -DomainName analema.internal -Credential ANALEMA\Administrator -Restart
```
Log in as a domain user such as `ANALEMA\alice.mwangi`. Make `ANALEMA\GRP-Helpdesk` a local administrator on `WS01` if you want a helpdesk privilege scenario.

### 5. Enable Windows audit logging

Raise the default Windows auditing so attacks leave evidence. Run on each Windows host, or set the same options through **Group Policy** (recommended on the domain):

```powershell
auditpol /set /subcategory:"Logon" /success:enable /failure:enable
auditpol /set /subcategory:"Account Lockout" /success:enable /failure:enable
auditpol /set /subcategory:"Process Creation" /success:enable
auditpol /set /subcategory:"User Account Management" /success:enable /failure:enable
auditpol /set /subcategory:"Security Group Management" /success:enable /failure:enable
auditpol /set /subcategory:"Kerberos Service Ticket Operations" /success:enable /failure:enable
```
Include the command line in process creation events (Event ID 4688):
```powershell
reg add "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System\Audit" /v ProcessCreationIncludeCmdLine_Enabled /t REG_DWORD /d 1 /f
```

### 6. Enable PowerShell logging

Attackers rely on PowerShell, so log its content:
```powershell
reg add "HKLM\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ScriptBlockLogging" /v EnableScriptBlockLogging /t REG_DWORD /d 1 /f
reg add "HKLM\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ModuleLogging" /v EnableModuleLogging /t REG_DWORD /d 1 /f
reg add "HKLM\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ModuleLogging\ModuleNames" /v * /t REG_SZ /d * /f
```
The events appear in `Microsoft-Windows-PowerShell/Operational` (Event ID **4104** for script blocks). In a domain, set the same options with a GPO under **Administrative Templates → Windows Components → Windows PowerShell**.

### 7. Install Sysmon

Sysmon records process creation, network connections, file creation, registry changes, DNS queries and more.

1. Download **Sysmon** from Microsoft Sysinternals.
2. Download the community configuration **SwiftOnSecurity `sysmon-config`** from its GitHub repository. Review it before use.
3. Install it (elevated PowerShell, in the folder with both files):
   ```powershell
   .\Sysmon64.exe -accepteula -i sysmonconfig.xml
   ```
4. Update the configuration later without reinstalling:
   ```powershell
   .\Sysmon64.exe -c sysmonconfig.xml
   ```
5. Confirm the service and the log:
   ```powershell
   Get-Service Sysmon64
   Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" -MaxEvents 5
   ```
Do this on `DC01` and `WS01`. Note the config version in your documentation.

### 8. Install the Wazuh agent on Windows

1. In the Wazuh dashboard, open **Agents → Deploy new agent**, select Windows, set the server address to `10.10.10.10`, name the agent (`DC01`, `WS01`) and copy the generated command.
2. Run it in an elevated PowerShell, then start the service:
   ```powershell
   NET START WazuhSvc
   ```
3. Put the agent in a group. On the Wazuh server:
   ```bash
   sudo /var/ossec/bin/agent_groups -a -i <AGENT_ID> -g windows
   sudo /var/ossec/bin/agent_groups -a -i <AGENT_ID_OF_DC> -g domain-controllers
   ```
   (Create the group first in the dashboard under **Agents → Groups**, or with `agent_groups -a -g windows`.)

### 9. Send Sysmon and PowerShell logs to Wazuh

The Windows agent collects the `Application`, `Security` and `System` logs by default. Add the Sysmon and PowerShell channels in the group configuration, so every Windows agent receives them. On the Wazuh server, edit:
```bash
sudo nano /var/ossec/etc/shared/windows/agent.conf
```
```xml
<agent_config>
  <localfile>
    <location>Microsoft-Windows-Sysmon/Operational</location>
    <log_format>eventchannel</log_format>
  </localfile>
  <localfile>
    <location>Microsoft-Windows-PowerShell/Operational</location>
    <log_format>eventchannel</log_format>
  </localfile>
</agent_config>
```
Agents pull the updated configuration automatically (or restart the agent service to force it). Wazuh ships with rules for Sysmon events, so alerts appear without extra work.

### 10. Build and enrol the Linux endpoint

On `LNX01` (Ubuntu Server):
1. Set the static IP `10.10.20.31/24`, gateway `10.10.20.1`, DNS `10.10.20.10`, and install `qemu-guest-agent`.
2. Install the Wazuh agent with the command generated by the dashboard, then:
   ```bash
   sudo systemctl daemon-reload
   sudo systemctl enable --now wazuh-agent
   ```
3. Add it to the `linux` group.
4. Install a service worth attacking, such as SSH (already present) and a small web application (for example Apache with a test page, or DVWA in a container).

### 11. Add auditd for Linux visibility

```bash
sudo apt install -y auditd audispd-plugins
sudo systemctl enable --now auditd
```
Add a small, readable rule set in `/etc/audit/rules.d/lab.rules`:
```
-w /etc/passwd -p wa -k identity
-w /etc/shadow -p wa -k identity
-w /etc/sudoers -p wa -k sudoers
-w /etc/ssh/sshd_config -p wa -k sshd_config
-a always,exit -F arch=b64 -S execve -F euid=0 -k root_commands
```
Load them and confirm:
```bash
sudo augenrules --load
sudo auditctl -l
```
Tell the Wazuh agent to read the audit log, in `/var/ossec/etc/shared/linux/agent.conf` (group configuration):
```xml
<agent_config>
  <localfile>
    <location>/var/log/audit/audit.log</location>
    <log_format>audit</log_format>
  </localfile>
</agent_config>
```
Check that the agent already reads `/var/log/auth.log` (SSH logins and `sudo` use). A well-known community rule set such as Neo23x0's `auditd` rules is a good next step once the lab is stable, but start small to avoid noise.

### 12. Turn on File Integrity Monitoring

Add critical paths to the group configuration:

**Windows (`windows` group)**
```xml
<syscheck>
  <directories check_all="yes" realtime="yes">C:\Windows\System32\drivers\etc</directories>
  <directories check_all="yes" realtime="yes">C:\Users\Public</directories>
  <windows_registry>HKEY_LOCAL_MACHINE\Software\Microsoft\Windows\CurrentVersion\Run</windows_registry>
</syscheck>
```

**Linux (`linux` group)**
```xml
<syscheck>
  <directories check_all="yes" realtime="yes">/etc,/usr/bin,/usr/sbin,/root/.ssh</directories>
</syscheck>
```

### 13. Add realistic background activity (optional)

A SOC is mostly noise. Make the lab less sterile:
- Schedule a task on `WS01` that browses a few sites and opens files.
- Log in as different users at different times.
- Leave some low-level false-positive generators (scheduled tasks, admin tools, software updates) so you have something to tune.

### 14. Build the mail server (MAIL01)

Phishing is one of the most common attacks, so Analema needs real mailboxes. **iRedMail** installs Postfix (SMTP), Dovecot (IMAP), spam and antivirus filtering, and Roundcube (webmail) on one server. Check iRedMail's website for the supported Ubuntu release before you build, and install it on a **clean** server because it expects to own the machine.

**14.1 Create the VM**
- Ubuntu Server 24.04 LTS (confirm on iRedMail's site that it is supported, and if it is not, use the newest Ubuntu LTS that iRedMail lists for this one VM), 2 vCPU, 6 GB RAM, 60 GB disk, bridge `vmbr2`.
- Static IP `10.10.20.40/24`, gateway `10.10.20.1`, DNS `10.10.20.10`.
- Set a fully qualified hostname and hosts entry (iRedMail requires an FQDN):
  ```bash
  sudo hostnamectl set-hostname mail.analema.internal
  echo "10.10.20.40 mail.analema.internal mail" | sudo tee -a /etc/hosts
  ```

**14.2 Add the DNS records on `DC01`**
```powershell
Add-DnsServerResourceRecordA  -Name "mail" -ZoneName "analema.internal" -IPv4Address "10.10.20.40"
Add-DnsServerResourceRecordMX -Name "."    -ZoneName "analema.internal" -MailExchange "mail.analema.internal" -Preference 10
# SPF: only MAIL01 may send mail for analema.internal
Add-DnsServerResourceRecord -ZoneName "analema.internal" -Name "@" -Txt -DescriptiveText "v=spf1 ip4:10.10.20.40 -all"
# DMARC policy
Add-DnsServerResourceRecord -ZoneName "analema.internal" -Name "_dmarc" -Txt -DescriptiveText "v=DMARC1; p=quarantine; rua=mailto:soc@analema.internal"
```
After the install, publish the **DKIM** public key as a `TXT` record too. iRedMail prints how to show the key (for example with `sudo amavisd-new showkeys`).

**14.3 Install iRedMail**
```bash
cd ~
# Download the current release from https://www.iredmail.org/download.html, then:
tar xjf iRedMail-*.tar.bz2
cd iRedMail-*
sudo bash iRedMail.sh
```
Recommended answers: web server **Nginx**, backend **MariaDB**, first mail domain **`analema.internal`**, a strong administrator password, and components **Roundcube** and **Fail2ban**. Reboot when it finishes, and save the generated credentials in your password manager. Never commit them.

**14.4 Create the mailboxes**
Create a mailbox for each of the **15 staff** in the form `first.last@analema.internal`, plus three shared mailboxes:

| Mailbox | Purpose |
|---|---|
| `phishing@analema.internal` | Where staff report suspicious emails (feeds the phishing playbook) |
| `helpdesk@analema.internal` | IT services helpdesk |
| `soc@analema.internal` | SOC notifications and DMARC reports |

Add them in **iRedAdmin** (`https://mail.analema.internal/iredadmin/`), or use the helper scripts in the `tools/` folder of the iRedMail download, which generate the SQL for bulk user creation (read the folder's notes for your version). Use a lab-only password.

**14.5 Test mail flow**
1. On `WS01`, open `https://mail.analema.internal/mail/` and sign in as `alice.mwangi@analema.internal`.
2. Send a message to `brian.otieno@analema.internal`, then sign in as Brian and read it.
3. Open the message source and look at the headers (`Received`, `Authentication-Results`, `Message-ID`). You will analyse these in the phishing playbook.

**14.6 Install the Wazuh agent and collect mail logs**
- Install the agent with the dashboard's generated command, and add it to the `linux` group.
- Add the mail logs to the agent (adjust the paths to what exists on your install):
  ```xml
  <localfile>
    <location>/var/log/mail.log</location>
    <log_format>syslog</log_format>
  </localfile>
  <localfile>
    <location>/var/log/dovecot/dovecot.log</location>
    <log_format>syslog</log_format>
  </localfile>
  ```
  Wazuh ships with decoders and rules for Postfix and Dovecot, so authentication failures and mail events appear as alerts.

**14.6b Safety and noise notes**
- **Keep lab mail inside the lab.** The OPNsense rule from [02](02-network-design.md) blocks `MAIL01` from sending SMTP to the internet.
- iRedMail enables **Fail2ban**, which bans IPs after repeated failures. That is realistic, but it will interrupt brute force tests against SSH or IMAP. Record when you change it for a test.
- Take a snapshot after the mailboxes work.

### 15. Snapshot and document

- Snapshot all three VMs: "Agents enrolled, logging enabled".
- Record the Sysmon config source and version, and any changes you made.
- Store sanitised copies of your `agent.conf` files and audit rules in `configs/`. Remove passwords, keys and real addresses.

## Verification

- [ ] **Agents → Overview** shows `DC01`, `WS01`, `LNX01` and `MAIL01` as **Active**.
- [ ] Sysmon events (Event ID 1, 3, 11) appear in Wazuh when you search `data.win.system.providerName:"Microsoft-Windows-Sysmon"`.
- [ ] A PowerShell test is logged. On `WS01`, run an encoded harmless command and look for the script block and process creation events:
  ```powershell
  powershell -EncodedCommand dwBoAG8AYQBtAGkA     # decodes to: whoami
  ```
- [ ] A scheduled task creation is logged:
  ```powershell
  schtasks /create /tn "LabTest" /tr notepad.exe /sc once /st 23:59
  schtasks /delete /tn "LabTest" /f
  ```
  Expect Event ID 4698 in the Security log and Sysmon Event 1 for `schtasks.exe`.
- [ ] A failed logon produces Event 4625. Sign in to `WS01` with a wrong password and check the alert.
- [ ] On `LNX01`, a `sudo` command and a failed SSH login produce Wazuh alerts, and a change to `/etc/passwd` produces an auditd or FIM alert.
- [ ] The AD domain works: `WS01` is joined, and domain users can log in.
- [ ] Mail works: `alice.mwangi` can send to `brian.otieno` in Roundcube, and the Postfix and Dovecot events appear in Wazuh.

_Add screenshots and command output here._

## Troubleshooting

| Problem | Fix |
|---|---|
| Agent cannot connect | Check the CORP → MGMT rule for 1514 and 1515, the server IP in the agent config and the agent service |
| Sysmon events missing in Wazuh | Confirm the Sysmon service runs, the `localfile` block is in the group `agent.conf`, and the agent is in that group |
| `agent.conf` changes not applied | Check the XML for errors, wait a few minutes or restart the agent, and check the manager log (`/var/log/ossec.log`) |
| Windows domain join fails | The client's DNS must be the domain controller. Test with `nslookup analema.internal` |
| No Event 4688 command lines | Enable the command-line registry setting and the "Process Creation" audit policy |
| Too much noise from Sysmon | Tune the config with exclusions, and use a quieter community config at first |
| Clocks differ between hosts | Fix NTP (DC as time source for the domain, OPNsense for Linux). Time skew breaks Kerberos |
| auditd floods the log | Remove the broad `execve` rule or limit it to root, and tune with `-F` filters |

## Screenshots

- `images/04-ad-users-computers.png`
- `images/04-sysmon-events.png`
- `images/04-wazuh-agents-active.png`
- `images/04-powershell-4104-alert.png`

## Result

_Summarise the endpoints, the log sources, the Sysmon config used and anything you tuned._

## Next step

[05 - TheHive and Cortex](05-thehive-cortex.md)
