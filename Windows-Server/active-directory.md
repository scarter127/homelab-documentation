# Active Directory Domain Services

## Overview

This project documents the deployment and configuration of Active Directory Domain Services (AD DS) within my home lab.

The environment simulates a small restaurant business. Active Directory provides centralized identity management for employee accounts, computer objects, and security groups.

The objective is to gain practical experience with domain administration, organizational unit design, user management, and access control.

## Environment

| Component | Configuration |
|---|---|
| Domain Controller | DC01 |
| Operating System | Windows Server 2025 Standard Evaluation |
| Domain Name | ad.home.test |
| Directory Service | Active Directory Domain Services |
| DNS | Windows Server DNS |
| Hypervisor | Proxmox VE 9.3 |

## Domain Controller Configuration

Windows Server 2025 was deployed as a virtual machine within Proxmox VE.

Initial configuration included:

- Renaming the server to `DC01`.
- Configuring network settings.
- Installing the Active Directory Domain Services role.
- Installing and configuring DNS.
- Promoting the server to a domain controller.
- Creating the `ad.home.test` domain.

## Active Directory Structure

The domain uses organizational units (OUs) to organize employee accounts, computers, and security groups.

The structure separates employee departments from computer objects and security groups.

### OU Layout

```text
ad.home.test
├── Employees
│   ├── Accounting
│   ├── Bartenders
│   ├── Carryout
│   ├── Cooks
│   ├── EXPO
│   ├── Food Runners
│   ├── Managers
│   └── Wait Staff
├── Devices
│   ├── Servers
│   └── Workstations
│       ├── Office
│       └── POS
└── Security Groups
    ├── Global Groups
    └── Access Groups
```

![Active Directory organizational unit structure](screenshots/AD-OU-structure.png)

*Organizational units separating employee departments, devices, and security groups.*

### Employee Accounts

Employee accounts are organized into department-specific OUs.

This structure makes it easier to locate and manage accounts based on job responsibilities. It also provides a foundation for applying policies to specific groups of users in the future.

Ownership is represented through a security group rather than a separate employee OU. The owner's individual user account remains in the appropriate employee OU and is a member of `GG_Ownership`.

![Employee accounts](screenshots/AD-employee-accounts.png)

*Employee user accounts organized for centralized administration.*

### Security Groups

Security groups are organized into two categories:

**Global Groups**

Global security groups represent employee roles and departments. User accounts are added to the appropriate groups based on their responsibilities.

Examples include:

- `GG_Accounting`
- `GG_Bartenders`
- `GG_Carryout`
- `GG_Cooks`
- `GG_Expo`
- `GG_FoodRunners`
- `GG_Managers`
- `GG_Ownership`
- `GG_WaitStaff`
- `GG_AllEmployees`

![Global security groups](screenshots/AD-global-groups.png)

*Global groups represent employee departments and roles.*

**Domain Local Groups**

Domain local groups are used to assign permissions to shared resources.

Rather than assigning folder permissions directly to individual users, global groups are nested inside domain local groups. The domain local groups are then assigned the appropriate resource permissions.

![Access groups](screenshots/AD-access-groups.png)

*Domain local access groups used to assign permissions to shared resources.*

This follows the AGDLP model:

- **A**ccounts are members of
- **G**lobal groups, which are members of
- **D**omain **L**ocal groups, which receive
- **P**ermissions

This approach simplifies permission management as employees join, leave, or change departments.

## DNS and Domain Verification

Windows Server DNS was configured as part of the domain controller deployment.

Name resolution was tested using `nslookup` to verify that the domain controller could be resolved by its domain name.

The Windows 11 client was also joined to the `ad.home.test` domain, confirming that the client could participate in the Active Directory environment.

## Verification and Testing

The following items have been configured and tested:

- Active Directory domain successfully created.
- Domain controller successfully promoted.
- DNS name resolution tested.
- Organizational units created.
- Employee user accounts created.
- Global and domain local security groups created.
- Group nesting configured for resource access.
- Windows 11 client joined to the domain.

## Skills Demonstrated

- Windows Server 2025 administration
- Active Directory Domain Services deployment
- Domain controller configuration
- DNS configuration and troubleshooting
- Organizational Unit design
- User and security group management
- AGDLP group nesting
- Centralized identity and access management
