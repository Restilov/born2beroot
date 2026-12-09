*This project has been created as part of the 42 curriculum by ybarut.*

# Born2beRoot

## Description

Born2beRoot is a system administration project from the 42 curriculum. Its goal is to
introduce virtualization by building a minimal, hardened Linux server inside a virtual
machine, following strict rules and without any graphical interface.

The server is a **Debian (latest stable)** virtual machine running in **VirtualBox**. It
includes:

- At least two encrypted partitions managed with LVM.
- An SSH service listening on port **4242**, with root login disabled.
- The **UFW** firewall, active at boot, with only port 4242 open.
- **AppArmor** enabled at startup.
- A strong password policy and a strict `sudo` configuration.
- A user named `ybarut` who belongs to the `user42` and `sudo` groups.
- The hostname `ybarut42`.
- A `monitoring.sh` script that broadcasts system information to all terminals every 10 minutes.

The repository itself only contains this `README.md` and a `signature.txt` file holding
the SHA1 signature of the virtual machine's disk. The virtual machine is not part of the
repository.

### Project description

#### Choice of operating system

I chose **Debian**. The subject recommends it for beginners. It is stable, well documented,
and its package manager (`apt`) and default tools are easy to learn.

| | Debian | Rocky Linux |
|---|---|---|
| Origin | Community-driven, independent | Enterprise clone, binary-compatible with RHEL |
| Package manager | `apt` / `dpkg` (`.deb`) | `dnf` / `rpm` (`.rpm`) |
| Mandatory access control | AppArmor | SELinux |
| Firewall | UFW (frontend for nftables/iptables) | firewalld |
| Release model | Stable releases about every 2 years, very conservative | Follows RHEL releases, long enterprise support |
| Advantages | Lightweight, huge documentation and community, easy setup | Enterprise standard, long support cycle, close to what many companies run |
| Disadvantages | Packages in stable can be old | Harder setup (SELinux, firewalld), less beginner-friendly |

#### Main design choices

**Partitioning**

- `/boot` stays on an unencrypted primary partition, so the bootloader can read the kernel.
- The rest of the disk is a LUKS encrypted partition (`sda5_crypt`).
- Inside it, LVM creates a volume group with logical volumes for `root`, `swap` and `home`.
- LVM makes it possible to resize, add or move volumes later without repartitioning the disk.
- The sizes are kept small, but big enough for the system to run and receive updates.

**Security policies**

- *SSH*: `/etc/ssh/sshd_config` sets `Port 4242` and `PermitRootLogin no`.
- *Firewall*: UFW is enabled at boot. Its default policy denies incoming traffic, and
  `ufw allow 4242` is the only rule.
- *AppArmor*: enabled at startup (`aa-status`).
- *Password policy*: in `/etc/login.defs`, which applies to new users. Existing users are
  updated with `chage`.
  - `PASS_MAX_DAYS 30`: the password expires every 30 days.
  - `PASS_MIN_DAYS 2`: there must be at least 2 days between password changes.
  - `PASS_WARN_AGE 7`: the user is warned 7 days before the password expires.
- *Password complexity*: the `libpam-pwquality` module in `/etc/pam.d/common-password`:

  ```
  password requisite pam_pwquality.so retry=3 minlen=10 ucredit=-1 lcredit=-1 dcredit=-1 maxrepeat=3 reject_username difok=7 enforce_for_root
  ```

  - `minlen=10`: at least 10 characters.
  - `ucredit` / `lcredit` / `dcredit = -1`: at least one uppercase letter, one lowercase letter and one digit.
  - `maxrepeat=3`: no more than 3 identical characters in a row.
  - `reject_username`: the password cannot contain the user name.
  - `difok=7`: at least 7 characters must differ from the old password. This rule does not
    apply to root, because root is not asked for its old password.
  - `enforce_for_root`: the rules above also apply to root.
- *sudo*: in a file under `/etc/sudoers.d/`, edited with `visudo`:

  ```
  Defaults  passwd_tries=3
  Defaults  badpass_message="<custom message>"
  Defaults  logfile="/var/log/sudo/sudo.log"
  Defaults  log_input, log_output
  Defaults  iolog_dir="/var/log/sudo"
  Defaults  requiretty
  Defaults  secure_path="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/snap/bin"
  ```

**User management**

- Besides `root`, the user `ybarut` exists and belongs to the `sudo` and `user42` groups.
- Useful commands: `adduser`, `groupadd`, `usermod -aG`, `getent group <group>`,
  `chage -l <user>`.

**Services installed**

- `openssh-server`: remote access on port 4242.
- `ufw`: the firewall.
- `sudo`: privilege escalation with logging.
- `libpam-pwquality`: password strength rules.
- `cron`: runs `monitoring.sh` every 10 minutes.
- No graphical server (X.org, Wayland) is installed.

#### AppArmor vs SELinux

| | AppArmor | SELinux |
|---|---|---|
| Default on | Debian, Ubuntu | Rocky, RHEL, Fedora |
| Model | Path-based profiles per program | Label-based (every file and process has a security context) |
| Complexity | Simpler to read and write profiles | More fine-grained and powerful, but harder to configure |
| Modes | enforce / complain | enforcing / permissive / disabled |

Both are **Mandatory Access Control (MAC)** systems. They limit what a program can do,
even when it runs as root.

#### UFW vs firewalld

| | UFW | firewalld |
|---|---|---|
| Default on | Debian, Ubuntu | Rocky, RHEL, Fedora |
| Concept | Simple allow/deny rules per port or service | Zones (public, home, trusted...) with services and ports |
| Usage | `ufw allow 4242` | `firewall-cmd --permanent --add-port=4242/tcp` |
| Changes | Applied by reloading the rule set | Runtime changes without dropping connections |

Both are frontends for the kernel's netfilter (nftables/iptables). UFW focuses on
simplicity, and firewalld focuses on dynamic, zone-based management.

#### VirtualBox vs UTM

| | VirtualBox | UTM |
|---|---|---|
| Platforms | Windows, Linux, macOS (Intel) | macOS and iOS (Apple Silicon and Intel) |
| Engine | Own hypervisor (Type 2) | QEMU, or Apple's Hypervisor framework |
| Disk format | `.vdi` | `.qcow2` |
| Strengths | Mature, cross-platform, widely documented | Runs on Apple Silicon, can emulate other architectures |
| Weaknesses | Limited support on Apple Silicon | macOS only, smaller community |

I used **VirtualBox** because it is available on the machines I work on and it is the
reference tool of the subject.

#### aptitude vs apt

`apt` is the standard command-line package manager. `aptitude` is a higher-level tool with
an interactive text interface. It also offers smarter dependency resolution: it can suggest
several solutions when there is a conflict.

## Instructions

### Getting the virtual machine signature

The VM disk is not in this repository. To check that the VM matches `signature.txt`:

```bash
cd ~/VirtualBox\ VMs/<vm_name>/
shasum <vm_name>.vdi        # macOS
sha1sum <vm_name>.vdi       # Linux
```

The output must be identical to the content of `signature.txt`. Starting the VM changes
the disk and its signature, so evaluations are run on a snapshot or a copy of the disk.

### Starting and connecting

1. Start the VM in VirtualBox and unlock the encrypted disk with its passphrase.
2. Log in as `ybarut`.
3. In VirtualBox, set up port forwarding for SSH (host port, for example 4242 → guest 4242), then connect from the host:

   ```bash
   ssh ybarut@localhost -p 4242
   ```

### Useful checks during the defense

```bash
lsb_release -a                      # OS version (Debian)
head -n 2 /etc/os-release
sudo aa-status                      # AppArmor status
sudo ufw status verbose             # firewall, only 4242 open
sudo systemctl status ssh           # SSH service
ss -tunlp | grep 4242               # SSH listening on 4242
hostnamectl                         # hostname (ybarut42)
sudo hostnamectl set-hostname <new> # change hostname (also edit /etc/hosts)
lsblk                               # partitions, LVM and encryption
groups ybarut                       # user42 and sudo
sudo adduser <new_user>             # create a user
sudo groupadd <group>               # create a group
sudo usermod -aG <group> <user>     # add user to group
sudo chage -l <user>                # password aging settings
sudo cat /var/log/sudo/sudo.log     # sudo logs
sudo crontab -u root -e             # monitoring.sh schedule
```

### monitoring.sh

`monitoring.sh` is a bash script that `cron` runs at startup and every 10 minutes. It uses
`wall` to broadcast the following information to all terminals:

- The OS architecture and kernel version (`uname -a`).
- The number of physical and virtual processors (`/proc/cpuinfo`).
- RAM usage and its percentage (`free`).
- Disk usage and its percentage (`df`).
- CPU load as a percentage (`top` / `vmstat`).
- The date and time of the last boot (`who -b`).
- Whether LVM is active (`lsblk`).
- The number of established TCP connections (`ss`).
- The number of logged-in users (`users` / `who`).
- The IPv4 and MAC address (`hostname -I`, `ip link`).
- The number of commands run with sudo (`journalctl _COMM=sudo`).

To stop it without changing the script, comment out its line in root's crontab, or stop
the cron service (`sudo systemctl stop cron`).

## Resources

- [Debian Administrator's Handbook](https://debian-handbook.info/)
- [Debian Wiki: LVM](https://wiki.debian.org/LVM)
- [Debian Wiki: Cryptsetup / LUKS](https://wiki.debian.org/CryptsetupDebug)
- [Debian Wiki: AppArmor](https://wiki.debian.org/AppArmor)
- [Ubuntu Wiki: UFW](https://help.ubuntu.com/community/UFW)
- [Arch Wiki: Security / Password policy (pam_pwquality)](https://wiki.archlinux.org/title/Security#Passwords)
- `man sudoers`, `man sshd_config`, `man login.defs`, `man pam_pwquality`, `man chage`, `man crontab`, `man wall`
- [Red Hat: What is SELinux?](https://www.redhat.com/en/topics/linux/what-is-selinux)
- [firewalld documentation](https://firewalld.org/documentation/)
- [VirtualBox manual](https://www.virtualbox.org/manual/)
- [UTM documentation](https://docs.getutm.app/)

### AI usage

AI (Claude) was used only to help write and structure this `README.md`: the comparison
tables (Debian vs Rocky, AppArmor vs SELinux, UFW vs firewalld, VirtualBox vs UTM) and the
command reference. I installed and configured the virtual machine myself (OS installation,
partitioning, SSH, UFW, password policy, sudo and users), using the resources above and
help from peers.
