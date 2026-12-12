# Enterprise System & Cloud Engineering Lab
## Progress Sheet — Phase 1

**Project:** Professional Enterprise Infrastructure Lab  
**Host OS:** Windows 11  
**Virtualization:** Hyper-V  
**Lab Network:** `Enterprise-External`, `Enterprise-LAN`  
**Primary Server:** `Ubuntu-Server01`  
**Status:** Initial Ubuntu server setup and SSH practice completed

---

## 1. Lab Environment

| Item | Configuration / Status |
|---|---|
| Host operating system | Windows 11 |
| CPU | Intel Core i5 |
| RAM | 16 GB |
| Storage | 256 GB SSD |
| Hypervisor | Hyper-V |
| Virtualization check | Completed |
| Lab folder | `M:\Enterprise-Lab\` |
| Folder structure | `Virtual-Machines`, `ISO-Files`, `Network-Labs`, `Backups`, `Projects` |

> Keep the limited RAM and SSD capacity in mind. Do not run every planned VM at the same time.

## 2. Completed Tasks

### Task 01 — Host and Hyper-V Preparation
- [x] Checked hardware virtualization in Task Manager.
- [x] Checked/enabled Hyper-V features.
- [x] Created the lab folder structure under `M:\Enterprise-Lab\`.

### Task 02 — Hyper-V Virtual Switches
- [x] Created `Enterprise-External` for external network connectivity.
- [x] Created `Enterprise-LAN` as an internal lab network.

**Purpose:** External networking provides a path to the outside network; the internal switch provides communication between lab VMs and the host.

### Task 03 — Ubuntu Server Installation
- [x] Created and installed `Ubuntu-Server01`.
- [x] Configured the Ubuntu user account.
- [x] Enabled the OpenSSH Server option during installation.

### Task 04 — Ubuntu Initial Configuration
- [x] Updated package lists with `sudo apt update`.
- [x] Upgraded installed packages with `sudo apt upgrade -y`.
- [x] Installed essential tools:
  - `openssh-server`
  - `curl`
  - `wget`
  - `git`
  - `vim`
  - `htop`
  - `net-tools`
  - `iperf3`
- [x] Checked SSH service status.
- [x] Checked hostname, IP information, memory, disk and uptime.

### Task 05 — Network Information Review
- [x] Ran `ip -br addr`.
- [x] Ran `ip route`.
- [x] Checked Netplan configuration file names.

**Important:** A permanent/static IP configuration has **not yet been confirmed**. Record the actual interface, IP address, subnet and gateway before applying a static configuration.

### Task 06 — SSH Remote Administration
- [x] Checked that the SSH service was running.
- [x] Connected from Windows PowerShell to Ubuntu using SSH.
- [x] Practised an SSH service failure by stopping SSH from the VM console.
- [x] Restored SSH and verified remote access again.

Example connection command (replace the values with the actual username and server IP):

```powershell
ssh username@SERVER_IP
```

SSH service recovery commands:

```bash
sudo systemctl start ssh
sudo systemctl status ssh
```

---

## 3. Skills Practised

- Hyper-V virtual machine and virtual switch basics
- Ubuntu Server installation and initial administration
- Linux package updates and essential utilities
- Basic IP, route, memory and disk inspection
- SSH remote administration
- Basic incident simulation and service recovery

## 4. Not Yet Completed

These are planned, not completed. Do not mark them as done until tested.

- [ ] Configure and verify a stable IP address for the server
- [ ] Create the Ubuntu Ansible Controller VM
- [ ] Install Ansible on the Controller
- [ ] Configure SSH key-based authentication
- [ ] Create an Ansible inventory
- [ ] Run the first Ansible ad-hoc command
- [ ] Create and run the first Ansible playbook
- [ ] Build Windows Server, GNS3, MikroTik and pfSense labs
- [ ] Deploy Zabbix, Grafana and SmokePing monitoring
- [ ] Practise controlled traffic tests and failure recovery
- [ ] Add Docker, Jenkins, Terraform and cloud projects

## 5. Next Session — Controller Installation

**Next task:** Create a separate VM named `Ubuntu-Controller`.

Suggested starting configuration:

| Setting | Value |
|---|---|
| VM name | `Ubuntu-Controller` |
| Generation | 2 |
| RAM | 2 GB |
| vCPU | 2 |
| Virtual disk | 20 GB |
| Network | `Enterprise-LAN` |
| OS | Ubuntu Server 22.04 LTS |

Install and test this VM before proceeding to Ansible installation. With a 16 GB host, run only the VMs needed for each exercise.

## 6. Git Commit Suggestion

Suggested file name: `phase-01-lab-progress.md`

Suggested commit message:

```text
docs: record Hyper-V, Ubuntu Server and SSH lab progress
```

---

**Documentation rule:** Only mark a task complete after performing it and verifying the result. Keep screenshots, command outputs and troubleshooting notes in the project repository when useful.
