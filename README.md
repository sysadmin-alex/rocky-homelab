<img width="587" height="132" alt="add_swap_task3" src="https://github.com/user-attachments/assets/dc635eff-53da-4922-af52-4141769c6f57" /># rocky-homelab

Unattended **Rocky Linux 10.2** install. A Kickstart file is baked into a bootable ISO with `mkksiso`. After the install, a first-boot script hardens the system and logs every step. A separate script handles encrypted, deduplicated backups with restic.

Rocky Linux is a community RHEL-compatible distribution.

## What it does

1. Builds a custom ISO that installs Rocky Linux with no prompts (`ks.cfg`).
2. During install, `%post` downloads `setup.sh` and registers a one-time systemd service (`firstboot.service`). It also sets up the SSH public key for the `sysadmin` user.
3. On first boot, `setup.sh` applies updates, hardens SSH, checks SELinux and the firewall, and validates the result.
4. `backup.sh` takes restic snapshots of the chosen paths and logs the run.

```mermaid
flowchart LR
    A["Boot ISO + ks.cfg (mkksiso)"] --> B["Unattended install"]
    B --> C["%post: fetch setup.sh, create firstboot.service"]
    C --> D["Reboot"]
    D --> E["firstboot.service runs setup.sh once"]
    E --> F["Log + /var/lib/firstboot.done"]
```

## Repository layout

| File        | Purpose                                                                                 |
|-------------|-----------------------------------------------------------------------------------------|
| `ks.cfg`    | Kickstart file: disks, user, network, packages, base security settings                  |
| `setup.sh`  | First-boot hardening script, run once after the install                                 |
| `backup.sh` | Selects what to back up, logs the run, then hands the data over to restic               |

## Quick start

Requirements: `mkksiso` (from lorax), `xorriso`, and the Rocky 10.2 boot ISO.

```bash
# 1. Bake the Kickstart file into the ISO
sudo mkksiso --ks ks.cfg Rocky-10.2-x86_64-boot.iso ./auto.iso

# 2. Extract the GRUB configs so they can be adjusted
xorriso -osirrox on -indev auto.iso \
  -extract /EFI/BOOT/grub.cfg efi-grub.cfg \
  -extract /boot/grub2/grub.cfg bios-grub.cfg

# 3. Shorten the menu timeout to 5 s so the install starts by itself
sed -i 's/^set timeout=.*/set timeout=5/; s/^set default=.*/set default="0"/' efi-grub.cfg bios-grub.cfg

# 4. Repack the ISO with the edited GRUB configs
xorriso \
  -indev auto.iso \
  -outdev final_kickstart.iso \
  -boot_image any replay \
  -map ./efi-grub.cfg /EFI/BOOT/grub.cfg \
  -map ./bios-grub.cfg /boot/grub2/grub.cfg
```

Boot a VM from `final_kickstart.iso`. The install runs with no input and reboots into the finished system.

> **Note:** Double-check the SSH key and SSH settings in `ks.cfg` before deploying, so you do not lock yourself out.

## Screenshots

Tested in a VM with a 23 GB SATA disk, 2.6 GB RAM, 4 CPU cores and NAT networking.

### Install

| Hands-free setup | Post-install script execution |
|:---:|:---:|
| <img src="https://github.com/user-attachments/assets/b333b75a-de3c-4d21-a6fd-9b25248dc13f" alt="Hands-free Kickstart install" width="100%"> | <img src="https://github.com/user-attachments/assets/0ae933c5-2e4b-4373-93cd-016a5ff569b3" alt="setup.sh fetched and executed from %post" width="100%"> |

The script is fetched with `curl` in the `%post` block and runs on first boot.

### Hardening logs

Sample output from `setup.sh` applying the hardening steps:

| Part 1 | Part 2 |
|:---:|:---:|
| <img src="https://github.com/user-attachments/assets/5d6c80c9-2caf-4b4c-8719-7034bddbda84" alt="Hardening logs part 1" width="100%"> | <img src="https://github.com/user-attachments/assets/42b269e2-8104-4715-ae33-7693af92c855" alt="Hardening logs part 2" width="100%"> |

## What gets configured

### ks.cfg

| Area     | Setting                                                                                 |
|----------|-----------------------------------------------------------------------------------------|
| Mode     | Text, non-interactive, `en_US.UTF-8`, US keyboard                                       |
| Time     | `Europe/Athens`, Greek NTP pool (`0.gr.pool.ntp.org`, `1.gr.pool.ntp.org`)              |
| Access   | Root locked; `sysadmin` user in `wheel` with an SSH public key                          |
| Source   | Rocky 10.2 BaseOS and AppStream from `dl.rockylinux.org`                                |
| Disk     | GPT, `autopart` without LVM, XFS, no separate `/home`                                   |
| Network  | DHCP, hostname `rocky99`, DNS `1.1.1.1`                                                 |
| Security | SELinux enforcing; firewall enabled with SSH only                                       |
| Services | `sshd`, `chronyd`, `auditd`, `NetworkManager`, `rsyslog`                                |
| Packages | `@^server-product-environment`, `audit`, `rsyslog`, `bash-completion`, `open-vm-tools`  |
| `%post`  | Downloads `setup.sh` to `/usr/local/sbin/`, creates and enables `firstboot.service`     |

`firstboot.service` runs `setup.sh` once. It starts after the network and `firewalld`, writes output to `/var/log/firstboot_script.log`, and creates `/var/lib/firstboot.done` on success so it does not run again. If the script fails, it retries on the next boot.

### setup.sh

| Step       | What it does                                                                                                                                   |
|------------|------------------------------------------------------------------------------------------------------------------------------------------------|
| Updates    | `dnf upgrade`, installs `dnf-automatic` set to security updates, enables its timer                                                             |
| Time       | Enables `chronyd`, forces a sync, shows tracking status                                                                                        |
| SSH        | Drop-in `00-hardening.conf`: no root login, `MaxAuthTries 3`, `wheel` only. Password login is turned off only if `sysadmin` has an authorized key |
| SELinux    | Confirms Enforcing, fixes Permissive, fails if Disabled                                                                                        |
| Firewall   | Allows SSH, removes `cockpit`                                                                                                                  |
| Logging    | Enables `auditd`, sets persistent `journald` storage                                                                                           |
| Validation | Checks that services are active, prints SELinux status, notes whether a reboot is needed                                                       |

The script uses `set -euo pipefail`, so a failed step stops it instead of continuing silently.

## Verify after install

```bash
systemctl status firstboot
cat /var/log/firstboot_script.log
ls /var/lib/firstboot.done
sshd -T | grep -E 'permitrootlogin|passwordauthentication|allowgroups'
getenforce
systemctl list-timers | grep dnf
```

Reboot once and check that the log shows no second run.

## Backups with restic

`backup.sh` decides which paths go into the backup, logs the run, and hands the data to [restic](https://restic.net/).

### Setup

```bash
# Install restic
sudo dnf install restic -y

# Initialize the repository
restic init -r /opt/backups/my-repo

# Install the script
sudo install -m 750 backup.sh /usr/local/sbin/backup.sh
```

<img src="https://github.com/user-attachments/assets/ba1dd895-2d76-46e0-9ceb-250a6aafd159" alt="backup.sh script" width="80%">

### Run and verify

Run the script manually and confirm that snapshots are created:

```bash
sudo /usr/local/sbin/backup.sh
restic -r /opt/backups/my-repo snapshots
```

<img src="https://github.com/user-attachments/assets/d2cfde4f-fe78-48b4-87eb-e692e84db297" alt="Manual backup execution showing snapshots" width="80%">

### Restore

Restore into a scratch directory first and inspect the result:

```bash
restic -r /opt/backups/my-repo restore latest --target /tmp/restore-test
```

Restoring with `--target /` overwrites live files, so only do that when you really mean to replace the system state..

> **Limitation:** the repository above is on the same disk as the system. That protects against deleted or corrupted files, but not against disk failure. For a real backup, add a second copy elsewhere (another machine over SFTP, or object storage) and run `restic check` regularly.

## RHCSA practice notes

Some tasks I worked through in an RHCSA practice simulator. Just the commands that worked, plus the small mistakes I don't want to repeat.

### 1. ACLs on a copy of fstab

**Task:** copy `/etc/fstab` to `/var/tmp/fstab`. It must be `root:root`, not executable by anyone, readable and writable by `frank`, completely off limits for `grace`, and readable by everybody else, including users created later.

```bash
cp /etc/fstab /var/tmp/fstab
cd /var/tmp
chown root:root fstab
chmod ugo-x fstab
setfacl -m u:frank:rw- fstab
setfacl -m u:grace:--- fstab
chmod o+r fstab
```

I check it with `getfacl fstab`. The named entries win over `other`, so `other::r--` only applies to everyone else. One thing to watch: running `chmod g...` after `setfacl` changes the mask, not the group, so stick to the `o` bits.

### 2. systemd service and timer

**Task:** `pulse.service` (oneshot, runs `/usr/bin/logger tmr`) and `pulse.timer` that fires it every 15 minutes. Units go in `/etc/systemd/system`, timer enabled now and at boot.
<img width="714" height="518" alt="systemd_timer_collage" src="https://github.com/user-attachments/assets/0323ba35-9ed3-4bdd-8c59-67460b94fc61" />
Copying an existing service and timer from `/etc/systemd/system` and editing them is faster than remembering the syntax.

```ini
# pulse.service
[Unit]
Description=Pulse logger service

[Service]
Type=oneshot
ExecStart=/usr/bin/logger tmr
```

```ini
# pulse.timer
[Unit]
Description=Run pulse.service every 15 minutes

[Timer]
OnBootSec=15min
OnUnitActiveSec=15min
Unit=pulse.service

[Install]
WantedBy=timers.target
```

```bash
systemctl daemon-reload
systemctl enable --now pulse.timer
```

Gotcha: `OnUnitActiveSec` alone has nothing to count from if the service never ran, so I add `OnBootSec` for the first run. `OnCalendar=*:0/15` also works.

### 3. Add 512 MiB of swap

**Task:** use the spare disk, make the swap active now and on every boot, and leave the existing swap alone.
<img width="587" height="132" alt="add_swap_task3" src="https://github.com/user-attachments/assets/cae5e71d-8139-448a-a2dc-a40fe8cb7e1f" />

```bash
lsblk -f                         # find the empty disk (/dev/sda for me)
parted /dev/sda
(parted) mktable gpt
(parted) mkpart swap1 linux-swap 1MiB 513MiB
(parted) quit
mkswap /dev/sda1                 # prints the UUID
echo "UUID=<uuid> none swap defaults,nofail 0 0" >> /etc/fstab
systemctl daemon-reload
swapon -a
swapon --show                    # new 512M partition should be listed
```

What I got wrong at first:

- I ran `swapon -a` before adding the fstab line, so nothing got activated. The fstab entry comes first.
- On GPT, the first argument of `mkpart` is just a name, not the device.
- `1M`-`513M` is 512 MB, not 512 MiB. Use `MiB`.

### 4. Reset a lost root password

**Task:** root password is unknown, reset it from the VM console (SSH won't work for this).
<img width="606" height="210" alt="recover_root_password" src="https://github.com/user-attachments/assets/365ccc87-8e03-4480-bc99-262f89bfe5fa" />

Method A, the one I used:

1. Reboot, press `e` in GRUB.
2. Add ` rw init=/bin/sh` to the end of the `linux` line, then `Ctrl-X`.
3. In the shell:

```bash
mount -o remount,rw /       # only if root is still read-only
passwd root
touch /.autorelabel
exec /sbin/init
```

Method B, the classic one: add ` rd.break` instead, then `mount -o remount,rw /sysroot`, `chroot /sysroot`, `passwd root`, `touch /.autorelabel`, and `exit` twice.

Don't forget `touch /.autorelabel`. Without it SELinux can block the login afterwards. The first boot is slow because of the relabel, that's normal.
