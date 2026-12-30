# Proxmox VE Installation

## Project Overview

I built this home lab to gain hands-on experience with virtualization, server administration, networking, and infrastructure management.

The lab runs on an upgraded iBUYPOWER Element Mini 9300. I upgraded the system memory and storage before installing Proxmox Virtual Environment (PVE) 9.3 as the hypervisor.

Proxmox provides the platform for running and managing multiple virtual machines, each serving a different role in the lab.

## Hardware

| Component | Specification |
|---|---|
| System | iBUYPOWER Element Mini 9300 |
| CPU | AMD Ryzen 3 3100 (4 cores / 8 threads) |
| RAM | 32 GB DDR4 (2 × 16 GB) |
| Storage | 1 TB NVMe SSD |
| Motherboard | ASRock A320M/ac |
| Hypervisor | Proxmox VE 9.3 |

## Installation and Host Configuration

- Downloaded the Proxmox VE 9.3 ISO.
- Created a bootable USB installer.
- Installed Proxmox VE on the home lab server.
- Configured a static IP address, network gateway, and DNS.
- Accessed the Proxmox web interface from a separate computer.
- Configured virtual networking to support the home LAN and internal lab environment.

![Proxmox dashboard showing the virtual environment](screenshots/proxmox-dashboard.png)

*Proxmox web interface and virtual environment overview.*

![Proxmox node summary](screenshots/proxmox-node-summary.png)

*Node summary showing the host's resource and system information.*

## Virtual Networking

Configured two Proxmox network bridges:

- `vmbr0`: Connects the Proxmox host and virtual machines to the home LAN.
- `vmbr1`: Provides an internal network for lab virtual machines.

This setup allows the lab to use both the existing home network and a separate internal network for domain services and client testing.

![Proxmox network bridges](screenshots/proxmox-network-bridges.png)

*Virtual bridge configuration used to separate the home LAN and internal lab network.*

## Virtual Machines

The Proxmox host currently runs several virtual machines:

| Virtual Machine | Operating System | Purpose |
|---|---|---|
| Debian VM | Debian Linux | Linux administration and command-line practice |
| DC01 | Windows Server 2025 Standard Evaluation | Active Directory, DNS, and file services |
| POS01 | Windows 11 | Domain-joined client and employee access testing |

![Linux VM](screenshots/linux-vm.png)

*Debian virtual machine running in the Proxmox environment.*

## Skills Demonstrated

- Hypervisor installation and configuration
- Virtual machine creation and management
- Host network configuration
- Virtual network bridge configuration
- Resource allocation and VM administration
- Linux and Windows virtualization

## Future Improvements

- Expand networking documentation and troubleshooting exercises.
- Develop PowerShell administration and automation skills.
- Add additional infrastructure and security projects.
