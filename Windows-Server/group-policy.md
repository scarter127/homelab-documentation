# Group Policy - Workstation Baseline

## Overview

This project documents the configuration and deployment of a workstation security baseline using Group Policy in the `ad.home.test` domain.

The goal is to apply consistent security settings to domain-joined workstations while keeping the domain controller outside the scope of workstation-specific policies.

## Environment

| Component | Configuration |
|---|---|
| Domain | `ad.home.test` |
| Domain Controller | DC01 |
| Client Workstation | POS01 (Windows 11) |
| Group Policy Object | `GPO - Workstation Baseline` |
| Linked OU | `Devices\Workstations` |

## GPO Scope and Design

The `GPO - Workstation Baseline` policy is linked to the parent `Workstations` OU.

The Office and POS organizational units are child OUs beneath Workstations. Linking the policy at the parent level allows both workstation groups to inherit the same baseline settings.

DC01 is located outside the Workstations OU structure and does not receive this workstation policy.

This design provides a central location for common workstation security settings and avoids maintaining duplicate policies for each workstation OU.

## Configured Security Settings

### Windows Defender Firewall

Configured Windows Defender Firewall with Advanced Security:

- Domain, Private, and Public firewall profiles enabled.
- Inbound connections blocked by default.
- Outbound connections allowed by default.
- Dropped packets logged.
- Successful connections not logged.
- Maximum log size configured to 16,384 KB (16 MB).

### Microsoft Defender Antivirus

Configured Microsoft Defender Antivirus settings:

- Turn off Microsoft Defender Antivirus: Disabled.
- Turn off real-time protection: Disabled.
- Turn on behavior monitoring: Enabled.
- Join Microsoft MAPS: Enabled, Basic membership.
- Block at First Sight: Enabled.
- Send file samples when further analysis is required: Enabled, with safe samples sent automatically.
- Security intelligence update interval: 4 hours.

These settings keep antivirus and real-time protection enabled while configuring additional cloud protection and update behavior.

### Interactive Logon and Inactivity Lock

Configured the machine inactivity limit to 900 seconds (15 minutes).

This locks the workstation after 15 minutes of inactivity.

The policy does not force users to sign out or close their sessions.

### User Account Control

Configured User Account Control settings:

- Run all administrators in Admin Approval Mode: Enabled.
- Admin elevation prompt: Prompt for consent on the secure desktop.
- Standard user elevation prompt: Automatically deny elevation requests.

These settings provide additional control over administrative elevation and help prevent standard users from approving privileged actions.

### Removable Storage

Configured removable disk restrictions:

- Removable Disks: Deny read access: Enabled.
- Removable Disks: Deny write access: Enabled.

These settings restrict access to removable disk storage. They do not disable all USB devices; devices such as USB keyboards and mice are not targeted by these removable-disk policies.

## Deployment and Verification

The workstation baseline was applied to POS01.

Deployment and verification included:

1. Linking the GPO to the Workstations OU.
2. Running `gpupdate /force` on POS01.
3. Running `gpresult /r /scope computer` to review applied computer policies.
4. Confirming `GPO - Workstation Baseline` appeared under Applied Group Policy Objects.
5. Checking Windows Security to confirm the Domain network was active, Windows Firewall was on, and Microsoft Defender real-time protection was on.
6. Checking User Account Control configuration on POS01.

The removable-disk restrictions are configured in the GPO but have not yet been tested with a physical USB storage device.

![Group Policy configuration overview](screenshots/AD-gp.png)

*Group Policy configuration captured during setup of the workstation baseline.*

![Additional Group Policy setting](screenshots/AD-gp-1.png)

*Additional view of the workstation baseline policy configuration.*

![Additional Group Policy setting](screenshots/AD-gp-2.png)

*Additional view of the workstation baseline policy configuration.*

![Additional Group Policy setting](screenshots/AD-gp-3.png)

*Additional view of the workstation baseline policy configuration.*

![Additional Group Policy setting](screenshots/AD-gp-4.png)

*Additional view of the workstation baseline policy configuration.*

## Skills Demonstrated

- Group Policy Object creation and configuration
- Organizational Unit policy scope and inheritance
- Windows Defender Firewall configuration
- Microsoft Defender Antivirus policy management
- User Account Control configuration
- Interactive logon security settings
- Removable storage restrictions
- Group Policy deployment and verification using `gpupdate` and `gpresult`
