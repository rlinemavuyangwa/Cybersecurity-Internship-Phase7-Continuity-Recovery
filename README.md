# Phase 7: Business Continuity and Disaster Recovery (BCP/DRP) Plan

## Overview

This repository contains my work for **Phase 7** of the Cybersecurity Internship, focused on developing a robust **Business Continuity and Disaster Recovery (BCP/DRP)** plan, along with implementing and testing backup and recovery solutions using **Bacula**.

The goal of this phase was to ensure the resilience and availability of my cybersecurity lab environment by:

- Creating a comprehensive continuity and recovery plan
- Installing and configuring Bacula backup system
- Testing backup and restore procedures on critical data
- Documenting the entire process with screenshots, configurations, and step-by-step explanations
- Addressing physical security considerations for data protection

---

## Business Continuity and Disaster Recovery (BCP/DRP) Plan Summary

### Executive Summary

This plan establishes procedures to respond to incidents that disrupt key systems, such as Wazuh SIEM, pfSense firewall, OpenCart web server, and the Bacula backup server, aiming to minimize downtime and data loss.

### Critical Assets and Functions

| Asset                | Purpose                                     |
|----------------------|---------------------------------------------|
| Wazuh Server         | Security monitoring and alerting             |
| pfSense Firewall     | Network segmentation and perimeter defense  |
| OpenCart Web Server  | E-commerce platform for testing               |
| Bacula Backup Server | Backup and recovery of system data           |

### Recovery Objectives

| System          | Recovery Time Objective (RTO) | Recovery Point Objective (RPO) |
|-----------------|-------------------------------|--------------------------------|
| Wazuh Server    | 2 hours                       | 15 minutes                     |
| pfSense Firewall| 1 hour                        | 5 minutes                      |
| OpenCart        | 4 hours                       | 30 minutes                    |
| Bacula          | 2 hours                      | 10 minutes                     |

### Recovery Procedures

- Restore services using Bacula backups.
- Restart services and verify operational status.
- Monitor logs and alerts post-recovery.

### Roles and Responsibilities

As a solo lab environment, I undertook all roles:

| Role                | Responsibilities                         |
|--------   ----------|------------------------------------------|
| Incident Handler/me | Activate and manage recovery plan        |
| Backup Operator/me  | Manage Bacula backup and restore jobs    |
| Security Lead/me    | Monitor security alerts and logs post-incident |

---

## Bacula Backup and Restore Procedure

### Installation

- Installed Bacula server components (Director, Storage Daemon, File Daemon) on Kali/Ubuntu VM.
- Configured Bacula to backup critical directories.
- Enabled Bacula services and verified operation.

### Backup Job Configuration

- Created a manual backup job targeting test directories such as `/home/vboxuser/testbackup`.
- Defined FileSets specifying what to back up.
- Scheduled backups and ran manual backup jobs via `bconsole`.

### Testing

- Verified backup job completion status using Bacula console commands.
- Simulated file loss by deleting test files.
- Restored files from backup to a designated restore directory (`/tmp/bacula-restores` or custom location).
- Confirmed file integrity post-restore.

---

## Repository Structure

Phase7_Continuity_Recovery/
│
├── bacula-configs/ # Bacula configuration files
├── docs/ # BCP/DRP plan documents and notes
├── screenshots/ # Screenshots of installation, backup, and restore
│ └── Step3_BackupRestore/ # Evidence of backup and recovery testing
├── README.md # This project overview and documentation


---

## How to Use This Repository

- Review the BCP/DRP plan in the `docs` folder for continuity policies and recovery steps.
- Reference Bacula configurations in `bacula-configs` to replicate backup setups.
- Study screenshots under `screenshots` to follow the process visually.
- Use the backup and restore testing steps to build your own resilience strategies in lab environments.

---

## Contact

For further information or collaboration, please reach out.

---

*Prepared by Rulane Hlongwani as part of the Cybersecurity Internship - Phase 7.*

---

### Notes:

- This project demonstrates practical skills in disaster recovery planning and backup management using open-source tools.
- It reflects hands-on experience in maintaining service availability and data integrity in a virtual lab environment.

