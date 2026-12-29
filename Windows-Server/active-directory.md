# Active Directory Domain Services

## Overview

This project documents the deployment and configuration of Active Directory Domain Services (AD DS) within my home lab.

The environment simulates a small business network, using a restaurant as the basis for its domain structure, employee accounts, organizational units, and security groups.

The objective is to gain practical experience with centralized identity management, domain administration, and access control.

## Environment

| Component | Configuration |
|---|---|
| Domain Controller | DC01 |
| Operating System | Windows Server 2025 Standard Evaluation |
| Domain Name | ad.home.test |
| Directory Service | Active Directory Domain Services |
| DNS | Windows Server DNS |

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

The domain was designed to represent a restaurant business with separate organizational units (OUs) for different employee departments.

The OU structure provides a way to organize employee accounts and manage resources based on job responsibilities.

### Employee Department OUs

The following organizational units were created:

- Ownership
- Accounting
- Wait Staff
- Carryout Staff
- Bartenders
- Food Runners
- EXPO
- Cooks
- Managers

### Security Groups

Security groups were created to organize permissions and simplify resource access management.

An additional `Access Groups` OU was created under the Security Groups organizational structure to help organize groups used for resource permissions.

## Verification and Testing

The following items have been configured and tested:

- Active Directory domain successfully created.
- Domain Controller successfully promoted.
- DNS name resolution tested.
- Organizational Units created.
- Employee user accounts created.
- Security groups created.

## Skills Demonstrated

- Windows Server 2025 administration.
- Active Directory Domain Services deployment.
- Domain Controller configuration.
- DNS configuration and troubleshooting.
- Organizational Unit design.
- User and security group management.
- Centralized identity management.
