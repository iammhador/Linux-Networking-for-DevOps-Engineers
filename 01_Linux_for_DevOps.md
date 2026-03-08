# 🐧 COURSE 1: LINUX FOR DEVOPS ENGINEERS
*A Complete, In-Depth Offline Study Guide*

Welcome to Course 1. Here we explore the beating heart of the DevOps ecosystem: **Linux**.
Instead of just showing you commands, this guide focuses heavily on **Why**, **How**, and **Where** we use these concepts in real-world DevOps pipelines.

---

## 1. Introduction to Linux

### What actually is Linux?
Linux is technically just a **kernel**—the core software that sits between the hardware of your machine (CPU, RAM, Disks) and the applications you want to run. When we say "Linux", we usually mean a "Linux Distribution" (like Ubuntu or CentOS), which is the Linux kernel bundled with utilities, a shell, a package manager, and sometimes a graphical interface.

### Why do we need it?
Windows and macOS are great for personal computers, but they are heavy, consume a lot of resources for their graphical interfaces (GUI), require costly licensing, and are incredibly hard to automate via scripts reliably at scale.
Linux operates flawlessly via the **Command Line Interface (CLI)**. It can run on a toaster, a tiny Raspberry Pi, or a massive 128-core AWS server.

### How does it solve the problem? / Real World Use Case
Imagine you need to deploy 500 web servers in AWS for Black Friday traffic.
If you use Windows: You'd pay thousands in licenses, script complex PowerShell commands, and give up GBs of RAM just to render the desktop environment on the server.
If you use Linux: You write a simple 10-line bash script (or use Terraform/Ansible), tell AWS to launch 500 Ubuntu VMs, and since they have no GUI, almost 100% of the server's RAM goes directly to serving web traffic.

### The DevOps Perspective 🚀
*   **Docker & Kubernetes:** Both are fundamentally built on top of unique Linux kernel features called `cgroups` (control groups) and `namespaces`. You **cannot** truly master Kubernetes without understanding how the Linux kernel isolates processes.
*   **Automation:** Everything in Linux is a file or a command. This means everything can be automated. DevOps is all about automation.
*   **Cloud Native:** When you deploy an EC2 instance in AWS, an AKS cluster in Azure, or a Cloud Run service in GCP—you are deploying onto Linux.

---

## 2. Linux File System

### How it works (The FHS)
Windows uses drive letters (`C:\`, `D:\`). Linux uses a **single unified tree structure** starting at the Root directory, designated by a forward slash `/`. Everything—even secondary hard drives, network drives, or USB sticks—is attached (mounted) to a folder inside this single tree. This is called the Filesystem Hierarchy Standard (FHS).

### Why we need it
This unified structure provides extreme consistency. Scripts know exactly where to find configurations (`/etc/`), where to write temporary files (`/tmp/`), and where to log output (`/var/log/`).

### Critical Directories for DevOps
1.  `/etc/` — **The Brains.** Every system-wide configuration file lives here. If you need to change how Nginx runs, or how SSH allows logins, you edit a file in `/etc/`.
2.  `/var/log/` — **The Black Box.** When your server crashes, or your application fails to start, the very first place you look is here.
3.  `/tmp/` — **The Scratchpad.** A directory where any user can write files. Crucially, *this directory is often wiped completely when the server reboots*. Do not store important data here.
4.  `/dev/` — **The Hardware.** In Linux, "Everything is a file". Want to write directly to a hard drive? You write data to `/dev/sda`.
5.  `/home/` vs `/root/` — Normal users get a folder in `/home/username/`. The God-mode user (root) gets their own private home directory at `/root/`.

### The DevOps Perspective 🚀
When you mount a volume into a Docker container, you are mapping a folder from the host's Ext4 filesystem into the container's isolated filesystem tree. Understanding where applications default to looking for configurations (`/etc/nginx/nginx.conf`) is critical when you need to inject custom configuration via Kubernetes ConfigMaps.

---

## 3. Working with Files & Directories

### Command Line Navigation
*   `pwd` (Print Working Directory): Your map. Find out exactly where you are.
*   `ls` (List): Show me what is in this room.
    *   *DevOps Pro-tip:* Always use `ls -la`. The `-a` flag shows "hidden" files (files starting with `.`, like `.env` or `.git`), which are heavily used in modern configuration. The `-l` gives you a detailed list so you can see file sizes and permissions.
*   `cd` (Change Directory): Move to a different room.

### Manipulating Files
*   `touch`: Creates an empty file. In DevOps, this is often used simply to "flag" that a process is running (e.g., `touch /tmp/backup_running.lock`).
*   `cat`: Dumps the entire contents of a file to your screen. Great for small files, terrible for 10,000-line logs.
*   `tail -f`: **CRITICAL DEVOPS TOOL.** Meaning "Follow the tail". It prints the end of a file to the screen, and keeps the stream open, printing new lines as they are added in real-time. This is how you watch application logs live.

### Archiving (tar)
Linux doesn't heavily rely on `.zip`. It relies on `.tar.gz`.
*   `tar -czvf archive.tar.gz /folder_to_compress/`
    *   `c` = create, `z` = use gzip compression, `v` = verbose (show me what you're doing), `f` = filename follows.
*   `tar -xzvf archive.tar.gz`
    *   `x` = extract.

### The DevOps Perspective 🚀
When writing CI/CD pipelines (like GitHub Actions or Jenkins), you don't have a file explorer. You have to move built binaries (`mv`), copy configuration modules (`cp -r`), compress artifacts (`tar`), and read testing logs (`tail`) purely via these command-line tools.

---

## 4. File Permissions & Ownership

### How does it work?
In Linux, security is baked into the filesystem. Every single file and directory has a defined **Owner User** and an **Owner Group**.
For every file, you define three sets of permissions:
1.  What the **Owner** can do.
2.  What the **Group** members can do.
3.  What **Others** (everyone else on the server) can do.

The permissions themselves are: Read (`r` = 4), Write (`w` = 2), and Execute (`x` = 1).

### The Math (Octal Notation)
You add the numbers up.
*   Read (4) + Write (2) + Execute (1) = 7 (Full Power)
*   Read (4) + Write (2) = 6 (Can edit, but can't run it as a script)
*   Read (4) = 4 (Can only read)

When you see `chmod 755 file.sh`:
*   Owner = 7 (Full Power)
*   Group = 5 (Read 4 + Execute 1 = 5)
*   Others = 5 (Read 4 + Execute 1 = 5)

### Why we need it
It stops the Web Server application (Nginx) from accidentally (or maliciously) overwriting critical system configuration files.

### The DevOps Perspective 🚀
This is the root cause of 50% of deployment failures. "Application failed to start". Why? Because you created the deployment script as the `root` user, but the web service runs as the `www-data` user, and therefore lacks the `Read` permission to access the code!
Understanding `chown` (change owner) and `chmod` (change permissions) is how you fix "Permission Denied" errors in CI/CD runners and Docker persistent volumes.

---

## 5. Users & Groups Management

### How does it work?
Linux is fundamentally a multi-user environment. A single powerful server can host 50 different users simultaneously, all logged in via SSH.
*   **UID (User ID) / GID (Group ID):** Linux doesn't actually care about names like "john" or "devops_team". Under the hood, it converts these to numbers (e.g., UID 1000).
*   **root (UID 0):** The God user. Bypasses all permissions. Can delete the entire operating system with a single keystroke.

### How to use it safely (`sudo`)
**NEVER log in as root.**
Instead, log in as a normal user (like `ubuntu` or `ec2-user`), and when you need God-powers for a specific command, prefix it with `sudo` (SuperUser DO). We configure who is allowed to use `sudo` inside the `/etc/sudoers` file.

### The DevOps Perspective 🚀
*   **Service Accounts:** In DevOps, we don't just make users for humans. We make accounts for applications. We create a user named `jenkins`, or `postgres`, or `nginx`. These users are given `nologin` shells (meaning a human cannot SSH in as them), and they exist solely so the application has an identity that we can restrict permissions on.
*   **Docker Security:** If you don't declare a `USER` in a Dockerfile, the container runs as `root`. If a hacker compromises your container, they are running as `root`. Best practice is to create a limited user inside the Dockerfile and run the app as that restricted user.

---

## 6. Package Management

### How does it work?
In Windows, you go to a website, download an `.exe`, double-click it, click 'Next' ten times, and hope it doesn't install a toolbar.
Linux pioneered the "App Store" concept decades before Apple. Programs are bundled into "packages" (like `.deb` on Ubuntu, `.rpm` on CentOS). A **Package Manager** (like `apt` or `yum`) handles downloading the software from official trusted repositories, verifying its cryptographic signature, installing it, and downloading any dependencies (other software it relies on) automatically.

### Why we need it
It provides extreme consistency, security, and scriptability. A package manager tracks exactly what files were installed for every application, meaning uninstallation is clean. Updates can be pushed out system-wide (`apt upgrade`) globally securing the entire OS against zero-day vulnerabilities in minutes.

### The DevOps Perspective 🚀
*   **Infrastructure as Code (IaC):** Ansible playbooks and Terraform scripts rely heavily on `apt` or `yum` to guarantee that fresh servers boot up with the correct versions of Nginx, Docker, or Postgres.
*   **Docker Images:** When you build a Docker `Dockerfile`, the very first lines are almost always `RUN apt-get update && apt-get install -y <package>`. If you don't understand how `apt` works and caches data, your Docker images will be massively bloated and slow to build.

---

## 7. Process Management

### How does it work?
A program sitting on a disk is just a binary file. When you ask Linux to run it, it gets loaded into RAM and becomes a **Process**. Every single process is assigned a unique number: the **Process ID (PID)**.

### Tools to View
*   `ps aux`: Takes a snapshot of every running process on the system right now.
*   `top` (or `htop`): A real-time, self-updating dashboard showing CPU and RAM usage for every process.
*   `kill <PID>`: Gracefully ask a process to stop.
*   `kill -9 <PID>`: Tell the kernel to brutally terminate the process right this second without giving it a chance to save state.

### Why we need it
A physical server has finite CPU and RAM. When the CPU hits 100%, everything collapses. Process management tools are the diagnostics DevOps engineers use to find memory leaks, runaway scripts, or zombie applications that have frozen but are still hoarding RAM.

### The DevOps Perspective 🚀
If a service like Nginx hangs, a junior engineer reboots the server. A senior DevOps engineer runs `htop`, finds the PID of the hung Nginx worker thread, runs `kill -15 <PID>` to kill ONLY the frozen thread, letting the master Nginx process spin up a fresh worker, achieving zero-downtime recovery. Furthermore, Kubernetes probes rely completely on checking if specific PIDs are healthy inside containers.

---

## 8. Shell Scripting (Bash)

### How does it work?
Bash scripting is simply taking the commands you would type manually in the terminal (like `cd`, `ls`, `mkdir`, `cp`) and putting them into a text file so they run automatically in sequence. It introduces logic like `if/else` statements, loops (`for`, `while`), and variables to standard terminal commands.

### Why we need it
To eliminate human error and toil. If a task takes five minutes but you do it every day, you are wasting 30 hours a year. A 10-line bash script turns that into 0 hours.

### Real World Use Case
Creating a backup routine. You write a script that compresses the `/var/www/html` folder using `tar`, securely copies (`scp`) it to a backup server, and checks the `$?` variable (which holds the exit status: 0 for success, >0 for failure) to see if the copy succeeded. If it failed, it sends an alert to Slack.

### The DevOps Perspective 🚀
Bash is the ultimate "duct tape" of DevOps. CI/CD platforms like GitHub Actions or GitLab CI? They are essentially just glamorous wrappers that execute Bash scripts on remote servers. Learning Kubernetes or Terraform without knowing Bash is like trying to build a house without knowing how to use a hammer. It's the unifying tool across all platforms.

---

## 9. Text Processing Tools (grep, awk, sed)

### How does it work?
Unix philosophy dictates that tools should output pure text, so that the output of one tool can be piped directly into the input of another.
1.  `grep`: Search tool. Pull out only the lines that contain a specific word or pattern.
2.  `awk`: Column manager. Splits text by spaces or delimiters, allowing you to manipulate specific columns (Fields).
3.  `sed`: Stream editor. Finds text and automatically replaces it.

### Why we need it
A busy web server creates access logs with millions of lines. You physically cannot open it in a text editor to look for a bug. `grep` can scan a 2GB log file in three seconds and return only the lines featuring the word "ERROR".

### Real World Use Case
*   `cat /var/log/nginx/access.log | grep "404"`: Show me all missing page errors.
*   `cat /etc/passwd | awk -F: '{print $1}'`: Show me a list of all users on this server without showing their encrypted password hashes or group IDs.
*   `sed -i 's/80/8080/g' /etc/nginx/nginx.conf`: Find the port 80 configuration and instantly change it to port 8080.

### The DevOps Perspective 🚀
During a production outage, the speed at which you can parse logs dictates the speed at which you can restore service to users. `grep`, `awk`, and `sed` are the scalpel tools that DevOps engineers use to perform surgery on broken JSON configurations, corrupted log files, and malformed database dumps.

---

## 10. Storage & Disk Management

### How does it work?
Disks are physical raw storage devices (like `/dev/sda`). Before you can put files on them, two things must happen:
1.  **Partitioning:** Slicing the disk into chunks (`fdisk` or `parted`).
2.  **Formatting:** Writing a table of contents to the chunk so the OS knows how to store data on it (creating a filesystem like `ext4` or `xfs`).

Once it's formatted, you **Mount** the partition to a folder in the Linux directory tree (e.g., `mount /dev/sda1 /mnt/data`).

### Logical Volume Management (LVM)
Instead of rigidly locking partitions to specific disks, LVM abstracts this. It lets you take three 1TB physical hard drives, pool them into one virtual 3TB drive, and carve out flexible volumes. If you run out of space, you buy a new drive, slot it in, and dynamically expand your storage with zero downtime.

### The DevOps Perspective 🚀
*   **Cloud Volumes (EBS, Persistent Volumes):** When you request 100GB of storage in AWS for your database, you attach an EBS volume. It shows up in Linux completely blank as `/dev/nvmeXn1`. You, the DevOps engineer, must write the automation that formats it to `ext4` and mounts it to `/var/lib/postgresql`, ensuring it happens reliably on every boot via `/etc/fstab`.
*   **Kubernetes Storage:** PVCs (Persistent Volume Claims) in Kubernetes are literally just automating the process of creating elastic cloud disks, formatting them, and mounting them into the pod namespaces.

---

## 11. Environment Variables & Shell Config

### How does it work?
An Environment Variable is a dynamic-named value that can affect the way running processes will behave on a computer. In Linux, they are usually strictly uppercase words like `PATH`, `USER`, or `PWD`.
When you type `python` in your terminal and press enter, how does Linux know where the `python` binary actually is? It looks at your `$PATH` variable, which is just a list of directories separated by colons (e.g., `/usr/bin:/bin:/usr/local/bin`). It searches each folder in order until it finds the binary.

### Shell Configurations
When you log in, Linux runs a setup script (usually `~/.bashrc` or `~/.profile`). This is where you configure aliases (`alias k='kubectl'`) and export permanent environment variables so they persist across reboots.

### The DevOps Perspective 🚀
**This is the cornerstone of 12-Factor App architecture.** Hardcoding database passwords inside your Python code is a massive security risk. Instead, your Python code should say: `DB_PASSWORD = os.getenv("DB_PASSWORD")`.
Then, when you deploy the app, you inject the actual password into the environment via a Kubernetes Secret, Docker Compose's `.env` file, or AWS Parameter Store. Understanding how a parent process (like Docker) passes environment variables down to its child processes (your application) is mission-critical.

---

## 12. Systemd & Services

### How does it work?
`systemd` is the "mother of all processes." When a Linux server boots, the first thing the kernel starts is `systemd` (PID 1). Then, `systemd` is responsible for starting absolutely everything else: networking, the SSH server, cron, your database, your web servers.

### Using systemctl
You interact with `systemd` using the `systemctl` command.
*   `systemctl start nginx`: Runs the Nginx binary.
*   `systemctl enable nginx`: Tells systemd, "When this server reboots, start Nginx automatically so I don't have to."
*   `systemctl status nginx`: Shows you if the service is running, and prints the last few log lines.

### Creating a Custom Service
You can tell `systemd` to manage your custom NodeJS app by creating a text file in `/etc/systemd/system/myapp.service`. You specify `ExecStart=/usr/bin/node /opt/myapp/app.js` and `Restart=always`.

### The DevOps Perspective 🚀
Before Docker took over the world, DevOps heavily relied on writing `systemd` unit files using Ansible to ensure applications run consistently. Even today, the Docker daemon itself runs as a `systemd` service! If Docker crashes on a host node, Kubernetes cannot save you; you need `systemd` configured to automatically `Restart=on-failure` to bring Docker back online.

---

## 13. Cron Jobs & Scheduling

### How does it work?
Cron is a time-based job scheduler. You create a simple text table (a `crontab`) that dictates exactly when a command should run.

### The Syntax (Minute Hour Day(Month) Month Day(Week))
`* * * * * command`
*   `0 * * * *`: Run at minute zero (top of every hour).
*   `0 2 * * *`: Run at 2:00 AM every single day.
*   `0 0 * * 0`: Run at midnight on Sunday (0).

### The DevOps Perspective 🚀
Cron is the original automation tool. We use it to trigger nightly database backups, rotate logs out of `/var/log` so the disk doesn't fill up, or run automated security scans. In a modern Kubernetes architecture, you will eventually outgrow local cron and transition these exact same concepts to `CronJob` API resources in Kubernetes—but the underlying logic and syntax remain identical.

---

## 14. Logs & Monitoring

### How does it work?
In Linux, logs traditionally go to `/var/log/`. Because writing logs endlessly will eventually consume 100% of the disk and crash the server, Linux uses a tool called `logrotate` to take yesterday's massive log file, zip it up, save it, and create a fresh empty log file for today (and delete logs older than say, 14 days).

### journalctl
Because `systemd` manages all services, it captures all their output (STDOUT/STDERR) using its own logging tool called `journald`. You read these logs using `journalctl`.
*   `journalctl -u nginx`: Show me all logs for Nginx.
*   `journalctl -u nginx -f`: Follow the logs live as they happen.

### The DevOps Perspective 🚀
A single microservice application might span 50 servers. You cannot SSH into 50 servers to run `tail -f` to find an error. Modern DevOps uses tools like Filebeat, Fluentd, or Promtail to automatically harvest all Linux logs and ship them to a centralized dashboard (Datadog, Splunk, ElasticSearch, or Grafana Loki). But when the harvesting agent breaks, you must know how to SSH in and read the raw logs.

---

## 15. SSH & Remote Access

### How does it work?
Secure Shell (SSH) is how you access a remote Linux server cryptographically encrypted.
While you *can* use passwords, the standard mechanism is **Asymmetric Key Cryptography**.
You use `ssh-keygen` to create a pair of keys:
1.  **Private Key (`id_rsa` or `.pem`):** The master key. Never given to anyone. Kept on your laptop.
2.  **Public Key (`id_rsa.pub`):** The lock. Given to any server you want to access.

You install the Public Key into a server's `~/.ssh/authorized_keys` file. When you try to connect (`ssh user@ip`), the server sends a cryptographic puzzle that can ONLY be solved by the Private Key. If your laptop solves it, you are granted access immediately without a password.

### Port Forwarding (SSH Tunneling)
SSH can also be used as a proxy. If a database is hidden deep inside a private network, but you can SSH into a "Bastion Host" that can see the database, you can bind the remote database port securely over SSH to your `localhost`.

### The DevOps Perspective 🚀
Disabling password authentication inside `/etc/ssh/sshd_config` and forcing Public Key Authentication is **Security Rule #1** for any cloud server. Every tool from Ansible to Jenkins to Git relies entirely on SSH keys functioning correctly under the hood to deploy code and pull repositories. Without mastering SSH, you cannot do DevOps.

---

> 🎉 **END OF PART 1: LINUX.**
> *Proceed to Part 2 to master how these Linux machines communicate with each other over the network.*
