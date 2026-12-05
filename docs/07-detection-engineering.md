# 07 - Detection Engineering

## Purpose

Turn raw telemetry into reliable alerts. Wazuh ships with thousands of rules, but a SOC's value comes from detections tuned to its own environment and mapped to attacker behaviour. This stage covers how the lab **writes, tests, documents, tunes and maintains** detections, treating them like code.

By the end you will have custom Wazuh rules for several ATT&CK techniques, a repeatable test method, a tuning process for false positives, and a detection catalogue you can show in your portfolio.

## The detection lifecycle

```mermaid
flowchart LR
    A[Pick a technique<br/>MITRE ATT&CK] --> B[Simulate it<br/>Atomic Red Team / Kali]
    B --> C{Did Wazuh alert?}
    C -- No --> D[Find the log evidence<br/>write a rule]
    C -- Yes --> E[Check quality<br/>severity, noise, context]
    D --> F[Test with wazuh-logtest]
    E --> F
    F --> G[Deploy and re-run attack]
    G --> H[Tune false positives]
    H --> I[Document and commit]
    I --> A
```

This is the **purple-team loop**: attack, check detection, fix the gap, repeat.

## Prerequisites

- [ ] Wazuh with Windows and Linux agents, Sysmon and PowerShell logging ([03](03-wazuh-setup.md), [04](04-endpoints-sysmon.md))
- [ ] The alert pipeline into TheHive ([06](06-soar-integration.md)), so you can see how detections behave end to end
- [ ] Kali and Atomic Red Team available for simulation ([08](08-attack-simulations.md))
- [ ] A Git working copy of the repo, where detections will be stored

## Steps

### 1. Understand how Wazuh rules work

- **Decoders** parse a raw log into fields (for example `srcip`, `win.eventdata.commandLine`).
- **Rules** match on those fields and assign a **level (0 to 15)** and a description.
- Custom rules live in `/var/ossec/etc/rules/local_rules.xml`. Use IDs in the range **100000 to 120000** so they never clash with built-in rules.
- Rules can chain: `<if_sid>` builds on another rule, and `<if_matched_sid>` with `frequency` and `timeframe` builds **correlations**.
- Field names differ by context. In a rule, a Windows field is `win.eventdata.commandLine`. In the indexed alert and in dashboard searches it appears as `data.win.eventdata.commandLine`.

**Level guidance for the lab**

| Level | Meaning | SOC handling |
|---|---|---|
| 0 | Ignore (used for tuning) | No alert |
| 3 to 6 | Informational / low | Dashboard only |
| 7 to 9 | Suspicious | Visible, not ticketed |
| 10 to 11 | Likely malicious activity | Ticket in TheHive (medium) |
| 12 to 13 | Confirmed technique or chain | Ticket (high) |
| 14 to 15 | Critical (ransomware, domain compromise) | Ticket (critical), immediate response |

This matches the severity mapping used by the SOAR in doc 06.

### 2. Set up a detection-as-code workflow

Keep detections in the repo and deploy from there:
```
detections/
├── README.md                 # catalogue and coverage table
├── wazuh/
│   └── local_rules.xml       # custom Wazuh rules
├── sigma/                    # Sigma rules you studied or adapted
└── tests/                    # one test note per detection (attack command, expected alert)
```
Deploy to the Wazuh server (copy the file, then validate and restart):
```bash
sudo cp local_rules.xml /var/ossec/etc/rules/local_rules.xml
sudo /var/ossec/bin/wazuh-analysisd -t        # checks the configuration and rules for errors
sudo systemctl restart wazuh-manager
```
Always run the syntax check first. A broken rule file can stop the manager from starting, so take a snapshot or a copy of the old file before changes.

### 3. Write your first detections

Start with five rules that cover different tactics. Each uses fields that exist in the Sysmon and Windows Security logs you configured in doc 04.

Add to `local_rules.xml`:

```xml
<group name="local,lab_detections,">

  <!-- 100100: Encoded PowerShell command (Sysmon Event 1) -->
  <rule id="100100" level="12">
    <decoded_as>windows_eventchannel</decoded_as>
    <field name="win.system.providerName">Microsoft-Windows-Sysmon</field>
    <field name="win.system.eventID">^1$</field>
    <field name="win.eventdata.commandLine" type="pcre2">(?i)powershell(\.exe)?.*\s-(e|enc|encodedcommand)\s</field>
    <description>PowerShell started with an encoded command on $(win.system.computer)</description>
    <mitre>
      <id>T1059.001</id>
      <id>T1027</id>
    </mitre>
    <group>powershell,execution,</group>
  </rule>

  <!-- 100110: SSH login succeeded shortly after a brute force from the same IP -->
  <rule id="100110" level="13" timeframe="300">
    <if_sid>5715</if_sid>
    <if_matched_sid>5763</if_matched_sid>
    <same_source_ip />
    <description>SSH login succeeded after brute force from the same source IP $(srcip)</description>
    <mitre>
      <id>T1110</id>
      <id>T1078</id>
    </mitre>
    <group>authentication_success,credential_access,</group>
  </rule>

  <!-- 100120: Possible Kerberoasting - RC4 service ticket for a user-account SPN (Event 4769) -->
  <rule id="100120" level="10">
    <decoded_as>windows_eventchannel</decoded_as>
    <field name="win.system.eventID">^4769$</field>
    <field name="win.eventdata.ticketEncryptionType">^0x17$</field>
    <field name="win.eventdata.serviceName" type="pcre2" negate="yes">(?i)(krbtgt|\$$)</field>
    <description>Possible Kerberoasting: RC4 service ticket requested for $(win.eventdata.serviceName)</description>
    <mitre>
      <id>T1558.003</id>
    </mitre>
    <group>kerberoasting,credential_access,</group>
  </rule>

  <!-- 100130: Process opened a handle to LSASS (Sysmon Event 10) -->
  <rule id="100130" level="12">
    <decoded_as>windows_eventchannel</decoded_as>
    <field name="win.system.providerName">Microsoft-Windows-Sysmon</field>
    <field name="win.system.eventID">^10$</field>
    <field name="win.eventdata.targetImage" type="pcre2">(?i)\\lsass\.exe$</field>
    <field name="win.eventdata.grantedAccess" type="pcre2">(?i)^0x(1010|1038|1fffff|143a)$</field>
    <description>Process $(win.eventdata.sourceImage) accessed LSASS memory (possible credential dumping)</description>
    <mitre>
      <id>T1003.001</id>
    </mitre>
    <group>credential_access,lsass,</group>
  </rule>

  <!-- 100140: New scheduled task created (Security Event 4698) -->
  <rule id="100140" level="8">
    <decoded_as>windows_eventchannel</decoded_as>
    <field name="win.system.eventID">^4698$</field>
    <description>Scheduled task created on $(win.system.computer): $(win.eventdata.taskName)</description>
    <mitre>
      <id>T1053.005</id>
    </mitre>
    <group>persistence,</group>
  </rule>

</group>
```

Notes on these rules:
- **Check the field names against a real event.** Open a matching event in the dashboard (Discover) and look at the JSON. Names such as `win.eventdata.commandLine` depend on the decoder and version.
- The **Kerberoasting** rule uses ticket encryption type `0x17` (RC4), which is the classic indicator. Modern environments use AES, so RC4 requests for service accounts stand out. Expect some false positives from legacy systems.
- The **LSASS** rule filters on common access masks, but legitimate security tools also touch LSASS, so it will need tuning (step 6).
- The **brute force then success** rule is a correlation. It only fires if Wazuh's built-in brute-force rule `5763` fired first for that IP.
- Rule IDs in the built-in set (`5715`, `5763`) are as I know them. Confirm them in **Management → Rules** in your version.

### 4. Test rules before deploying: `wazuh-logtest`

`wazuh-logtest` runs a log line through the decoders and rules without creating real alerts:
```bash
sudo /var/ossec/bin/wazuh-logtest
```
Paste a sample log and read the phase output: which decoder matched, which fields were extracted and which rule fired.

For a Linux example, paste an SSH success line such as:
```
Dec  3 10:15:01 lnx01 sshd[1234]: Accepted password for testuser from 203.0.113.50 port 51234 ssh2
```
For Windows events, copy the JSON of a real event from the Wazuh dashboard (Discover → the event → JSON) and paste that into the tool.

The test is fast, safe and repeatable. Record each test in `detections/tests/`.

### 5. Prove each detection with a real simulation

For every rule, run the matching attack in the lab, then confirm the alert and the TheHive ticket. Use only your own lab VMs, and take a snapshot first.

| Rule | Simulation | Where |
|---|---|---|
| 100100 Encoded PowerShell | `powershell -EncodedCommand dwBoAG8AYQBtAGkA` (decodes to `whoami`) | `WS01` |
| 100110 Brute force then success | `hydra` against `LNX01` with a short wordlist that includes the real test password, then a normal login | Kali → `LNX01` |
| 100120 Kerberoasting | A Kerberoasting tool such as Impacket's `GetUserSPNs` requesting a ticket for `svc-sql` | Kali → `DC01` |
| 100130 LSASS access | Atomic Red Team test for T1003.001 (`Invoke-AtomicTest T1003.001 -ShowDetails`, then run a suitable test) | `WS01` |
| 100140 Scheduled task | `schtasks /create /tn "LabTest" /tr notepad.exe /sc once /st 23:59` | `WS01` |

Windows Defender may block some Atomic tests. In an isolated lab, you can add an exclusion for the Atomic folder, but record that in your documentation.

For each test, record:
1. The command run and the time
2. Whether an alert fired, its rule ID and level
3. The TheHive alert and case
4. What was missing (for example field context or the severity)

### 6. Tune false positives

New rules are noisy. Tuning is half the job.

**Find the noise**
- In the dashboard, group alerts by `rule.id` and `agent.name` over 24 hours and see which rules dominate.
- Review a sample of each noisy rule and decide: **real, benign, or too broad**.

**Fix it in the right place**
- **Narrow the match** by tightening the regex or adding fields.
- **Raise the threshold** with `frequency` and `timeframe`.
- **Suppress a known-good case** with a child rule at level 0:
  ```xml
  <!-- 100900: Ignore LSASS access by the approved backup agent -->
  <rule id="100900" level="0">
    <if_sid>100130</if_sid>
    <field name="win.eventdata.sourceImage" type="pcre2">(?i)\\Program Files\\BackupAgent\\agent\.exe$</field>
    <description>Ignore LSASS access by approved backup agent</description>
  </rule>
  ```
- **Lower the level** instead of deleting a rule, when the activity is useful context but not worth a ticket.

**Rules for tuning**
- Never disable a detection without writing down why.
- Suppress by **specific path, user or host**, not broadly.
- Re-test the original attack afterwards to confirm the rule still fires.
- Track the **false positive rate** for each rule in the catalogue.

### 7. Use Sigma as a source of ideas

**Sigma** is a vendor-neutral format for detection rules, with a large public library (SigmaHQ on GitHub).
- Browse Sigma rules for a technique, read the `detection` logic, and translate it into a Wazuh rule by hand. This also teaches you what the rule really matches.
- The `sigma-cli` tool can convert Sigma rules into search queries for backends such as OpenSearch, which Wazuh's indexer is built on. You can use these as **hunting queries** in the Wazuh dashboard, after adjusting the field names to Wazuh's `data.win.eventdata.*` style.
- Keep any rules you adapt in `detections/sigma/`, with a note of the source and the Wazuh rule ID you created from it.

### 8. Document every detection

Give each detection a short, consistent record in `detections/README.md`, or one file per detection:

| Field | Example |
|---|---|
| ID | 100100 |
| Name | Encoded PowerShell command |
| MITRE ATT&CK | T1059.001 (Execution), T1027 |
| Data source | Sysmon Event 1 |
| Logic | Command line contains `powershell` with `-enc`, `-e` or `-encodedcommand` |
| Severity | Level 12 |
| Known false positives | Management tools that run encoded scripts |
| Test | `powershell -EncodedCommand ...` on `WS01` |
| Playbook | Malware PB-003 / investigation steps |
| Status | Tested, tuned on (date) |

### 9. Track coverage and gaps

Build a simple coverage table, keep it in the README of `detections/`, and update it as you add detections.

| Tactic | Technique | Detection | Tested | Notes |
|---|---|---|---|---|
| Initial Access | T1566 Phishing | `MAIL01` mail logs plus manual triage (PB-002) | Partly | Mail-log detections are in the backlog (lookalike sender domain, SPF or DMARC failure, burst of identical messages) |
| Execution | T1059.001 PowerShell | 100100 | Yes | |
| Persistence | T1053.005 Scheduled Task | 100140 | Yes | |
| Credential Access | T1110 Brute Force | 5763 (built in) + 100110 | Yes | |
| Credential Access | T1558.003 Kerberoasting | 100120 | Yes | |
| Credential Access | T1003.001 LSASS | 100130 | Yes | Needs tuning |
| Lateral Movement | T1021 Remote Services | _backlog_ | No | |
| Exfiltration | T1041 | _backlog_ | No | |

Gaps become a **detection backlog**, which you work through just like a real engineering team. A **coverage heat map** from the Wazuh MITRE view, or a screenshot of an ATT&CK Navigator layer, makes a strong portfolio visual.

### 10. Metrics to record

| Metric | How |
|---|---|
| Detection coverage | Techniques with a tested detection ÷ techniques targeted |
| True positive rate | Alerts confirmed real ÷ total alerts per rule |
| False positive rate | Alerts that were benign ÷ total alerts per rule |
| Time to detect | Attack time to alert time in the simulations |
| Tuning actions | Number of suppressions and threshold changes |

### 11. Snapshot and commit
- Snapshot the Wazuh VM before every major rule change.
- Commit `local_rules.xml`, the test notes and the catalogue to the repo, with clear messages such as "Add Kerberoasting detection 100120".
- Do not commit real secrets, API keys or sensitive log samples.

## Verification

- [ ] `wazuh-analysisd -t` reports no errors and the manager starts cleanly.
- [ ] Each custom rule fires in `wazuh-logtest` with the expected rule ID and level.
- [ ] Each simulated attack produces an alert in the dashboard with the MITRE technique shown.
- [ ] Alerts at level 10 and above arrive in TheHive and Slack through the SOAR.
- [ ] A tuned rule stops alerting on the known-good case but still alerts on the attack.
- [ ] The detection catalogue and coverage table are up to date in the repo.

_Add screenshots and command output here._

## Troubleshooting

| Problem | Fix |
|---|---|
| Manager will not start after a rule change | Restore the previous `local_rules.xml` and run `wazuh-analysisd -t` to find the error line |
| Rule never fires | Check the field names against a real event, the regex, the decoder and the `if_sid` parent. Test with `wazuh-logtest` |
| Rule fires on everything | Tighten the regex, add more fields, raise `frequency` or add a level-0 suppression rule |
| Correlation rule never fires | The parent rule in `if_matched_sid` must fire first, from the same source, within the `timeframe` |
| Sysmon fields missing | Check the Sysmon channel is collected in the agent group configuration and that the Sysmon config logs that event type |
| Defender blocks the Atomic tests | Use a lab-only exclusion for the test folder and document it |
| Alerts appear but not in TheHive | Check the level against the Wazuh integration threshold and the SOAR workflow |
| Rule ID clash | Use IDs 100000 and above and keep a register of the IDs you use |

## Screenshots

- `images/07-mitre-coverage.png`
- `images/07-logtest-output.png`
- `images/07-alert-kerberoasting.png`
- `images/07-tuning-before-after.png`

## Result

_Summarise the detections you built, the techniques covered, the false positives you tuned and the gaps still in the backlog._

## Next step

[08 - Attack Simulations](08-attack-simulations.md)
