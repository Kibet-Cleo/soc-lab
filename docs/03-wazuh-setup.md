# 03 - Wazuh Setup

## Purpose

Deploy **Wazuh** as the SIEM/XDR at the centre of the lab. Wazuh collects logs from Windows and Linux endpoints (and from OPNsense), applies detection rules mapped to MITRE ATT&CK, monitors file integrity, assesses configuration and detects vulnerabilities. Its alerts feed the SOAR and TheHive pipeline built later.

This stage ends with a working Wazuh server (manager, indexer and dashboard on one VM), the first agents enrolled, and OPNsense logs flowing in.

## Architecture

```mermaid
flowchart LR
    A[Windows agents] -->|1514/tcp| M
    B[Linux agents] -->|1514/tcp| M
    P[OPNsense syslog] -->|514/udp| M
    subgraph W[Wazuh VM 10.10.10.10]
      M[Wazuh manager<br/>rules, decoders] --> I[Wazuh indexer<br/>OpenSearch]
      I --> D[Wazuh dashboard<br/>443/tcp]
    end
    D --> U[Analyst browser]
    M -->|webhook, later| S[SOAR / TheHive]
```

This lab uses the **all-in-one** deployment: manager, indexer and dashboard on a single VM. It is enough for a small lab. Production environments use a distributed deployment.

## VM specification

| Setting | Value |
|---|---|
| Name | `wazuh` |
| OS | Ubuntu Server 24.04 LTS (64-bit) |
| vCPU | 2 minimum, 4 if the host allows |
| RAM | **8 GB** (the indexer is the main memory user) |
| Disk | 100 GB, thin-provisioned, on the lab's VM storage (a 1 TB HDD in my setup) |
| Network | `vmbr1` (MGMT), VirtIO |
| Static IP | `10.10.10.10/24`, gateway `10.10.10.1` |
| CPU type | `host` |

Because my VM storage is a 1 TB HDD, I expect the indexer to be slow on first start and the dashboard to feel sluggish when other VMs are busy. A SATA SSD is the best option if you can afford one. Until then I boot Wazuh on its own and wait for it to settle before starting the other VMs. Wazuh's documentation lists 4 vCPU and 8 GB RAM as the recommended size for a small deployment of up to about 25 agents. Below that, expect slow dashboards and indexer pressure.

## Prerequisites

- [ ] Proxmox and OPNsense working ([01](01-hardware-and-proxmox.md), [02](02-network-design.md))
- [ ] Ubuntu Server 24.04 ISO uploaded to Proxmox
- [ ] Internet access from the MGMT zone (the installer downloads packages)
- [ ] A password manager ready for the generated credentials

## Steps

### 1. Create the VM in Proxmox

I follow my standard procedure in [00 - VM Onboarding](00-vm-onboarding.md) (create, check `qm config`, install, static IP, guest agent, snapshot). The settings specific to Wazuh are below.

1. **Create VM** with the specification above and the Ubuntu ISO.
2. Tick **Qemu Agent**, use **VirtIO SCSI** for the disk, and attach the NIC to `vmbr1`.
3. Install Ubuntu Server: hostname `wazuh`, enable **OpenSSH server**, no extra snaps.

### 2. Set a static IP

Edit the netplan file (the file name can differ):
```bash
sudo nano /etc/netplan/50-cloud-init.yaml
```
```yaml
network:
  version: 2
  ethernets:
    ens18:
      dhcp4: false
      addresses: [10.10.10.10/24]
      routes:
        - to: default
          via: 10.10.10.1
      nameservers:
        addresses: [10.10.10.1]
```
Apply and test:
```bash
sudo netplan apply
ping -c 3 10.10.10.1
ping -c 3 packages.wazuh.com
```

### 3. Prepare the system
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y qemu-guest-agent curl
sudo systemctl enable --now qemu-guest-agent
sudo timedatectl set-timezone <YOUR_TIMEZONE>      # same on every VM
timedatectl status
```
Time must match across the lab, or the timeline of alerts will be wrong.

Take a Proxmox **snapshot** now ("Ubuntu base").

### 4. Install Wazuh (all-in-one)

Check the current stable version in the Wazuh quickstart: https://documentation.wazuh.com/current/quickstart.html. At the time of writing, the command is:

```bash
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh && sudo bash ./wazuh-install.sh -a
```

The installer takes roughly 10 to 20 minutes and prints the dashboard URL and the `admin` password at the end.

- Save the credentials in your **password manager**.
- The installer also creates `wazuh-install-files.tar` with all the passwords. To print them:
  ```bash
  sudo tar -O -xvf wazuh-install-files.tar wazuh-install-files/wazuh-passwords.txt
  ```
- **Never commit this file or any password to the repo.**

### 5. Stop accidental upgrades

Wazuh recommends disabling the Wazuh package repository after installing, so a routine `apt upgrade` does not break the stack:
```bash
sudo sed -i "s/^deb/#deb/" /etc/apt/sources.list.d/wazuh.list
sudo apt update
```
Upgrade Wazuh deliberately and with a snapshot, following the official upgrade guide.

### 6. Verify the services
```bash
sudo systemctl status wazuh-manager wazuh-indexer wazuh-dashboard filebeat
sudo ss -tulpn | grep -E '1514|1515|55000|9200|443'
```
All four services should be `active (running)`.

### 7. Open the dashboard
1. From your admin PC (using the static route from doc 02), browse to `https://10.10.10.10`.
2. Accept the self-signed certificate warning.
3. Sign in as `admin` with the generated password.

### 8. Enrol agents

Use the dashboard to generate the exact commands for your version: **Agents → Deploy new agent**. Choose the OS, set the server address to `10.10.10.10`, give the agent a name, and copy the command.

| Endpoint | Method |
|---|---|
| Ubuntu server | Run the generated `apt`-based commands, then `sudo systemctl enable --now wazuh-agent` |
| Windows 10 and Windows Server | Run the generated command in an **elevated PowerShell**, then `NET START WazuhSvc` |

Organise agents into **groups** (Agents → Groups), for example `windows`, `linux` and `domain-controllers`, so that each group gets its own configuration and log collection.

The CORP → MGMT firewall rule for ports `1514/tcp` and `1515/tcp` must be in place (see doc 02). Test it from a CORP host:
```powershell
Test-NetConnection 10.10.10.10 -Port 1514
Test-NetConnection 10.10.10.10 -Port 1515
```

### 9. Receive OPNsense logs

On the Wazuh VM, add a syslog listener to the manager configuration:
```bash
sudo nano /var/ossec/etc/ossec.conf
```
Add inside the `<ossec_config>` block, beside the other `<remote>` entries:
```xml
<remote>
  <connection>syslog</connection>
  <port>514</port>
  <protocol>udp</protocol>
  <allowed-ips>10.10.10.1</allowed-ips>
  <local_ip>10.10.10.10</local_ip>
</remote>
```
Restart the manager:
```bash
sudo systemctl restart wazuh-manager
```
On OPNsense, go to **System → Settings → Logging / Targets** and add a target: transport **UDP**, hostname `10.10.10.10`, port `514`, and the applications you want (firewall filter log, intrusion detection, system). Wazuh ships decoders for the OPNsense firewall log format, which OPNsense's filter log closely resembles. Confirm in the dashboard that the events are decoded. If they are not, write a custom decoder for the OPNsense log lines (see [07](07-detection-engineering.md)).

### 10. Turn on core detection features

Review these in the dashboard and in the group configuration:

| Feature | What it gives you | Where to check |
|---|---|---|
| **MITRE ATT&CK** | Alerts mapped to techniques | Dashboard → MITRE ATT&CK |
| **File Integrity Monitoring (FIM)** | Alerts on changes to monitored files and registry keys | `syscheck` in `ossec.conf` or the agent group config |
| **Security Configuration Assessment (SCA)** | CIS benchmark checks per host | Dashboard → SCA |
| **Vulnerability detection** | Known CVEs in installed software | Dashboard → Vulnerability Detection |
| **Log collection** | Windows Event Logs, auth logs, Sysmon, PowerShell logs | Agent group configuration (see [04](04-endpoints-sysmon.md)) |

### 11. Control disk growth

The indexer stores every alert, and a lab fills the disk surprisingly fast once Sysmon is on.

1. Plan a short retention of **7 to 14 days** for lab data.
2. In the dashboard, use **Index Management → State management policies** (or the Wazuh documentation on index retention) to delete old `wazuh-alerts-*` indices automatically.
3. Check usage regularly:
   ```bash
   df -h /
   sudo du -sh /var/lib/wazuh-indexer
   ```
4. Check the indexer heap in `/etc/wazuh-indexer/jvm.options.d/` (or `jvm.options`), and keep it at about half of the VM's RAM.

### 12. Prepare for the SOAR pipeline (preview)

Later, in [06 - SOAR Integration](06-soar-integration.md), Wazuh will send alerts to Shuffle with an `<integration>` block in `ossec.conf`, filtered by alert level (for example level 10 and above). Keep your API keys and webhook URLs **out of the repository**.

### 13. Snapshot and back up
- Snapshot the VM: "Wazuh installed, agents enrolled".
- Export a **sanitised** copy of any custom configuration to `configs/` (remove passwords, keys and tokens).
- Add these lines to `.gitignore` if they are not already there:
  ```
  wazuh-install-files.tar
  wazuh-passwords.txt
  ```

## Verification

- [ ] `https://10.10.10.10` loads and the login works.
- [ ] The four services are running.
- [ ] **Agents → Overview** shows your Windows and Linux agents as **Active**.
- [ ] A test event produces an alert. On the Ubuntu agent:
  ```bash
  sudo useradd labtest && sudo userdel labtest
  ```
  Then search **Threat Hunting / Events** for the user creation and deletion alerts.
- [ ] A few failed SSH logins to the Ubuntu agent appear as authentication failure alerts.
- [ ] OPNsense firewall events appear in the dashboard.
- [ ] The MITRE ATT&CK view shows technique mappings.

_Add screenshots and command output here._

## Troubleshooting

| Problem | Fix |
|---|---|
| Installer fails to download packages | Check the VM's DNS, gateway and the MGMT → internet firewall rule |
| Installer reports not enough memory or hangs | Increase the VM to 8 GB RAM and re-run |
| Dashboard does not load | Check `systemctl status wazuh-dashboard`, the static route on your PC, and the OPNsense WAN rule for the admin PC |
| "Wazuh dashboard server is not ready yet" | Wait a few minutes after boot, then check `wazuh-indexer` is running |
| Agent stays "Never connected" | Check the CORP → MGMT rule for 1514 and 1515, the manager IP in the agent config (`ossec.conf`) and the agent service |
| Agent shows "Disconnected" | Check the agent service, firewall, and clock differences |
| No OPNsense logs | Check OPNsense remote logging, the `allowed-ips` value, port `514/udp` and restart the manager |
| Indexer uses all RAM or crashes | Reduce the JVM heap to match the VM RAM, or give the VM more memory |
| Disk filling fast | Shorten retention, reduce noisy log sources, or enlarge the disk |
| Certificate warning in the browser | Expected with the self-signed certificate. Replace it later with your own CA if you want |

## Screenshots

- `images/03-wazuh-dashboard.png`
- `images/03-agents-active.png`
- `images/03-mitre-attack.png`
- `images/03-opnsense-events.png`

## Result

_Summarise what you achieved: Wazuh version, number of agents, log sources, and any tuning decisions._

## Next step

[04 - Endpoints and Sysmon](04-endpoints-sysmon.md)
