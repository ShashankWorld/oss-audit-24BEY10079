# OSS Audit — VLC Media Player
**Student Name:** Shashank Shekhar Prakash  
**Registration Number:** 24BEY10079  
**Course:** CSE0002 — Open Source Software | VIT Bhopal University  
**Software Audited:** VLC Media Player (LGPL v2.1 / GPL v2)  
**Repository:** `oss-audit-24BEY10079`

---

## About This Project

This repository contains the five shell scripts for the Open Source Software Capstone Project — *The Open Source Audit*. The project audits **VLC Media Player**, examining its origin story (École Centrale Paris, 1996), dual LGPL/GPL license, philosophy, Linux footprint, FOSS ecosystem, and a comparison with proprietary alternatives (Windows Media Player).

# OSS Audit — VLC Media Player
**Student Name:** Shashank Shekhar Prakash  
**Registration Number:** 24BEY10079  
**Course:** CSE0002 — Open Source Software | VIT Bhopal University  
**Software Audited:** VLC Media Player (LGPL v2.1 / GPL v2)  
**Repository:** `oss-audit-24BEY10079`

---

## About This Project

This repository contains the five shell scripts for the Open Source Software Capstone Project — *The Open Source Audit*. The project audits **VLC Media Player**, examining its origin story (École Centrale Paris, 1996), dual LGPL/GPL license, philosophy, Linux footprint, FOSS ecosystem, and a comparison with proprietary alternatives (Windows Media Player).

---

## Repository Contents

| File | Description |
|------|-------------|
| `script1_system_identity.sh` | Displays system info: VLC version, distro, kernel, uptime, user, and LGPL/GPL license details |
| `script2_package_inspector.sh` | Checks if a FOSS package is installed, shows version/metadata, and prints a philosophy note (case statement) |
| `script3_disk_permission_auditor.sh` | Audits system directories and VLC-specific paths: permissions, ownership, and disk usage using a for loop |
| `script4_log_analyzer.sh` | Reads a log file line by line, counts keyword matches, and displays the last 5 matches |
| `script5_manifesto_generator.sh` | Interactively generates and saves a personalised open-source philosophy statement |
| `README.md` | This file |

The project report PDF is submitted separately via the VITyarthi portal.

---

## Environment Requirements

- **OS:** Ubuntu 22.04 LTS or any Debian-based Linux  
- **Shell:** Bash (version 4.0+)  
- **Dependencies:** `vlc`, `uname`, `whoami`, `uptime`, `dpkg`, `apt-cache`, `ls`, `du`, `grep`, `awk`, `cut`, `date`  
  - Install VLC using:  
    ```bash
    sudo apt install vlc
    ```
- **Permissions:** Script 4 may require `sudo` to read `/var/log/syslog`

---

## Setup Instructions

### Step 1 — Clone the repository
```bash
git clone https://github.com/ShashankWorld/oss-audit-24BEY10079.git
cd oss-audit-24BEY10079

### Step 2 — Make all scripts executable
```bash
chmod +x *.sh
```

---

## Running Each Script

### Script 1 — System Identity Report
Displays system info and VLC license details.
```bash
./script1_system_identity.sh
```
**Expected output:** VLC version, distribution name, kernel, uptime, user info, date/time, and LGPL v2.1/GPL v2 license statement.

---

### Script 2 — FOSS Package Inspector
Checks if a package is installed and prints a philosophy note.
```bash
# Inspect the vlc package (default)
./script2_package_inspector.sh

# Inspect a specific package
./script2_package_inspector.sh vlc
./script2_package_inspector.sh ffmpeg
./script2_package_inspector.sh python3
```
**Expected output:** Package install status, version, and a philosophy note about the package.

---

### Script 3 — Disk and Permission Auditor
Audits system directories and VLC-specific installation paths.
```bash
./script3_disk_permission_auditor.sh
```
**Expected output:** Formatted table of directories with permissions, owner, group, and size. Also checks `/usr/bin/vlc`, `/usr/lib/vlc/plugins`, `/usr/share/vlc`, and `~/.config/vlc`.

---

### Script 4 — Log File Analyzer
Reads a log file and counts keyword matches.
```bash
# Analyse syslog for 'vlc' entries (default)
sudo ./script4_log_analyzer.sh /var/log/syslog vlc

# Search for codec/audio/video events
sudo ./script4_log_analyzer.sh /var/log/syslog audio

# Custom keyword
sudo ./script4_log_analyzer.sh /var/log/syslog error
```
**Expected output:** Match count and the last 5 matching lines.

> **Note:** May require sudo or `adm` group membership: `sudo usermod -aG adm $USER`

---

### Script 5 — Open Source Manifesto Generator
Interactive — asks three questions and saves a personalised manifesto.
```bash
./script5_manifesto_generator.sh
```
**Follow the prompts:**
1. Enter a tool you use every day (e.g., `VLC`, `bash`, `git`)
2. Enter one word for what software freedom means (e.g., `choice`, `control`)
3. Enter something you would build and share (e.g., `a music visualiser`)

**Expected output:** A manifesto printed to the terminal and saved as `manifesto_[yourusername].txt`.

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| `Permission denied` on script | Run `chmod +x scriptname.sh` |
| `vlc: command not found` | Install with `sudo apt install vlc` |
| Log file not found (Script 4) | Script auto-detects fallbacks; or try `./script4_log_analyzer.sh /var/log/syslog error` |
| `dpkg: not found` (Script 2) | Replace `dpkg -l` with `rpm -qa` for RPM-based systems |
| Script outputs nothing | Ensure Bash is your shell: `echo $SHELL` should show `/bin/bash` |

---

## License

These scripts are written for educational purposes as part of the VIT Bhopal OSS course. They may be freely used and modified.

---

*VIT Bhopal University | CSE0002 — Open Source Software | Capstone Project*

