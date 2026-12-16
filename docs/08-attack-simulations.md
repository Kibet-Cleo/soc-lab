# 08 - Attack Simulations

## Purpose

Prove that the lab works as a SOC. This stage runs controlled attacks against the lab's own systems, then follows the full defender workflow: detect, enrich, ticket, triage, investigate, respond and report. Every simulation tests a detection from [07](07-detection-engineering.md), a playbook from `playbooks/`, and the pipeline from [06](06-soar-integration.md).

The result is evidence: real alerts, real cases, measured response times and documented gaps, which is exactly what a portfolio reviewer wants to see.

## Rules of engagement (read first)

These simulations use real attack tools. Run them **only against your own lab VMs**, in the isolated lab network.

- [ ] The ATTACKER zone can reach CORP, and is **blocked from MGMT and from your home network** ([02](02-network-design.md)). Confirm this before you start.
- [ ] Take a **snapshot** of every victim VM before each scenario, and revert afterwards.
- [ ] Never point these tools at any system you do not own and control.
- [ ] Use lab-only passwords and accounts. Never reuse real credentials.
- [ ] Use harmless actions (for example `whoami`, `notepad.exe`) rather than destructive payloads.
- [ ] Record any Defender exclusion or security setting you weaken for testing, and restore it afterwards.

## Scenario method

Every scenario follows the same loop, written up with the template in `scenarios/_scenario-template.md`:

```mermaid
flowchart LR
    A[Plan<br/>objective, ATT&CK] --> B[Prepare<br/>snapshot, baseline]
    B --> C[Attack<br/>record UTC times]
    C --> D[Detect<br/>Wazuh alert?]
    D --> E[Respond<br/>TheHive case + playbook]
    E --> F[Review<br/>gaps, metrics]
    F --> G[Tune and retest]
    G --> A
```

## Tools

| Tool | Where | Used for |
|---|---|---|
| **Kali Linux** | `10.10.30.10` (ATTACKER) | Nmap, Hydra, NetExec, Impacket, GoPhish |
| **Atomic Red Team** | `WS01` and `DC01` | Small, technique-level tests mapped to ATT&CK |
| **GoPhish** | Kali | Phishing campaigns to the Analema mailboxes, with click tracking |
| **Wazuh, TheHive, Slack** | MGMT | Detection, ticketing and notification |

### Install Atomic Red Team (on the Windows VMs)
Atomic Red Team is open source from Red Canary. Review the project's documentation first, then in an elevated PowerShell on `WS01`:
```powershell
Add-MpPreference -ExclusionPath "C:\AtomicRedTeam"        # lab only, record this in your notes
IEX (IWR 'https://raw.githubusercontent.com/redcanaryco/invoke-atomicredteam/master/install-atomicredteam.ps1' -UseBasicParsing)
Install-AtomicRedTeam -getAtomics
```
Always read a test first, and clean up after it:
```powershell
Invoke-AtomicTest T1053.005 -ShowDetails
Invoke-AtomicTest T1053.005 -TestNumbers <N>
Invoke-AtomicTest T1053.005 -TestNumbers <N> -Cleanup
```

### Prepare Kali
```bash
sudo gunzip /usr/share/wordlists/rockyou.txt.gz         # if still compressed
ip a                                                     # confirm 10.10.30.10
ping -c 2 10.10.20.1
```

## Prerequisites

- [ ] Everything from docs 01 to 07 is working: agents active, Sysmon and PowerShell logs flowing, custom rules deployed, SOAR creating TheHive alerts
- [ ] Kali VM built on `vmbr3` with a static IP, and snapshotted
- [ ] Time synchronised on every VM (log correlation depends on it)
- [ ] The mail server `MAIL01` works and the Analema mailboxes exist ([04](04-endpoints-sysmon.md), step 14)
- [ ] A simple log sheet ready (a table in `scenarios/`) to record **UTC times** of every attacker action

## Before every scenario

1. **Snapshot** the target VMs, and note the Wazuh state.
2. Confirm agents are **Active** and Sysmon is running.
3. Open Wazuh (Threat Hunting / Events), TheHive and Slack, so you can watch the alert arrive.
4. Note the **start time** (UTC).
5. Decide who you are: attacker first, then analyst. Do the analysis only after the attack is complete.

## Scenarios

### Scenario 1: Network reconnaissance

| | |
|---|---|
| **Objective** | Discover live hosts and services in CORP |
| **ATT&CK** | T1046 Network Service Discovery, T1018 Remote System Discovery |
| **Attacker** | Kali, `10.10.30.10` |
| **Targets** | `10.10.20.0/24` |

**Attack**
```bash
sudo nmap -sn 10.10.20.0/24                      # host discovery
sudo nmap -sS -sV -T4 10.10.20.10,21,31          # service scan of the three hosts
```
**Expected telemetry:** OPNsense firewall logs showing many blocked or passed connections, Suricata scan signatures if installed, and Sysmon network events on the targets.

**Expected detection:** a Suricata or OPNsense scan alert forwarded to Wazuh. If none appears, that is a **detection gap**: add a rule for many connections from one source in a short time.

**Response:** treat as low or medium severity, enrich the source IP (internal, from the ATTACKER zone) and note that the source should never appear in CORP in real life.

**Extra check, segmentation:** scan `10.10.10.0/24` and `192.168.100.0/24` from Kali. Every port should show as filtered. Record this as proof that the zones are isolated.

### Scenario 2: SSH brute force, then successful login

| | |
|---|---|
| **Objective** | Guess an SSH password and log in |
| **ATT&CK** | T1110.001 Password Guessing, T1078 Valid Accounts |
| **Target** | `LNX01`, `10.10.20.31` |
| **Playbook** | PB-001 Brute Force |

**Attack** (use a small wordlist that includes the real lab password, so the attempt succeeds)
```bash
hydra -l testuser -P mini-wordlist.txt -t 4 ssh://10.10.20.31
ssh testuser@10.10.20.31
```
**Expected detection:** Wazuh rule `5763` (SSH brute force) at level 10, then custom rule `100110` (login after brute force) at level 13. Both should reach TheHive and Slack.

**Analyst response:** follow PB-001. Confirm the success, review post-login activity, block the source IP, lock the account, and close with a summary.

### Scenario 3: Password spraying against Active Directory

| | |
|---|---|
| **Objective** | Try one password across many domain accounts |
| **ATT&CK** | T1110.003 Password Spraying |
| **Target** | `DC01`, `10.10.20.10` |
| **Playbook** | PB-001 Brute Force |

**Attack**
```bash
# users.txt contains the Analema usernames (alice.mwangi, brian.otieno, svc-sql, ...)
nxc smb 10.10.20.10 -u users.txt -p '<ONE_LAB_PASSWORD>' --continue-on-success
```
**Expected telemetry:** Windows Security events 4625 (failed logon) and 4771 or 4776 for each account, and 4624 for any success.

**Expected detection:** Wazuh Windows logon failure rules, including multiple failures from one source (`60204`). Spraying uses **one attempt per account**, so a per-account threshold will miss it. This scenario shows why detection logic must count failures **per source across many accounts**. If it is not detected, write a rule for that pattern.

### Scenario 4: Phishing email to a staff mailbox

| | |
|---|---|
| **Objective** | Deliver a phishing email to an Analema employee, have the user act on it, and work the case end to end |
| **ATT&CK** | T1566.002 Spearphishing Link, T1204 User Execution, T1059.001 PowerShell |
| **Attacker** | Kali with GoPhish, acting as an external sender using the lookalike domain `analema-support.example` |
| **Target** | `alice.mwangi@analema.internal` on `MAIL01`, user on `WS01` |
| **Playbooks** | PB-002 Phishing, PB-003 Malware |

**Prepare**
1. On `MAIL01`, confirm the mailboxes work and take a snapshot.
2. **Install GoPhish on Kali.** Download the latest Linux release from the GoPhish releases page on GitHub (check the current version), unzip it, and edit `config.json`:
   - leave `admin_server` on `127.0.0.1:3333` (open `https://127.0.0.1:3333` in Kali's browser)
   - set `phish_server` to listen on `0.0.0.0:8080`
   ```bash
   chmod +x gophish
   sudo ./gophish          # the first-run admin password is printed in the console output
   ```
3. On OPNsense, add the **temporary** rule `CORP → ATTACKER 8080/tcp` (logged), so the user's click can reach Kali. Remove it afterwards.

**Build the campaign in GoPhish** (lab only, with a fake test password and never a real one)
1. **Sending Profile:** name `Analema-MAIL01`, From `IT Support <it-support@analema-support.example>`, host `10.10.20.40:25`, no username or password, tick **Ignore Certificate Errors**.
2. **Landing Page:** a simple page titled "Analema password check (lab test)" with a form, and **Capture Submitted Data** ticked.
3. **Email Template:** subject `Action required: your Analema password expires today`, with a link to `{{.URL}}` and the tracking image enabled.
4. **Users & Groups:** one group with `Alice Mwangi`, `alice.mwangi@analema.internal`.
5. **Campaign:** select the profile, page, template and group, set the URL to `http://10.10.30.10:8080`, and launch.

**Attack: the user acts**
1. On `WS01`, sign in to Roundcube as Alice, open the email and click the link. GoPhish records the open and the click.
2. Simulate the follow-on payload with the harmless encoded command:
   ```powershell
   powershell -EncodedCommand dwBoAG8AYQBtAGkA
   ```

**Expected telemetry**
- **`MAIL01`:** Postfix log entries for the connection from `10.10.30.10`, the sender and recipient, and the stored message, plus the SPF result in the message headers (the sender domain is not covered by your SPF record).
- **OPNsense:** the logged connection from `WS01` to Kali on port 8080.
- **`WS01`:** Sysmon network and process events, PowerShell script block logs and Security 4688.
- **GoPhish:** a timeline of "Email Sent", "Email Opened" and "Clicked Link", which also gives you click-rate numbers for the write-up.

**Expected detection**
- Wazuh alerts from the Postfix logs and the OPNsense connection, and custom rule `100100` (level 12) for the encoded command.
- There is **no mail-content detection** yet. Use this as a backlog item for doc 07: a rule for mail from lookalike domains, and for SPF or DMARC failures.

**Analyst response**
1. Alice forwards the email to `phishing@analema.internal`, and the SOAR or an analyst opens a TheHive alert.
2. Follow **PB-002**: analyse the headers (`Received`, `Authentication-Results`), find every recipient in the Postfix log, check who clicked, purge the message with the mail-server commands from the playbook, and block the sender domain.
3. Follow **PB-003** for `WS01`: isolate it, check persistence and scope the same indicators on other hosts.
4. Reset Alice's password if she entered credentials, and close the case with a summary.

**Clean up:** remove the temporary firewall rule, stop GoPhish, and revert the `WS01` and `MAIL01` snapshots.

### Scenario 5: Persistence

| | |
|---|---|
| **Objective** | Keep access after a reboot |
| **ATT&CK** | T1053.005 Scheduled Task, T1547.001 Registry Run Keys |
| **Target** | `WS01` |
| **Playbook** | PB-003 Malware |

**Attack**
```powershell
schtasks /create /tn "LabUpdater" /tr notepad.exe /sc onlogon
Invoke-AtomicTest T1547.001 -ShowDetails        # read, then run a suitable test
```
**Expected detection:** rule `100140` (scheduled task created) from Event 4698, Sysmon Event 13 for the Run key, and a Wazuh file integrity or registry alert if configured.

**Cleanup:** `schtasks /delete /tn "LabUpdater" /f` and `Invoke-AtomicTest T1547.001 -Cleanup`.

### Scenario 6: Credential access in Active Directory

| | |
|---|---|
| **Objective** | Obtain credential material from the domain |
| **ATT&CK** | T1558.003 Kerberoasting, T1003.001 LSASS Memory |
| **Targets** | `DC01` (Kerberos), `WS01` (LSASS) |

**Attack: Kerberoasting** (requests a service ticket for the `svc-sql` account you created in doc 04)
```bash
impacket-GetUserSPNs analema.internal/alice.mwangi:'<LAB_PASSWORD>' -dc-ip 10.10.20.10 -request
```
**Expected detection:** Event 4769 with RC4 encryption on a user-account SPN, triggering custom rule `100120`.

**Attack: LSASS access.** Use the Atomic Red Team test for T1003.001 after reading its details, inside the isolated lab only.

**Expected detection:** Sysmon Event 10 on `lsass.exe`, triggering rule `100130`. Defender may block it first. If so, record what Defender did, because blocking is itself a valid outcome, and test again with Defender's detection logged rather than relied on.

**Analyst response:** treat as high severity. Reset the affected account passwords, check for follow-on logons from the same account, and review the DC's authentication logs.

### Scenario 7 (stretch): Lateral movement

| | |
|---|---|
| **Objective** | Move from the workstation to another host with a valid account |
| **ATT&CK** | T1021.002 SMB/Windows Admin Shares, T1550 Use of Alternate Authentication Material |
| **Targets** | `WS01` to `DC01` |

Use an authenticated remote execution test from a tool such as NetExec or an Atomic test, with a lab account only. **Expected telemetry:** Event 4624 with logon type 3, Event 5140 or 5145 (share access), Event 7045 or 4697 (service installed), and unusual process trees in Sysmon. This scenario usually exposes **detection gaps**, so treat it as the backlog driver for doc 07.

### Scenario 8 (capstone): Full attack chain

Combine the scenarios into one story, run over a single session with a timeline:

1. **Recon** (Scenario 1) from Kali.
2. **Initial access:** simulated phishing click on `WS01` (Scenario 4).
3. **Persistence** on `WS01` (Scenario 5).
4. **Credential access:** Kerberoast `svc-sql` (Scenario 6).
5. **Lateral movement** to `DC01` (Scenario 7).

**Analyst side:** work the alerts as they arrive, promote them into a **single case**, link the observables, assign tasks, follow the playbooks, contain and eradicate, and write the incident report with `reports/_incident-report-template.md`.

Record the chain:

| Step | Technique | Attacker action time (UTC) | Alert time (UTC) | Detected? | Rule / source | Time to detect |
|---|---|---|---|---|---|---|
| 1 | T1046 | | | | | |
| 2 | T1059.001 | | | | | |
| 3 | T1053.005 | | | | | |
| 4 | T1558.003 | | | | | |
| 5 | T1021.002 | | | | | |

## After every scenario

1. **Stop the attack** and note the end time.
2. **Capture evidence:** screenshots of the Wazuh alerts (rule ID, level, MITRE tag), the TheHive alert and case, the Slack message and the enrichment results.
3. **Export** the case summary and the relevant alert JSON, with sensitive values removed.
4. **Clean up:** run Atomic `-Cleanup`, remove test accounts and tasks, and **revert the snapshot**.
5. **Restore** any weakened setting (for example the Defender exclusion).
6. **Write up** the scenario in `scenarios/` with the template.
7. **Feed the findings back:** update the detection backlog, tune noisy rules, adjust playbooks.

## Results log

Keep one summary table in `scenarios/README.md` and in your main README:

| Scenario | ATT&CK | Detected | Rule(s) | Time to detect | Time to contain | Gaps found | Follow-up |
|---|---|---|---|---|---|---|---|
| 1 Recon | T1046 | | | | | | |
| 2 SSH brute force | T1110.001 | | 5763, 100110 | | | | |
| 3 Password spraying | T1110.003 | | | | | | |
| 4 Phishing execution | T1059.001 | | 100100 | | | | |
| 5 Persistence | T1053.005 | | 100140 | | | | |
| 6 Credential access | T1558.003, T1003.001 | | 100120, 100130 | | | | |
| 7 Lateral movement | T1021.002 | | | | | | |
| 8 Full chain | Multiple | | | | | | |

### Metrics to calculate

| Metric | Formula |
|---|---|
| **MTTD** | Alert time minus attacker action time |
| **MTTA** (acknowledge) | TheHive acknowledgement time minus alert time |
| **MTTR** | Containment time minus alert time |
| **Detection rate** | Scenarios with a timely alert ÷ scenarios run |
| **False positive rate** | Benign alerts ÷ total alerts during the run |

Put the best numbers in your main README, with a dashboard screenshot.

## Next level (optional)

- **Run the chain weekly,** and track MTTD and MTTR over time as you tune.
- **Swap roles:** have a friend or colleague attack while you defend, to remove your own bias.
- **Threat hunting:** after a scenario, search the logs for the technique **without** relying on alerts, and write down what you find.
- **Add the vulnerability scanner** (Greenbone) to model the "find, prioritise, patch, rescan" cycle.

## Verification

- [ ] Each scenario has a written record with UTC times, alerts, the TheHive case and the outcome.
- [ ] At least one scenario produced a **detection gap**, and you fixed it with a new or tuned rule.
- [ ] The full attack chain was worked end to end as a single case with an incident report.
- [ ] Victim VMs were reverted to clean snapshots, and test accounts, tasks and exclusions were removed.
- [ ] The results table and metrics are filled in and committed.
- [ ] No sensitive data (passwords, API keys, real IPs) appears in the committed evidence.

## Troubleshooting

| Problem | Fix |
|---|---|
| Kali cannot reach CORP | Check the ATTACKER → CORP rule order, the Kali gateway (`10.10.30.1`) and OPNsense interface assignments |
| Kali can reach MGMT or the home network | A broad allow rule sits above your block rule. Fix the order and re-test |
| No alert appears for an attack | Check the agent is active, the log source is collected, the rule fires in `wazuh-logtest` and the manager restarted |
| Alert appears in Wazuh but not in TheHive | Check the level against the integration threshold, the SOAR workflow execution and the TheHive API key |
| Atomic tests are blocked | Defender is working. Record it, and use a lab-only exclusion if you need to test detection logic |
| Atomic install fails | Check internet access from the VM and the PowerShell execution policy |
| Hydra finds nothing | Check the wordlist, the user, and that SSH password authentication is enabled on `LNX01` |
| Kerberoast returns no ticket | Check the SPN on `svc-sql`, the DC IP and DNS, and that the clocks match within five minutes |
| Too many duplicate tickets | Add de-duplication in the SOAR and raise the Wazuh integration level |
| Timeline does not line up | Fix time sync (NTP) on every VM, and use UTC in your notes |

## Screenshots

- `images/08-kali-attack-output.png`
- `images/08-wazuh-alerts-timeline.png`
- `images/08-thehive-case-timeline.png`
- `images/08-slack-notifications.png`
- `images/08-attack-navigator-coverage.png`

## Result

_Summarise the scenarios you ran, the detections that worked, the gaps you found and fixed, and your final MTTD and MTTR figures._

## Next steps

- Update the main [README](../README.md): hardware, metrics, lessons learned and roadmap.
- Publish sanitised configs, rules, playbooks and write-ups.
- Add the vulnerability management stage and further detections from your backlog.
