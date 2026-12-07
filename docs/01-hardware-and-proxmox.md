# 01 - Hardware and Proxmox

## Purpose

Prepare the physical server and install **Proxmox VE** as the bare-metal hypervisor that hosts every VM in the SOC lab (Wazuh, TheHive, SOAR, Active Directory, endpoints, attacker and firewall).

This stage ends with a running Proxmox host that is reachable from the web UI, updated, and ready for network design (see [02 - Network Design](02-network-design.md)).

## Hardware

| Component | Specification |
|---|---|
| Server | HPE ProLiant ML10 Gen9 (tower) |
| CPU | Intel Xeon E3-1225 v5, 3.30 GHz, 4 cores / 4 threads |
| RAM | 62 GB DDR4 ECC UDIMM |
| Storage | Non Hot Plug LFF SATA, 1 TB HDD |
| Network | Onboard gigabit NIC _(add a second NIC if you build physical segmentation)_ |
| Remote management | None (a monitor and keyboard are needed for install) |

### Why this host works for the lab
- x86 server hardware with ECC memory and hardware virtualization (VT-x, VT-d).
- RAM can be expanded, which is the main constraint for a SOC lab.
- Low cost compared with cloud labs, and it can run continuously.

### Constraints to plan around
- **4 threads only:** CPU is overcommitted across VMs. Not every VM can be busy at the same time.
- **RAM is the limiting resource:** SIEM and case management stacks (Wazuh indexer, TheHive with Elasticsearch/Cassandra) are memory hungry.
- **Single NIC:** network segmentation is done with VLANs or virtual bridges inside Proxmox.
- **Disk I/O:** use an SSD if possible for VM storage. Spinning disks make the indexers very slow; For this lab i will be using HDD as this is what was readily available.

## Prerequisites

- [ ] RAM upgrade installed and recognised in the BIOS
- [ ] HDD/SSD installed for VM storage
- [ ] A second computer to create the USB installer and use the Proxmox web UI
- [ ] USB stick of 8 GB or more (it will be erased)
- [ ] A monitor, keyboard and network cable for the server
- [ ] A free static IP address on your network for Proxmox (for example `192.168.1.50`)
- [ ] The existing Windows Server evaluation install backed up, if you need anything from it (the disk will be wiped)

## Steps

### 1. Verify the hardware
1. Power on and press **F9** to enter System Utilities (the BIOS on HPE ProLiant servers).
2. Confirm the installed **memory total** and the **CPU model** match the table above.
3. Confirm the SSD is detected.

### 2. Configure the BIOS
In System Utilities, check or enable (menu names vary by BIOS version):

| Setting | Value |
|---|---|
| Intel Virtualization Technology (VT-x) | **Enabled** |
| Intel VT-d | **Enabled** |
| Boot mode | UEFI (or Legacy, if the installer will not boot) |
| SATA mode | AHCI (preferred for Proxmox) |
| Boot order | USB first for the install, then the SSD |

Save and exit.

### 3. Create the Proxmox installer
1. Download the **Proxmox VE ISO** from https://www.proxmox.com/en/downloads. Choose the current stable release.
2. Verify the SHA256 checksum shown on the download page:
   ```powershell
   Get-FileHash .\proxmox-ve_*.iso -Algorithm SHA256
   ```
3. Write the ISO to the USB stick with **Rufus** (choose **DD Image mode** if asked) or **balenaEtcher**.

### 4. Install Proxmox VE
1. Plug in the USB stick, boot the server and press **F11** for the boot menu. Choose the USB device.
2. Select **Install Proxmox VE (Graphical)**.
3. Accept the licence agreement.
4. **Target disk:** choose the SSD, then open **Options**:
   - **Filesystem:** `ext4` (simple and light on RAM for a single-disk setup). Consider ZFS only if you have two or more disks and spare RAM, since ZFS uses memory for its cache.
   - Optionally reduce the root partition size so that the rest is used for VM storage (LVM-thin).
5. **Location and time zone:** set your country, time zone and keyboard layout.
6. **Administrator password and email:** use a strong, unique password. Store it in a password manager. Never commit it to the repo.
7. **Network configuration:**
   - Management interface: the onboard NIC
   - Hostname (FQDN): for example `pve.lab.local`
   - IP address (CIDR): a static address, for example `192.168.1.50/24`
   - Gateway and DNS: your router's address
8. Review the summary, click **Install**, and remove the USB stick when it asks to reboot.

### 5. First login
1. From another computer on the same network, open:
   ```
   https://<PROXMOX_IP>:8006
   ```
2. Accept the browser certificate warning (self-signed certificate).
3. Sign in as `root` with **Linux PAM standard authentication**.
4. Dismiss the "No valid subscription" notice. It is cosmetic for a lab.

### 6. Update Proxmox (no subscription)
Without a paid subscription, switch to the community repositories using the web UI:

1. Select the **node** → **Updates** → **Repositories**.
2. **Disable** the enterprise repositories (`pve-enterprise` and, if present, `ceph` enterprise).
3. Click **Add** and select **No-Subscription**.
4. Go to **Updates**, click **Refresh**, then **Upgrade**.
5. Reboot if a new kernel was installed.

Or from the shell (**node → Shell**):
```bash
apt update
apt full-upgrade -y
```

### 7. Prepare storage
1. Go to **Datacenter → Storage** and confirm `local` (ISOs, backups) and `local-lvm` (VM disks), or your own layout.
2. Upload ISOs: **local → ISO Images → Upload** (Ubuntu Server, Windows Server, Windows 10, Kali, OPNsense).
3. Upload VirtIO drivers for Windows guests (the `virtio-win.iso` from the Fedora project) so Windows can use fast disk and network devices.

### 8. Basic hardening
- [ ] Use a strong root password, and create a named admin user: **Datacenter → Permissions → Users**.
- [ ] Do not expose port **8006** or SSH to the internet.
- [ ] Enable two-factor authentication for the admin account: **Datacenter → Permissions → Two Factor**.
- [ ] Keep the host updated and take regular backups (see below).
- [ ] Disable root SSH password login after you set up key-based access.

### 9. Plan VM resources

With **32 GB RAM and 4 threads**, a starting allocation looks like this. The mail server adds about 6 GB, so **48 to 64 GB of RAM is recommended** for the full lab (the ML10 Gen9 supports up to 64 GB of ECC UDIMM, so check HPE's QuickSpecs). Adjust to match your real RAM and keep about **2 GB for Proxmox itself**.

| VM | vCPU | RAM | Disk | Notes |
|---|---|---|---|---|
| Wazuh (all-in-one) | 2 | 6-8 GB | 100 GB | Indexer is the main memory user |
| TheHive + Cortex (Docker) | 2 | 6 GB | 60 GB | Elasticsearch, Cassandra and Cortex |
| SOAR (Shuffle) | 2 | 3-4 GB | 40 GB | Self-hosted SOAR in the MGMT zone |
| Windows Server (AD DS) | 2 | 3 GB | 60 GB | Domain controller |
| Windows 10 | 2 | 3 GB | 60 GB | Victim workstation, Sysmon and Wazuh agent |
| Ubuntu Server | 1 | 2 GB | 30 GB | Victim server (SSH, web app) |
| Mail server `MAIL01` (iRedMail) | 2 | 6 GB | 60 GB | Staff mailboxes, phishing scenarios |
| Kali Linux | 2 | 3 GB | 50 GB | Attacker, start only when needed |
| OPNsense | 2 | 4 GB | 20 GB | Gateway, segmentation and Suricata IDS |

**Notes**
- The total allocated is more than 32 GB if everything runs at once, so keep the attacker, the second Windows VM and optional tools **powered off until needed**.
- Set the VM **CPU type to `host`** for best performance.
- Use **VirtIO** disk and network devices, and install the **QEMU guest agent** in each guest.
- Use thin-provisioned disks and keep Wazuh log retention short (7 to 14 days).
- Take a **snapshot** of the victim VMs before each attack simulation.

### 10. Backups and snapshots
- Take a snapshot after each major build stage (for example "Wazuh installed", "AD joined").
- Schedule backups: **Datacenter → Backup → Add**, to a second disk or external storage.
- Keep ISOs and backups off the VM SSD if space is tight.

## Verification

- [ ] The Proxmox web UI loads at `https://<PROXMOX_IP>:8006`.
- [ ] The node summary shows the expected CPU and total RAM.
- [ ] Virtualization is enabled. In the **node shell**:
  ```bash
  egrep -c '(vmx|svm)' /proc/cpuinfo   # should be greater than 0
  lscpu | grep -i virtualization
  free -h
  lsblk
  ```
- [ ] System is up to date: **Updates** shows no pending upgrades.
- [ ] A test VM (for example a small Ubuntu Server) installs and boots.

_Add the screenshots and command output here._

## Troubleshooting

| Problem | Fix |
|---|---|
| USB installer will not boot | Re-create it in DD mode, try another USB port, and switch between UEFI and Legacy boot in the BIOS |
| Installer hangs on the graphical screen | Choose the **terminal UI** installer, or add the `nomodeset` kernel option |
| "No virtualization support" when starting a VM | Enable **VT-x** (and VT-d) in the BIOS, then power-cycle fully |
| Web UI does not load | Check the IP, gateway and cable. Make sure your PC is on the same subnet and use `https://` with port `8006` |
| Updates fail with a 401 error | The enterprise repository is still enabled. Disable it and add the no-subscription repository |
| Windows VM disk or network is not found | Mount the VirtIO driver ISO and load the drivers during setup |
| System is slow or swapping | Reduce VM RAM, stop unused VMs, and check disk I/O (an HDD will struggle) |
| Memory not fully detected | Reseat the DIMMs, use matching ECC **UDIMM** modules, and check the slot order in the manual |

## Screenshots

_Place images in `images/` and link them here._

- `images/01-bios-virtualization.png`
- `images/01-proxmox-installer.png`
- `images/01-proxmox-dashboard.png`
- `images/01-node-summary.png`

## Result

_Summarise what you achieved: the final specs, Proxmox version, storage layout and any lessons learned._

## Next step

[02 - Network Design](02-network-design.md)
