# Windows Client - POS01

## Overview

This project documents the deployment and configuration of a Windows 11 client within my home lab.

The workstation simulates a restaurant point-of-sale (POS) computer. It is joined to the Active Directory domain and used to test centralized authentication, Group Policy, shared folder access, and employee permissions.

## Environment

| Component | Configuration |
|---|---|
| Computer Name | POS01 |
| Operating System | Windows 11 |
| Domain | ad.home.test |
| Domain Controller | DC01 |
| Hypervisor | Proxmox VE 9.3 |
| Network Bridge | vmbr1 |
| IP Address | 10.10.10.20 |
| Subnet Mask | 255.255.255.0 |
| IP Assignment | Static |

## Deployment

- Created a Windows 11 virtual machine in Proxmox.
- Installed Windows 11.
- Installed VirtIO drivers for virtual hardware.
- Installed the QEMU Guest Agent.
- Configured the virtual network adapter.
- Assigned a static IP address on the internal lab network.

## Active Directory Integration

- Renamed the workstation to POS01.
- Joined the workstation to the ad.home.test domain.
- Placed the computer account in Devices → Workstations → POS.
- Verified domain connectivity and authentication.

## File Services and Drive Mapping

Connected the workstation to the Windows Server file share:

- Network share: `\\DC01\Shares`
- Drive letter: `S:`
- Drive label: Restaurant Shared Drive

Tested access using different employee accounts to verify that folder visibility and permissions matched each user's department and role.

![Owner account mapped drive](screenshots/Owner-mapped-drive.png)

*Owner account showing the Restaurant Shared Drive and its available departmental folders.*

![Cook account mapped drive](screenshots/Cook-mapped-drive.png)

*Cook account showing access limited to the Kitchen and Public folders.*

## Group Policy

Applied the `GPO - Workstation Baseline` policy through the Workstations OU.

Verified policy application using:

`gpresult /r /scope computer`

Confirmed key security settings, including Windows Defender Firewall, Microsoft Defender real-time protection, and User Account Control.

![POS01 Group Policy verification](screenshots/POS01-gp.png)

*POS01 showing the workstation Group Policy verification result.*

## Skills Demonstrated

- Windows 11 deployment and configuration
- Virtual hardware and VirtIO driver installation
- Static IP configuration
- Active Directory domain joining
- Computer account organization
- SMB network drive mapping
- User access and permission testing
- Group Policy deployment and verification
