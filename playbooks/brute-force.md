# Playbook: Brute Force / Password Attacks

| Field | Value |
|---|---|
| **Playbook ID** | PB-001 |
| **Version** | 1.0 |
| **Owner** | SOC Lead |
| **Applies to** | SSH, RDP, SMB, web logins, VPN, Active Directory |
| **MITRE ATT&CK** | T1110 Brute Force (.001 Guessing, .003 Spraying, .004 Credential Stuffing), T1078 Valid Accounts, T1021 Remote Services |

## Severity and SLA

| Severity | Condition | Respond within | Contain within |
|---|---|---|---|
| **Low** | Failed attempts only, internet-facing, no success, no valid usernames | 4 hours | 8 hours |
| **Medium** | Many failures against valid usernames, no success | 1 hour | 4 hours |
| **High** | **Successful login after failures**, or spraying across many accounts | 15 minutes | 1 hour |
| **Critical** | Successful login to a privileged or admin account, or post-login activity (new process, new user, lateral movement) | 15 minutes | 30 minutes |

Escalate one level if the target is a domain controller, a server holding sensitive data, or an admin account.

## Trigger

Any of the following alerts starts this playbook (verify rule IDs against your Wazuh version):

| Source | Alert |
|---|---|
| Wazuh (Linux) | `5710`, `5712`, `5763` (sshd brute force / non-existent user / repeated auth failures), `5551` (PAM multiple failed logins) |
| Wazuh (Windows) | `60122` (logon failure), `60204` (multiple Windows logon failures) |
| Windows Security log | Event **4625** (failed logon), **4740** (account lockout), **4776** (NTLM validation failure) |
| Suricata / firewall | Repeated connection attempts to SSH (22), RDP (3389) or SMB (445) from one source |
| User report | Repeated lockouts or unexpected MFA prompts |

## Roles

| Role | Responsibility |
|---|---|
| Tier 1 | Triage, enrich, close false positives, escalate |
| Tier 2 | Investigate, decide containment, coordinate recovery |
| SOC Lead | Approve high-impact actions (host isolation, privileged account disable) |

## Decision flow

```mermaid
flowchart TD
    A[Alert received in TheHive] --> B{Valid alert?}
    B -- No --> C[Close as false positive and log tuning note]
    B -- Yes --> D{Any successful login<br/>from the same source/account?}
    D -- No --> E[Block source, monitor, close as attempted attack]
    D -- Yes --> F[Escalate to case: assume compromise]
    F --> G[Contain account and host]
    G --> H[Investigate post-login activity]
    H --> I[Eradicate and recover]
    E --> J[Closure and lessons learned]
    I --> J
```

## Triage (Tier 1)

- [ ] Acknowledge the alert in TheHive and note the time (starts MTTR).
- [ ] Record: **source IP, target host, target account(s), service/protocol, number of attempts, time window**.
- [ ] Classify the attack pattern:
  - **Brute force:** many passwords against **one** account
  - **Password spraying:** one or few passwords against **many** accounts
  - **Credential stuffing:** valid-looking pairs from a leaked list, often across many accounts
- [ ] **Check for a success after the failures** (the most important question):

  Wazuh Discover (adjust field names to your index):
  ```
  data.srcip:"<SOURCE_IP>" AND (rule.id:(5715 OR 60106 OR 5501))
  ```
  Linux:
  ```bash
  grep "Accepted" /var/log/auth.log | grep "<SOURCE_IP>"
  ```
  Windows (Event Viewer or PowerShell):
  ```powershell
  Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4624} |
    Where-Object { $_.Message -match '<SOURCE_IP>' } | Select -First 20
  ```
- [ ] Enrich the source IP (automatic via SOAR if built; otherwise manual):
  - AbuseIPDB: abuse confidence score and report history
  - VirusTotal: detections and relations
  - GeoIP: country, ASN, hosting provider
  - Is it an **internal IP**? If so, treat as higher risk (possible lateral movement or insider).
- [ ] Check if the activity is expected:
  - Authorised vulnerability scan or pentest? (check the change calendar)
  - Misconfigured service or script using an old password?
  - User who forgot their password (single account, a few attempts, known user, known location)?
- [ ] **Decide:**
  - False positive, or expected activity → close with a reason documented.
  - Failed attempts only → apply Containment step 1, set severity Low/Medium, monitor.
  - Any success, or spraying across accounts → **escalate to Tier 2 and promote to a case** (severity High).

## Investigation (Tier 2)

- [ ] **Scope the attack:** how many source IPs, how many target accounts, how many hosts, start and end time.

  Wazuh query for all targets from the source:
  ```
  data.srcip:"<SOURCE_IP>"
  ```
- [ ] **Confirm whether any attempt succeeded** and identify the account, host, logon type and time:
  - Windows 4624 logon types: **3** (network), **10** (RDP), **2** (interactive)
  - Linux: `Accepted password` / `Accepted publickey` in `/var/log/auth.log`, plus `last` and `lastb`
- [ ] If a login succeeded, **review post-login activity** from that time forward:
  - [ ] New processes (Sysmon Event ID 1), especially `cmd.exe`, `powershell.exe`, `whoami`, `net user`, `curl`, `wget`
  - [ ] New accounts, group changes (Event 4720, 4732), sudoers changes
  - [ ] New services, scheduled tasks or cron jobs (persistence)
  - [ ] Outbound connections to unusual IPs (Sysmon Event ID 3, Suricata, firewall logs)
  - [ ] Other hosts the account logged into (lateral movement)
  - [ ] File access or data staging
- [ ] **Check the same account and IP across other systems** (VPN, email, web apps, cloud).
- [ ] Check password hygiene: was the password weak, reused or in a known breach?
- [ ] Add findings as **observables** in TheHive (IPs, usernames, hostnames, hashes) and run Cortex analyzers.
- [ ] Map findings to MITRE ATT&CK techniques and add them to the case.
- [ ] Record a timeline in the case: first attempt, last attempt, success (if any), first post-login action.

## Containment

**1. Attempts only, no success**
- [ ] Block the source IP at the firewall/pfSense, or via Wazuh active response (`firewall-drop`).
  ```bash
  # Linux host (temporary example)
  sudo ufw deny from <SOURCE_IP>
  ```
  ```powershell
  # Windows host
  New-NetFirewallRule -DisplayName "Block <SOURCE_IP>" -Direction Inbound -RemoteAddress <SOURCE_IP> -Action Block
  ```
- [ ] If the account is under attack, confirm lockout policy is active.
- [ ] Add the IP to the watchlist or blocklist for 7 to 30 days.

**2. A login succeeded (assume compromise)**
- [ ] **Disable or lock the account** (get SOC Lead approval for privileged accounts):
  ```powershell
  Disable-ADAccount -Identity <username>
  ```
  ```bash
  sudo usermod -L <username>
  ```
- [ ] **Terminate active sessions** (`query user` / `logoff <id>` on Windows, `pkill -KILL -u <username>` on Linux).
- [ ] **Reset the password** and require MFA re-enrolment where it is available.
- [ ] **Isolate the host** from the network if post-login malicious activity is found (Wazuh active response, hypervisor network disconnect, or VLAN change). Take a snapshot first if it is a VM.
- [ ] Block the source IP as above.
- [ ] Preserve evidence before changes: export logs, take a memory capture or a Velociraptor collection if available.

## Eradication and recovery

- [ ] Remove any persistence found (new users, services, scheduled tasks, SSH keys, startup items).
- [ ] Remove malware or tools dropped by the attacker; verify with an AV/EDR scan and Velociraptor hunt.
- [ ] Rotate credentials for every account used on the compromised host, including service accounts and any shared passwords.
- [ ] Patch or harden the exposed service:
  - Disable password authentication for SSH and use keys only
  - Restrict RDP and SSH to VPN or allowed IP ranges
  - Enforce account lockout policy and MFA
  - Remove default or unused accounts
- [ ] Restore the host from a clean snapshot or rebuild it if integrity cannot be confirmed.
- [ ] Re-enable the account and the network connection only after verification.
- [ ] **Monitor** the account, host and source IP closely for at least 7 days.

## Closure

- [ ] Set the final classification: **True positive (compromise)**, **True positive (attempt blocked)**, **False positive**, or **Benign (expected activity)**.
- [ ] Write the case summary: what happened, how it was detected, impact, actions taken, root cause.
- [ ] Record metrics:
  - **MTTD:** first attempt time to alert time
  - **MTTR:** alert time to containment time
- [ ] List lessons learned and gaps (missing logs, slow response, weak policy).
- [ ] Raise a **detection tuning ticket** where needed:
  - Adjust thresholds (for example failures per minute per source)
  - Add allowlists for scanners and known scripts
  - Add a rule for success after repeated failures
  - Add correlation for spraying (many accounts, one source)
- [ ] Update this playbook if a step was missing or unclear.
- [ ] Close the TheHive case.

## TheHive task template

Create these tasks automatically when a case is created from this playbook:

| # | Task | Owner |
|---|---|---|
| 1 | Validate alert and classify attack pattern | Tier 1 |
| 2 | Enrich source IP and check for success | Tier 1 |
| 3 | Scope the attack across hosts and accounts | Tier 2 |
| 4 | Review post-login activity | Tier 2 |
| 5 | Contain: block IP, lock account, isolate host | Tier 2 |
| 6 | Eradicate and harden | Tier 2 |
| 7 | Recover and monitor | Tier 2 |
| 8 | Close case, report and tuning ticket | SOC Lead |

## Automation opportunities (Tines / Shuffle)

- Auto-enrich the source IP (AbuseIPDB, VirusTotal) and attach results to the TheHive alert.
- Auto-deduplicate repeated alerts from the same source IP within 15 minutes.
- Post a Slack message with severity, source IP, target and a link to the case.
- Ask for approval in Slack before disabling an account or isolating a host.
- Auto-block IPs with a high abuse score after analyst approval.

## Test this playbook (lab only)

Run these against **your own lab VMs** and confirm the alert, ticket and playbook flow works end to end:

```bash
# From Kali against the Ubuntu victim
hydra -l testuser -P /usr/share/wordlists/rockyou.txt ssh://<UBUNTU_IP> -t 4

# Spraying simulation against the AD / Windows host
crackmapexec smb <WINDOWS_IP> -u users.txt -p 'Winter2026!' --continue-on-success
```

Record in `scenarios/`: the commands used, the alerts fired, the case created and the time to containment.

## References

- MITRE ATT&CK T1110: https://attack.mitre.org/techniques/T1110/
- Wazuh rules documentation: https://documentation.wazuh.com/
- Microsoft: Event 4625 and 4624 logon type reference