# Active Directory & Group Policy Security Lab (`robytech.local`)

A hands-on enterprise Active Directory home lab built in VirtualBox to practice domain architecture, identity and access management (IAM), Group Policy hardening, and SIEM log monitoring.

---

## Project Overview

This lab simulates a small corporate Windows domain (`robytech.local`) designed around least privilege and centralized administration. The goal was to build an Active Directory environment from scratch, structure Organizational Units (OUs) and security groups by department, enforce security baselines with Group Policy Objects (GPOs), and verify security events in Wazuh SIEM.

### Skills Demonstrated
- **Active Directory Administration:** Domain Controller setup, OU hierarchy design, user lifecycle, and Role-Based Access Control (RBAC)
- **Group Policy Management (`gpmc.msc`):** Password/lockout baselines, advanced audit policies, and endpoint restrictions
- **Authentication Hardening:** Kerberos pre-authentication controls, service account hygiene, and least-privilege access
- **Networking & Virtualization:** VirtualBox isolated Host-Only networking (`192.168.56.0/24`) with NAT internet access
- **Security Monitoring (SIEM):** Connecting Windows Server and Ubuntu endpoints to Wazuh for centralized event visibility

---

## Lab Architecture

| Virtual Machine | Role | Network / IP | Notes |
|---|---|---|---|
| **Windows Server** | Domain Controller (`robytech.local`) | `192.168.56.x` | AD DS, DNS, Group Policy Management, Wazuh Agent |
| **Windows 11 (`win-guest`)** | Domain-Joined Workstation | `192.168.56.x` | Used to test user logins and verify GPO enforcement |
| **Wazuh SIEM (v4.14.8)** | Log Collection & Alerting | `192.168.56.x` | Monitors active agents on Windows Server and Ubuntu |
| **Ubuntu (`Ubuntu-target`)** | Linux Endpoint | `192.168.56.x` | Wazuh Agent active for cross-platform monitoring |

**Network Design:** Each VM uses a dual-adapter setup in VirtualBox — **Adapter 1 (NAT)** for updates/internet and **Adapter 2 (Host-Only, `vboxnet0`)** for isolated internal lab traffic.

---

## Active Directory Structure

Users, computers, and service accounts are organized under a custom `RobyTech` OU so Group Policies can be targeted cleanly by department without modifying default containers.

```text
robytech.local
└── RobyTech
    ├── Departments
    │   ├── IT
    │   ├── Operations
    │   ├── HR
    │   ├── Finance
    │   └── Sales
    ├── Groups
    │   ├── IT-Admins
    │   ├── HR-Staff
    │   ├── Finance-Staff
    │   ├── Sales-Staff
    │   ├── Operations-Staff
    │   └── All-Employees
    ├── Computers
    └── ServiceAccounts
       └── SQL Service
