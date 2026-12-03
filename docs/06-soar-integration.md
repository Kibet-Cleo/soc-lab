# 06 - SOAR Integration

## Purpose

Connect the lab into one automated pipeline so that a Wazuh detection becomes an enriched, assigned ticket without manual copying:

**Wazuh alert → SOAR → enrichment → TheHive alert → Slack notification → analyst triage**

The SOAR (Security Orchestration, Automation and Response) layer is the glue. It receives alerts, adds context, creates tickets, notifies the team and, once the basics work, can trigger response actions after analyst approval.

## Tool choice: Shuffle (self-hosted)

This guide uses **Shuffle**, which is fully open source and runs inside the MGMT zone next to TheHive and Wazuh.

| | Shuffle (self-hosted) | Tines (cloud) |
|---|---|---|
| Cost | Free, open source | Free community tier with limits that can change |
| Location | Runs in your lab (`10.10.10.12`) | Runs in Tines's cloud |
| Reaching TheHive | Direct, same subnet | Cloud cannot reach private lab addresses without a tunnel or exposing TheHive |
| RAM cost | About 4 GB | None |
| Best for | A fully self-contained lab | Learning a polished commercial tool, if you accept the connectivity workaround |

Because TheHive and Wazuh sit on private addresses, Shuffle is the simpler and safer fit. A short Tines section at the end explains how the same flow maps over.

## Architecture

```mermaid
flowchart LR
    W[Wazuh<br/>10.10.10.10] -->|webhook: alerts level 10+| SH
    subgraph SH[Shuffle workflow - 10.10.10.12]
      A[Webhook trigger] --> B[Extract IOCs]
      B --> C[AbuseIPDB lookup]
      B --> D[VirusTotal lookup]
      C --> E[Build alert]
      D --> E
      E --> F[Create TheHive alert]
      F --> G[Slack notification]
      G --> H[Approval, optional]
      H --> I[Response action]
    end
    F --> T[TheHive<br/>10.10.10.11]
    G --> S[Slack]
    I -->|API| W
```

## VM specification

| Setting | Value |
|---|---|
| Name | `shuffle` |
| OS | Ubuntu Server 24.04 LTS |
| vCPU / RAM / disk | 2 / 4 GB / 40 GB |
| Network | `vmbr1` (MGMT), static IP `10.10.10.12/24`, gateway `10.10.10.1` |

Shuffle's own install notes ask for at least 2 GB of RAM. It runs an OpenSearch database, so give it 4 GB.

## Prerequisites

- [ ] Wazuh working ([03](03-wazuh-setup.md)), TheHive and Cortex working ([05](05-thehive-cortex.md))
- [ ] TheHive **service account API key** (`soar.service`) from doc 05
- [ ] Free API keys: **VirusTotal** and **AbuseIPDB** (store in a password manager)
- [ ] A **Slack workspace** you control, with a channel such as `#soc-alerts`
- [ ] pfSense: MGMT → internet on `443` is allowed (see [02](02-network-design.md))

## Steps

### 1. Build the Shuffle VM

Create the VM, set the static IP and prepare it as in the earlier guides (guest agent, time zone, updates). Install Docker with Compose, following the same steps as [05 - TheHive and Cortex](05-thehive-cortex.md).

```bash
echo "vm.max_map_count=262144" | sudo tee /etc/sysctl.d/99-opensearch.conf
sudo sysctl --system
```

### 2. Install Shuffle
```bash
cd ~
git clone https://github.com/Shuffle/Shuffle
cd Shuffle
mkdir shuffle-database
sudo chown -R 1000:1000 shuffle-database      # if chown fails: sudo useradd opensearch
sudo swapoff -a                               # Shuffle's guide asks for swap to be off
docker compose up -d
docker compose ps
```
Notes:
- If your server name or IP matters, set `OUTER_HOSTNAME` in the `.env` file to `10.10.10.12`, as Shuffle's guide describes, and restart the stack.
- `swapoff -a` lasts until the next reboot. To keep it off, comment out the swap line in `/etc/fstab`.
- The first start downloads several images and can take several minutes.

### 3. First login
1. Browse to `http://10.10.10.12:3001` (HTTPS is on port `3443`).
2. Shuffle has **no default username or password**. Create the admin account on first visit and store the credentials in your password manager.
3. Open **Apps** and confirm that apps appear. If not, check the internet access and Docker logs.

### 4. Create the Slack webhook
1. In Slack, create an app at `api.slack.com/apps` (from scratch) in your workspace.
2. Enable **Incoming Webhooks**, add a webhook to your `#soc-alerts` channel, and copy the URL.
3. Store the URL in your password manager. **It is a secret, so never commit it.**

### 5. Create the workflow in Shuffle

Create a new workflow named `Wazuh-to-TheHive`, then add the steps below.

**5.1 Webhook trigger**
1. Drag in a **Webhook** trigger and click **Start**.
2. Copy its URL (`http://10.10.10.12:3001/api/v1/hooks/webhook_<ID>`). Wazuh will post here.

**5.2 Look at the incoming data**
Wazuh's Shuffle integration posts a JSON document with fields such as `title`, `text`, `rule_id`, `severity`, `timestamp`, `id` and `all_fields` (the full Wazuh alert). Run a test (step 7) and inspect the execution to see the exact field names for your version, then use them as variables, for example:

| Value you need | Typical path in the execution |
|---|---|
| Rule description | `$exec.title` |
| Rule ID | `$exec.rule_id` |
| Alert level | `$exec.all_fields.rule.level` |
| Agent name / IP | `$exec.all_fields.agent.name`, `$exec.all_fields.agent.ip` |
| Source IP | `$exec.all_fields.data.srcip` |
| MITRE technique | `$exec.all_fields.rule.mitre.id` |
| Raw log | `$exec.text` or `$exec.all_fields.full_log` |

**5.3 Enrichment: AbuseIPDB** (HTTP app, `GET`)
```
URL:     https://api.abuseipdb.com/api/v2/check?ipAddress=$exec.all_fields.data.srcip&maxAgeInDays=90
Headers: Key: <ABUSEIPDB_API_KEY>
         Accept: application/json
```
Use the `abuseConfidenceScore` from the response.

**5.4 Enrichment: VirusTotal** (HTTP app, `GET`)
```
URL:     https://www.virustotal.com/api/v3/ip_addresses/$exec.all_fields.data.srcip
Headers: x-apikey: <VIRUSTOTAL_API_KEY>
```
Use the `last_analysis_stats` (malicious and suspicious counts).

Add a **condition** so these steps only run when a source IP exists, because some alerts (for example file changes) have none. Private IPs are not worth sending to external services, so skip enrichment for `10.`, `172.16-31.` and `192.168.` addresses.

**5.5 Create the TheHive alert** (HTTP app, `POST`)
```
URL:     https://10.10.10.11/api/v1/alert        (add the option to ignore the self-signed certificate)
Headers: Authorization: Bearer <SOAR_API_KEY>
         Content-Type: application/json
Body:
{
  "type": "wazuh",
  "source": "wazuh-lab",
  "sourceRef": "$exec.id",
  "title": "$exec.title",
  "description": "Agent: $exec.all_fields.agent.name\nSource IP: $exec.all_fields.data.srcip\nRule: $exec.rule_id\nAbuseIPDB score: <score>\nVirusTotal malicious: <count>\n\nLog:\n$exec.text",
  "severity": <mapped severity 1-4>,
  "tags": ["source:wazuh", "mitre:$exec.all_fields.rule.mitre.id"],
  "tlp": 2,
  "pap": 2,
  "observables": [
    {"dataType": "ip", "data": "$exec.all_fields.data.srcip"},
    {"dataType": "hostname", "data": "$exec.all_fields.agent.name"}
  ]
}
```
Map the Wazuh level to the TheHive severity:

| Wazuh level | TheHive severity |
|---|---|
| 7 to 9 | 1 (Low) |
| 10 to 11 | 2 (Medium) |
| 12 to 13 | 3 (High) |
| 14 to 15 | 4 (Critical) |

Check the TheHive API documentation for your version in case a field name differs. TheHive can use the `type`, `source` and `sourceRef` combination to recognise duplicates, so a stable `sourceRef` helps with de-duplication.

**5.6 Notify Slack** (Slack app, or HTTP `POST` to the webhook URL)
```json
{
  "text": ":rotating_light: *[$exec.all_fields.rule.level] $exec.title*\nHost: $exec.all_fields.agent.name | Source IP: $exec.all_fields.data.srcip\nAbuseIPDB: <score> | VirusTotal: <count> malicious\nTheHive alert: https://10.10.10.11/"
}
```
Use different emoji or channels by severity (for example `#soc-critical` for level 12 and above), so the channel stays useful.

**5.7 Save the workflow** and keep it running.

### 6. Point Wazuh at the webhook

On the Wazuh server, add an integration block to `/var/ossec/etc/ossec.conf`, inside `<ossec_config>`:
```xml
<integration>
  <name>shuffle</name>
  <hook_url>http://10.10.10.12:3001/api/v1/hooks/webhook_<ID></hook_url>
  <level>10</level>
  <alert_format>json</alert_format>
</integration>
```
Restart the manager and check for errors:
```bash
sudo systemctl restart wazuh-manager
sudo tail -f /var/ossec/logs/integrations.log
```
- Start with a **low level during testing** (for example `5`), then raise it to **10** so that only important alerts become tickets. This level is your first noise filter.
- You can also filter by rule ID or rule group inside the `<integration>` block.
- Keep the real webhook ID out of the repository.

### 7. Test the pipeline in stages

1. **Test the webhook alone** from the Wazuh VM or any MGMT host:
   ```bash
   curl -X POST http://10.10.10.12:3001/api/v1/hooks/webhook_<ID> \
     -H "Content-Type: application/json" \
     -d '{"title":"Test SSH brute force","rule_id":"5763","severity":3,"text":"sshd: authentication failed","id":"test-1","all_fields":{"rule":{"level":10,"mitre":{"id":["T1110"]}},"agent":{"name":"LNX01","ip":"10.10.20.31"},"data":{"srcip":"203.0.113.50"}}}'
   ```
   Open the execution in Shuffle and check each step.
2. **Check TheHive** for the new alert and the Slack channel for the message.
3. **Generate a real alert.** From Kali, run a small SSH attempt against `LNX01` and confirm the whole chain fires:
   ```bash
   hydra -l testuser -P /usr/share/wordlists/rockyou.txt -t 4 ssh://10.10.20.31
   ```
   (Lab only. Stop it after a minute.)
4. **Triage it** in TheHive: open the alert, promote it to a case, apply the Brute Force template and assign it to `t2.lead`.

### 8. Reduce alert fatigue (de-duplication and thresholds)

A brute-force attack can create hundreds of alerts. Real SOCs group them.
- Keep the Wazuh integration at level 10 or above.
- In Shuffle, use its cache or datastore actions to remember a key such as `rule_id + agent + source IP` for 15 minutes, and skip the ticket if the key already exists.
- Alternatively, let TheHive's alert de-duplication and your `sourceRef` design merge repeats.

### 9. Add an approval-based response (optional, after the basics work)

For a high-severity brute force alert, you can ask an analyst before blocking the IP.
1. Add a **User Input** step in Shuffle that sends the analyst an approval link (through Slack or email), and waits for the answer.
2. On approval, call the **Wazuh API** to run an active response on the agent. Authenticate first:
   ```bash
   TOKEN=$(curl -sk -u wazuh-wui:<PASSWORD> -X POST "https://10.10.10.10:55000/security/user/authenticate?raw=true")
   ```
   Then call the active-response endpoint (`PUT /active-response`) with the agent ID and the command, following the Wazuh API reference for your version. The built-in `firewall-drop` command blocks a source IP on a Linux agent.
3. Add a comment to the TheHive case recording who approved the action and what was done.

Keep response actions **analyst-approved** in the lab, which also mirrors how real SOCs handle disruptive actions.

### 10. Record timestamps for metrics

Put the Wazuh alert time in the TheHive alert (`date`) and compare it with the time an analyst acknowledges and closes the case. This gives you real **MTTD** and **MTTR** numbers for the metrics section of the README.

### 11. Export, secure and snapshot
- Export the workflow from Shuffle as JSON, **remove API keys, webhook IDs and tokens**, and store the sanitised copy in `configs/shuffle-workflow.json`.
- Add the Shuffle `.env`, API keys and the Slack webhook URL to `.gitignore` or keep them out of the repo entirely.
- Snapshot the VM: "Shuffle workflow working".
- Keep Shuffle reachable on the MGMT network only.

## If you prefer Tines (cloud)

The same flow maps over with these differences:

| Shuffle | Tines |
|---|---|
| Workflow | Story |
| Webhook trigger | Webhook action |
| HTTP app | HTTP Request action |
| Variables like `$exec.title` | Liquid templates like `{{ webhook.body.title }}` |
| Slack app | Slack action or HTTP Request to the webhook |

The main obstacle is connectivity. Tines cloud cannot reach `10.10.10.x`, and Wazuh would need to post to a public Tines URL, while Tines would need a route to TheHive. Tines offers a tunnel option for this, but its availability on the free tier can change, so check Tines's documentation. **Do not expose TheHive or Wazuh directly to the internet** to make this work.

## Verification

- [ ] The Shuffle UI loads at `http://10.10.10.12:3001` and the workflow shows as running.
- [ ] The manual `curl` test creates an execution, a TheHive alert and a Slack message.
- [ ] A real Wazuh alert at or above the chosen level reaches Shuffle (check `/var/ossec/logs/integrations.log`).
- [ ] The TheHive alert contains the enrichment (AbuseIPDB and VirusTotal values), the observables and the right severity.
- [ ] You can promote the alert to a case, apply a template and assign it to an analyst.
- [ ] A repeated alert does not create dozens of duplicate tickets once de-duplication is in place.

_Add screenshots and command output here._

## Troubleshooting

| Problem | Fix |
|---|---|
| Shuffle containers restart | Check `docker compose logs`, `vm.max_map_count`, the `shuffle-database` permissions and the RAM |
| No apps shown in Shuffle | Check internet access from the VM, the proxy settings and the backend logs |
| Wazuh never posts to Shuffle | Check `integrations.log`, the `hook_url`, the level, that the workflow is started and that the manager was restarted |
| Webhook returns an error | Confirm the workflow is running and the webhook ID is correct |
| TheHive returns 401 or 403 | Check the bearer key, the service account and its organisation |
| TheHive rejects the alert (400) | Compare the JSON body with the API documentation (field names, severity range, `observables` format) |
| TLS or certificate errors | The TheHive certificate is self-signed. Use the HTTP app's option to skip verification in the lab |
| AbuseIPDB or VirusTotal returns 429 | Free keys have rate limits. Cache results and skip private IPs |
| Variables show up empty | Open the execution, check the real field names in the webhook payload and update the variable paths |
| Too many tickets | Raise the Wazuh level, filter by rule, and add de-duplication |

## Screenshots

- `images/06-shuffle-workflow.png`
- `images/06-slack-alert.png`
- `images/06-thehive-enriched-alert.png`
- `images/06-integrations-log.png`

## Result

_Summarise the pipeline: the trigger level, the enrichment sources, how long an alert takes to reach TheHive, and any tuning you did._

## Next step

[07 - Detection Engineering](07-detection-engineering.md)