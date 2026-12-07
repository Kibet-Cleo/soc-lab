# 05 - TheHive and Cortex

## Purpose

Deploy the **case management and enrichment layer** of the SOC:

- **TheHive** receives alerts from Wazuh (through the SOAR in [06](06-soar-integration.md)), lets Tier 1 triage them, promotes the real ones to cases, assigns them to analysts, and tracks tasks, observables, SLAs and closure.
- **Cortex** runs **analyzers** (VirusTotal, AbuseIPDB and others) and **responders** on observables, so IPs, domains, URLs and hashes are enriched with one click or automatically.

This stage ends with a working TheHive and Cortex pair, analyst accounts with roles, case templates built from the playbooks, and an API key ready for the SOAR.

## Version note

StrangeBee's current documentation is titled **TheHive 6**, and TheHive 5.x remains documented. The deployment method below (the official `StrangeBeeCorp/docker` repository with `docker compose`) is the same approach in both. Menu names and a few features differ between versions, so follow your own screens and note the version you deployed in the Result section. TheHive's **Community edition** is free for on-premises use but needs a licence key from the StrangeBee licence portal. At the time of writing, StrangeBee's pricing page lists it as free for **2 users and 1 organisation**, and its licence terms decide what use counts as permitted, so check both pages before you start. **Cortex** is a separate, open-source project and does not need a licence.

## Architecture

```mermaid
flowchart LR
    S[SOAR<br/>Shuffle] -->|API: create alert| T
    subgraph TH[TheHive + Cortex VM - 10.10.10.11]
      N[Nginx<br/>HTTPS 443] --> T[TheHive<br/>app]
      T --> C1[(Cassandra<br/>database)]
      T --> E1[(Elasticsearch<br/>index)]
      T -->|run analyzers| CX[Cortex<br/>9001]
      CX --> E2[(Elasticsearch<br/>Cortex)]
      CX --> AN[Analyzers<br/>Docker containers]
    end
    AN -->|443| VT[VirusTotal / AbuseIPDB]
    A[Analyst browser] --> N
```

TheHive uses **Cassandra** for data and **Elasticsearch** for indexing. Cortex has its own Elasticsearch instance.

## VM specification

| Setting | Value |
|---|---|
| Name | `thehive` |
| OS | Ubuntu Server 24.04 LTS |
| vCPU | 4 (shared) |
| RAM | **8 GB minimum.** This is the heaviest stack in the lab. Check StrangeBee's system requirements page for the profile you choose |
| Disk | 80 GB, thin-provisioned, on the lab's VM storage (a 1 TB HDD in my setup) |
| Network | `vmbr1` (MGMT), VirtIO |
| Static IP | `10.10.10.11/24`, gateway `10.10.10.1`, DNS `10.10.10.1` |

**Resource planning:** with 64 GB of RAM, memory is not my limit. The limits are the 4 CPU threads and the HDD. TheHive's Cassandra and Elasticsearch are disk-hungry, so on an HDD I expect a slow first start (several minutes), and I start TheHive only after Wazuh has settled. A SATA SSD is the best option if you can afford one.

## Prerequisites

- [ ] Wazuh running ([03](03-wazuh-setup.md)) and endpoints reporting ([04](04-endpoints-sysmon.md))
- [ ] Ubuntu Server 24.04 VM created on `vmbr1` with the static IP above
- [ ] Internet access from the MGMT zone (images and packages are downloaded)
- [ ] A **TheHive Community licence** requested from StrangeBee
- [ ] Free API keys ready: VirusTotal and AbuseIPDB (kept in a password manager, never in the repo)
- [ ] OPNsense firewall rule: admin PC → `10.10.10.11` on `443` and `9001` (see [02](02-network-design.md))

## Steps

### 1. Prepare the VM
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y qemu-guest-agent git jq curl
sudo systemctl enable --now qemu-guest-agent
sudo timedatectl set-timezone <YOUR_TIMEZONE>      # same on every VM
```
Set the static IP with netplan, as in the Wazuh guide, and take a Proxmox snapshot ("Ubuntu base").

Elasticsearch needs a higher memory-map limit:
```bash
echo "vm.max_map_count=262144" | sudo tee /etc/sysctl.d/99-elasticsearch.conf
sudo sysctl --system
```

### 2. Install Docker
Follow Docker's official instructions for Ubuntu (https://docs.docker.com/engine/install/ubuntu/), which install the repository key and then:
```bash
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo usermod -aG docker $USER
newgrp docker
```
StrangeBee requires **Docker Engine 23.0.15 or later**, the **Compose plugin 2.20.2 or later**, and `jq`. Verify:
```bash
docker version
docker compose version
docker run hello-world
```

### 3. Deploy TheHive with the official stack
```bash
cd ~
git clone https://github.com/StrangeBeeCorp/docker.git
cd docker
ls
```
The repository contains deployment profiles. Choose the smaller one, **`prod1-thehive`** (standard production workload), and read its `README` and the hardware requirements first.
```bash
cd prod1-thehive
bash ./scripts/init.sh
```
The script asks for a server name (used in the self-signed certificate; use `thehive.lab.local` or the IP), creates the TheHive configuration files, generates a random Elasticsearch password and writes a `.env` file.

- **Keep the `.env` file and the generated secrets out of Git.** Store the Elasticsearch password in your password manager.

Start the stack:
```bash
docker compose up -d
docker compose ps
```
All services (Cassandra, Elasticsearch, TheHive and Nginx) should show as running. The first start can take a few minutes. If something fails, run `docker compose down` and then `docker compose up` (without `-d`) to see live logs.

### 4. Activate the Community licence and first login
1. Browse to `https://10.10.10.11` from your admin PC (accept the self-signed certificate warning).
2. Sign in with the **default administrator credentials** given in StrangeBee's *First Start* guide, and **change the password immediately**.
3. Activate the **Community licence** key you received (platform administration → licence), following StrangeBee's licence guide.

### 5. Create the SOC organisation and users

Platform administration is separate from daily SOC work, so create an organisation for the SOC.

1. **Create an organisation**, for example `SOC-Lab`.
2. **Create users** in that organisation. The Community licence covers **two licensed users**, so plan around that limit. As far as StrangeBee's documentation states, **service accounts** (API only) and users with no licensed permissions, such as read-only users, do not count toward it:

| User | Role | Profile | Counts toward the 2-user limit? |
|---|---|---|---|
| `t1.analyst` | Tier 1 analyst: triage and escalate | `analyst` | Yes |
| `t2.lead` | Tier 2 analyst **and** SOC lead (you switch hats) | `org-admin` | Yes |
| `soar.service` | Service account for the SOAR (API key only, no UI login) | service user with `analyst` rights | No |
| `viewer` | Read-only reviewer (for demos and portfolio screenshots) | `read-only` | No |

3. Set strong passwords for the human users. For the service account, generate an **API key** and store it in your password manager.
4. Check **licence usage** in platform administration, and confirm the limit and the user types against StrangeBee's licence guide for your version.

Even with two licensed users, separate accounts keep assignment, audit logs and shift handover realistic. Alerts go to Tier 1, then cases are assigned to `t2.lead`.

### 6. Configure the SOC workflow

**Case templates.** Create one template per playbook, with tasks matching the playbook, so a case starts with the right checklist:

| Template | Tasks (from the playbook) |
|---|---|
| Brute Force (PB-001) | Validate alert, Enrich source IP, Scope attack, Review post-login activity, Contain, Eradicate and harden, Monitor, Close and tune |
| Phishing (PB-002) | Collect email, Analyse headers/URLs/attachments, Find recipients, Identify clickers, Purge and block, Contain accounts, Review activity, Close and tune |
| Malware (PB-003) | Validate and check AV, Enrich hash/IOC, Isolate, Preserve evidence, Scope, Analyse behaviour, Block IOCs, Eradicate and recover, Monitor, Close and tune |

**Other settings to review**
- **Tags and conventions:** use tags such as `source:wazuh`, `tactic:credential-access`, `mitre:T1110`, `playbook:PB-001`.
- **Custom fields:** `affected-host`, `affected-user`, `source-ip`, `detection-rule-id`.
- **Case statuses and closure:** require a resolution status and an impact, plus a summary when closing.
- **SLA rules:** if your edition supports SLA management, set response and resolution targets that match the playbooks (for example critical = 15 minutes, high = 1 hour).
- **Notifications:** send a notification to Slack when an alert is created or a case is assigned (done fully in [06](06-soar-integration.md)).
- **TTPs:** import the MITRE ATT&CK catalogue so cases can be mapped to techniques.

### 7. Deploy Cortex

Cortex has its own deployment profiles in StrangeBee's documentation (*Run Cortex with Docker*). Use the same VM, a separate folder and a separate Compose project:
```bash
cd ~/docker
ls                       # find the Cortex profile folder named in StrangeBee's Cortex guide
cd <cortex-profile>
bash ./scripts/init.sh   # if the profile provides one
docker compose up -d
docker compose ps
```
Notes:
- If both stacks publish the **same host port**, change one of them in its `docker-compose.yml`.
- Cortex runs analyzers and responders as **Docker containers**, so its container needs access to the Docker socket (`/var/run/docker.sock`). That is powerful: anything that controls the socket controls the host. Keep Cortex on the MGMT network only, and never expose it to the internet.
- Browse to `http://10.10.10.11:9001` (or the port from your setup).

### 8. First start of Cortex
1. On the first visit, Cortex asks you to **update the database**. Do that.
2. Create the **superadmin** account, and set a strong password.
3. Create an **organisation** (for example `SOC-Lab`) and an **org admin** user.
4. Create an **analyst user** for TheHive's integration, with the roles `read` and `analyze`, and generate its **API key** (store it in your password manager).
5. In the organisation, open **Analyzers** and enable at least:
   - `VirusTotal_GetReport` (hashes, URLs, domains, IPs)
   - `AbuseIPDB`
   - a GeoIP or WHOIS analyzer, and `Urlscan.io` if you have a key
6. Add the **API keys** in each analyzer's configuration. Cortex starts the analyzer containers the first time they run, which downloads images, so the first run is slow.

### 9. Connect TheHive to Cortex
1. In TheHive, go to platform administration and **add a Cortex server**:
   - Name: `Cortex-Lab`
   - URL: the address TheHive can reach, such as `http://cortex:9001` (if the stacks share a Docker network) or `http://10.10.10.11:9001`
   - API key: the Cortex analyst key from step 8
2. Save and check that the connection shows as **OK**.
3. Open an observable in a test case and **run an analyzer** on it.

### 10. Test alert creation through the API

The SOAR will use TheHive's API. Test it manually first, with the service account's key:
```bash
curl -k -X POST https://10.10.10.11/api/v1/alert \
  -H "Authorization: Bearer <SOAR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "type": "wazuh",
    "source": "wazuh-lab",
    "sourceRef": "test-0001",
    "title": "Test alert: SSH brute force",
    "description": "Manual API test",
    "severity": 2,
    "tags": ["source:wazuh", "mitre:T1110"],
    "observables": [
      {"dataType": "ip", "data": "203.0.113.50"}
    ]
  }'
```
Check the API documentation for your version in case a field name differs. The alert should appear in the **Alerts** queue. Promote it to a case, assign it to `t2.lead` and apply the Brute Force template.

### 11. Back up and snapshot
- Use the stack's `backup.sh` script for a **cold backup** (it stops the stack briefly), and store the backup outside the VM.
- Snapshot the VM: "TheHive and Cortex configured".
- Store sanitised settings in `configs/`: exclude `.env`, `secret.conf`, API keys, certificates and passwords.
- Make sure `.gitignore` covers them:
  ```
  .env
  secret.conf
  *.key
  *.crt
  ```

## Verification

- [ ] `docker compose ps` shows all containers running in both stacks.
- [ ] `https://10.10.10.11` loads and the licence shows as active.
- [ ] You can sign in as each user and see the permissions you expect (the read-only user cannot edit).
- [ ] The test alert from the API appears, can be promoted to a case, and shows the template tasks.
- [ ] TheHive shows the Cortex server as connected, and an analyzer run on `203.0.113.50` or a known IP returns a report.
- [ ] Cases can be assigned and closed with a summary, and the audit log shows the actions.

_Add screenshots and command output here._

## Troubleshooting

| Problem | Fix |
|---|---|
| TheHive container keeps restarting | Check the logs with `docker compose logs thehive`. Usually Cassandra or Elasticsearch is not ready yet. Wait and check memory |
| Elasticsearch exits immediately | Set `vm.max_map_count=262144` and confirm the VM has enough RAM |
| Out of memory or very slow | Increase the VM to 10 GB or more, or stop other VMs. Check StrangeBee's performance and JVM memory guidance |
| Permission errors on mounted folders | Run the stack as the same user that ran `init.sh`, and use the provided `check_permissions.sh` |
| Cannot reach the web interface | Check `docker compose ps`, the Nginx container, the OPNsense rule for your admin PC and the static route |
| Licence not accepted | Re-check the key, the system clock and StrangeBee's licence guide |
| Cortex shows an Elasticsearch error | Wait for Elasticsearch to start, then update the Cortex database again |
| Analyzers fail or stay pending | The first run downloads images. Check Docker socket access, internet access and the analyzer API keys |
| TheHive cannot reach Cortex | Check the URL, the Cortex API key, the shared Docker network and firewall rules |
| API call returns 401 or 403 | Check the bearer key, the user's profile and that the service account belongs to the right organisation |
| Self-signed certificate warnings | Expected. Replace with your own certificate later by following the TheHive HTTPS guide |

## Screenshots

- `images/05-thehive-alert-queue.png`
- `images/05-thehive-case-template.png`
- `images/05-cortex-analyzers.png`
- `images/05-analyzer-report.png`

## Result

_Summarise what you built: the TheHive and Cortex versions, the users and roles, the case templates and the analyzers enabled._

## Next step

[06 - SOAR Integration](06-soar-integration.md)
