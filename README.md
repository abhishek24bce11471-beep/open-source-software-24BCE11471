# open-source-software-24BCE11471
oss project
# Open Source Audit Capstone Project

**Course:** Open Source Software (OSS NGMC)
**Institution:** VITyarthi

---

## 👤 Student Information

**Name:** Abhishek Sharma
**Registration Number:** 24BCE11471
**Selected Software:** Apache HTTP Server
**Execution Platform:** Ubuntu Linux

---

## 📁 Repository Structure

```
VITYA/
├── report/
│   └── oss_audit_24BCE11471_abhishek_sharma.pdf
├── scripts/
│   ├── 01_system_identity_report.sh
│   ├── 02_foss_package_inspector.sh
│   ├── 03_disk_permission_auditor.sh
│   ├── 04_log_file_analyzer.sh
│   ├── 05_open_source_manifesto_generator.sh
│   └── manifesto_*.txt
├── screenshots/
│   ├── script1.png
│   ├── script2.png
│   ├── script3.png
│   ├── script4.png
│   └── script5.png
├── .gitignore
└── README.md
```

---

## 🎯 Project Overview

This project focuses on analyzing **Apache HTTP Server**, one of the most widely used open-source web servers. The audit covers both technical aspects (Linux integration, system behavior) and conceptual understanding (open-source philosophy, licensing, ecosystem).

Along with the report, five shell scripts have been developed to demonstrate practical Linux and Bash scripting skills.

---

## ⚙️ Requirements

The project is tested on **Ubuntu Linux** with the following tools:

* bash
* coreutils (uname, whoami, uptime, date, du, cut)
* grep
* awk
* dpkg / apt
* systemctl (systemd)
* Apache HTTP Server (`apache2`)

---

## 🚀 Setup Instructions

Open terminal and navigate to your project directory.

### 1. Update and Install Packages

```bash
sudo apt update
sudo apt install -y apache2 git grep gawk coreutils curl
```

### 2. Start and Enable Apache

```bash
sudo systemctl enable --now apache2
sudo systemctl status apache2
```

### 3. Make Scripts Executable

```bash
chmod +x scripts/*.sh
```

---

## ▶️ Running the Scripts

Run scripts in the following order:

```bash
./scripts/01_system_identity_report.sh
./scripts/02_foss_package_inspector.sh apache2
./scripts/03_disk_permission_auditor.sh

# Generate some log entries
curl -I http://localhost
curl -I http://localhost/nonexistent

./scripts/04_log_file_analyzer.sh /var/log/apache2/access.log GET
./scripts/04_log_file_analyzer.sh /var/log/apache2/error.log error

./scripts/05_open_source_manifesto_generator.sh
```

⚠️ If you face permission issues while reading logs:

```bash
sudo ./scripts/04_log_file_analyzer.sh /var/log/apache2/error.log error
```

---

## 📜 Script Descriptions

### 🔹 Script 1 — System Identity Report

Displays key system details such as OS name, kernel version, logged-in user, uptime, and current date/time. Also includes a short note about Linux licensing.

**Concepts used:** variables, command substitution, formatted output

---

### 🔹 Script 2 — FOSS Package Inspector

Checks if a given package (like apache2) is installed. If present, it prints package details and displays a short description using a case statement.

**Concepts used:** if-else, case statement, dpkg queries, grep

---

### 🔹 Script 3 — Disk and Permission Auditor

Analyzes important directories and displays their size, ownership, and permissions. It also checks Apache configuration directories.

**Concepts used:** loops, du, ls -ld, awk/cut

---

### 🔹 Script 4 — Log File Analyzer

Reads log files and counts how many times a keyword appears. It also prints the last few matching lines and handles empty file cases.

**Concepts used:** while-read loop, conditionals, counters, arguments

---

### 🔹 Script 5 — Open Source Manifesto Generator

Collects user input and generates a personalized open-source statement saved as a text file.

**Concepts used:** read input, string formatting, file output, date

---

## 🧪 Testing Steps (Ubuntu)

### Verify OS

```bash
lsb_release -a
```

### Check Apache Service

```bash
ps aux | grep apache2
systemctl status apache2
```

### Generate Log Data

```bash
curl -I http://localhost
curl -I http://localhost/nonexistent
```

Then run all scripts sequentially and capture screenshots.

---

## 📸 Screenshots

All execution outputs are captured and stored in the `screenshots/` folder as proof:

* Script 1 output
* <img width="866" height="629" alt="Screenshot from 2026-04-01 22-19-00" src="https://github.com/user-attachments/assets/9437f032-8321-46a9-a0d4-8294efa7b88a" />

* Script 2 output
* <img width="866" height="629" alt="Screenshot from 2026-04-01 22-18-26" src="https://github.com/user-attachments/assets/781b21bd-dd24-4a75-9637-7eaad5ccfcff" />

* Script 3 output
* <img width="866" height="629" alt="Screenshot from 2026-04-01 22-19-39" src="https://github.com/user-attachments/assets/dad28c54-0b9e-4259-935e-ded0cc8d77ce" />

* Script 4 output
* <img width="866" height="629" alt="Screenshot from 2026-04-01 22-20-04" src="https://github.com/user-attachments/assets/f3a00262-b97b-47d0-9e32-a474590f5333" />

* Script 5 output
* <img width="866" height="629" alt="Screenshot from 2026-04-01 22-23-52" src="https://github.com/user-attachments/assets/a3a26b43-70ac-41db-bef4-04550297007b" />


---

## ✅ Final Note

This project demonstrates both theoretical understanding and practical implementation of open-source tools. By working with Apache HTTP Server on Ubuntu, it shows how open-source software integrates with Linux systems and supports real-world applications.

---
