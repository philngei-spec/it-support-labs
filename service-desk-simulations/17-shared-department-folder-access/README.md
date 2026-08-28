# Service Desk Simulation 17 – Shared Department Folder Access

## Ticket
**Ticket:** INC517452  
**User:** Tom Wilson  
**Priority:** Medium  
**Issue:** Need access to shared department folder

## Problem Description
The user had recently transferred to the Engineering department but could not access the team's shared folder. The network drive was not mapped on the workstation and attempting to access the path resulted in a "network path not found" error.

## Initial Assessment
The user's manager confirmed that the user should have access. The issue appeared to be related to network connectivity or drive mapping rather than authorization.

## Troubleshooting and Resolution

1. Connected to the user's workstation using Remote Support.
2. Checked connectivity to the corporate network.
3. Ensured the VPN connection was active where required.
4. Opened the internal File Server documentation.
5. Located the correct UNC path for the Engineering department.
6. Opened File Explorer and selected **Map network drive**.
7. Entered the documented UNC path.
8. Completed the network-drive mapping.
9. Opened the mapped drive and verified access.
10. Confirmed with the user that the shared department resources were accessible.

## Root Cause
The Engineering department shared drive had not been mapped on the user's workstation following their department transfer.

## Resolution
The correct departmental UNC path was obtained from internal documentation and mapped as a network drive.

## Verification
The mapped drive opened successfully and the user regained access to the department's documentation and templates.

## Skills Demonstrated
- Remote support
- Network drive mapping
- UNC paths
- File server administration
- VPN connectivity
- Windows File Explorer
- Internal documentation usage
- Access troubleshooting
- User verification
