# Proxmox VE Installation #

## Project Overview ##

Welcome!

I've decided to build my own home lab to practice and develop hands-on experience with various IT and networking concepts, such as virtualization, server administration, and infrastructure management. My old iBUYPOWER Element Mini 9300 didn't have quite the amount RAM or Storage I was looking for, so I purchased and installed 32GBs of DDR4 RAM (2x16GB) and a 1TB NVMe SSD. Now we're cooking. 

Once hardware upgrades were complete, I installed and configured Proxmox Virtual Environment (PVE) to serve as my home lab's virtualization platform. 

## Hardware ##

- CPU: AMD Risen 3 3100 (4 cores / 8 threads)
- RAM: 32GB DDR4
- Storage: 1TB NVMe SSD
- Motherboard: ASRock A320M/ac

## Installation ##

- Downloaded Proxmox VE 9.3 ISO.
- Created a bootable USB installer.
- Installed Proxmox VE on the home lab server.
- Configured a static IP address
- Configured the network gateway and DNS.
- Accessed the Proxmox web interface from a separate device.

![Proxmox Dashboard](screenshots/proxmox-dashboard.png)

## Virtualization ##

Created a Debian Linux virtual machine to begin learning Linux administration and virtualization.

![Linux VM](screenshots/linux-vm.png)

## Skills Demonstrated ##

- Hypervisor installation and configuration
- Virtual machine creation and management
- Basic network configuration
- Linux virtualization
- Server hardware management

## Future Improvements ##

- Deploy Windows Server
- Configure Active Directory
- Create a Windows client VM
- Implement DNS and DHCP
- Document additional networking configurations
