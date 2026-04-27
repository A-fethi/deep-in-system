# deep-in-system — Linux Server Administration Project

## Overview

This project involves setting up a secure, production-like Ubuntu Server environment inside a virtual machine. It covers disk partitioning, networking, security hardening, user management, service configuration (FTP, MySQL, WordPress), and automated backups using cron jobs.

---

## Table of Contents

1. [Virtual Machine Setup](#1-virtual-machine-setup)
2. [Network Configuration](#2-network-configuration)
3. [Security Hardening](#3-security-hardening)
4. [User Management](#4-user-management)
5. [FTP Server (vsftpd)](#5-ftp-server-vsftpd)
6. [MySQL Database](#6-mysql-database)
7. [WordPress](#7-wordpress)
8. [Automated Backups](#8-automated-backups)
9. [Concepts Learned](#9-concepts-learned)

---

## 1. Virtual Machine Setup

### What is a Virtual Machine?
A virtual machine (VM) is a software-based computer that runs inside your physical machine. It has its own OS, disk, memory, and network — completely isolated from the host. We use VirtualBox/VMware to create it.

### OS Installed
- **Ubuntu Server 24.04 LTS** (latest LTS = Long Term Support, meaning it receives security updates for 5 years — ideal for servers)
- Server version chosen over desktop because it has no graphical interface, uses fewer resources, and is designed for headless (terminal-only) operation

### Disk Partitioning

The 30GB disk was divided into 4 partitions during installation:

| Partition | Size | Purpose |
|-----------|------|---------|
| swap | 4GB | Acts as overflow RAM when physical memory is full. The kernel moves inactive memory pages here. |
| `/` (root) | 15GB | The main filesystem. Contains the OS, installed packages, and configuration files. |
| `/home` | 5GB | Stores user home directories (`/home/afethi`, `/home/luffy`, etc.). Separating it protects user data if the root partition fills up. |
| `/backup` | 6GB | Dedicated partition for backup files. Isolating backups prevents them from filling up the root filesystem and crashing the server. |

**Why separate partitions?**
If everything is on one partition and it fills up, the entire system crashes. Separating partitions limits the blast radius — a full `/backup` won't affect `/` or `/home`.

### Verify partitions
```bash
lsblk -o NAME,FSTYPE,SIZE,MOUNTPOINT /dev/sda
```

### Hostname
The hostname identifies the machine on a network. Set during installation to `afethi-host` following the format `{username}-host`.

```bash
hostname         # check current hostname
hostnamectl set-hostname afethi-host  # set hostname
```

---

## 2. Network Configuration

### Concepts

**IP Address** — a unique identifier for a device on a network. Like a postal address for your machine.

**Static IP** — an IP address that never changes. Essential for servers because clients (browsers, SSH clients) need to know where to find the server. If the IP changed every time, connections would break.

**DHCP (Dynamic Host Configuration Protocol)** — a protocol where a router automatically assigns IP addresses to devices. Fine for laptops, bad for servers.

**Netmask (Subnet Mask)** — defines the size of a network. `/24` means the first 24 bits are the network address, leaving 8 bits for hosts — allowing up to 254 devices on the network (`192.168.1.1` to `192.168.1.254`).

**Gateway** — the router's IP address. All traffic going outside the local network is sent to the gateway first.

**DNS (Domain Name System)** — translates human-readable domain names (like `google.com`) into IP addresses. Without DNS, you'd have to memorize IPs for every website.

**Bridged Network Mode** — the VM acts as a real machine on your local network, getting an IP directly from your router. Required for this project so that SSH, FTP, and HTTP are accessible from outside the VM.

### Configuration File
Ubuntu uses **Netplan** for network configuration. The config file is at:
```
/etc/netplan/00-installer-config.yaml
```

### Configuration Applied
```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: no
      dhcp6: no
      addresses:
        - 192.168.1.50/24
      routes:
        - to: default
          via: 192.168.1.1
      nameservers:
        addresses: [8.8.8.8, 1.1.1.1]
```

- `dhcp4: no` / `dhcp6: no` — disables automatic IP assignment
- `addresses` — sets our static IP and subnet mask
- `routes` — tells the system to send all traffic through the gateway `192.168.1.1`
- `nameservers` — Google DNS (`8.8.8.8`) and Cloudflare DNS (`1.1.1.1`) for domain resolution

### Apply configuration
```bash
sudo netplan apply
```

### Test connectivity
```bash
ping -c 5 google.com
ip a | grep dynamic   # should return nothing — confirms no DHCP
```

---

## 3. Security Hardening

### SSH Configuration

**SSH (Secure Shell)** — a protocol that allows secure remote access to a server over an encrypted connection. It replaces older insecure protocols like Telnet.

The SSH server configuration file is at:
```
/etc/ssh/sshd_config
```

#### Changes made:

**Change SSH port from 22 to 2222:**
```
Port 2222
```
Port 22 is the default and is constantly targeted by automated bots scanning for SSH servers. Moving to 2222 reduces noise from these attacks.

**Disable root login:**
```
PermitRootLogin no
```
Logging in as root directly is dangerous — root has unlimited privileges. Instead, we use a regular user with `sudo` for controlled privilege escalation.

**Apply changes:**
```bash
sudo systemctl restart ssh
ss -tlnp | grep 2222   # confirm SSH is listening on 2222
```

### Firewall (UFW)

**Firewall** — a security system that monitors and controls incoming and outgoing network traffic based on rules. It blocks all unauthorized access to the server.

**UFW (Uncomplicated Firewall)** — Ubuntu's user-friendly frontend for managing firewall rules using `iptables` under the hood.

#### Ports opened and why:

| Port | Protocol | Service | Reason |
|------|----------|---------|--------|
| 2222 | TCP | SSH | Remote server administration |
| 80 | TCP | HTTP | WordPress web server |
| 21 | TCP | FTP | FTP control connection for nami user |
| 40000-40010 | TCP | FTP Passive | FTP data transfer in passive mode |

#### Commands used:
```bash
sudo ufw allow 2222/tcp
sudo ufw allow 80/tcp
sudo ufw allow 21/tcp
sudo ufw allow 40000:40010/tcp
sudo ufw enable
sudo ufw status
```

**Why passive FTP ports?**
FTP has two modes:
- **Active mode** — the server initiates the data connection back to the client. This often fails through firewalls/NAT.
- **Passive mode** — the client initiates both connections. More firewall-friendly. We open ports 40000-40010 for passive data transfers.

---

## 4. User Management

### Concepts

**sudo** — stands for "superuser do". It allows a regular user to run specific commands with root privileges. It's safer than using root directly because every sudo command is logged, and you know exactly what ran with elevated privileges.

**sudo group** — users in this group can run any command with `sudo`. Adding a user to this group grants them full admin capabilities.

**SSH Key-based Authentication** — instead of a password, the server verifies your identity using a cryptographic key pair:
- **Private key** — stays on your machine, never shared
- **Public key** — placed on the server in `~/.ssh/authorized_keys`

When you connect, SSH proves you have the private key without ever sending it. More secure than passwords because keys can't be brute-forced.

### User: luffy

```bash
sudo adduser luffy                    # create user with home directory
sudo usermod -aG sudo luffy          # add to sudo group
```

**Generate SSH key pair (on host machine):**
```bash
ssh-keygen -t rsa -b 4096 -C "luffy@deep-in-system"
# saved as ~/.ssh/id_luffy and ~/.ssh/id_luffy.pub
```

**Set up authorized_keys on VM:**
```bash
sudo mkdir -p /home/luffy/.ssh
sudo touch /home/luffy/.ssh/authorized_keys
sudo chmod 700 /home/luffy/.ssh          # only owner can read/write/execute
sudo chmod 600 /home/luffy/.ssh/authorized_keys   # only owner can read/write
sudo chown -R luffy:luffy /home/luffy/.ssh
```

**Copy public key from host:**
```bash
ssh-copy-id -i ~/.ssh/id_luffy.pub -p 2222 luffy@192.168.1.50
```

**Test key-based login (no password prompt):**
```bash
ssh -i ~/.ssh/id_luffy -p 2222 luffy@192.168.1.50
```

### User: zoro

```bash
sudo adduser zoro    # create with password, no sudo group
```

- Password authentication only
- Not in sudo group — cannot run privileged commands
- Verify: `groups zoro` should show only `zoro`

### Verify users
```bash
groups luffy    # should show: luffy sudo
groups zoro     # should show: zoro
```

---

## 5. FTP Server (vsftpd)

### What is FTP?
**FTP (File Transfer Protocol)** — a standard protocol for transferring files between a client and server over a network. It uses port 21 for control commands and separate ports for data transfer.

**vsftpd (Very Secure FTP Daemon)** — a lightweight, secure FTP server for Linux. "Daemon" means it runs in the background as a service.

### Installation
```bash
sudo apt install vsftpd -y
sudo cp /etc/vsftpd.conf /etc/vsftpd.conf.bak   # backup original config
```

### Configuration
File: `/etc/vsftpd.conf`

Key settings applied:

```
anonymous_enable=NO       # disables anonymous FTP access (security risk)
local_enable=YES          # allows local system users to log in
write_enable=NO           # disables all write operations (read-only)
chroot_local_user=YES     # jails users to their local_root directory
local_root=/backup        # sets /backup as the FTP root for all users
allow_writable_chroot=YES # required when chroot directory is not owned by the user
pasv_enable=YES           # enables passive mode
pasv_min_port=40000       # passive mode port range start
pasv_max_port=40010       # passive mode port range end
pasv_address=192.168.1.50 # server's IP for passive mode connections
```

### User: nami

```bash
sudo adduser nami
sudo usermod -s /usr/sbin/nologin nami   # prevents SSH login, FTP only
echo "/usr/sbin/nologin" | sudo tee -a /etc/shells  # vsftpd requires shell to be in /etc/shells
```

**Why `/usr/sbin/nologin`?**
It's a special shell that immediately exits with a "not allowed" message. It prevents the user from getting an interactive shell via SSH while still allowing FTP access.

**Fix /backup permissions:**
```bash
sudo chown root:root /backup
sudo chmod 755 /backup
sudo chmod 700 /backup/lost+found   # hide lost+found from FTP users
```

### Restart and test
```bash
sudo systemctl restart vsftpd
ftp 192.168.1.50
# login as nami
# ls — should list files
# get filename — should work (download)
# put filename — should fail with 550 Permission denied
```

---

## 6. MySQL Database

### What is MySQL?
**MySQL** — an open-source relational database management system. WordPress stores all its content (posts, users, settings) in a MySQL database.

### Installation
```bash
sudo apt install mysql-server -y
```

### Security hardening
```bash
sudo mysql_secure_installation
```

This script:
- Removes anonymous users (anyone could connect without credentials)
- Disables remote root login (root can only connect from localhost)
- Removes the test database (default insecure database)
- Reloads privilege tables

### Why no remote root access?
Root has full control over all databases. Allowing remote root connections would mean anyone who discovers the password (or brute-forces it) gets complete database control. By restricting root to `localhost`, only processes running on the server itself can connect as root.

### Create WordPress database and user
```bash
sudo mysql
```

```sql
CREATE DATABASE wordpress_db;
CREATE USER 'wp_user'@'localhost' IDENTIFIED BY 'YourStrongPassword';
GRANT ALL PRIVILEGES ON wordpress_db.* TO 'wp_user'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

**Why a dedicated user?**
The principle of least privilege — `wp_user` only has access to `wordpress_db`. If WordPress is compromised, the attacker can only access that one database, not all databases on the server.

**Why `@'localhost'`?**
Restricts the user to connect only from the server itself, not from external machines. MySQL listens only locally anyway, but this adds an extra layer.

---

## 7. WordPress

### What is WordPress?
WordPress is an open-source content management system (CMS) written in PHP. It requires a web server (Apache), PHP, and a MySQL database to run.

### Install Apache and PHP
```bash
sudo apt install apache2 php php-mysql php-curl php-gd php-mbstring php-xml php-xmlrpc php-soap php-intl php-zip -y
```

- **Apache** — web server that handles HTTP requests and serves WordPress files
- **PHP** — server-side scripting language WordPress is built on
- **php-mysql** — PHP extension to communicate with MySQL
- **php-gd** — image processing (thumbnails, image editing)
- **php-mbstring** — multibyte string handling for international characters
- **php-curl** — makes HTTP requests (used by plugins)
- **php-xml** — XML parsing (used by feeds and plugins)

### Install WordPress
```bash
cd /tmp
sudo wget https://wordpress.org/latest.tar.gz    # download latest WordPress
sudo tar -xzf latest.tar.gz                      # extract archive
sudo mv wordpress/* /var/www/html/               # move to Apache web root
sudo rm /var/www/html/index.html                 # remove Apache default page
sudo chown -R www-data:www-data /var/www/html/   # Apache user owns the files
sudo chmod -R 755 /var/www/html/                 # read/execute for all, write for owner
```

**Why `/var/www/html`?**
This is Apache's default document root — the directory it serves files from. Any file placed here is accessible via HTTP.

**Why `www-data` ownership?**
Apache runs as the `www-data` user. WordPress needs to read, write (uploads, updates), and execute PHP files — so `www-data` must own them.

### Configure WordPress
```bash
cd /var/www/html
sudo cp wp-config-sample.php wp-config.php
sudo nano wp-config.php
```

Set database credentials:
```php
define( 'DB_NAME', 'wordpress_db' );
define( 'DB_USER', 'wp_user' );
define( 'DB_PASSWORD', 'YourStrongPassword' );
define( 'DB_HOST', 'localhost' );
```

### Block wp-config.php from public access
`wp-config.php` contains database credentials. If publicly accessible, anyone could steal them.

Add to `/etc/apache2/sites-available/000-default.conf` inside `<VirtualHost *:80>`:
```apache
<Files wp-config.php>
    Order allow,deny
    Deny from all
</Files>
```

```bash
sudo a2enmod rewrite
sudo systemctl restart apache2
```

Test — `http://192.168.1.50/wp-config.php` should return **403 Forbidden**.

---

## 8. Automated Backups

### What is a cron job?
**Cron** — a Linux time-based job scheduler. It runs commands or scripts automatically at specified times. The schedule is defined in a **crontab** (cron table) file.

**Cron syntax:**
```
* * * * * command
│ │ │ │ │
│ │ │ │ └── Day of week (0-7, 0=Sunday)
│ │ │ └──── Month (1-12)
│ │ └────── Day of month (1-31)
│ └──────── Hour (0-23)
└────────── Minute (0-59)
```

### Why backups?
Backups protect against:
- Human errors (accidental deletion)
- Hardware failure
- Virus/ransomware attacks
- Power failures
- Natural disasters

Without backups, any of these events means permanent data loss.

### Backup script
File: `/usr/local/bin/wp-backup.sh`

```bash
#!/bin/bash
DATE=$(date +%Y-%m-%d)
mysqldump -u wp_user -pYourStrongPassword wordpress_db > /backup/wordpress-$DATE.sql
echo "wordpress backup created!, date: $DATE" >> /var/log/backup.log
```

- `#!/bin/bash` — shebang line, tells the OS to run this with bash
- `date +%Y-%m-%d` — generates today's date in `YYYY-MM-DD` format
- `mysqldump` — MySQL utility that exports a database to a SQL file
- `-u wp_user -pPassword` — authenticate as wp_user (no space between -p and password)
- `> /backup/wordpress-$DATE.sql` — redirect output to a dated file in /backup
- `>>` — appends to the log file (doesn't overwrite)

```bash
sudo chmod +x /usr/local/bin/wp-backup.sh   # make script executable
```

### Cron job
```bash
sudo crontab -e
```

```
0 0 * * * /usr/local/bin/wp-backup.sh
```

Runs at minute 0, hour 0 (midnight) every day.

```bash
sudo crontab -l   # verify cron job is set
```

### Verify backup works
```bash
ls /backup                      # see backup SQL files
cat /var/log/backup.log         # check success log messages
```

Backup files are accessible via FTP as `nami` user — downloadable but not modifiable.

---

## 9. Concepts Learned

### Linux Fundamentals
- **sudo vs root** — sudo provides controlled, logged privilege escalation. Root is unrestricted and dangerous to use directly.
- **File permissions** — `chmod 755` means owner can read/write/execute, group and others can read/execute. `chmod 600` means only owner can read/write.
- **chown** — changes file/directory ownership. Format: `chown user:group file`
- **systemctl** — manages systemd services. Key commands: `start`, `stop`, `restart`, `status`, `enable`

### Networking
- **Static vs DHCP** — servers need static IPs for consistent accessibility
- **Netplan** — Ubuntu's network configuration tool using YAML files
- **Firewall (UFW)** — blocks all unauthorized ports, only opens what's needed
- **SSH** — encrypted remote access protocol, more secure than passwords with key-based auth
- **FTP passive mode** — client-initiated data connections, works through firewalls

### Security Principles
- **Principle of least privilege** — users and services only get the minimum permissions they need
- **Defense in depth** — multiple layers of security (firewall + SSH hardening + disabled root)
- **No anonymous access** — all services require authentication
- **Chroot jail** — restricts FTP users to a specific directory, preventing access to the rest of the filesystem

### Services
- **Apache** — web server handling HTTP requests
- **PHP** — server-side language powering WordPress
- **MySQL** — relational database storing WordPress data
- **vsftpd** — secure FTP server for file transfers
- **cron** — task scheduler for automated jobs

---

## Open Ports Summary

| Port | Service | Justification |
|------|---------|--------------|
| 2222/tcp | SSH | Remote server administration |
| 80/tcp | HTTP | WordPress website access |
| 21/tcp | FTP | File transfer for nami user |
| 40000-40010/tcp | FTP Passive | FTP data transfer connections |

---

## Key File Locations

| File | Purpose |
|------|---------|
| `/etc/netplan/00-installer-config.yaml` | Static IP configuration |
| `/etc/ssh/sshd_config` | SSH server configuration |
| `/etc/vsftpd.conf` | FTP server configuration |
| `/var/www/html/wp-config.php` | WordPress database credentials |
| `/usr/local/bin/wp-backup.sh` | Backup script |
| `/var/log/backup.log` | Backup success log |
| `/backup/` | Backup files storage partition |
| `/home/luffy/.ssh/authorized_keys` | luffy's SSH public key |
