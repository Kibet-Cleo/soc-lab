# Playbook: Phishing

| Field | Value |
|---|---|
| **Playbook ID** | PB-002 |
| **Version** | 1.0 |
| **Owner** | SOC Lead |
| **Applies to** | Email (corporate and personal), SMS, chat and QR-code phishing reported or detected in the environment. Lab mail server: `MAIL01` (iRedMail) for the fictional company Analema |
| **MITRE ATT&CK** | T1566 Phishing (.001 Attachment, .002 Link, .003 via Service), T1598 Phishing for Information, T1204 User Execution, T1078 Valid Accounts, T1114.003 Email Forwarding Rule, T1621 MFA Request Generation |

## Severity and SLA

| Severity | Condition | Respond within | Contain within |
|---|---|---|---|
| **Low** | Suspicious email reported, **no one clicked or opened** it, generic spam or marketing | 4 hours | 8 hours |
| **Medium** | Malicious email delivered to several users, **no clicks or attachment opens confirmed** | 1 hour | 4 hours |
| **High** | A user **clicked the link or opened the attachment**, or entered credentials | 15 minutes | 1 hour |
| **Critical** | Credentials of a privileged user were entered, malware executed, mailbox rules or forwarding created, or business email compromise (payment fraud) | 15 minutes | 30 minutes |

Escalate one level for executives, finance staff, admins and any targeted (spear phishing) campaign.

## Trigger

Any of the following starts this playbook:

| Source | Alert |
|---|---|
| User report | Email forwarded to the phishing mailbox or reported through a "Report phish" button |
| Email gateway | Detection for malicious URL, attachment or spoofed sender |
| Wazuh / Sysmon | Office or PDF reader spawning `cmd.exe` / `powershell.exe` (Sysmon Event 1), a file dropped in `Downloads` or `Temp` (Event 11) |
| Proxy / DNS / Suricata | A user visited a known phishing or newly registered domain |
| Identity logs | Sign-in from an unusual location or IP right after a reported email, MFA prompts the user did not start, impossible travel |
| Mailbox audit | New inbox rule, auto-forwarding or mass deletion |
| Threat intel | Campaign targeting the organisation or industry |

## Roles

| Role | Responsibility |
|---|---|
| Tier 1 | Triage the report, analyse safely, find recipients, escalate |
| Tier 2 | Investigate compromise, contain, remediate accounts and endpoints |
| SOC Lead | Approve mass purge and communications, declare a campaign |

## Decision flow

```mermaid
flowchart TD
    A[Report or alert received in TheHive] --> B{Phishing, spam or legitimate?}
    B -- Legitimate --> C[Reply to user, close as benign]
    B -- Spam --> D[Block sender, close as spam]
    B -- Phishing --> E[Find all recipients and purge]
    E --> F{Anyone clicked,<br/>opened or replied?}
    F -- No --> G[Block IOCs, close as blocked phishing]
    F -- Yes --> H[Escalate to case]
    H --> I{Credentials entered<br/>or malware executed?}
    I -- Credentials --> J[Reset password, revoke sessions, check mailbox]
    I -- Malware --> K[Follow the Malware playbook PB-003]
    I -- Click only --> L[Check endpoint and sign-in activity]
    J --> M[Closure and lessons learned]
    K --> M
    L --> M
    G --> M
```

## Triage (Tier 1)

- [ ] Acknowledge the report in TheHive and note the time (starts MTTR).
- [ ] Thank the reporting user and tell them **not to click, reply or delete** the email until told.
- [ ] Obtain the **original email** as an `.eml` or `.msg` attachment, not a screenshot or forward-as-text, so headers are preserved.
- [ ] Record: **sender address, display name, subject, received time, recipient(s), URLs, attachment names and hashes**.
- [ ] **Analyse the headers:**
  - `From`, `Reply-To` and `Return-Path` mismatches
  - `Received` chain and originating IP
  - **SPF, DKIM and DMARC** results (look for `fail` or `none`)
  - Lookalike or newly registered sender domain (check WHOIS age)
  - Tools: MXToolbox Header Analyzer, PhishTool, or manual review
- [ ] **Analyse the content for common signs:**
  - Urgency, threats, rewards, unexpected invoices or payment changes
  - Generic greeting, wrong brand details, poor language
  - Link text that differs from the real destination (hover, do not click)
  - Attachments with macros, `.html`, `.iso`, `.lnk`, `.zip` or password-protected archives
  - QR codes, which hide the URL
- [ ] **Safely analyse URLs and files. Never open them on a normal machine:**
  - URL: urlscan.io, VirusTotal, or a sandbox browser
  - Attachment: hash it, check VirusTotal, and detonate in a sandbox (Any.Run, Hybrid Analysis or a local isolated VM)
  - Decode obfuscated links with CyberChef
- [ ] **Enrich IOCs** (automatic through SOAR if built): sender domain, IP, URL, hash, using VirusTotal, AbuseIPDB and Cortex analyzers.
- [ ] **Find all recipients** and anyone who interacted:
  - Search the mail gateway or mailbox for the same sender, subject, URL or attachment hash
  - Check proxy/DNS logs for the URL or domain, to find who clicked
- [ ] **Decide:**
  - Legitimate → tell the user and close as benign.
  - Spam or marketing → block the sender and close.
  - Phishing with **no interaction** → go to Containment (purge and block), set severity Low or Medium.
  - **Any click, attachment open, reply or credential entry** → **escalate to Tier 2 and promote to a case** (severity High).

## Investigation (Tier 2)

**Scope**
- [ ] Confirm the full list of recipients, and who clicked, opened, replied or entered credentials (proxy logs, DNS, gateway click tracking, user interviews).
- [ ] Identify the campaign: same sender infrastructure, URL pattern, or attachment across other mailboxes.

**If a link was clicked**
- [ ] Check the destination: is it a credential harvesting page, a malware download, or a redirect chain?
- [ ] Check whether the user **submitted credentials** (proxy POST requests to the phishing domain, user confirmation).
- [ ] Review the user's endpoint for downloads and new processes (Sysmon Events 1, 11, 22).

**If credentials were entered, review account activity**
- [ ] Sign-in logs for the account from the time of the click: unfamiliar IPs, countries, user agents, legacy protocols, failed MFA prompts.
- [ ] **Mailbox changes:** new inbox rules, forwarding, delegates, OAuth app consents.
  ```powershell
  # Microsoft 365 / Exchange Online (cloud example)
  Get-InboxRule -Mailbox user@domain.com | Select Name, Enabled, ForwardTo, RedirectTo, DeleteMessage
  Get-Mailbox user@domain.com | Select ForwardingAddress, ForwardingSmtpAddress
  ```
  **Lab mail server (iRedMail, Postfix and Dovecot):**
  ```bash
  # Trace one message through the mail log by queue ID
  sudo grep "<QUEUE_ID>" /var/log/mail.log
  # Find all recipients of a sender
  sudo grep "from=<it-support@analema-support.example>" /var/log/mail.log
  # Preview which messages match, in every mailbox
  sudo doveadm search -A mailbox INBOX from it-support@analema-support.example
  ```
  Check the user's mail filters (Roundcube: Settings, Filters) and forwarding addresses (iRedAdmin: user profile) for anything the attacker added.
- [ ] Mail sent from the account after the compromise (internal phishing, invoice fraud).
- [ ] Access to files, SharePoint or cloud apps, and any data downloaded.
- [ ] Other systems where the user reuses the password (VPN, VDI, cloud, internal apps).

**If an attachment was opened**
- [ ] Check for process execution, persistence and C2 connections. **Switch to the Malware playbook (PB-003)** for investigation and containment on the endpoint.

**Case recording**
- [ ] Add every IOC (sender, domain, IP, URL, hash, subject) to TheHive as **observables** and run analyzers.
- [ ] Map findings to MITRE ATT&CK and build the timeline: delivery, click, credential entry, first malicious sign-in, actions taken.

## Containment

- [ ] **Purge the email from all mailboxes** (get SOC Lead approval for large purges):
  ```powershell
  # Microsoft 365 Compliance (example)
  New-ComplianceSearch -Name "Phish-<ID>" -ExchangeLocation All -ContentMatchQuery 'from:"sender@bad.com" AND subject:"<SUBJECT>"'
  Start-ComplianceSearch -Identity "Phish-<ID>"
  New-ComplianceSearchAction -SearchName "Phish-<ID>" -Purge -PurgeType SoftDelete
  ```
  **Lab mail server (Postfix and Dovecot):**
  ```bash
  # Preview, then delete the message from every mailbox (run the preview first)
  sudo doveadm search  -A mailbox INBOX from it-support@analema-support.example
  sudo doveadm expunge -A mailbox INBOX from it-support@analema-support.example
  # Block the sender domain at the mail server
  echo "analema-support.example REJECT Phishing sender" | sudo tee -a /etc/postfix/sender_access
  sudo postmap /etc/postfix/sender_access      # the file must also be referenced by smtpd_sender_restrictions
  sudo postfix reload
  ```
  For other platforms, use the gateway's "remove delivered email" feature.
- [ ] **Block the IOCs:**
  - Sender address and domain on the mail gateway
  - Malicious URLs and domains on the proxy, DNS filter and firewall/pfSense
  - Attachment hashes on AV/EDR
- [ ] **If credentials were entered:**
  - [ ] Reset the password immediately.
  - [ ] **Revoke all sessions and tokens:**
    ```powershell
    Revoke-MgUserSignInSession -UserId user@domain.com
    ```
    Lab mail server: reset the mailbox password in iRedAdmin, then end active sessions with `sudo doveadm kick user@analema.internal`. Reset the AD password too, since the account exists in both places.
  - [ ] Review and reset MFA methods (attackers sometimes register their own).
  - [ ] Remove malicious inbox rules, forwarding and OAuth app grants.
  - [ ] Temporarily block sign-in for high-risk accounts until verified.
- [ ] **If malware was executed:** isolate the endpoint and follow the Malware playbook PB-003.
- [ ] **If payment fraud is suspected (business email compromise):** alert finance immediately and ask the bank to recall or hold the transfer.
- [ ] Warn affected users and, for a campaign, send a short alert to staff describing what to look for.

## Eradication and recovery

- [ ] Confirm the email is gone from all mailboxes, including shared mailboxes and archives.
- [ ] Verify the compromised account is clean: no rules, forwarding, delegates, OAuth apps or unfamiliar MFA devices.
- [ ] Re-enable the account only after the password reset, MFA review and endpoint check.
- [ ] Rotate credentials on other systems where the same password was used.
- [ ] Rebuild or restore any endpoint that executed malware.
- [ ] **Harden:**
  - Enforce MFA (prefer phishing-resistant methods such as FIDO2) and conditional access
  - Strengthen SPF, DKIM and DMARC (`p=quarantine` or `p=reject`) on your domains
  - Block risky attachment types and external-sender macros
  - Add external-sender banners and safe-link rewriting
  - Disable legacy authentication
- [ ] **Monitor** the account, the user's endpoint and the IOCs for at least 7 days.

## Closure

- [ ] Set the final classification: **True positive (compromise)**, **True positive (blocked, no interaction)**, **Spam**, **False positive / benign**.
- [ ] Write the case summary: sender, lure, targets, who interacted, impact, actions taken, root cause.
- [ ] Record metrics:
  - **MTTD:** delivery time to report or alert time
  - **MTTR:** report time to purge and containment time
  - Number of recipients, clicks, credential submissions
  - **User reporting rate** (a healthy sign for the SOC)
- [ ] List lessons learned and gaps (late reporting, missing gateway rules, weak MFA, training needs).
- [ ] Raise **detection tuning tickets**:
  - Gateway rules for the lure, domain pattern or attachment type
  - Wazuh/Sigma rules for Office spawning shells and suspicious downloads
  - Alerts for new inbox rules, forwarding and impossible travel
- [ ] Share IOCs with MISP or your threat intel platform.
- [ ] Give feedback to the reporting user and add the sample to awareness training.
- [ ] Update this playbook if a step was missing or unclear.
- [ ] Close the TheHive case.

## TheHive task template

| # | Task | Owner |
|---|---|---|
| 1 | Collect original email and acknowledge the reporter | Tier 1 |
| 2 | Analyse headers, URLs and attachments safely | Tier 1 |
| 3 | Enrich IOCs and find all recipients | Tier 1 |
| 4 | Identify who clicked, opened or entered credentials | Tier 2 |
| 5 | Purge the email and block IOCs | Tier 2 |
| 6 | Contain affected accounts and endpoints | Tier 2 |
| 7 | Review mailbox, sign-in and cloud activity | Tier 2 |
| 8 | Remediate and harden | Tier 2 |
| 9 | Monitor for 7 days | Tier 1 |
| 10 | Close case, report, awareness feedback and tuning tickets | SOC Lead |

## Automation opportunities (Tines / Shuffle)

- Receive reported emails from the phishing mailbox (`phishing@analema.internal` on `MAIL01`) and create a TheHive alert automatically. Shuffle can read a mailbox with its email trigger or an IMAP action, which you set up in doc 06.
- Extract URLs, domains, IPs and hashes from the email and enrich them (VirusTotal, urlscan.io, AbuseIPDB, Cortex).
- Search for other recipients of the same sender or URL, and attach the list to the case.
- Post a Slack summary with sender, verdict, recipients and a link to the case.
- Ask for approval in Slack, then purge the email, block the domain and reset the password.
- Send an automatic acknowledgment and verdict to the reporting user.

## Test this playbook (lab only)

Use **only your own lab accounts and mailboxes**, and never send simulated phishing to real people without authorisation.

**1. Phishing simulation with GoPhish**
- Deploy GoPhish (free, open source) on a lab VM and point its sending profile at the lab mail server (`10.10.20.40:25`), with Analema staff mailboxes as the targets.
- Create a campaign with a landing page that captures a fake test password for a lab user.
- Send it to a lab mailbox and click the link from a lab Windows VM.

**2. Analysis practice**
- Forward the test email as an `.eml` file and work through the Triage steps (headers, URL scan, hash check).
- Open a Word document with a harmless macro test on a lab VM and watch for Sysmon Event 1 showing Office spawning a shell.

**3. Expected results**
- A TheHive alert or case created from the report, IOCs added as observables, Slack notification sent, and a closed case with a summary.

Record in `scenarios/`: the lure used, the alerts fired, the time to containment and any gaps found.

## References

- MITRE ATT&CK T1566: https://attack.mitre.org/techniques/T1566/
- GoPhish: https://getgophish.com/
- urlscan.io: https://urlscan.io/
- CyberChef: https://gchq.github.io/CyberChef/
- Anti-Phishing Working Group: https://apwg.org/
