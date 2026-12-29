# Windows File Server and Access Management

## Overview

This project documents the configuration of a Windows file server within my home lab.

The environment simulates a restaurant business with multiple departments, each requiring controlled access to shared files and resources.

The objective was to implement centralized file access management using Active Directory security groups, NTFS permissions, share permissions, and Access-Based Enumeration.

## Environment

| Component | Configuration |
|---|---|
| Domain Controller | DC01 |
| Operating System | Windows Server 2025 |
| Domain | ad.home.test |
| Directory Service | Active Directory |
| File Access Management | NTFS and SMB Share Permissions |

## Departmental File Structure

Shared folders were organized according to business departments and employee responsibilities.

The following departmental shares were configured:

- Accounting
- Front of House
- Kitchen
- Management
- Public

This structure allows employees to access the resources required for their job responsibilities without exposing unrelated departmental information.

## Active Directory Security Groups

Security groups were used to centralize permission management rather than assigning permissions directly to individual employee accounts.

The lab uses the AGDLP security group model:

- **A**ccounts
- **G**lobal Groups
- **D**omain **L**ocal Groups
- **P**ermissions

Global security groups organize employees based on their departments and responsibilities. Domain Local security groups are used to assign permissions to shared resources.

The Ownership account was also configured with access across all departmental shares.

## Share Permissions and NTFS Permissions

Both SMB share permissions and NTFS permissions were configured to control access to shared resources.

- Share permissions control access over the network.
- NTFS permissions control access at the file system level.
- Effective network access is determined by the combined restrictions of both permission layers.

Permission inheritance was configured to allow appropriate access to propagate through the departmental folder structure.

## Access-Based Enumeration

Access-Based Enumeration (ABE) was enabled on the departmental file shares.

ABE prevents users from seeing files and folders they do not have permission to access when browsing shared resources.

This provides a cleaner and more secure experience for employees accessing departmental files.

## Drive Mapping

The departmental file shares were made accessible through a mapped network drive on the windows 11 domain-joined workstation.

| Drive | Name | Purpose |
|---|---|---|
| S: | Restaurant Shared Drive | Centralized access to departmental shared folders |

The network drive was successfully mapped and tested using domain employee accounts.

Access was verified using different employee profiles to confirm that users could only access authorized departmental resources.

## Access Testing and Verification

The following tests were performed:

| Account | Expected Access | Result |
|---|---|---|
| Owner | All departmental folders | Successful |
| Cook | Kitchen and Public | Successful |
| Wait Staff | Front of House and Public | Successful |
| Food Runner | Front of House, Kitchen, Public | Successful |
| Manager | Front of House, Kitchen, Management, Public | Successful |

Testing confirmed that users could access their authorized departmental resources while unrelated folders remained hidden.

The Owner account successfully accessed all departmental folders, while the Cook account was restricted to Kitchen and Public.

## Skills Demonstrated

- Windows Server file services administration.
- SMB shared folder configuration.
- NTFS permission management.
- Active Directory security group management.
- AGDLP security group implementation.
- Access-Based Enumeration configuration.
- Permission inheritance.
- Network drive mapping.
- User access testing and troubleshooting.
