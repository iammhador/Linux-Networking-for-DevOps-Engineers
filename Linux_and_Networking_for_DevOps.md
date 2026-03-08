# 🚀 Linux & Networking for DevOps Engineers
### A Complete Learning Guide — Inspired by KodeKloud & A Cloud Guru

> **Who is this for?** Anyone starting their DevOps journey who wants a solid foundation in Linux and Networking — the two pillars every DevOps Engineer must master.

---

## 📚 Table of Contents

### 🐧 PART 1: LINUX
1. [Introduction to Linux](#1-introduction-to-linux)
2. [Linux File System](#2-linux-file-system)
3. [Working with Files & Directories](#3-working-with-files--directories)
4. [File Permissions & Ownership](#4-file-permissions--ownership)
5. [Users & Groups Management](#5-users--groups-management)
6. [Package Management](#6-package-management)
7. [Process Management](#7-process-management)
8. [Shell Scripting (Bash)](#8-shell-scripting-bash)
9. [Text Processing Tools](#9-text-processing-tools)
10. [Storage & Disk Management](#10-storage--disk-management)
11. [Environment Variables & Shell Config](#11-environment-variables--shell-config)
12. [Systemd & Services](#12-systemd--services)
13. [Cron Jobs & Scheduling](#13-cron-jobs--scheduling)
14. [Logs & Monitoring](#14-logs--monitoring)
15. [SSH & Remote Access](#15-ssh--remote-access)

### 🌐 PART 2: NETWORKING
16. [Networking Fundamentals](#16-networking-fundamentals)
17. [OSI & TCP/IP Models](#17-osi--tcpip-models)
18. [IP Addressing & Subnetting](#18-ip-addressing--subnetting)
19. [DNS — Domain Name System](#19-dns--domain-name-system)
20. [HTTP & HTTPS](#20-http--https)
21. [Network Tools & Commands](#21-network-tools--commands)
22. [Firewalls & Security Groups](#22-firewalls--security-groups)
23. [Load Balancing & Proxies](#23-load-balancing--proxies)
24. [VPN & Tunneling](#24-vpn--tunneling)
25. [Linux Networking Configuration](#25-linux-networking-configuration)

### ⚙️ PART 3: DEVOPS CONNECTION
26. [Linux + Networking in DevOps Workflows](#26-linux--networking-in-devops-workflows)

---

# 🐧 PART 1: LINUX

---

## 1. Introduction to Linux

### What is Linux?
Linux is a **free, open-source operating system kernel** created by Linus Torvalds in 1991. It is the backbone of DevOps — almost every server, container, and cloud environment runs on Linux.

### Why Linux for DevOps?
| Reason | Explanation |
|--------|-------------|
| **Servers run Linux** | 96%+ of web servers use Linux |
| **Docker & Kubernetes** | Both built on Linux kernel features |
| **Automation** | Shell scripting, cron jobs, systemd |
| **Free & Open Source** | No license cost, full control |
| **Stability** | Runs for years without rebooting |
| **Cloud Native** | AWS, GCP, Azure default to Linux VMs |

### Popular Linux Distributions
```
┌─────────────────────────────────────────────────────────┐
│  DISTRO          │ USE CASE                             │
├─────────────────────────────────────────────────────────┤
│  Ubuntu          │ Beginner-friendly, cloud VMs         │
│  CentOS/RHEL     │ Enterprise servers                   │
│  Debian          │ Stable, minimal                      │
│  Alpine Linux    │ Docker containers (tiny ~5MB)        │
│  Amazon Linux    │ AWS EC2 default                      │
│  Kali Linux      │ Security & penetration testing       │
└─────────────────────────────────────────────────────────┘
```

### Linux Architecture
```
┌────────────────────────────────────┐
│         USER APPLICATIONS          │  ← bash, nginx, python
├────────────────────────────────────┤
│         SHELL / CLI                │  ← bash, zsh, sh
├────────────────────────────────────┤
│         LINUX KERNEL               │  ← process, memory, drivers
├────────────────────────────────────┤
│         HARDWARE                   │  ← CPU, RAM, Disk, NIC
└────────────────────────────────────┘
```

### Terminal Basics
```bash
# Open a terminal and try these first commands:
whoami          # Shows your current username
hostname        # Shows machine name
pwd             # Print Working Directory (where you are)
date            # Show current date/time
uptime          # How long system has been running
uname -a        # Kernel and system info
```

---

## 2. Linux File System

### The Filesystem Hierarchy Standard (FHS)
Everything in Linux is a file. There is **one root `/`** and everything branches from it.

```
/
├── bin/        → Essential user binaries (ls, cp, mv)
├── sbin/       → System binaries (fdisk, ifconfig)
├── etc/        → Configuration files
├── home/       → User home directories (/home/john)
├── root/       → Root user's home directory
├── var/        → Variable data (logs, databases, mail)
├── tmp/        → Temporary files (cleared on reboot)
├── usr/        → User programs and libraries
│   ├── bin/    → Non-essential binaries
│   ├── lib/    → Libraries
│   └── local/  → Locally compiled software
├── opt/        → Optional/third-party software
├── proc/       → Virtual filesystem for processes
├── sys/        → Virtual filesystem for hardware
├── dev/        → Device files (disks, terminals)
├── boot/       → Boot loader files (kernel, grub)
├── lib/        → Shared libraries
├── mnt/        → Mount points for temporary mounts
└── media/      → Mount points for removable media
```

### Key Directories Every DevOps Engineer Must Know
```bash
/etc/           # ALL configuration files live here
/etc/passwd     # User account information
/etc/shadow     # Encrypted passwords
/etc/hosts      # Static hostname to IP mapping
/etc/fstab      # Filesystem mount table
/etc/crontab    # System cron jobs

/var/log/       # All system logs
/var/log/syslog     # General system log (Ubuntu)
/var/log/messages   # General system log (RHEL/CentOS)
/var/log/auth.log   # Authentication logs
/var/log/nginx/     # Nginx web server logs

/proc/          # Runtime kernel info
/proc/cpuinfo   # CPU information
/proc/meminfo   # Memory information
/proc/net/      # Network statistics

/dev/           # Device files
/dev/sda        # First hard disk
/dev/sda1       # First partition of first disk
/dev/null       # Discard output (black hole)
/dev/zero       # Provides zero bytes
/dev/random     # Random data generator
```

---

## 3. Working with Files & Directories

### Navigation Commands
```bash
pwd                 # Print current directory
ls                  # List files
ls -l               # Long listing (permissions, size, owner)
ls -la              # Including hidden files (starting with .)
ls -lh              # Human-readable file sizes
ls -lt              # Sort by modification time
cd /var/log         # Change to absolute path
cd ..               # Go up one directory
cd ~                # Go to home directory
cd -                # Go to previous directory
```

### Creating & Removing
```bash
touch file.txt          # Create empty file OR update timestamp
mkdir mydir             # Create a directory
mkdir -p a/b/c          # Create nested directories
rm file.txt             # Remove a file
rm -rf mydir/           # Remove directory recursively (DANGEROUS!)
rmdir mydir             # Remove empty directory only
```

### Copying, Moving & Renaming
```bash
cp file.txt backup.txt          # Copy file
cp -r dir1/ dir2/               # Copy directory recursively
mv file.txt /tmp/file.txt       # Move file
mv oldname.txt newname.txt      # Rename a file
```

### Viewing File Contents
```bash
cat file.txt            # Print entire file
less file.txt           # Scroll through file (q to quit)
more file.txt           # Page through file
head file.txt           # First 10 lines
head -n 20 file.txt     # First 20 lines
tail file.txt           # Last 10 lines
tail -n 20 file.txt     # Last 20 lines
tail -f /var/log/syslog # LIVE follow log file (DevOps essential!)
```

### Finding Files
```bash
find / -name "file.txt"             # Find by name from root
find /home -name "*.log"            # Find all .log files
find /var -type f -size +100M       # Files larger than 100MB
find /etc -name "*.conf" -mtime -7  # Modified in last 7 days
locate file.txt                     # Fast find (uses database)
which python3                       # Find binary in PATH
whereis nginx                       # Find binary + manpage location
```

### Links: Hard & Soft (Symbolic)
```bash
ln file.txt hardlink.txt            # Hard link (same inode)
ln -s file.txt softlink.txt         # Soft/Symbolic link (like shortcut)
ls -li                              # Show inode numbers
readlink softlink.txt               # Show where symlink points
```

> **DevOps Use:** Nginx, Apache configs often use symlinks to enable/disable sites (`sites-available` → `sites-enabled`).

### Archiving & Compression
```bash
# TAR (most common in Linux)
tar -cvf archive.tar files/         # Create tar archive
tar -xvf archive.tar                # Extract tar archive
tar -czvf archive.tar.gz files/     # Create compressed tar (gzip)
tar -xzvf archive.tar.gz            # Extract compressed tar
tar -cjvf archive.tar.bz2 files/    # Create bz2 compressed tar
tar -tzvf archive.tar.gz            # List contents without extracting

# ZIP
zip -r archive.zip folder/          # Create zip
unzip archive.zip                   # Extract zip
unzip -l archive.zip                # List contents

# GZIP/GUNZIP
gzip file.txt                       # Compress → file.txt.gz
gunzip file.txt.gz                  # Decompress

# Flags reminder: c=create, x=extract, v=verbose, f=file, z=gzip
```

---

## 4. File Permissions & Ownership

### Understanding Permissions
```bash
ls -l file.txt
# Output: -rwxr-xr-- 1 john developers 1024 Mar 8 10:00 file.txt
#          ↑↑↑↑↑↑↑↑↑   ↑  ↑     ↑         ↑
#          │└─ perms   │  │     group    size
#          │           │  owner
#          └─ type     link count
```

### Permission Types
```
┌────────────────────────────────────────────┐
│ Character │ Meaning                        │
├────────────────────────────────────────────┤
│  -        │ Regular file                   │
│  d        │ Directory                      │
│  l        │ Symbolic link                  │
│  c        │ Character device               │
│  b        │ Block device                   │
└────────────────────────────────────────────┘

Permissions broken down:
- rwx r-x r--
  │   │   └── Others: read only
  │   └─────── Group: read + execute
  └─────────── Owner: read + write + execute
```

### Numeric (Octal) Mode
```
r = 4
w = 2
x = 1

Examples:
777 = rwxrwxrwx (everyone full access) — AVOID IN PRODUCTION!
755 = rwxr-xr-x (owner full, others read+exec) — common for dirs
644 = rw-r--r-- (owner rw, others read) — common for files
600 = rw------- (owner only) — SSH private keys!
400 = r-------- (read only) — config files
```

### chmod — Change Permissions
```bash
chmod 755 script.sh             # Numeric mode
chmod u+x script.sh             # Add execute to user (owner)
chmod g-w file.txt              # Remove write from group
chmod o+r file.txt              # Add read to others
chmod a+x script.sh             # Add execute to ALL
chmod -R 755 /var/www/          # Recursive change
```

### chown — Change Ownership
```bash
chown john file.txt             # Change owner
chown john:developers file.txt  # Change owner and group
chown -R www-data:www-data /var/www/html/   # Recursive (NGINX/Apache)
chgrp developers file.txt       # Change group only
```

### Special Permissions
```bash
# SUID (Set User ID) — runs as file owner
chmod u+s /usr/bin/passwd
# rws shows SUID is set

# SGID (Set Group ID) — new files inherit group
chmod g+s /shared/folder/

# Sticky Bit — only owner can delete (used on /tmp)
chmod +t /tmp
# drwxrwxrwt shows sticky bit

ls -ld /tmp
# Output: drwxrwxrwt 10 root root 4096 Mar 8 10:00 /tmp
```

### umask — Default Permission Mask
```bash
umask           # Show current umask (usually 022)
umask 027       # Set umask (files = 640, dirs = 750)
# umask 022: new files = 644, new dirs = 755
```

---

## 5. Users & Groups Management

### User Account Files
```bash
cat /etc/passwd     # Format: username:x:UID:GID:comment:home:shell
cat /etc/shadow     # Encrypted passwords (root only)
cat /etc/group      # Group information
```

### Managing Users
```bash
# Create users
useradd john                        # Basic user creation
useradd -m -s /bin/bash -c "John Doe" john   # Full options
useradd -m -d /home/john -u 1050 john        # Custom home + UID
adduser john                        # Interactive (Debian/Ubuntu)

# Set password
passwd john                         # Set/change password
passwd -l john                      # Lock account
passwd -u john                      # Unlock account
passwd -e john                      # Force password change on next login

# Modify users
usermod -s /bin/zsh john            # Change shell
usermod -d /home/newjohn john       # Change home directory
usermod -aG sudo john               # Add to sudo group
usermod -G docker,developers john   # Set groups (replaces existing)
usermod -L john                     # Lock user
usermod -U john                     # Unlock user

# Delete users
userdel john                        # Delete user (keep home dir)
userdel -r john                     # Delete user + home directory
```

### Managing Groups
```bash
groupadd developers         # Create group
groupadd -g 1100 developers # Create group with specific GID
groupmod -n devteam developers  # Rename group
groupdel developers         # Delete group

# Show groups for current user
groups
id                          # Show UID, GID, all groups
id john                     # Show info for specific user

# Add user to group
usermod -aG groupname username
gpasswd -a john developers  # Alternative method
gpasswd -d john developers  # Remove from group
```

### sudo — Superuser Access
```bash
sudo command                # Run command as root
sudo -i                     # Open root shell (interactive)
sudo -u john command        # Run as different user
sudo !!                     # Re-run last command with sudo
visudo                      # Edit sudoers file safely

# /etc/sudoers syntax:
# username  ALL=(ALL:ALL) ALL    → Full sudo access
# john      ALL=(ALL) NOPASSWD: /usr/bin/apt  → No password for apt
# %sudo     ALL=(ALL:ALL) ALL   → Group sudo access
```

### Switching Users
```bash
su john             # Switch to user john (needs john's password)
su -                # Switch to root with environment
su - john           # Switch to john with full environment
exit                # Return to previous user
```

---

## 6. Package Management

### APT — Debian/Ubuntu Systems
```bash
# Update & Upgrade
apt update                      # Refresh package list
apt upgrade                     # Upgrade all packages
apt full-upgrade                # Upgrade with dependency changes

# Install & Remove
apt install nginx               # Install package
apt install -y nginx curl git   # Install multiple (auto yes)
apt remove nginx                # Remove package (keep config)
apt purge nginx                 # Remove package + config files
apt autoremove                  # Remove unused dependencies

# Search & Info
apt search nginx                # Search for package
apt show nginx                  # Show package details
dpkg -l | grep nginx            # Check if installed
dpkg -L nginx                   # List files installed by package
dpkg -i package.deb             # Install a .deb file manually

# Package cache
apt clean                       # Clear downloaded packages
apt autoclean                   # Clear old downloaded packages
```

### YUM/DNF — RHEL/CentOS/Fedora Systems
```bash
# Update
yum update                      # Update all (CentOS 7)
dnf update                      # Update all (CentOS 8+/Fedora)

# Install & Remove
yum install nginx -y
dnf install nginx -y
yum remove nginx
dnf remove nginx

# Search & Info
yum search nginx
dnf info nginx
rpm -qa | grep nginx            # List installed RPM packages
rpm -ql nginx                   # List files of installed package
rpm -ivh package.rpm            # Install .rpm file

# Groups
yum groupinstall "Development Tools"
```

### Snap & Other Package Managers
```bash
snap install code --classic     # Install VS Code via snap
snap list                       # List installed snaps
snap remove code                # Remove snap package
snap refresh                    # Update all snaps

# Flatpak
flatpak install flathub org.gimp.GIMP
flatpak list

# Compile from source
./configure
make
make install
```

---

## 7. Process Management

### Viewing Processes
```bash
ps aux              # All processes, detailed
ps aux | grep nginx # Find specific process
ps -ef              # Full format listing
ps -p 1234          # Process with specific PID
pstree              # Process tree view

top                 # Interactive process viewer (q to quit)
htop                # Enhanced top (install separately)
# In top: k = kill, r = renice, q = quit, P = sort by CPU, M = sort by Memory

pidof nginx         # Get PID of a program
pgrep nginx         # Get PID by name (same as pidof)
```

### Foreground vs Background
```bash
command &           # Run in background
jobs                # List background jobs
fg                  # Bring background job to foreground
fg %1               # Bring job #1 to foreground
bg                  # Send stopped job to background
Ctrl+Z              # Suspend current process
Ctrl+C              # Kill current process
nohup command &     # Run immune to hangups (survives logout)
disown %1           # Detach job from shell
```

### Killing Processes
```bash
kill 1234           # Graceful shutdown (SIGTERM = 15)
kill -9 1234        # Force kill (SIGKILL = 9)
kill -15 1234       # Graceful kill (SIGTERM)
kill -HUP 1234      # Reload config (SIGHUP = 1)
killall nginx       # Kill all processes named nginx
pkill nginx         # Kill process by name pattern
```

### Process Priority (Nice)
```bash
nice -n 10 command          # Start with lower priority (-20 to 19)
renice -n -5 -p 1234        # Change priority of running process
# Lower nice = higher priority; only root can set negative values
```

### System Resource Monitoring
```bash
free -h                 # Memory usage (human readable)
vmstat                  # Virtual memory statistics
iostat                  # I/O statistics
sar                     # System Activity Reporter
uptime                  # Load average (1, 5, 15 min)
lscpu                   # CPU information
lsmem                   # Memory information
df -h                   # Disk usage per filesystem
du -sh /var/log/        # Disk usage of directory
```

---

## 8. Shell Scripting (Bash)

### Script Basics
```bash
#!/bin/bash             # Shebang line — always first!
# This is a comment

echo "Hello DevOps!"
chmod +x script.sh      # Make executable
./script.sh             # Run script
bash script.sh          # Run without execute permission
```

### Variables
```bash
NAME="John"                     # String variable (no spaces around =)
AGE=25                          # Integer
echo $NAME                      # Use variable
echo "Hello, $NAME!"            # In double quotes
echo 'Hello, $NAME!'            # Single quotes = literal (no expansion)
readonly PI=3.14                # Constant variable
unset NAME                      # Remove variable

# Command substitution
TODAY=$(date +%Y-%m-%d)
FILES=$(ls /var/log)

# Arithmetic
COUNT=$((5 + 3))
echo $((10 * 5))
```

### Special Variables
```bash
$0          # Script name
$1, $2...   # Positional arguments
$@          # All arguments
$#          # Number of arguments
$?          # Exit status of last command (0 = success)
$$          # Current script's PID
$!          # PID of last background process
$USER       # Current username
$HOME       # Home directory
$PATH       # Command search path
$HOSTNAME   # Machine hostname
```

### Input & Output
```bash
read NAME                       # Read input from user
read -p "Enter name: " NAME     # With prompt
read -s PASSWORD                # Silent (for passwords)

echo "Output"
echo -e "Line1\nLine2"          # Enable escape sequences
printf "Hello %s, you are %d years old\n" $NAME $AGE
```

### Conditionals
```bash
# if-elif-else
if [ $AGE -ge 18 ]; then
    echo "Adult"
elif [ $AGE -ge 13 ]; then
    echo "Teenager"
else
    echo "Child"
fi

# File tests
if [ -f /etc/passwd ]; then echo "File exists"; fi
if [ -d /var/log ]; then echo "Directory exists"; fi
if [ -z "$VAR" ]; then echo "Variable is empty"; fi
if [ -n "$VAR" ]; then echo "Variable is not empty"; fi

# String comparison
if [ "$NAME" == "John" ]; then echo "Hello John"; fi
if [ "$NAME" != "John" ]; then echo "Not John"; fi

# Integer comparison
-eq   # equal
-ne   # not equal
-gt   # greater than
-lt   # less than
-ge   # greater than or equal
-le   # less than or equal

# Double brackets (more powerful)
if [[ $NAME == J* ]]; then echo "Name starts with J"; fi
```

### Loops
```bash
# For loop
for i in 1 2 3 4 5; do
    echo "Number: $i"
done

# C-style for loop
for ((i=1; i<=10; i++)); do
    echo $i
done

# For loop over files
for file in /var/log/*.log; do
    echo "Processing: $file"
done

# While loop
COUNT=0
while [ $COUNT -lt 5 ]; do
    echo "Count: $COUNT"
    COUNT=$((COUNT + 1))
done

# Until loop (opposite of while)
until [ $COUNT -ge 5 ]; do
    echo "Count: $COUNT"
    COUNT=$((COUNT + 1))
done

# Loop over command output
while read line; do
    echo "$line"
done < /etc/hosts
```

### Functions
```bash
# Define function
greet() {
    local NAME=$1           # local = only visible inside function
    echo "Hello, $NAME!"
    return 0                # Return exit code
}

# Call function
greet "John"
greet "DevOps"

# Function with return value via echo
get_date() {
    echo $(date +%Y-%m-%d)
}
TODAY=$(get_date)
echo "Today is: $TODAY"
```

### Real-World DevOps Script Example
```bash
#!/bin/bash
# ============================================
# Server Health Check Script
# DevOps Essential Script
# ============================================

LOG_FILE="/var/log/health_check.log"
ALERT_THRESHOLD=80      # Alert if above 80% usage

log() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $1" | tee -a $LOG_FILE
}

check_disk() {
    USAGE=$(df -h / | awk 'NR==2{print $5}' | tr -d '%')
    if [ $USAGE -ge $ALERT_THRESHOLD ]; then
        log "WARNING: Disk usage is ${USAGE}%"
    else
        log "OK: Disk usage is ${USAGE}%"
    fi
}

check_memory() {
    USAGE=$(free | awk '/Mem:/{printf "%.0f", $3/$2*100}')
    if [ $USAGE -ge $ALERT_THRESHOLD ]; then
        log "WARNING: Memory usage is ${USAGE}%"
    else
        log "OK: Memory usage is ${USAGE}%"
    fi
}

check_cpu() {
    LOAD=$(uptime | awk -F'load average:' '{print $2}' | cut -d, -f1 | tr -d ' ')
    log "INFO: CPU Load Average (1min): $LOAD"
}

check_service() {
    SERVICE=$1
    if systemctl is-active --quiet $SERVICE; then
        log "OK: $SERVICE is running"
    else
        log "ERROR: $SERVICE is NOT running!"
    fi
}

log "=== Health Check Started ==="
check_disk
check_memory
check_cpu
check_service nginx
check_service sshd
log "=== Health Check Complete ==="
```

---

## 9. Text Processing Tools

### grep — Search Text
```bash
grep "error" /var/log/syslog        # Find lines with "error"
grep -i "error" file.txt            # Case insensitive
grep -n "error" file.txt            # Show line numbers
grep -v "error" file.txt            # Invert (lines without match)
grep -r "password" /etc/            # Recursive search
grep -c "error" file.txt            # Count matching lines
grep -l "error" *.log               # Show filenames only
grep -E "error|warning" file.txt    # Extended regex (OR)
grep -A 3 "error" file.txt          # 3 lines After match
grep -B 3 "error" file.txt          # 3 lines Before match
grep -C 3 "error" file.txt          # 3 lines before+After (Context)
```

### awk — Field Processing
```bash
# awk processes text column by column
awk '{print $1}' file.txt           # Print first column
awk '{print $1, $3}' file.txt       # Print 1st and 3rd columns
awk -F: '{print $1}' /etc/passwd    # Use ':' as delimiter
awk 'NR==5' file.txt                # Print 5th line
awk 'NR>=5 && NR<=10' file.txt      # Print lines 5-10
awk '{sum += $1} END {print sum}' file.txt   # Sum first column
awk '/error/{print}' file.txt       # Print lines matching pattern
awk -F: '{if ($3 > 1000) print $1}' /etc/passwd   # Users with UID>1000
df -h | awk 'NR>1{print $5, $6}'   # Disk usage columns
```

### sed — Stream Editor
```bash
sed 's/old/new/' file.txt           # Replace first occurrence per line
sed 's/old/new/g' file.txt          # Replace ALL occurrences (global)
sed 's/old/new/gi' file.txt         # Case insensitive global replace
sed -i 's/old/new/g' file.txt       # Edit file in-place
sed -i.bak 's/old/new/g' file.txt   # In-place with backup
sed '5d' file.txt                   # Delete line 5
sed '/pattern/d' file.txt           # Delete lines matching pattern
sed -n '5,10p' file.txt             # Print lines 5-10
sed 'p' file.txt                    # Print (duplicates output)
sed '1i\Header Line' file.txt       # Insert before line 1
sed '$a\Footer Line' file.txt       # Append after last line

# Real-world example: Update config file
sed -i 's/^#Port 22/Port 2222/' /etc/ssh/sshd_config
```

### cut, sort, uniq, wc
```bash
# cut — Extract columns
cut -d: -f1 /etc/passwd             # Get usernames (field 1, delimiter :)
cut -d, -f2,4 file.csv              # CSV: fields 2 and 4
cut -c1-10 file.txt                 # Characters 1-10

# sort — Sort lines
sort file.txt                       # Alphabetical sort
sort -r file.txt                    # Reverse sort
sort -n numbers.txt                 # Numeric sort
sort -k2 file.txt                   # Sort by column 2
sort -u file.txt                    # Sort + remove duplicates
sort -t: -k3 -n /etc/passwd         # Sort by UID

# uniq — Remove duplicates
uniq file.txt                       # Remove adjacent duplicates
sort file.txt | uniq                # Remove ALL duplicates
sort file.txt | uniq -c             # Count occurrences
sort file.txt | uniq -d             # Show only duplicates
sort file.txt | uniq -u             # Show only unique lines

# wc — Word Count
wc file.txt                         # Lines, words, bytes
wc -l file.txt                      # Count lines only
wc -w file.txt                      # Count words only
wc -c file.txt                      # Count bytes
ls /var/log/ | wc -l                # Count files in directory
```

### Pipes and Redirection
```bash
# Pipes — pass output to next command
ps aux | grep nginx | grep -v grep
cat /etc/passwd | awk -F: '{print $1}' | sort
ls -la | head -20

# Redirection
command > file.txt          # Redirect STDOUT (overwrite)
command >> file.txt         # Redirect STDOUT (append)
command 2> error.txt        # Redirect STDERR
command 2>&1 > all.txt      # Redirect STDERR to STDOUT
command &> all.txt          # Both STDOUT and STDERR
command < file.txt          # Redirect file as STDIN
command < input.txt > output.txt  # Both

# /dev/null — throw away output
command > /dev/null 2>&1    # Suppress ALL output
```

---

## 10. Storage & Disk Management

### Viewing Disks & Partitions
```bash
lsblk                   # List block devices (tree view)
fdisk -l                # List all disks and partitions
df -h                   # Disk space usage per filesystem
df -i                   # Inode usage
du -sh /var/            # Disk usage of /var directory
du -sh /* | sort -rh    # Find biggest directories
mount                   # Show all mounted filesystems
cat /proc/mounts        # Alternative to mount
blkid                   # Show block device UUIDs
```

### Partitioning with fdisk
```bash
fdisk /dev/sdb          # Interactive partition tool
# Commands inside fdisk:
# n = new partition
# d = delete partition
# p = print partition table
# t = change partition type
# w = write and exit
# q = quit without saving

# Modern alternative
parted /dev/sdb         # GNU parted (supports large disks)
gdisk /dev/sdb          # GPT partition table editor
```

### Filesystem Creation & Mounting
```bash
# Create filesystem
mkfs.ext4 /dev/sdb1         # Create ext4 filesystem
mkfs.xfs /dev/sdb1          # Create XFS filesystem
mkfs.vfat /dev/sdb1         # Create FAT32 (USB drives)

# Mount and unmount
mount /dev/sdb1 /mnt/data       # Mount partition
umount /mnt/data                # Unmount
mount -t ext4 /dev/sdb1 /mnt    # Specify filesystem type

# Persistent mount in /etc/fstab
# UUID=xxxx  /mnt/data  ext4  defaults  0  2
# Get UUID: blkid /dev/sdb1

# Check filesystem for errors
fsck /dev/sdb1              # Must be unmounted first!
e2fsck -f /dev/sdb1         # ext4 check
```

### Logical Volume Manager (LVM)
```bash
# LVM allows flexible disk management
# Physical Volume → Volume Group → Logical Volume

# Create PV
pvcreate /dev/sdb /dev/sdc
pvdisplay                   # Show physical volumes

# Create VG
vgcreate my_vg /dev/sdb /dev/sdc
vgdisplay

# Create LV
lvcreate -L 50G -n my_lv my_vg      # 50GB logical volume
lvcreate -l 100%FREE -n my_lv my_vg # Use all free space
lvdisplay

# Format and mount
mkfs.ext4 /dev/my_vg/my_lv
mount /dev/my_vg/my_lv /mnt/data

# Extend LV (online, no downtime with ext4/xfs!)
lvextend -L +20G /dev/my_vg/my_lv
resize2fs /dev/my_vg/my_lv          # Resize ext4
xfs_growfs /mnt/data                # Resize XFS
```

### Swap Management
```bash
swapon --show               # Show swap usage
free -h                     # Show memory + swap
mkswap /dev/sdb2            # Create swap partition
swapon /dev/sdb2            # Enable swap

# Create swap file
dd if=/dev/zero of=/swapfile bs=1G count=2  # 2GB swap file
chmod 600 /swapfile
mkswap /swapfile
swapon /swapfile
```

---

## 11. Environment Variables & Shell Config

### Environment Variables
```bash
env                         # Show all environment variables
printenv PATH               # Show specific variable
echo $PATH                  # Show PATH

# Set variables
export MY_VAR="hello"       # Set for current session + child processes
MY_VAR="hello"              # Set for current shell only (no export)
unset MY_VAR                # Remove variable

# PATH — where Linux looks for commands
echo $PATH
export PATH=$PATH:/usr/local/myapp/bin  # Add to PATH (current session)
```

### Shell Configuration Files (Bash)
```bash
~/.bashrc           # Runs for every interactive non-login shell
~/.bash_profile     # Runs for login shells
~/.profile          # Runs for login shells (if no .bash_profile)
~/.bash_aliases     # Alias definitions (sourced from .bashrc)
~/.bash_history     # Command history

/etc/environment    # System-wide environment variables
/etc/profile        # System-wide profile (login shells)
/etc/profile.d/     # Drop-in profile scripts
/etc/bash.bashrc    # System-wide bashrc (Ubuntu)
```

### Making Variables Permanent
```bash
# Add to ~/.bashrc for user-specific
echo 'export MY_VAR="hello"' >> ~/.bashrc
echo 'export PATH=$PATH:/usr/local/bin/myapp' >> ~/.bashrc
source ~/.bashrc    # Apply changes without restarting terminal

# System-wide: /etc/environment
echo 'MY_APP_ENV=production' | sudo tee -a /etc/environment
```

### Aliases
```bash
alias ll='ls -la'
alias gs='git status'
alias update='sudo apt update && sudo apt upgrade -y'
alias ..='cd ..'
alias k='kubectl'           # Kubernetes shortcut!
alias dc='docker-compose'

# Remove alias
unalias ll

# Put in ~/.bashrc to make permanent
```

---

## 12. Systemd & Services

### What is Systemd?
`systemd` is the init system (PID 1) and service manager for most modern Linux distributions. It starts, stops, and manages all services.

### systemctl — Service Management
```bash
# Start/Stop/Restart/Reload
systemctl start nginx           # Start service
systemctl stop nginx            # Stop service
systemctl restart nginx         # Stop then start
systemctl reload nginx          # Reload config (no restart)

# Enable/Disable (auto-start on boot)
systemctl enable nginx          # Enable on boot
systemctl disable nginx         # Disable on boot
systemctl enable --now nginx    # Enable AND start immediately

# Status & Info
systemctl status nginx          # Detailed status (logs, PID, state)
systemctl is-active nginx       # Returns active/inactive
systemctl is-enabled nginx      # Returns enabled/disabled
systemctl list-units            # List all active units
systemctl list-units --type=service --state=running
systemctl list-unit-files       # All unit files

# System-wide
systemctl reboot
systemctl poweroff
systemctl daemon-reload         # Reload systemd after config changes
```

### Creating a Custom Service
```bash
# Create: /etc/systemd/system/myapp.service
[Unit]
Description=My Custom Application
After=network.target

[Service]
Type=simple
User=myapp
WorkingDirectory=/opt/myapp
ExecStart=/opt/myapp/bin/myapp
ExecReload=/bin/kill -HUP $MAINPID
Restart=always
RestartSec=5
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target
```

```bash
# Apply and start
systemctl daemon-reload
systemctl enable myapp
systemctl start myapp
systemctl status myapp
```

### journalctl — Logs
```bash
journalctl                      # All logs
journalctl -u nginx             # Logs for nginx service
journalctl -u nginx -f          # Follow nginx logs live
journalctl -n 100               # Last 100 lines
journalctl --since "1 hour ago"
journalctl --since "2024-01-01" --until "2024-01-31"
journalctl -p err               # Only error level logs
journalctl -p warning..err      # Warning to error
journalctl --disk-usage         # How much space logs use
journalctl --vacuum-size=500M   # Limit logs to 500MB
```

---

## 13. Cron Jobs & Scheduling

### Cron Syntax
```
┌───────────── Minute (0-59)
│ ┌─────────── Hour (0-23)
│ │ ┌───────── Day of Month (1-31)
│ │ │ ┌─────── Month (1-12)
│ │ │ │ ┌───── Day of Week (0-7, 0&7=Sunday)
│ │ │ │ │
* * * * *  command_to_run
```

### Cron Examples
```bash
# Edit user crontab
crontab -e          # Edit current user's crontab
crontab -l          # List current user's crontab
crontab -r          # Remove crontab
crontab -u john -e  # Edit another user's crontab (as root)

# Examples:
* * * * *           # Every minute
*/5 * * * *         # Every 5 minutes
0 * * * *           # Every hour at :00
0 0 * * *           # Daily at midnight
0 2 * * *           # Daily at 2:00 AM
0 2 * * 0           # Every Sunday at 2:00 AM
0 2 1 * *           # 1st of every month at 2:00 AM
0 2 1 1 *           # January 1st at 2:00 AM

# Real-world crontab entries:
*/5 * * * * /opt/scripts/health_check.sh >> /var/log/health.log 2>&1
0 2 * * * /opt/scripts/backup.sh
0 0 * * 0 apt update && apt upgrade -y
30 23 * * * find /tmp -mtime +7 -delete

# Special keywords
@reboot     # Run once at startup
@daily      # Same as 0 0 * * *
@weekly     # Same as 0 0 * * 0
@monthly    # Same as 0 0 1 * *
@hourly     # Same as 0 * * * *

@reboot /opt/scripts/startup.sh
```

### System Cron
```bash
/etc/crontab            # System-wide crontab (has user column)
/etc/cron.d/            # Drop-in cron files
/etc/cron.daily/        # Scripts run daily
/etc/cron.weekly/       # Scripts run weekly
/etc/cron.monthly/      # Scripts run monthly
/etc/cron.hourly/       # Scripts run hourly

# /etc/crontab format (extra user field):
# Min Hour DOM Month DOW User Command
0 2 * * * root /opt/scripts/backup.sh
```

---

## 14. Logs & Monitoring

### Key Log Files
```bash
/var/log/syslog             # General system log (Ubuntu/Debian)
/var/log/messages           # General system log (RHEL/CentOS)
/var/log/auth.log           # Authentication (SSH logins, sudo)
/var/log/secure             # Auth log (RHEL/CentOS)
/var/log/kern.log           # Kernel messages
/var/log/dmesg              # Boot + hardware messages
/var/log/apt/history.log    # APT package history
/var/log/nginx/             # Nginx access + error logs
/var/log/apache2/           # Apache access + error logs
/var/log/mysql/             # MySQL logs
```

### Viewing & Following Logs
```bash
tail -f /var/log/syslog                     # Follow system log
tail -f /var/log/nginx/access.log           # Follow nginx access
tail -100 /var/log/auth.log                 # Last 100 auth lines
grep "Failed password" /var/log/auth.log    # Failed SSH attempts
grep "error" /var/log/nginx/error.log | tail -20

# dmesg — kernel ring buffer
dmesg                       # All kernel messages
dmesg | tail -20            # Last 20 kernel messages
dmesg -T                    # With human-readable timestamps
dmesg | grep -i error       # Kernel errors
```

### Log Rotation (logrotate)
```bash
cat /etc/logrotate.conf         # Main config
ls /etc/logrotate.d/            # Per-service configs

# Example /etc/logrotate.d/nginx:
/var/log/nginx/*.log {
    daily                   # Rotate daily
    missingok               # Don't error if missing
    rotate 14               # Keep 14 days
    compress                # Compress rotated logs
    delaycompress           # Compress one cycle later
    notifempty              # Don't rotate if empty
    sharedscripts
    postrotate
        nginx -s reopen     # Signal nginx to reopen logs
    endscript
}

# Force rotation
logrotate -f /etc/logrotate.d/nginx
```

### System Performance Monitoring
```bash
# CPU
top                 # Interactive
vmstat 1            # CPU, memory, I/O every 1 second
mpstat -P ALL 1     # Per-CPU statistics
sar -u 1 10         # CPU utilization 10 times at 1-second intervals

# Memory
free -h
vmstat -s
cat /proc/meminfo

# Disk I/O
iostat -xz 1        # Extended I/O stats
iotop               # I/O per process (like top for disk)
hdparm -tT /dev/sda # Disk read speed test

# Network
netstat -tuln       # Open ports
ss -tuln            # Modern alternative to netstat
iftop               # Network bandwidth per connection
nethogs             # Network usage per process
nload               # Real-time network bandwidth
```

---

## 15. SSH & Remote Access

### SSH Basics
```bash
ssh user@hostname           # Connect to remote host
ssh user@192.168.1.100      # Connect by IP
ssh -p 2222 user@hostname   # Custom port
ssh -i ~/.ssh/mykey.pem user@hostname  # Specify key file
ssh -v user@hostname        # Verbose (debug connection)
```

### SSH Key Authentication (Most Important for DevOps!)
```bash
# Generate SSH key pair
ssh-keygen -t rsa -b 4096 -C "your@email.com"
# Creates: ~/.ssh/id_rsa (private) and ~/.ssh/id_rsa.pub (public)

ssh-keygen -t ed25519 -C "your@email.com"   # Modern, more secure

# Copy public key to remote server
ssh-copy-id user@hostname                    # Easiest method
ssh-copy-id -i ~/.ssh/mykey.pub user@hostname

# Manual method
cat ~/.ssh/id_rsa.pub | ssh user@hostname "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"

# Key permissions (CRITICAL!)
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_rsa          # Private key must be 600
chmod 644 ~/.ssh/id_rsa.pub      # Public key
chmod 600 ~/.ssh/authorized_keys
```

### SSH Config File (~/.ssh/config)
```bash
# Makes SSH connections easy!
Host myserver
    HostName 192.168.1.100
    User john
    Port 2222
    IdentityFile ~/.ssh/mykey.pem

Host bastion
    HostName bastion.company.com
    User ec2-user
    IdentityFile ~/.ssh/aws-key.pem

Host private-server
    HostName 10.0.1.50
    User ubuntu
    ProxyJump bastion          # Jump through bastion host!

# Now just type:
ssh myserver
ssh private-server             # Automatically jumps through bastion
```

### SCP & SFTP — File Transfer
```bash
# SCP — Secure Copy
scp file.txt user@hostname:/remote/path/     # Upload file
scp user@hostname:/remote/file.txt ./        # Download file
scp -r mydir/ user@hostname:/remote/path/   # Upload directory
scp -P 2222 file.txt user@hostname:/tmp/    # Custom port

# rsync — Better than SCP for large transfers
rsync -avz /local/dir/ user@hostname:/remote/dir/
rsync -avz --progress /local/dir/ user@hostname:/remote/dir/
rsync -avz --delete /local/dir/ user@hostname:/remote/dir/  # Mirror
rsync -avzn /local/dir/ user@hostname:/remote/dir/          # Dry run

# SFTP — Interactive
sftp user@hostname
sftp> put file.txt          # Upload
sftp> get file.txt          # Download
sftp> ls                    # List remote
sftp> lls                   # List local
sftp> quit
```

### SSH Server Configuration
```bash
/etc/ssh/sshd_config        # SSH server config

# Important settings:
Port 22                         # Change port (security)
PermitRootLogin no              # NEVER allow root SSH!
PasswordAuthentication no       # Keys only (most secure)
PubkeyAuthentication yes        # Allow key auth
AllowUsers john devops          # Whitelist users
MaxAuthTries 3                  # Limit auth attempts
ClientAliveInterval 300         # Keepalive

# Apply changes
systemctl restart sshd
```

---

# 🌐 PART 2: NETWORKING

---

## 16. Networking Fundamentals

### What is a Network?
A network is a collection of computers and devices connected together to share resources and communicate.

### Key Networking Concepts
| Term | Meaning |
|------|---------|
| **IP Address** | Unique identifier for a device on a network |
| **MAC Address** | Hardware address of a network interface |
| **Port** | Logical endpoint for a specific service |
| **Protocol** | Rules for communication between systems |
| **Packet** | Unit of data transmitted over a network |
| **Bandwidth** | Maximum data transfer rate |
| **Latency** | Delay in data transmission |
| **Throughput** | Actual data transfer rate achieved |

### Network Types
```
┌────────────────────────────────────────────────────┐
│  LAN  │ Local Area Network  │ Home, office, campus │
│  WAN  │ Wide Area Network   │ Internet, cross-city  │
│  MAN  │ Metro Area Network  │ City-wide             │
│  VPN  │ Virtual Private Net │ Encrypted tunnel      │
│  VLAN │ Virtual LAN         │ Logical segmentation  │
└────────────────────────────────────────────────────┘
```

---

## 17. OSI & TCP/IP Models

### The OSI Model (7 Layers)
```
┌─────────────────────────────────────────────────────────────────┐
│  #  │  Layer        │  Protocol Examples    │  Device/Concept   │
├─────────────────────────────────────────────────────────────────┤
│  7  │  Application  │  HTTP, FTP, DNS, SMTP │  Web apps, email  │
│  6  │  Presentation │  SSL/TLS, JPEG, MP4   │  Encryption, comp │
│  5  │  Session      │  NetBIOS, RPC         │  Session mgmt     │
│  4  │  Transport    │  TCP, UDP             │  Port numbers     │
│  3  │  Network      │  IP, ICMP, OSPF       │  Router           │
│  2  │  Data Link    │  Ethernet, Wi-Fi, ARP │  Switch, MAC      │
│  1  │  Physical     │  Cables, Radio, Fiber │  Hub, NIC         │
└─────────────────────────────────────────────────────────────────┘
Memory tip: "All People Seem To Need Data Processing"
```

### TCP/IP Model (4 Layers)
```
┌──────────────────────────────────────────────────────┐
│  TCP/IP Layer     │  OSI Equivalent  │  Examples     │
├──────────────────────────────────────────────────────┤
│  Application      │  Layers 5-7      │  HTTP, DNS    │
│  Transport        │  Layer 4         │  TCP, UDP     │
│  Internet         │  Layer 3         │  IP, ICMP     │
│  Network Access   │  Layers 1-2      │  Ethernet     │
└──────────────────────────────────────────────────────┘
```

### TCP vs UDP
```
┌───────────────────────────────────────────────────────────────┐
│  Feature          │  TCP                  │  UDP              │
├───────────────────────────────────────────────────────────────┤
│  Connection       │  Connection-oriented   │  Connectionless   │
│  Reliability      │  Guaranteed delivery   │  Best effort      │
│  Order            │  In-order delivery     │  No guarantee     │
│  Speed            │  Slower               │  Faster           │
│  Error checking   │  Yes (ACK/NAK)        │  Minimal          │
│  Use cases        │  HTTP, SSH, FTP       │  DNS, Video, VoIP │
└───────────────────────────────────────────────────────────────┘
```

### TCP 3-Way Handshake
```
Client                          Server
  │                               │
  │──── SYN ─────────────────────►│   (I want to connect)
  │                               │
  │◄─── SYN-ACK ─────────────────│   (OK, I'm ready)
  │                               │
  │──── ACK ─────────────────────►│   (Great, let's go!)
  │                               │
  │    [Data Transfer Begins]     │
```

### Common Port Numbers
```
┌────────────────────────────────────────────────────┐
│  Port  │  Protocol  │  Service                     │
├────────────────────────────────────────────────────┤
│  20    │  TCP       │  FTP Data                    │
│  21    │  TCP       │  FTP Control                 │
│  22    │  TCP       │  SSH                         │
│  23    │  TCP       │  Telnet (INSECURE!)           │
│  25    │  TCP       │  SMTP (email sending)         │
│  53    │  TCP/UDP   │  DNS                         │
│  80    │  TCP       │  HTTP                        │
│  110   │  TCP       │  POP3                        │
│  143   │  TCP       │  IMAP                        │
│  443   │  TCP       │  HTTPS                       │
│  3306  │  TCP       │  MySQL                       │
│  5432  │  TCP       │  PostgreSQL                  │
│  6379  │  TCP       │  Redis                       │
│  8080  │  TCP       │  HTTP Alt / App servers      │
│  27017 │  TCP       │  MongoDB                     │
└────────────────────────────────────────────────────┘
```

---

## 18. IP Addressing & Subnetting

### IPv4 Addressing
```
Format: xxx.xxx.xxx.xxx (32-bit, 4 octets)
Example: 192.168.1.100

┌───────────────────────────────────────────────┐
│  Class │  Range                │  Default Mask │
├───────────────────────────────────────────────┤
│  A     │  1.0.0.0 - 126.x.x.x  │  /8  (255.0.0.0)     │
│  B     │  128.0.0.0 - 191.x.x.x│  /16 (255.255.0.0)   │
│  C     │  192.0.0.0 - 223.x.x.x│  /24 (255.255.255.0) │
└───────────────────────────────────────────────┘
```

### Private IP Ranges (RFC 1918)
```
10.0.0.0/8          → 10.0.0.0 – 10.255.255.255      (Class A private)
172.16.0.0/12       → 172.16.0.0 – 172.31.255.255    (Class B private)
192.168.0.0/16      → 192.168.0.0 – 192.168.255.255  (Class C private)

127.0.0.0/8         → Loopback (127.0.0.1 = localhost)
169.254.0.0/16      → Link-local (APIPA — no DHCP available)
```

### CIDR Notation & Subnetting
```
CIDR: Classless Inter-Domain Routing
Format: IP/prefix-length  (e.g., 192.168.1.0/24)

┌──────────────────────────────────────────────────────────────────┐
│  CIDR  │  Subnet Mask      │  Hosts    │  Usage                  │
├──────────────────────────────────────────────────────────────────┤
│  /32   │  255.255.255.255  │  1        │  Single host/loopback   │
│  /30   │  255.255.255.252  │  2        │  Point-to-point links   │
│  /29   │  255.255.255.248  │  6        │  Small subnets          │
│  /28   │  255.255.255.240  │  14       │  Small networks         │
│  /27   │  255.255.255.224  │  30       │                         │
│  /26   │  255.255.255.192  │  62       │                         │
│  /25   │  255.255.255.128  │  126      │                         │
│  /24   │  255.255.255.0    │  254      │  Small company/office   │
│  /23   │  255.255.254.0    │  510      │                         │
│  /22   │  255.255.252.0    │  1,022    │                         │
│  /20   │  255.255.240.0    │  4,094    │  Medium network         │
│  /16   │  255.255.0.0      │  65,534   │  Large organization     │
│  /8    │  255.0.0.0        │  16M+     │  Internet class A       │
└──────────────────────────────────────────────────────────────────┘
```

### Subnetting Example
```
Network: 192.168.1.0/24

Network Address:    192.168.1.0
Subnet Mask:        255.255.255.0
First Host:         192.168.1.1
Last Host:          192.168.1.254
Broadcast Address:  192.168.1.255
Total Usable Hosts: 254

Dividing into /25 subnets (2 subnets):
  Subnet 1: 192.168.1.0/25   → Hosts: .1 to .126,  Broadcast: .127
  Subnet 2: 192.168.1.128/25 → Hosts: .129 to .254, Broadcast: .255
```

### IPv6 Basics
```
Format: 8 groups of 4 hex digits
Example: 2001:0db8:85a3:0000:0000:8a2e:0370:7334
Short:   2001:db8:85a3::8a2e:370:7334

Loopback: ::1  (equivalent to 127.0.0.1)
Link-local: fe80::/10
Global unicast: 2000::/3

IPv6 has 128-bit addresses = 3.4 × 10^38 addresses
```

---

## 19. DNS — Domain Name System

### What is DNS?
DNS translates human-readable domain names into IP addresses.
```
User types: www.google.com
DNS resolves: 142.250.80.46
Browser connects to: 142.250.80.46:443
```

### DNS Hierarchy
```
                    . (Root)
                    │
        ┌───────────┼────────────┐
       .com        .org         .net
        │
    google.com
        │
    www.google.com
```

### DNS Record Types
```
┌────────────────────────────────────────────────────────────────┐
│  Record │  Purpose                │  Example                   │
├────────────────────────────────────────────────────────────────┤
│  A      │  IPv4 address          │  google.com → 142.250.80.46│
│  AAAA   │  IPv6 address          │  google.com → 2607:f8b0:..  │
│  CNAME  │  Alias to another name │  www → google.com          │
│  MX     │  Mail server           │  google.com mail server    │
│  TXT    │  Text info (SPF, DKIM) │  v=spf1 include:...        │
│  NS     │  Nameserver            │  Points to DNS servers     │
│  PTR    │  Reverse DNS (IP→name) │  142.250.80.46 → google    │
│  SOA    │  Start of Authority    │  Zone admin info           │
│  SRV    │  Service location      │  _http._tcp.example.com    │
└────────────────────────────────────────────────────────────────┘
```

### DNS Resolution Process
```
1. Browser checks local cache
2. OS checks /etc/hosts
3. OS asks configured DNS resolver (e.g., 8.8.8.8)
4. Resolver checks its cache
5. Resolver asks Root nameserver (.)
6. Root refers to .com TLD nameserver
7. TLD refers to google.com's nameserver
8. google.com nameserver returns IP
9. Resolver caches result and returns to browser
```

### /etc/hosts — Local DNS Override
```bash
cat /etc/hosts
# 127.0.0.1     localhost
# 192.168.1.100 myserver myserver.local
# 10.0.0.5      db.internal

# DevOps use: override DNS for testing
echo "192.168.1.50 app.mycompany.com" >> /etc/hosts
```

### /etc/resolv.conf — DNS Servers
```bash
cat /etc/resolv.conf
# nameserver 8.8.8.8         (Google DNS)
# nameserver 8.8.4.4         (Google DNS secondary)
# nameserver 1.1.1.1         (Cloudflare DNS)
# search mycompany.com       (default domain suffix)
```

### DNS Tools
```bash
nslookup google.com             # Basic DNS lookup
nslookup -type=MX google.com    # Look up MX records

dig google.com                  # Detailed DNS lookup
dig google.com A                # A record
dig google.com MX               # MX records
dig google.com ANY              # All records
dig @8.8.8.8 google.com         # Query specific DNS server
dig +short google.com           # Short output (IP only)
dig -x 8.8.8.8                  # Reverse DNS lookup

host google.com                 # Simple lookup
host -t MX google.com           # MX records
```

---

## 20. HTTP & HTTPS

### HTTP Basics
**HTTP** (HyperText Transfer Protocol) is the foundation of data communication on the web.

### HTTP Methods
```
GET     → Retrieve data (read-only)
POST    → Send/create data
PUT     → Update/replace data
PATCH   → Partial update
DELETE  → Delete resource
HEAD    → GET without body (just headers)
OPTIONS → What methods does server support?
```

### HTTP Status Codes
```
┌──────────────────────────────────────────────────────┐
│  Code  │  Meaning                                    │
├──────────────────────────────────────────────────────┤
│  200   │  OK — Success                               │
│  201   │  Created — Resource created                 │
│  204   │  No Content — Success, no body              │
│  301   │  Moved Permanently — Redirect               │
│  302   │  Found — Temporary redirect                 │
│  304   │  Not Modified — Use cache                   │
│  400   │  Bad Request — Invalid input                │
│  401   │  Unauthorized — Need authentication         │
│  403   │  Forbidden — No permission                  │
│  404   │  Not Found — Resource missing               │
│  405   │  Method Not Allowed                         │
│  429   │  Too Many Requests — Rate limited           │
│  500   │  Internal Server Error — Server bug         │
│  502   │  Bad Gateway — Upstream error               │
│  503   │  Service Unavailable — Overloaded/down      │
│  504   │  Gateway Timeout — Upstream timeout         │
└──────────────────────────────────────────────────────┘
```

### HTTPS & TLS/SSL
```
HTTP  → Plaintext, no encryption (port 80)
HTTPS → Encrypted with TLS (port 443)

TLS Handshake:
1. Client says Hello + supported ciphers
2. Server sends Certificate (public key)
3. Client verifies certificate (CA signature)
4. Key exchange (asymmetric → symmetric)
5. Encrypted communication begins
```

### curl — HTTP from Command Line (DevOps Essential!)
```bash
curl https://google.com                     # GET request
curl -I https://google.com                  # Headers only
curl -X POST https://api.example.com/data   # POST request
curl -X POST -d '{"key":"value"}' \
     -H "Content-Type: application/json" \
     https://api.example.com/data           # POST JSON
curl -O https://example.com/file.tar.gz     # Download file
curl -u user:password https://api.example.com  # Basic auth
curl -H "Authorization: Bearer TOKEN" https://api.example.com
curl -v https://example.com                 # Verbose (debug)
curl -k https://self-signed.example.com     # Skip cert verify
curl --resolve myapp.com:443:192.168.1.10 https://myapp.com  # Override DNS

# Useful options:
-L   # Follow redirects
-s   # Silent mode
-w   # Write-out format: -w "%{http_code}"
```

### wget
```bash
wget https://example.com/file.tar.gz        # Download file
wget -O output.txt https://example.com      # Save to specific name
wget -r https://example.com                 # Recursive download
wget --spider https://example.com           # Check URL without downloading
```

---

## 21. Network Tools & Commands

### Basic Network Info
```bash
ip addr show                # Show all interfaces and IPs (modern)
ip addr show eth0           # Specific interface
ip link show                # Show network interfaces
ifconfig                    # Old command (still used)
ifconfig eth0               # Specific interface info

ip route show               # Show routing table
route -n                    # Old command for routes
netstat -rn                 # Routing table (old)

hostname -I                 # Show all IP addresses
ip -4 addr                  # Only IPv4
ip -6 addr                  # Only IPv6
```

### Connectivity Testing
```bash
ping google.com             # Test connectivity (ICMP)
ping -c 4 google.com        # Send 4 pings only
ping -i 0.2 google.com      # 0.2 second interval
ping6 google.com            # Ping over IPv6

traceroute google.com       # Trace path to destination (Linux)
tracert google.com          # Windows equivalent
tracepath google.com        # Like traceroute (no root needed)
mtr google.com              # Combined ping + traceroute (real-time)

telnet google.com 80        # Test port connectivity (old)
nc -zv google.com 443       # Test port with netcat (modern)
nc -zv 192.168.1.1 22       # Test if SSH port is open
```

### Port & Socket Information
```bash
# ss — socket statistics (modern netstat)
ss -tuln                    # TCP/UDP listening ports
ss -tulnp                   # With process names
ss -ta                      # All TCP connections
ss -s                       # Summary statistics
ss -p                       # With PIDs
ss state established        # Only established connections

# netstat (older, may need: apt install net-tools)
netstat -tuln               # Listening ports
netstat -tulnp              # With process names
netstat -an                 # All connections
netstat -rn                 # Routing table
netstat -i                  # Interface statistics
netstat -s                  # Protocol statistics

# Find what's using a port
lsof -i :80                 # What process is on port 80
lsof -i :443
fuser 80/tcp                # Process using TCP port 80
```

### Network Configuration
```bash
# Temporary changes (lost on reboot)
ip addr add 192.168.1.100/24 dev eth0   # Add IP
ip addr del 192.168.1.100/24 dev eth0   # Remove IP
ip link set eth0 up                     # Bring interface up
ip link set eth0 down                   # Bring interface down
ip route add default via 192.168.1.1    # Add default gateway

# Permanent changes (Ubuntu/Debian — Netplan)
cat /etc/netplan/01-network-manager-all.yaml
netplan apply               # Apply changes

# Permanent changes (RHEL/CentOS — nmcli/ifcfg)
nmcli connection show
nmcli con modify eth0 ipv4.addresses 192.168.1.100/24
nmcli con modify eth0 ipv4.gateway 192.168.1.1
nmcli con modify eth0 ipv4.method manual
nmcli con up eth0
```

### Packet Capture & Analysis
```bash
tcpdump -i eth0                     # Capture all traffic on eth0
tcpdump -i eth0 port 80             # Only HTTP traffic
tcpdump -i eth0 host 192.168.1.100  # Traffic to/from host
tcpdump -i eth0 -w capture.pcap     # Save to file (open in Wireshark)
tcpdump -i any -n port 443          # HTTPS on any interface
tcpdump -i eth0 'tcp[tcpflags] & tcp-syn != 0'  # SYN packets

# Wireshark — GUI packet analyzer (install separately)
wireshark
```

### ARP — Address Resolution Protocol
```bash
arp -a                          # Show ARP table (IP → MAC)
arp -n                          # No DNS resolution
ip neigh show                   # Modern ARP table
arp -d 192.168.1.1             # Delete ARP entry
```

---

## 22. Firewalls & Security Groups

### iptables — Linux Firewall
```bash
# View rules
iptables -L                     # List all rules
iptables -L -n -v               # Verbose with numbers
iptables -L --line-numbers      # Show line numbers

# Basic rules
iptables -A INPUT -p tcp --dport 22 -j ACCEPT      # Allow SSH
iptables -A INPUT -p tcp --dport 80 -j ACCEPT      # Allow HTTP
iptables -A INPUT -p tcp --dport 443 -j ACCEPT     # Allow HTTPS
iptables -A INPUT -i lo -j ACCEPT                  # Allow loopback
iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT  # Allow established
iptables -A INPUT -j DROP                           # Drop everything else

# Delete rules
iptables -D INPUT 3                                 # Delete rule #3
iptables -F INPUT                                   # Flush all INPUT rules

# Save rules (Ubuntu/Debian)
iptables-save > /etc/iptables/rules.v4
iptables-restore < /etc/iptables/rules.v4
```

### ufw — Uncomplicated Firewall (Ubuntu)
```bash
ufw status                  # Current status + rules
ufw enable                  # Enable firewall
ufw disable                 # Disable firewall

ufw allow 22                # Allow SSH (port 22 TCP)
ufw allow 80/tcp            # Allow HTTP
ufw allow 443/tcp           # Allow HTTPS
ufw allow ssh               # Allow by service name
ufw allow from 192.168.1.0/24   # Allow from subnet
ufw deny 23                 # Deny Telnet

ufw delete allow 80         # Remove rule
ufw status numbered         # Show with numbers
ufw delete 3                # Delete rule #3

ufw default deny incoming   # Block all incoming (default)
ufw default allow outgoing  # Allow all outgoing (default)

ufw logging on              # Enable firewall logging
```

### firewalld — RHEL/CentOS/Fedora
```bash
systemctl status firewalld
firewall-cmd --state                        # Is firewall running?
firewall-cmd --list-all                     # All current rules

# Zones (public, home, work, internal, trusted, drop)
firewall-cmd --get-active-zones
firewall-cmd --get-default-zone

# Permanent rules (--permanent + reload)
firewall-cmd --permanent --add-service=http
firewall-cmd --permanent --add-service=https
firewall-cmd --permanent --add-service=ssh
firewall-cmd --permanent --add-port=8080/tcp
firewall-cmd --permanent --remove-service=http

firewall-cmd --reload               # Apply permanent rules

# Runtime rules (lost on restart without --permanent)
firewall-cmd --add-port=3000/tcp
```

### Cloud Security Groups (AWS/GCP/Azure)
```
Security Groups are virtual firewalls for cloud instances.

Inbound rules example:
┌──────────────────────────────────────────────────────────┐
│  Type   │ Protocol │ Port  │ Source          │ Action    │
├──────────────────────────────────────────────────────────┤
│  SSH    │  TCP     │  22   │  My IP only     │  Allow    │
│  HTTP   │  TCP     │  80   │  0.0.0.0/0      │  Allow    │
│  HTTPS  │  TCP     │  443  │  0.0.0.0/0      │  Allow    │
│  Custom │  TCP     │  8080 │  10.0.0.0/8     │  Allow    │
│  All    │  All     │  All  │  0.0.0.0/0      │  DENY     │
└──────────────────────────────────────────────────────────┘

Best Practices:
✓ Allow SSH only from your IP (not 0.0.0.0/0)
✓ Use security groups per tier (web, app, db)
✓ DB security group: allow only from app security group
✓ Principle of least privilege
```

---

## 23. Load Balancing & Proxies

### What is a Load Balancer?
A load balancer distributes incoming traffic across multiple servers.

```
                    ┌──────────────┐
Users ──────────────►  LOAD        │──────► Server 1 (192.168.1.10)
                    │  BALANCER    │──────► Server 2 (192.168.1.11)
                    │  (Nginx/HAProxy) ─────► Server 3 (192.168.1.12)
                    └──────────────┘
```

### Load Balancing Algorithms
```
Round Robin      → Request 1→S1, Request 2→S2, Request 3→S3, repeat
Least Connections→ Send to server with fewest active connections
IP Hash          → Same client IP always goes to same server (sticky)
Weighted         → S1 gets 60%, S2 gets 40% based on capacity
Health Check     → Remove unhealthy servers automatically
```

### Nginx as Load Balancer
```nginx
upstream backend {
    server 192.168.1.10:8080 weight=3;   # 3x more traffic
    server 192.168.1.11:8080;
    server 192.168.1.12:8080;
    # least_conn;                        # Uncomment for least connections
    # ip_hash;                           # Uncomment for sticky sessions
}

server {
    listen 80;
    server_name example.com;

    location / {
        proxy_pass http://backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

### Reverse Proxy vs Forward Proxy
```
Forward Proxy:
  Client → [Forward Proxy] → Internet
  Used by: Corporate networks to control outbound traffic

Reverse Proxy:
  Internet → [Reverse Proxy] → Backend Servers
  Used by: Web servers (Nginx, HAProxy, Traefik)

Benefits of Reverse Proxy:
✓ SSL termination (decryption)
✓ Load balancing
✓ Caching
✓ Hide backend server details
✓ WAF (Web Application Firewall)
```

---

## 24. VPN & Tunneling

### What is a VPN?
A VPN (Virtual Private Network) creates an encrypted tunnel over the internet to connect to a private network.

```
Home Network ────encrypted tunnel────► VPN Server ──► Company Network
(192.168.1.x)                         (Public IP)     (10.0.0.x)
```

### Types of VPNs
```
┌──────────────────────────────────────────────────────────┐
│  Type         │  Use Case                               │
├──────────────────────────────────────────────────────────┤
│  Site-to-Site │  Connect two offices/data centers       │
│  Remote Access│  User connects from home to office      │
│  SSL VPN      │  Browser-based VPN access               │
│  IPSec VPN    │  Common enterprise standard             │
│  OpenVPN      │  Open source, flexible                  │
│  WireGuard    │  Modern, fast, minimal                  │
└──────────────────────────────────────────────────────────┘
```

### SSH Tunneling (Port Forwarding)
```bash
# Local Port Forwarding:
# Access remote database locally through SSH
ssh -L 3306:db.internal:3306 user@bastion.example.com
# Now: mysql -h 127.0.0.1 -P 3306 (connects through SSH tunnel)

# Remote Port Forwarding:
# Expose local service through remote server
ssh -R 8080:localhost:3000 user@remote-server.com
# Now: accessing remote-server:8080 reaches local:3000

# Dynamic Port Forwarding (SOCKS proxy):
ssh -D 1080 user@remote-server.com
# Configure browser to use SOCKS5 proxy at localhost:1080
```

---

## 25. Linux Networking Configuration

### Netplan (Ubuntu 18.04+)
```yaml
# /etc/netplan/01-netcfg.yaml

# DHCP configuration:
network:
  version: 2
  renderer: networkd
  ethernets:
    eth0:
      dhcp4: true

# Static IP configuration:
network:
  version: 2
  renderer: networkd
  ethernets:
    eth0:
      dhcp4: no
      addresses:
        - 192.168.1.100/24
      gateway4: 192.168.1.1
      nameservers:
        addresses: [8.8.8.8, 8.8.4.4]
```

```bash
netplan apply               # Apply changes
netplan try                 # Test for 120 seconds (auto-rollback)
netplan generate            # Generate config
```

### NetworkManager (nmcli)
```bash
nmcli device status                                 # Show devices
nmcli connection show                               # Show connections
nmcli connection show "Wired connection 1"          # Detail

# Create static connection
nmcli con add type ethernet con-name myconn ifname eth0 \
  ip4 192.168.1.100/24 gw4 192.168.1.1
nmcli con mod myconn ipv4.dns "8.8.8.8 8.8.4.4"
nmcli con up myconn

# Modify existing
nmcli con mod "Wired connection 1" ipv4.addresses 192.168.1.150/24
nmcli con reload
```

### DNS Configuration in Linux
```bash
# Check current DNS
cat /etc/resolv.conf
resolvectl status                   # systemd-resolved details
resolvectl dns                      # DNS servers per interface

# Set DNS with systemd-resolved
resolvectl dns eth0 8.8.8.8 8.8.4.4

# /etc/nsswitch.conf — name service order
cat /etc/nsswitch.conf
# hosts: files dns myhostname
# files = /etc/hosts checked FIRST
# dns = DNS server (from /etc/resolv.conf)
```

### Network Bonding & Bridging
```bash
# Bonding — multiple NICs act as one (redundancy + throughput)
# Modes: 0=balance-rr, 1=active-backup, 4=802.3ad(LACP)

# Bridging — connect network segments
# Used heavily in: KVM/QEMU VMs, Docker, Kubernetes

# Create bridge (useful for VMs)
ip link add name br0 type bridge
ip link set br0 up
ip link set eth0 master br0
ip addr add 192.168.1.100/24 dev br0
```

---

# ⚙️ PART 3: DEVOPS CONNECTION

---

## 26. Linux + Networking in DevOps Workflows

### How It All Connects
```
┌──────────────────────────────────────────────────────────────────────┐
│                        DEVOPS PIPELINE                               │
│                                                                      │
│  Developer     CI/CD Server    Container Registry   Production       │
│  (Linux)──────►(Jenkins/GH)───►(Docker Hub)────────►(K8s Cluster)   │
│                                                                      │
│  Linux Skills Used:                                                  │
│  ✓ Git on Linux CLI                                                  │
│  ✓ Shell scripts for build automation                                │
│  ✓ File permissions for deployment                                   │
│  ✓ Process management for services                                   │
│  ✓ Logs analysis for debugging                                       │
│                                                                      │
│  Networking Skills Used:                                             │
│  ✓ SSH to deploy and manage servers                                  │
│  ✓ DNS for service discovery                                         │
│  ✓ Load balancers for traffic distribution                           │
│  ✓ Firewall rules for security                                       │
│  ✓ VPN for secure access                                             │
└──────────────────────────────────────────────────────────────────────┘
```

### Linux in Docker & Kubernetes
```bash
# Every Docker container is a Linux process
docker run -it ubuntu /bin/bash     # Linux inside container
docker exec -it mycontainer bash    # Enter running container (SSH alternative)

# Kubernetes is Linux under the hood
kubectl exec -it mypod -- /bin/bash
kubectl logs mypod -f               # Same as tail -f

# Linux namespaces power containers
# Network namespace → container gets its own IP
# PID namespace → container has its own PID 1
# Mount namespace → container has its own filesystem
```

### Essential DevOps Linux Commands Quick Reference
```bash
# Deployment checklist
systemctl status myapp          # Is app running?
journalctl -u myapp -n 50       # Last 50 log lines
df -h                           # Disk space
free -h                         # Memory
ps aux | grep myapp             # Process running?
netstat -tuln | grep 8080       # Port listening?
curl -I http://localhost:8080   # App responding?

# Debugging production issues
tail -f /var/log/nginx/error.log    # Web server errors
journalctl -p err -n 100           # System errors
dmesg | tail -20                   # Kernel messages
sar -u 1 10                        # CPU for 10 seconds
iostat -x 1 5                      # I/O for 5 seconds
```

### Networking in CI/CD
```bash
# Health checks in pipelines
#!/bin/bash
# Wait for service to be ready
MAX_WAIT=60
COUNTER=0
until curl -sf http://localhost:8080/health; do
    if [ $COUNTER -ge $MAX_WAIT ]; then
        echo "Service failed to start!"
        exit 1
    fi
    COUNTER=$((COUNTER + 1))
    sleep 1
done
echo "Service is up!"
```

### Recommended Learning Path
```
WEEK 1-2: Linux Basics
  ✓ Navigation (ls, cd, pwd)
  ✓ File operations (cp, mv, rm)
  ✓ Permissions (chmod, chown)
  ✓ Users & groups

WEEK 3-4: Linux Intermediate
  ✓ Shell scripting
  ✓ Text processing (grep, awk, sed)
  ✓ Process management
  ✓ Systemd services

WEEK 5-6: Networking Basics
  ✓ OSI/TCP-IP model
  ✓ IP addressing & subnetting
  ✓ DNS, HTTP/HTTPS
  ✓ ping, traceroute, netstat, ss

WEEK 7-8: Advanced Topics
  ✓ SSH & key authentication
  ✓ Firewalls (ufw, iptables)
  ✓ Load balancing concepts
  ✓ VPN & tunneling

WEEK 9+: DevOps Tools (Now you're ready!)
  ✓ Docker & Kubernetes
  ✓ CI/CD (Jenkins/GitHub Actions)
  ✓ Ansible (uses SSH!)
  ✓ Terraform (provisions Linux VMs)
  ✓ Prometheus/Grafana (monitoring)
```

### Practice Labs — Hands-On Exercises
```
🔬 LAB 1: Basic Linux Navigation
  - Set up Ubuntu VM (VirtualBox or cloud)
  - Navigate filesystem, create directories
  - Set proper permissions on files

🔬 LAB 2: User & Permission Management
  - Create users and groups
  - Set up sudo access
  - Configure SSH key auth

🔬 LAB 3: Shell Scripting
  - Write a server health check script
  - Automate backup with cron job
  - Parse log files with grep/awk/sed

🔬 LAB 4: Networking Basics
  - Inspect your network config
  - Use ping, traceroute, netstat
  - Capture packets with tcpdump

🔬 LAB 5: Web Server Setup (Full Stack)
  - Install Nginx on Ubuntu
  - Configure firewall (ufw)
  - Set up SSL certificate (Let's Encrypt)
  - Configure load balancing

🔬 LAB 6: Security Hardening
  - Harden SSH config (disable root, password auth)
  - Set up fail2ban
  - Configure firewall rules
  - Set up log monitoring
```

### Free Practice Platforms
```
🆓 Play with Docker   → https://labs.play-with-docker.com
🆓 Katacoda           → https://katacoda.com (Linux scenarios)
🆓 TryHackMe          → https://tryhackme.com (Linux + Networking)
🆓 OverTheWire        → https://overthewire.org (Linux via SSH)
🆓 VirtualBox         → Install Ubuntu VM locally
🆓 AWS Free Tier      → Free EC2 Linux instances (12 months)
🆓 Google Cloud       → Free trial credit
```

---

## 📝 Quick Command Reference Cheatsheet

### Linux Cheatsheet
```bash
# FILES
ls -la          cat file    head/tail file    find / -name x    grep pattern file

# PERMISSIONS
chmod 755 f     chown user:grp f    ls -l

# PROCESSES
ps aux    top    kill PID    systemctl status svc

# USERS
useradd    usermod    passwd    sudo    su

# PACKAGES (Ubuntu)
apt update    apt install    apt remove

# DISK
df -h    du -sh    lsblk    mount    fdisk -l

# TEXT
grep    awk    sed    cut    sort    uniq    wc

# NETWORK
ping    ssh    curl    wget    scp
```

### Networking Cheatsheet
```bash
# INFO
ip addr show    ip route show    ss -tuln    arp -a

# CONNECTIVITY
ping host       traceroute host     mtr host    nc -zv host port

# DNS
dig domain      nslookup domain     host domain

# FIREWALL
ufw allow 80    ufw status    iptables -L -n

# SSH
ssh user@host   ssh-keygen    ssh-copy-id user@host    scp file user@host:path
```

---

*📖 This guide is inspired by KodeKloud, A Cloud Guru, and Linux Foundation training methodologies.*
*🎯 Goal: Give you production-ready Linux & Networking skills for your DevOps journey.*
*🔄 Keep practicing — labs matter more than theory!*
