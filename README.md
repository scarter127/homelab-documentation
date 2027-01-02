# Home Lab Documentation

## Overview

This repository documents my personal home lab, built to develop practical skills in virtualization, Windows Server administration, networking, Linux, and IT infrastructure management.

The environment uses a restaurant as a small-business scenario. This provides a realistic context for designing an Active Directory domain, organizing employee accounts, managing security groups, configuring shared storage, and applying workstation security policies.

The documentation focuses on the configuration decisions, implementation steps, and validation performed throughout the project.

## Hardware

| Component | Specification |
|---|---|
| Host system | iBUYPOWER Element Mini 9300 |
| CPU | AMD Ryzen 3 3100 (4 cores / 8 threads) |
| Memory | 32 GB DDR4 |
| Storage | 1 TB NVMe SSD |
| Motherboard | ASRock A320M/ac |
| Hypervisor | Proxmox VE 9.3 |

## Virtual Machines

| VM | Operating System | Role |
|---|---|---|
| DC01 | Windows Server 2025 Standard Evaluation | Active Directory Domain Services, DNS, and file services |
| POS01 | Windows 11 | Domain-joined client used for workstation configuration and access testing |
| Debian VM | Debian Linux | Linux administration and command-line practice |

## Repository Guide

| Folder | Contents |
|---|---|
| [Proxmox](Proxmox/) | Hypervisor installation and virtual machine deployment |
| [Azure](Azure/) | Azure infrastructure, Windows Server domain services, Microsoft Entra ID, and hybrid identity synchronization |
| [Windows Server](Windows-Server/) | Active Directory, DNS, file services, security groups, and Group Policy |
| [Windows Client](Windows-Client/) | Windows 11 deployment, domain integration, and workstation configuration |
| [Networking](Networking/) | Virtual network design, IP configuration, DNS, and connectivity |

## Implemented Projects

### Virtualization
- Installed and configured Proxmox VE 9.3.
- Upgraded the host to 32 GB RAM and 1 TB NVMe storage.
- Deployed Windows Server, Windows 11, and Debian virtual machines.
- Configured virtual network bridges for the home LAN and internal lab network.

### Windows Server and Active Directory
- Installed Windows Server 2025 and promoted DC01 to a domain controller.
- Created the `ad.home.test` Active Directory domain.
- Configured DNS for the domain environment.
- Designed organizational units for employee departments and managed domain user accounts.
- Created global and domain local security groups using the AGDLP model.

### File Services and Access Control
- Configured the `\\DC01\Shares` SMB share and departmental folder structure.
- Applied share permissions and NTFS permissions to control access.
- Used nested security groups to assign departmental access.
- Mapped the shared location on POS01 as `Restaurant Shared Drive (S:)`.
- Tested access using different domain accounts, including owner, manager, and department-level accounts.

### Windows Client and Group Policy
- Deployed and joined POS01 to the Active Directory domain.
- Applied a workstation baseline GPO linked to the Workstations OU.
- Configured Windows Defender Firewall, Microsoft Defender Antivirus, UAC, inactivity locking, and removable-storage restrictions.
- Ran Group Policy updates and verified that the workstation baseline was applied.
- Verified key security settings on the Windows client.

## Azure Hybrid Identity Lab

Built a separate hybrid identity environment in Microsoft Azure using Windows Server 2025, Active Directory Domain Services, Microsoft Entra ID, and Microsoft Entra Cloud Sync.

- Deployed an Azure virtual machine and configured its virtual network, subnet, and network security group.
- Promoted the Windows Server VM to a domain controller for the `cloudlab.test` domain.
- Installed and configured the Microsoft Entra provisioning agent and scoped Cloud Sync to a dedicated organizational unit.
- Successfully synchronized a test user from Active Directory to Microsoft Entra ID.
- Validated Password Hash Synchronization by changing the test user's password in Active Directory and signing in to Microsoft 365.

Detailed configuration and validation notes are available in [Azure Hybrid Identity Lab](Azure/README.md).

**Note:** This is a separate environment from the Proxmox lab. The Proxmox domain is `ad.home.test`; the Azure domain is `cloudlab.test`.

## Current Project Status

- [x] Proxmox VE installation and host configuration
- [x] Virtual network bridge configuration
- [x] Debian virtual machine deployment
- [x] Windows Server 2025 deployment
- [x] Active Directory Domain Services and domain configuration
- [x] DNS configuration and name-resolution testing
- [x] Employee organizational units, accounts, and security groups
- [x] AGDLP group nesting
- [x] SMB file share and departmental folder configuration
- [x] Share and NTFS permissions
- [x] Windows 11 domain integration
- [x] Drive mapping and account-based access testing
- [x] Workstation baseline Group Policy configuration and verification
- [ ] Further PowerShell administration and automation
- [ ] Additional networking and infrastructure projects

## Learning Objectives

- Build practical experience administering virtualized infrastructure.
- Understand Windows domain services, DNS, and centralized identity management.
- Apply least-privilege access through security groups and file permissions.
- Configure and validate workstation security policies.
- Develop Linux administration, networking, and PowerShell skills.
- Maintain clear technical documentation using Git and GitHub.

---

This is an ongoing learning project. Configurations and documentation will be updated as the lab expands.
