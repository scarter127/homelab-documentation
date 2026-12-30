# Networking

This section documents the network architecture, IP addressing, virtual bridges, and connectivity within the home lab.

## Network Architecture

The lab uses two Proxmox virtual network bridges to separate the home network from the internal lab network.

| Bridge | Network | Purpose |
|---|---|---|
| `vmbr0` | `10.0.0.0/24` | Connects the Proxmox host and DC01 to the home LAN |
| `vmbr1` | `10.10.10.0/24` | Internal network for lab virtual machines |

### Network Overview

```text
                 Home Network
                  10.0.0.0/24
                       |
                 Home Router
                   10.0.0.1
                       |
                 Proxmox Host
                  10.0.0.47
                       |
                     vmbr0
                       |
               DC01 - Home LAN NIC
                  10.0.0.254
                       |
                  DC01 - DNS
                       |
              Internal Lab Network
                  10.10.10.0/24
                       |
                     vmbr1
                       |
              +--------+--------+
              |                 |
             DC01              POS01
          10.10.10.10       10.10.10.20
          Windows Server    Windows 11
          2025              Workstation
```

## IP Addressing

| Device | Network Interface | IP Address | Subnet Mask |
|---|---|---|---|
| Proxmox Host | `vmbr0` | `10.0.0.47` | `255.255.255.0` |
| DC01 | Home LAN | `10.0.0.254` | `255.255.255.0` |
| DC01 | Internal Lab | `10.10.10.10` | `255.255.255.0` |
| POS01 | Internal Lab | `10.10.10.20` | `255.255.255.0` |

## DC01 Network Configuration

DC01 uses two virtual network adapters connected to separate Proxmox bridges.

**Home LAN Adapter (`vmbr0`)**
- IPv4 address: `10.0.0.254`
- Default gateway: `10.0.0.1`
- Preferred DNS server: `10.0.0.254`

**Internal Lab Adapter (`vmbr1`)**
- IPv4 address: `10.10.10.10`
- DNS server: `127.0.0.1` (loopback / localhost)

The home LAN adapter provides connectivity to the home network. The internal adapter provides connectivity to lab machines.

DC01 hosts Active Directory Domain Services and DNS for the `ad.home.test` domain. The internal adapter uses the loopback address to direct DNS queries to the DNS service running locally on DC01.

## Lab Devices

- **DC01:** Windows Server 2025 domain controller and DNS server.
- **POS01:** Windows 11 domain-joined workstation used to test authentication, Group Policy, and file-share permissions.

## Projects

- Proxmox virtual networking and bridge configuration
- IP addressing and static network configuration
- Active Directory DNS configuration
- Network connectivity and troubleshooting
