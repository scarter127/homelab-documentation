# Home Lab Documentation

## Overview

This repository documents my personal home lab environment, built using Proxmox VE. The goal of this project is to develop practical IT skills through hands-on experience with virtualization, Windows Server administration, Active Directory, networking, Linux, and access management.

The lab simulates a small business IT environment, using a restaurant as the foundation for its Active Directory structure, employee accounts, security groups, and departmental file access.

## Hardware

| Component | Specification |
|---|---|
| CPU | AMD Ryzen 3 3100 |
| Memory | 32GB DDR4 |
| Storage | 1TB NVMe SSD |
| Hypervisor | Proxmox VE 9.3 |

## Virtual Machines

| VM | Operating System | Purpose |
|---|---|---|
| Linux VM | Debian | Linux administration and command-line practice |
| DC01 | Windows Server 2025 | Active Directory, DNS, and file services |
| Workstation1 | Windows 11 | Domain-joined client and employee access testing |

## Projects & Documentation

### Proxmox
- [Proxmox Installation](Proxmox/installation.md)

### Windows Server
- [Windows Server Overview](Windows-Server/README.md)
- Active Directory Domain Services
- Organizational Units and User Management
- Security Groups and Access Control
- File Server Configuration and Permissions

### Windows Client
- [Windows Client Overview](Windows-Client/README.md)
- Windows 11 Deployment
- Domain Joining
- Drive Mapping and Access Testing

### Networking
- [Networking Overview](Networking/README.md)
- Proxmox Virtual Network Bridges
- IP Addressing and Configuration
- DNS Configuration
- Network Connectivity and Troubleshooting

## Project Progress

- [x] Proxmox installation and configuration
- [x] Debian VM deployment
- [x] Windows Server installation
- [x] Active Directory domain configuration
- [x] DNS configuration
- [x] Organizational Unit structure
- [x] Employee accounts and security groups
- [x] Windows 11 domain integration
- [x] Departmental file shares
- [x] NTFS and share permissions
- [x] Drive mapping and user access testing
- [ ] Group Policy management
- [ ] PowerShell administration
- [ ] Additional networking and infrastructure projects

## Learning Objectives

- Develop virtualization and server administration skills.
- Understand Active Directory and Windows domain environments.
- Practice user, group, and permission management.
- Configure and manage network infrastructure.
- Gain experience with Linux administration.
- Develop PowerShell and automation skills.
- Document technical projects using Git and GitHub.
