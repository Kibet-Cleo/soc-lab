# 01 - Hardware and Proxmox

## Purpose

This is where the lab starts. I'm turning a spare HPE ProLiant ML10 Gen9 server into a Proxmox VE host that will run every machine in my SOC lab: Wazuh, TheHive and Cortex, Shuffle, the Analema Active Directory domain, the mail server, the endpoints, the attacker box and the firewall.

By the end of this stage I have a Proxmox host that I can reach from the web UI, that is fully updated, and that is ready for the network design in [02 - Network Design](02-network-design.md).

## Starting point

The server arrived with **Windows Server 2025 Standard Evaluation** installed (dated 15/10/2026) and only **8 GB of RAM**. That was fine for checking that the machine worked, but it is not a base for a lab. An evaluation licence runs out, and 8 GB would not even hold Wazuh and TheHive together. So I'm replacing Windows with Proxmox and upgrading the memory.

## My hardware

| Component | What I have |
|---|---|
| Server | HPE ProLiant ML10 Gen9 (tower) |
| CPU | Intel Xeon E3-1225 v5, 3.30 GHz, 4 cores / 4 threads |
| RAM | **64 GB** DDR4 ECC UDIMM (upgraded from 8 GB) |
| Storage | **1 TB HDD** (the drive I have for now). A SATA SSD is the better option, see "Storage" below. _Fill in the model._ |
| Network | One onboard gigabit NIC |
| Remote management | None, so I need a monitor and keyboard for the install |

### Why I picked this host
- It is real x86 server hardware with ECC memory and hardware virtualisation (VT-x and VT-d).
- It costs me nothing extra, and it can run around the clock, unlike a cloud lab with a monthly bill.
- The RAM could be expanded, and memory is the main limit in a SOC lab.

### What I have to work around
- **Only 4 threads.** With 64 GB the CPU is now my bottleneck, not memory. I will give VMs more vCPUs than the host has threads, but the Wazuh indexer, TheHive and any scanner will compete if they are all busy at once.
- **One NIC.** I can't segment the network with physical ports, so I'll do it with virtual bridges inside Proxmox (covered in doc 02).
- **Disk speed.** I don't have an SSD, so everything runs from a 1 TB spinning HDD. The indexers (Wazuh and TheHive's Elasticsearch and Cassandra) are heavy on disk I/O, so this will be my slowest part. The next section explains how I'm handling it.

## Storage: what I'm using and what I recommend

**What I'm using:** one **1 TB HDD**. It's what I have, and thin-provisioned disks fit comfortably (the core VMs add up to about 500 GB if every disk filled up). If I need more speed later, I'll upgrade.

**What I'd recommend if you can afford it:** a **SATA SSD of 500 GB to 1 TB** is the best option for this lab. SIEM and case-management stacks read and write constantly, so an SSD makes boot times, searches and dashboards far faster, and it's the single upgrade that makes the biggest difference after RAM. The ML10 Gen9 takes SATA drives. An NVMe drive would need a PCIe adapter, which I haven't tried, so I wouldn't count on it.

| Storage | How the lab behaves |
|---|---|
| **1 TB HDD** (my setup) | Works, but expect slow VM boots, a slow first start for Wazuh and TheHive, and sluggish dashboards when several VMs are busy |
| **SATA SSD** (recommended) | Fast boots and searches, and several VMs can be busy at the same time |

**How I'm coping with the HDD**
- I start the VMs **one at a time**, beginning with OPNsense, then Wazuh, then TheHive, and wait for each to settle before the next. Booting everything together makes the disk the bottleneck.
- I keep Wazuh retention short (**7 days** to begin with) so the indexer has less to read and write.
- I stay on `ext4` with LVM-thin and avoid ZFS, which gains nothing on a single slow disk.
- I won't run a vulnerability scan while the SIEM is busy ingesting attack data.
- With only one disk, backups stored on it are not real protection, so I'll copy the important ones to an external drive.

**Upgrade path:** when I add an SSD, I can move each VM disk to it without rebuilding anything, using **VM → Hardware → select the disk → Disk Action → Move Storage** in Proxmox.

## Decisions I made

| Decision | What I chose | Why |
|---|---|---|
| Hypervisor | **Proxmox VE** | Free with no feature locks, snapshots and VLANs built in, and it runs well on this older server. VMware's free options have been unreliable since the Broadcom acquisition. |
| VM storage | **1 TB HDD** for now | It's what I have. An SSD is the recommended upgrade and I can move the VM disks to it later |
| Install target | Proxmox directly on the hardware | A hypervisor on bare metal wastes no RAM. Running VirtualBox on top of Windows Server would cost memory I need for VMs, and the Windows evaluation would expire. |
| File system | **ext4** | Simple and light on memory for a single-disk setup. ZFS would use RAM for its cache and only pays off with several disks. |

## Prerequisites

- [ ] RAM upgrade installed and recognised in the BIOS (64 GB)
- [ ] 1 TB HDD installed for VM storage (a SATA SSD is the better choice if you can afford one)
- [ ] A second computer to create the USB installer and use the Proxmox web UI
- [ ] USB stick of 8 GB or more (it gets erased)
- [ ] Monitor, keyboard and a network cable for the server
- [ ] A free static IP for Proxmox on my home network (I'm using `192.168.100.50`)
- [ ] Anything I still need from the old Windows Server install copied off first, because the disk gets wiped

## Steps

### 1. Verify the hardware
1. I power on and press **F9** to enter System Utilities, the BIOS on HPE ProLiant servers.
2. I confirm that the memory total shows **64 GB** and that the CPU is the Xeon E3-1225 v5.
3. I confirm the 1 TB HDD is detected.

### 2. Configure the BIOS
In System Utilities I check or enable the following. Menu names vary by BIOS version, so I note any differences:

| Setting | Value |
|---|---|
| Intel Virtualization Technology (VT-x) | **Enabled** |
| Intel VT-d | **Enabled** |
| Boot mode | UEFI (or Legacy, if the installer will not boot) |
| SATA mode | AHCI (preferred for Proxmox) |
| Boot order | USB first for the install, then the internal disk |

Then I save and exit.

### 3. Create the Proxmox installer
1. I download the **Proxmox VE ISO** from https://www.proxmox.com/en/downloads and take the current stable release.
2. I verify the SHA256 checksum shown on the download page:
   ```powershell
   Get-FileHash .\proxmox-ve_*.iso -Algorithm SHA256
   ```
3. I write the ISO to the USB stick with **Rufus** in **DD Image mode** (or balenaEtcher).

### 4. Install Proxmox VE
1. I plug in the USB stick, boot the server and press **F11** for the boot menu, then pick the USB device.
2. I select **Install Proxmox VE (Graphical)** and accept the licence.
3. **Target disk:** I choose the 1 TB HDD and open **Options**. Filesystem is `ext4`, as decided above.
4. **Location and time zone:** I set my country, time zone and keyboard layout.
5. **Administrator password and email:** I use a strong, unique password and store it in my password manager. It never goes into the repo.
6. **Network configuration:**
   - Management interface: the onboard NIC
   - Hostname (FQDN): `pve.lab.internal`
   - IP address: `192.168.100.50/24`
   - Gateway and DNS: my home router
7. I review the summary, click **Install**, and remove the USB stick when it asks to reboot.

### 5. First login
1. From another computer on the same network I open `https://192.168.100.50:8006`.
2. I accept the browser certificate warning, because the certificate is self-signed.
3. I sign in as `root` with **Linux PAM standard authentication**.
4. I ignore the "No valid subscription" notice. It is cosmetic for a lab.

### 6. Update Proxmox (no subscription)
Without a paid subscription I switch to the community repositories in the web UI:

1. **Node → Updates → Repositories**.
2. **Disable** the enterprise repositories (`pve-enterprise`, and the `ceph` enterprise one if present).
3. **Add** the **No-Subscription** repository.
4. **Updates → Refresh**, then **Upgrade**.
5. If the upgrade installed a new kernel, I reboot (`reboot` in the node shell) and confirm the new kernel with `uname -r`. A new kernel only takes effect after a restart, so I do this now, before any VMs exist.

The shell equivalent, under **node → Shell**:
```bash
apt update
apt full-upgrade -y
```

### 7. Prepare storage
1. **Datacenter → Storage:** I confirm `local` (ISOs and backups) and `local-lvm` (VM disks). On my 1 TB HDD the installer split the disk like this:
   - `local`: **100.86 GB**, which holds Proxmox itself, the ISO images and backups
   - `local-lvm`: **852.88 GB**, which is where the VM disks go

   The rest of the drive is the swap area and a small reserve the installer leaves free. I'm not changing the layout, because the ISOs (about 18 to 20 GB) fit easily in `local`, and the VM disks fit in `local-lvm`.
2. I download the ISOs on my PC and upload them through the left-hand tree: **node → `local (pve)` → ISO Images → Upload**. That is the only place with the upload button, because the `Datacenter → Storage` screen is just the configuration list. The server has no other way to read from a USB stick. The ISOs I need are:
   - Ubuntu Server 24.04 LTS
   - Windows Server 2025 (evaluation)
   - Windows 10 Enterprise (evaluation)
   - Kali Linux
   - OPNsense
3. I also upload the `virtio-win.iso` driver disk from the Fedora project, so the Windows VMs get fast disk and network drivers.

### 8. Basic hardening
- [ ] A strong root password, plus a named admin user under **Datacenter → Permissions → Users**
- [ ] Port **8006** and SSH are never exposed to the internet
- [ ] Two-factor authentication on the admin account (**Datacenter → Permissions → Two Factor**)
- [ ] Host kept updated, with regular backups (step 10)
- [ ] Root SSH password login disabled once key-based access works

### 9. Plan the VM resources

With 64 GB I can run the whole lab at once, with room to spare. I keep about **2 GB for Proxmox itself**.

| VM | vCPU | RAM | Disk | Notes |
|---|---|---|---|---|
| Wazuh (all-in-one) | 2-4 | 8 GB | 100 GB | The indexer is the main memory user |
| TheHive + Cortex (Docker) | 2-4 | 8 GB | 80 GB | Elasticsearch, Cassandra and Cortex |
| Shuffle (SOAR) | 2 | 4 GB | 40 GB | Self-hosted, in the MGMT zone |
| `DC01`, Windows Server 2025 | 2 | 4 GB | 60 GB | Domain controller for Analema |
| `WS01`, Windows 10 | 2 | 4 GB | 60 GB | Victim workstation with Sysmon and the Wazuh agent |
| `LNX01`, Ubuntu Server | 1 | 2 GB | 30 GB | Victim server (SSH, web app) |
| `MAIL01`, iRedMail | 2 | 6 GB | 60 GB | Staff mailboxes and the phishing scenarios |
| Kali Linux | 2 | 4 GB | 50 GB | Attacker, powered on only when I need it |
| OPNsense | 2 | 4 GB | 20 GB | Gateway, segmentation and Suricata IDS |
| **Core total** | | **about 44 GB** | | |
| Velociraptor, MISP, Greenbone (later) | 2 each | about 12 GB together | 100 GB | Optional extras |

That adds up to about **46 GB** with the host and **58 GB** once the optional tools are in, which still leaves a few GB spare.

**Notes**
- Memory is no longer the constraint, but the **4 threads** and the **HDD** are. I'll keep Kali and the scanners powered off until I need them and watch CPU load during busy moments.
- I set the VM **CPU type to `host`** for the best performance.
- I use **VirtIO** disks and network devices and install the **QEMU guest agent** in each guest.
- Disks are thin-provisioned. The core VMs total about 500 GB if every disk filled up, so the 1 TB drive is enough. I keep Wazuh log retention to 7 days to start, and up to 14 if the disk copes.
- I take a **snapshot** of the victim VMs before every attack simulation.

### 10. Backups and snapshots
- I snapshot after each major build stage (for example "Wazuh installed", "AD joined").
- I schedule backups under **Datacenter → Backup → Add**, to a second disk or external storage.
- ISOs and backups stay off the VM storage if space gets tight, and the important backups get copied to an external drive, since a backup on the same disk doesn't protect me from that disk failing.

## Verification

- [ ] The Proxmox web UI loads at `https://192.168.100.50:8006`.
- [ ] The node summary shows the Xeon E3-1225 v5 and **64 GB** of RAM.
- [ ] Virtualisation is enabled. In the node shell:
  ```bash
  egrep -c '(vmx|svm)' /proc/cpuinfo   # should be greater than 0
  lscpu | grep -i virtualization
  free -h
  lsblk
  ```
- [ ] **Updates** shows nothing pending.
- [ ] A small test VM (an Ubuntu Server) installs and boots.

_Add the screenshots and command output here._

## Problems I hit and might hit

**Hit during the first update refresh:** `apt update` failed with `401 Unauthorized` on `enterprise.proxmox.com/debian/ceph-tentacle`. The Ceph enterprise repository was still enabled, and it needs a paid subscription. A single-node lab doesn't use Ceph, so I disabled it under **Node → Updates → Repositories**. The Debian and Proxmox no-subscription repositories were already fetching fine, and the refresh then worked.

| Problem | Fix |
|---|---|
| USB installer will not boot | Re-create it in DD mode, try another USB port, and switch between UEFI and Legacy boot in the BIOS |
| Installer hangs on the graphical screen | Use the **terminal UI** installer, or add the `nomodeset` kernel option |
| "No virtualization support" when starting a VM | Enable **VT-x** and **VT-d** in the BIOS, then power-cycle fully |
| Web UI does not load | Check the IP, gateway and cable, make sure my PC is on the same subnet, and use `https://` with port `8006` |
| Updates fail with a 401 error | The enterprise repository is still enabled. Disable it and add the no-subscription one |
| Windows VM cannot find its disk or network | Mount the VirtIO driver ISO and load the drivers during setup |
| System is slow or swapping | On a single HDD, disk I/O is the most likely cause. Start VMs one at a time, stop unused ones, shorten Wazuh retention, and check with `iostat` or the Proxmox node summary (IO delay) |
| Memory shows less than 64 GB | Reseat the DIMMs, check that all four are ECC **UDIMM**, and check the slot order in the HPE manual |

## Screenshots

_I'll add these to `images/` as I go._

- `images/01-bios-virtualization.png`
- `images/01-proxmox-installer.png`
- `images/01-proxmox-dashboard.png`
- `images/01-node-summary.png`

## Result

_To fill in when I finish: final specs (storage model and size, Proxmox version), what went wrong, and what I'd do differently._

## Next step

[02 - Network Design](02-network-design.md)
