# rocky-homelab

A three-server **Rocky Linux 10** lab built with **Ansible**: a WordPress web server, a remote MariaDB database and a central log server, all hardened by the same role.

<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/6984c66e-dae3-478a-b24f-6e6e3c282b2d" />

## Architecture

```mermaid
flowchart LR
    U["Browser"] -->|"HTTP 80"| W["web .251<br/>Apache + PHP-FPM + WordPress"]
    W -->|"TCP 3306"| D["db .253<br/>MariaDB"]
    W -->|"syslog TCP 514"| L["log .252<br/>rsyslog"]
    D -->|"syslog TCP 514"| L
```

| Host  | IP               | Roles                              |
|-------|------------------|------------------------------------|
| `web` | `192.168.77.251` | `hardening`, `log_client`, `web`   |
| `log` | `192.168.77.252` | `hardening`, `log_server`          |
| `db`  | `192.168.77.253` | `hardening`, `log_client`, `database` |

## Roles

| Role         | What it does |
|--------------|--------------|
| `hardening`  | firewalld, SELinux enforcing, automatic security updates, fail2ban for SSH, persistent journal, network sysctl settings, no root SSH login |
| `log_server` | rsyslog TCP listener on 514, one file per host and program under `/var/log/remote/` |
| `log_client` | Forwards all logs to the log server, with a disk-backed queue for when it is unreachable |
| `database`   | MariaDB with a `wordpress` database and user limited to the web host, anonymous users and `test` database removed, port 3306 open to `web` only |
| `web`        | Apache, PHP-FPM and WordPress, connected to the remote database, with the needed SELinux boolean and HTTP firewall rule |

## Quick start

You need three Rocky Linux 10 VMs with the IPs above (or edit `inventory/hosts.yml`), a `sysadmin` user with sudo and your SSH key on each, and Ansible on the control machine.

The `hardening` role currently expects the repository at `/root/rocky-homelab`, so run these as root:

```bash
git clone https://github.com/sysadmin-alex/rocky-homelab.git /root/rocky-homelab
cd /root/rocky-homelab/ansible-rocky-homelab

ansible-galaxy collection install -r requirements.yml
ansible -i inventory/hosts.yml all -m ping
ansible-playbook -i inventory/hosts.yml main.yml -K
```

Then open `http://192.168.77.251` to finish the WordPress setup.

If you change the log server's IP, also update `roles/log_client/templates/00-forward-logs.conf`.

## Verify

```bash
# on web and db
logger "hello from $(hostname)"

# on log
sudo grep -r "hello from" /var/log/remote/

# on any host
getenforce
sudo fail2ban-client status sshd
sudo firewall-cmd --list-all
```

## Compliance scan

`scan.yml` runs an OpenSCAP **CIS Server Level 1** evaluation on every host and fetches the HTML reports into `reports/`.

```bash
ansible-playbook -i inventory/hosts.yml scan.yml -K -e stage=before
ansible-playbook -i inventory/hosts.yml main.yml -K
ansible-playbook -i inventory/hosts.yml scan.yml -K -e stage=after
```

## Repository layout

| Path                     | Purpose |
|--------------------------|---------|
| `ansible-rocky-homelab/` | Inventory, playbooks and roles |
| `configs/`               | Kickstart files for unattended installs |
| `scripts/`               | `setup.sh` (first-boot hardening) and `backup.sh` (restic) |

## Provisioning and backups

`configs/ks.cfg` installs Rocky Linux unattended and can be baked into an ISO with `mkksiso --ks configs/ks.cfg <boot.iso> auto.iso`. `configs/pxeboot.cfg` is a variant that installs from a local HTTP mirror.

`scripts/backup.sh` saves system metadata, takes a restic backup, applies retention (7 daily, 4 weekly, 6 monthly) and checks the repository. It expects `/etc/restic/env`, `include.txt`, `exclude.txt` and the directory `/var/backups/meta`.

## Lab-only shortcuts

This is a learning lab, not a production setup:

- The database password and WordPress keys are hardcoded. Ansible Vault is the next step.
- WordPress is served over plain HTTP.
- The Kickstart files use plaintext example passwords.

<img width="1048" height="457" alt="image" src="https://github.com/user-attachments/assets/80c38e68-fb7e-41c5-86fd-cb7aeb487c96" />
