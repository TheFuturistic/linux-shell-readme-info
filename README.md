# TheFuturistic — Linux Shell Scripts Collection

> High-efficiency, minimalistic, automation-ready shell scripts — engineered with TheFuturistic identity.

---

## ⚡ Vision — Why This Repository Exists

TheFuturistic is about **precision, automation, and zero-waste execution**. These shell scripts are built for:

* Lightning-fast workflows
* Real-world system utility
* Clean, readable, future-proof bash code

Whether you're backing up projects, monitoring resources, or downloading assets, this repo represents the **Futuristic engineering mindset** — simple, powerful, and beautifully optimised.

---

## 🚀 Scripts Included

### **1. backup.sh**

> Create timestamped backups of any directory.

**Usage:**

```bash
./backup.sh <source_directory> <backup_directory>
```

**Example:**

```bash
./backup.sh ~/projects ~/backups
```

**Sample Output:**

```
[2025-11-13 14:22:10] Starting backup...
Source: /home/user/projects
Destination: /home/user/backups/projects-20251113-142210
Copying files...
Backup completed successfully!
```

---

### **2. monitor.sh**

> Logs CPU & memory usage every 10 seconds.

**Usage:**

```bash
./monitor.sh [logfile]
```

**Example:**

```bash
./monitor.sh system.log
```

**Sample Output:**

```
[2025-11-13 14:30:00] CPU: 12% | MEM: 48%
[2025-11-13 14:30:10] CPU: 09% | MEM: 47%
[2025-11-13 14:30:20] CPU: 15% | MEM: 49%
```

---

### **3. download.sh**

> Download files using `wget` into an organised directory.

**Usage:**

```bash
./download.sh <url>
```

**Example:**

```bash
./download.sh https://example.com/file.zip
```

**Sample Output:**

```
[+] Downloading: https://example.com/file.zip
[+] Saving to: /home/user/downloads/
[✓] Download completed.
```

---

## 📦 Requirements

* Bash 4.0+
* wget
* awk / top / vmstat (for monitor script)

Make scripts executable:

```bash
chmod +x *.sh
```

---

## 🛠 Installation

```bash
git clone https://github.com/TheFuturistic/<repo-name>.git
cd <repo-name>
chmod +x *.sh
```

---

## 🧩 Directory Structure

```
<repo>/
│
├── backup.sh
├── monitor.sh
├── download.sh
└── README.md
```

---

## 🏷 Badges

![Bash](https://img.shields.io/badge/Bash-4.0%2B-green)
![License](https://img.shields.io/badge/License-MIT-blue)
![Status](https://img.shields.io/badge/Repo-Active-success)

---

## 📜 License

MIT License — simple, free, and open.

---

## ✨ The Futuristic Philosophy

"Tools should be silent allies — predictable, powerful, and always one step ahead."

This repository is built in that spirit.

---
