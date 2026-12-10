# Cybersecurity Home Lab

A hands-on cybersecurity home lab built with VMware Workstation to practice system administration, network security, Active Directory management, and Linux hardening.

## Project Overview

This project consists of an isolated virtual network containing four machines. It was designed to develop practical skills in Windows domain administration, access control, firewall configuration, Linux security, and network testing.

## Project Report

The complete project report is available in two languages:

- 🇬🇧 [Project Report (English, PDF)](docs/Cybersecurity_Home_Lab_revised.pdf)
- 🇫🇷 [Rapport du projet (Français, PDF)](docs/Laboratoire_Cybersecurite_FR.pdf)

## Lab Architecture

| Machine        | Operating System | IP Address      | Role                     |
| -------------- | ---------------- | --------------- | ------------------------ |
| Windows Server | Windows Server   | `192.168.50.20` | Active Directory and DNS |
| Windows 11     | Windows 11       | `192.168.50.40` | Domain workstation       |
| Debian         | Debian Linux     | `192.168.50.30` | Linux server             |
| Kali Linux     | Kali Linux       | `192.168.50.10` | Security testing         |

**Network:** `192.168.50.0/24`  
**Virtual Network:** VMware Host-only (VMnet2)  
**Domain:** `corp.test`  
**Domain Controller:** `server.corp.test`

The lab uses an isolated Host-only network to keep testing separate from the external network.

## Technologies Used

- **Virtualization:** VMware Workstation
- **Windows administration:** Windows Server, Active Directory Domain Services (AD DS), DNS, Group Policy
- **Windows security:** Windows Defender Firewall, Microsoft Defender
- **Linux:** Debian, OpenSSH, UFW
- **Security testing:** Kali Linux, Nmap

## Implemented Configurations

### 1. Active Directory

- Installed and configured Active Directory Domain Services.
- Created the `corp.test` domain.
- Organized users and groups into Organizational Units (IT, Employees, Management, Workstations).
- Created six domain user accounts and three global security groups (`GG_employee`, `GG_it`, `GG_management`).
- Joined a Windows 11 workstation to the domain.

### 2. DNS

- Configured forward and reverse lookup zones.
- Enabled secure dynamic updates.
- Created and tested DNS records, including a PTR record for the domain controller.
- Verified name resolution within the lab.

### 3. Group Policy

- Created workstation security policies.
- Configured screen-lock settings (600-second timeout, password required).
- Enforced Microsoft Defender real-time protection.
- Configured an interactive logon notice.
- Configured domain account lockout policies (5 attempts, 15-minute lockout, 10-minute reset).

### 4. File Share and Access Control

- Created an Employees network share.
- Configured share and NTFS permissions.
- Granted access to the appropriate security group.
- Tested access using authorized and unauthorized domain accounts.

### 5. Debian Server Hardening

- Installed and configured OpenSSH.
- Disabled direct root SSH login.
- Restricted SSH access to the lab subnet using UFW.
- Applied system updates.
- Disabled unnecessary services (`avahi-daemon`, `cups`, `cups-browsed`).

### 6. Firewall Configuration and Network Testing

- Configured Windows firewall settings (SMB rule restricted to the lab subnet and Domain profile).
- Configured Debian UFW rules (default deny incoming).
- Used Nmap to inspect services exposed by the lab machines.
- Tested SSH connectivity and file-share access.

## Verification and Testing

The following results were verified during the project:

- Windows 11 successfully joined the Active Directory domain.
- Domain user authentication was successful.
- Forward and reverse DNS resolution worked.
- Group Policy settings were applied and verified.
- Employee file-share access was successful.
- Unauthorized file-share access was denied.
- SSH access using the regular Debian user was successful.
- Direct root SSH login was denied.
- Nmap identified the expected SSH service on Debian, with port 80 filtered.

## Challenges Solved

- **Missing AD DNS records:** restarting the Netlogon service on the domain controller registered the required `_tcp` and `_ldap` records, which allowed domain joining to work.
- **Reverse DNS failing:** the reverse lookup zone and PTR record had not been created yet.
- **GPO precedence:** the account lockout GPO did not produce the intended values until its link order was corrected.
- **GPO scope:** the screen-lock settings are under User Configuration, so the GPO also had to be linked to the Employees OU.

## Skills Developed

- Windows Server administration
- Active Directory and DNS management
- Group Policy configuration
- User and group access control
- Linux server hardening
- SSH security
- Firewall configuration
- Network service discovery
- Security testing and troubleshooting
- Technical documentation

## Project Documentation and Evidence

- **Project Report:** see the `docs/` folder (English and French PDFs, linked above).
- **Network Topology:** see the `network/` folder.
- **Configuration Screenshots:** see the `screenshots/` folder.

## Future Improvements

- Deploy Wazuh for centralized security monitoring.
- Collect and analyze Windows and Linux security events.
- Configure security alerts and investigate suspicious activity.
- Configure a domain password policy (minimum length, complexity, maximum age).
- Replace SSH password authentication with key-based authentication.
- Restructure file-share permissions using domain local groups (AGDLP model).

---

**Project Type:** Personal Cybersecurity Home Lab  
**Environment:** Isolated Virtual Network  
**Purpose:** Practical cybersecurity learning and portfolio development
