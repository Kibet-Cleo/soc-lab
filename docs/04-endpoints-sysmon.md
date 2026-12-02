# 04 - Endpoints and Sysmon

## Purpose

Build the monitored "company": an Active Directory domain with Windows and Linux endpoints, instrumented so that attacker behaviour produces rich, searchable telemetry in Wazuh. Default operating system logs miss most attacker activity, so this stage adds **Sysmon**, **PowerShell logging**, **command-line auditing** and **auditd**.

This stage ends with a domain controller, a Windows workstation and an Ubuntu server, all reporting to Wazuh with the logging needed to detect the attacks in [08 - Attack Simulations](08-attack-simulations.md).

## Endpoints in the lab

| Host | Zone | IP | Role | Telemetry |
|---|---|---|---|---|
| `DC01` | CORP | `10.10.20.10` | Domain controller, DNS (`corp.lab.local`) | Windows Security, Sysmon, PowerShell, Wazuh agent |
| `WS01` | CORP | `10.10.20.21` | Windows 10/11 workstation (domain-joined) | Windows Security, Sysmon, PowerShell, Wazuh agent |
| `LNX01` | CORP | `10.10.20.31` | Ubuntu server (SSH, web app) | auth logs, auditd, Wazuh agent |

## Prerequisites

- [ ] Wazuh running and reachable on `10.10.10.10` ([03](03-wazuh-setup.md))
- [ ] CORP → MGMT firewall rule for ports `1514/tcp` and `1515/tcp` ([02](02-network-design.md))
- [ ] ISOs uploaded: Windows Server (evaluation), Windows 10/11 (evaluation), Ubuntu Server
- [ ] VirtIO driver ISO uploaded for the Windows VMs
- [ ] Agent groups planned in Wazuh: `windows`, `linux`, `domain-controllers`

## Steps

### 1. Build the VMs in Proxmox

| VM | vCPU | RAM | Disk | Notes |
|---|---|---|---|---|
| `DC01` | 2 | 3-4 GB | 60 GB | Windows Server, bridge `vmbr2` |
| `WS01` | 2 | 3-4 GB | 60 GB | Windows 10/11, bridge `vmbr2` |
| `LNX01` | 1 | 2 GB | 30 GB | Ubuntu Server, bridge `vmbr2` |

- Use VirtIO disk and network devices and load the VirtIO drivers during the Windows install.
- **Windows 11** needs UEFI (OVMF) and a virtual TPM. In Proxmox, set the BIOS to `OVMF (UEFI)`, add an **EFI disk** and a **TPM state** disk, and use machine type `q35`.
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
Install-ADDSForest -DomainName "corp.lab.local" -DomainNetbiosName "CORP" -InstallDns
```
The server restarts when finished.

Set the DNS forwarder so the domain can resolve internet names through pfSense:
```powershell
Add-DnsServerForwarder -IPAddress 10.10.20.1
```

### 3. Create a realistic directory

Make the domain look like a small company, with organisational units, users and groups:
```powershell
New-ADOrganizationalUnit -Name "LabUsers" -Path "DC=corp,DC=lab,DC=local"
New-ADOrganizationalUnit -Name "LabServers" -Path "DC=corp,DC=lab,DC=local"

$pw = ConvertTo-SecureString "<STRONG_LAB_PASSWORD>" -AsPlainText -Force
New-ADUser -Name "Alice Mwangi" -SamAccountName alice -AccountPassword $pw -Enabled $true -Path "OU=LabUsers,DC=corp,DC=lab,DC=local"
New-ADUser -Name "Brian Otieno" -SamAccountName brian -AccountPassword $pw -Enabled $true -Path "OU=LabUsers,DC=corp,DC=lab,DC=local"
New-ADGroup -Name "IT-Admins" -GroupScope Global -Path "OU=LabUsers,DC=corp,DC=lab,DC=local"
Add-ADGroupMember -Identity "IT-Admins" -Members brian
```
- Use different roles (standard user, IT admin, service account) so privilege-escalation scenarios make sense.
- For Kerberoasting practice, create a **service account with an SPN** and a deliberately weak password. Do this in the lab only and document it clearly as an intentional weakness:
  ```powershell
  New-ADUser -Name "svc-sql" -SamAccountName svc-sql -AccountPassword $pw -Enabled $true
  setspn -S MSSQLSvc/ws01.corp.lab.local:1433 svc-sql
  ```
- Never reuse a real password.

### 4. Join the workstation to the domain

On `WS01`, point DNS at the domain controller, then join:
```powershell
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 10.10.20.10
Add-Computer -DomainName corp.lab.local -Credential CORP\Administrator -Restart
```
Log in as a domain user such as `CORP\alice`, and make `CORP\IT-Admins` a local administrator on `WS01` if you want an IT admin scenario.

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
2. Download a well-known community configuration, for example **SwiftOnSecurity `sysmon-config`** or **Olaf Hartong `sysmon-modular`**, from their GitHub repositories. Review it before use.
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

### 14. Snapshot and document

- Snapshot all three VMs: "Agents enrolled, logging enabled".
- Record the Sysmon config source and version, and any changes you made.
- Store sanitised copies of your `agent.conf` files and audit rules in `configs/`. Remove passwords, keys and real addresses.

## Verification

- [ ] **Agents → Overview** shows `DC01`, `WS01` and `LNX01` as **Active**.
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

_Add screenshots and command output here._

## Troubleshooting

| Problem | Fix |
|---|---|
| Agent cannot connect | Check the CORP → MGMT rule for 1514 and 1515, the server IP in the agent config and the agent service |
| Sysmon events missing in Wazuh | Confirm the Sysmon service runs, the `localfile` block is in the group `agent.conf`, and the agent is in that group |
| `agent.conf` changes not applied | Check the XML for errors, wait a few minutes or restart the agent, and check the manager log (`/var/log/ossec.log`) |
| Windows domain join fails | The client's DNS must be the domain controller. Test with `nslookup corp.lab.local` |
| No Event 4688 command lines | Enable the command-line registry setting and the "Process Creation" audit policy |
| Too much noise from Sysmon | Tune the config with exclusions, and use a quieter community config at first |
| Windows 11 will not install | Add a vTPM and an EFI disk, and use `OVMF` and `q35` |
| Clocks differ between hosts | Fix NTP (DC as time source for the domain, pfSense for Linux). Time skew breaks Kerberos |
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