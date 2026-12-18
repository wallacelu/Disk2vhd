# Disk2vhd Automation — Unattended P2V Disk Backup

![PowerShell](https://shields.io)
![Platform](https://shields.io)
![License](https://shields.io)

A modular PowerShell automation suite for creating unattended Physical-to-Virtual (P2V) system backups using **Microsoft Sysinternals Disk2vhd**. Built for system administrators, homelab enthusiasts, and automated disaster recovery workflows.

## ✨ Features
* **Zero-Touch P2V Backups:** Captures live Windows volumes into `.vhdx` or `.vhd` virtual hard disks using Volume Shadow Copy (VSS) without downtime.
* **Centralized Configuration:** Easily define target drives, network/local output paths, retention policies, and VSS options in `config.txt`.
* **Automated Retention & Cleanup:** Automatically purges outdated virtual disk images via `cleanup-backups.ps1` to prevent storage exhaustion.
* **Task Scheduler Integration:** Deploy recurring daily or weekly backup jobs in one command using `schedule-disk2vhd.ps1`.
* **Monitoring & Health Checks:** Built-in status verification (`test-disk2vhd.ps1`) returning standard exit codes (`0` / `1`) for RMM/monitoring tools.

## 📋 Prerequisites
* **OS:** Windows 10 / Windows 11 / Windows Server 2016+ (x64)
* **PowerShell:** Version 5.1 or later
* **Privileges:** Administrator rights required (for VSS snapshot creation)
* **Dependency:** Official `disk2vhd64.exe` from [Microsoft Sysinternals](https://microsoft.com) (auto-downloaded or placed locally)

## 📁 Repository Structure
```text
├── backup-disk2vhd.ps1     # Main script for executing unattended VHD/VHDX snapshots
├── schedule-disk2vhd.ps1   # Registers a recurring Windows Scheduled Task
├── cleanup-backups.ps1     # Enforces retention policy and removes old VHDX images
├── test-disk2vhd.ps1       # Health check script for RMM/monitoring (Exit 0 or 1)
├── common.ps1              # Shared helpers (logging, free-space check, config loader)
├── config.txt              # User-editable backup targets, paths, and flags
├── README.md               # Project documentation
└── LICENSE                 # MIT License
```

## 🚀 Quick Start

1. **Clone the repository** (or download from [Releases](https://github.com)):
   ```powershell
   git clone https://github.com
   cd disk2vhd-automation
   ```

2. **Customize `config.txt`** to specify which drives to capture (e.g., `C:`) and where to save the `.vhdx` image.

3. **Open PowerShell as Administrator** and run the desired script:
   ```powershell
   # Run an immediate P2V backup
   .\backup-disk2vhd.ps1

   # Configure an automated Windows Scheduled Task
   .\schedule-disk2vhd.ps1

   # Clean up old backup images based on retention days
   .\cleanup-backups.ps1

   # Verify last backup status
   .\test-disk2vhd.ps1
   ```

> **Note:** If script execution is restricted on your system, allow it for the current session before running:
> ```powershell
> Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope Process
> ```

## ⚠️ Disclaimer
Creating full-volume `.vhdx` snapshots requires significant free disk space and relies on Windows Volume Shadow Copy Services (VSS). Always verify your backup images by mounting them or booting in Hyper-V before relying on them for disaster recovery. Use at your own risk.

## 📄 License
This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.
