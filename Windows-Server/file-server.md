# Windows Server File Server

## Overview

Configured a centralized Windows file server using Windows Server 2025 and Active Directory Domain Services.

The file server provides departmental shared storage with role-based access control using Microsoft's AGDLP security group model.

**Mapped Network Drive:**
- Drive Letter: `S:`
- Display Name: `Restaurant Shared Drive`
- Share: `\\DC01\Shares`

## Shared Folder Structure

The following departmental folders were created:

```text
C:\Shares
├── Accounting
├── FrontOfHouse
├── Kitchen
├── Management
└── Public
```

![Shared folder structure](screenshots/AD-file-structure.png)

*Departmental folders hosted under the central Shares directory.*

Each department has access to its designated folder, while the Public folder is available to all employees.

## Security Group Architecture

Implemented the AGDLP model:

1. **Accounts:** Individual employee accounts.
2. **Global Groups:** Employees organized by department or job function.
3. **Domain Local Groups:** Receive permissions to shared folders.
4. **Permissions:** NTFS permissions assigned to Domain Local Groups.

### Global Security Groups

| Group | Purpose |
|---|---|
| GG_Accounting | Accounting employees |
| GG_AllEmployees | All employees |
| GG_Bartenders | Bartending staff |
| GG_Carryout | Carryout staff |
| GG_Cooks | Kitchen staff |
| GG_Expo | Expo staff |
| GG_FoodRunners | Food runners |
| GG_Managers | Management staff |
| GG_Ownership | Ownership |
| GG_WaitStaff | Wait staff |

### Domain Local Access Groups

| Domain Local Group | Global Group Membership |
|---|---|
| DL_Kitchen_Modify | GG_Cooks, GG_Expo, GG_FoodRunners, GG_Managers |
| DL_FrontOfHouse_Modify | GG_Bartenders, GG_Carryout, GG_FoodRunners, GG_Managers, GG_WaitStaff |
| DL_Accounting_Modify | GG_Accounting |
| DL_Management_Modify | GG_Managers |
| DL_AllShares_Modify | GG_Ownership |

## Share Permissions

Configured permissions on the parent network share:

| Security Group | Share Permission |
|---|---|
| GG_AllEmployees | Change and Read |
| DL_AllShares_Modify | Modify |

![SMB share permissions](screenshots/AD-share-permissions.png)

*Share-level permissions establish the initial access boundary for the network share.*

Share permissions provide the initial access boundary. NTFS permissions further restrict access to individual departmental folders.

## NTFS Permissions

Configured NTFS permissions to control access at the folder level.

- Departmental Domain Local Groups receive Modify permissions on their respective folders.
- DL_AllShares_Modify receives Modify permissions on the parent `C:\Shares` directory.
- Parent directory permissions apply to the folder, subfolders, and files through inheritance.
- Permission inheritance is enabled.
- Ownership receives access across departmental folders through DL_AllShares_Modify rather than individual department group memberships.

![Kitchen folder NTFS permissions](screenshots/AD-kitchen-nfts.png)

*NTFS permissions for the Kitchen folder, assigned through the appropriate domain local access group.*

## Access Validation

Tested permissions using individual employee accounts from a Windows 11 workstation.

| Account | Expected and Verified Access |
|---|---|
| Owner | All folders |
| Manager | Kitchen, FrontOfHouse, Management, Public |
| Bartender | FrontOfHouse, Public |
| Carryout | FrontOfHouse, Public |
| Wait Staff | FrontOfHouse, Public |
| Food Runner | Kitchen, FrontOfHouse, Public |
| Expo | Kitchen, Public |
| Cook | Kitchen, Public |
| Accounting | Accounting, Public |

### Permission Testing

- Confirmed employees could access their designated departmental folders.
- Confirmed unauthorized departmental folders were inaccessible.
- Verified Managers could not access Accounting.
- Verified Ownership could access Accounting.
- Confirmed employees could access the Public folder.
- Tested actual folder access rather than relying solely on group membership.

## Skills Demonstrated

- Windows Server 2025 administration
- Active Directory security group management
- AGDLP security group implementation
- SMB network share configuration
- NTFS permissions and inheritance
- Role-based access control
- Network drive mapping
- Windows 11 domain workstation administration
- User access validation and troubleshooting

## Project Outcome

Implemented a centralized file-sharing environment with department-based access controls.

The configuration separates employee identity, group membership, and resource permissions, making access easier to manage as employees join, leave, or change departments.
