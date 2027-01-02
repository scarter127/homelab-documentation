# Azure Hybrid Identity Lab

## Overview

This project extends my home lab into Microsoft Azure and demonstrates a hybrid identity setup connecting an Active Directory Domain Services (AD DS) environment hosted on an Azure virtual machine to Microsoft Entra ID using Microsoft Entra Cloud Sync.

The objective was to build and validate the identity flow from an Active Directory user account to a cloud identity, then verify that Password Hash Synchronization (PHS) allows the synchronized user to authenticate to Microsoft 365 using the password managed in Active Directory.

> **Lab scope:** This Azure environment is a separate lab from the Proxmox environment documented elsewhere in this repository. The Proxmox lab uses the `ad.home.test` domain; this Azure lab uses `cloudlab.test`.

## Architecture

```text
Microsoft Azure
|
+-- Resource group: rg-cloudlab-core
|   |
|   +-- Virtual network: vnet-cloudlab-ncus (10.20.0.0/16)
|       |
|       +-- Subnet: snet-servers (10.20.1.0/24)
|           |
|           +-- AZ-DC01 (Windows Server 2025 Datacenter)
|               |-- Private IP: 10.20.1.4
|               |-- Active Directory Domain Services: cloudlab.test
|               |-- DNS
|               |-- Microsoft Entra provisioning agent
|               |
|               +---- Microsoft Entra Cloud Sync ----+
|                                                    |
+----------------------------------------------------+
                                                     |
                                             Microsoft Entra ID
                                             |
                                             +-- Cloud-only users
                                             +-- Synchronized user:
                                                 Charles Kelly
```

## Azure Infrastructure

| Resource | Configuration |
|---|---|
| Resource group | `rg-cloudlab-core` |
| Resource group metadata location | East US 2 |
| Deployment region | North Central US |
| Virtual network | `vnet-cloudlab-ncus` |
| Virtual network address space | `10.20.0.0/16` |
| Subnet | `snet-servers` — `10.20.1.0/24` |
| Network security group | `nsg-cloudlab-ncus` |
| Virtual machine | `AZ-DC01` |
| Operating system | Windows Server 2025 Datacenter: Azure Edition |
| VM size | Standard B2als v2 (2 vCPUs, 4 GiB RAM) |
| Private IP | `10.20.1.4` |

The resource group's metadata location is East US 2, while the virtual machine and networking resources are deployed in North Central US. These locations serve different purposes and do not need to match.

The network security group includes a Remote Desktop Protocol (RDP) inbound rule restricted to the administrator's home public IP address. The VM's public IP is not included in this documentation.

### Infrastructure screenshots

**Azure resource group**

![Azure resource group overview](screenshots/azure-resource-group.png)

**Virtual machine configuration**

![Azure virtual machine overview](screenshots/azure-virtual-machine.png)

**Virtual network configuration**

![Azure virtual network overview](screenshots/azure-virtual-network.png)

## Active Directory Domain Services

Active Directory Domain Services was installed on `AZ-DC01`, and the server was promoted to a domain controller for a new forest.

| Setting | Value |
|---|---|
| Domain | `cloudlab.test` |
| NetBIOS name | `CLOUDLAB` |
| Domain controller | `AZ-DC01` |
| DNS server | `10.20.1.4` |
| Cloud Sync scope OU | `CloudSync-Users` |

An alternative User Principal Name (UPN) suffix matching the tenant's initial Microsoft Entra domain was added in Active Directory Domains and Trusts. This allowed the test account to use an Entra-compatible sign-in name.

The `CloudSync-Users` organizational unit (OU) was created as the synchronization scope. The test account Charles Kelly (`ckelly`) was placed in this OU.

### Active Directory screenshots

**Domain and organizational unit structure**

![Active Directory domain and OU structure](screenshots/ad-cloudlab-OUs.png)

**Alternative UPN suffix**

![Alternative UPN suffix configuration](screenshots/ad-upn-suffix.png)

## Microsoft Entra ID and Cloud Sync

A Microsoft Entra provisioning agent was installed on `AZ-DC01` and registered with the Microsoft Entra tenant. A Cloud Sync configuration was created for the `cloudlab.test` domain.

| Configuration | Result |
|---|---|
| Connected Active Directory domain | `cloudlab.test` |
| Provisioning scope | `OU=CloudSync-Users,DC=cloudlab,DC=test` |
| Configuration status | Healthy |
| Password Hash Synchronization | Enabled |
| Provisioning agents | 1 enabled |
| Device synchronization | Disabled |
| Exchange hybrid writeback | Disabled |

The configuration was scoped to the dedicated OU so the initial synchronization test would be limited to the intended test account rather than all users in the domain.

### Cloud-only and synchronized accounts

The Entra tenant contains both cloud-only accounts and an account synchronized from Active Directory.

- **Cloud-only accounts:** John Smith, Jane Doe, Mike Johnson, and the Cloud Sync Administrator account.
- **Synchronized account:** Charles Kelly, sourced from the `cloudlab.test` Active Directory domain.

The Cloud Sync Administrator is a dedicated cloud account used to configure the provisioning agent and Cloud Sync. It is separate from the synchronized employee test account.

### Microsoft Entra screenshots

**Entra ID user list**

![Microsoft Entra ID users](screenshots/entra-users.png)

**Cloud Sync configuration status**

![Microsoft Entra Cloud Sync configuration](screenshots/entra-cloud-sync.png)

## Validation and Testing

The Cloud Sync provisioning log for Charles Kelly showed success at all three stages:

1. **Import User from Active Directory** — the user was imported from the connected directory.
2. **Determine if User is in scope** — the user passed the configured OU scope.
3. **Provision User in Microsoft Entra ID** — the user was successfully updated in Entra ID.

**Provisioning log**

![Successful Cloud Sync provisioning log](screenshots/entra-provisioning-log.png)

Password Hash Synchronization was then validated by resetting Charles Kelly's password in Active Directory and successfully signing in to Microsoft 365 using the synchronized account and new password.

This confirms that the lab successfully provisioned the user and that password hash synchronization was functioning during the test.

## Skills Demonstrated

- Azure virtual machine deployment and configuration
- Azure virtual network, subnet, and network security group configuration
- Windows Server 2025 administration
- Active Directory Domain Services deployment and domain controller promotion
- DNS configuration and domain name resolution
- Organizational unit and user account management
- User Principal Name suffix configuration
- Microsoft Entra ID user and administrative account management
- Microsoft Entra Cloud Sync agent deployment and configuration
- Password Hash Synchronization validation
- Provisioning log review and troubleshooting

## Current Status and Next Steps

### Completed

- [x] Deployed Windows Server 2025 virtual machine in Azure
- [x] Configured virtual network, subnet, and network security group
- [x] Promoted `AZ-DC01` to a domain controller for `cloudlab.test`
- [x] Configured DNS and an alternative UPN suffix
- [x] Created a dedicated OU for Cloud Sync scope
- [x] Installed and registered the Microsoft Entra provisioning agent
- [x] Configured Cloud Sync for the Active Directory domain
- [x] Successfully provisioned Charles Kelly into Microsoft Entra ID
- [x] Verified Password Hash Synchronization through a Microsoft 365 sign-in test

### Planned

- [ ] Join a Windows client to the `cloudlab.test` domain
- [ ] Create and test Group Policy Objects (GPOs)
- [ ] Explore Entra security groups and role-based access control
- [ ] Explore Microsoft Intune and device management

## Security and Cost Notes

This is a learning environment. Public IP addresses, subscription identifiers, tenant identifiers, user principal names, credentials, and secrets should not be published in screenshots or configuration files.

Azure compute charges can continue while the virtual machine is running. Deallocating the VM when it is not in use can reduce compute costs; managed disks and some networking resources may continue to incur charges.

---
