# Cybersecurity Home Lab

A hands-on cybersecurity home lab built with VMware Workstation to practice system administration, network security, Active Directory management, and Linux hardening.

## Project Overview

This project consists of an isolated virtual network containing four machines. It was designed to develop practical skills in Windows domain administration, access control, firewall configuration, Linux security, and network testing.

## Lab Architecture

| Machine | Operating System | IP Address | Role |
|---|---|---|---|
| Windows Server | Windows Server | `192.168.50.20` | Active Directory and DNS |
| Windows 11 | Windows 11 | `192.168.50.40` | Domain workstation |
| Debian | Debian Linux | `192.168.50.30` | Linux server |
| Kali Linux | Kali Linux | `192.168.50.10` | Security testing |

**Network:** `192.168.50.0/24`  
**Virtual Network:** VMware Host-only (VMnet2)  
**Domain:** `corp.test`  
**Domain Controller:** `server.corp.test`

The lab uses an isolated Host-only network to keep testing separate from the external network.

## Technologies Used

- VMware Workstation
- Windows Server
- Active Directory Domain Services (AD DS)
- DNS
- Group Policy
- Windows Defender Firewall
- Windows Defender
- Debian Linux
- OpenSSH
- UFW
- Kali Linux
- Nmap

## Implemented Configurations

### 1. Active Directory

- Installed and configured Active Directory Domain Services.
- Created the `corp.test` domain.
- Organized users and groups into Organizational Units.
- Created security groups for Employees, IT, and Management.
- Joined a Windows 11 workstation to the domain.

### 2. DNS

- Configured forward and reverse lookup zones.
- Enabled secure dynamic updates.
- Created and tested DNS records.
- Verified name resolution within the lab.

### 3. Group Policy

- Created workstation security policies.
- Configured screen-lock settings.
- Enforced Microsoft Defender real-time protection.
- Configured an interactive logon notice.
- Configured domain account lockout policies.

### 4. File Share and Access Control

- Created an Employees network share.
- Configured share and NTFS permissions.
- Granted access to the appropriate security group.
- Tested access using authorized and unauthorized domain accounts.

### 5. Debian Server Hardening

- Installed and configured OpenSSH.
- Disabled direct root SSH login.
- Restricted SSH access using UFW.
- Applied system updates.
- Disabled unnecessary services.

### 6. Firewall Configuration and Network Testing

- Configured Windows firewall settings.
- Configured Debian UFW rules.
- Used Nmap to inspect services exposed by the lab machines.
- Tested SSH connectivity and file-share access.

## Verification and Testing

The following results were verified during the project:

- Windows 11 successfully joined the Active Directory domain.
- Domain user authentication was successful.
- DNS resolution was tested.
- Group Policy settings were applied and verified.
- Employee file-share access was successful.
- Unauthorized file-share access was denied.
- SSH access using the regular Debian user was successful.
- Direct root SSH login was denied.
- Nmap identified the expected SSH service on Debian.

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

The repository includes the complete project report, network topology diagram, and selected screenshots documenting the lab architecture, security configurations, and verification tests.

- **Project Report:** See the `docs/` folder.
- **Network Topology:** See the `network/` folder.
- **Configuration Screenshots:** See the `screenshots/` folder.

## Future Improvements

- Deploy Wazuh for centralized security monitoring.
- Collect and analyze Windows and Linux security events.
- Configure security alerts and investigate suspicious activity.

---

**Project Type:** Personal Cybersecurity Home Lab  
**Environment:** Isolated Virtual Network  
**Purpose:** Practical cybersecurity learning and portfolio development
