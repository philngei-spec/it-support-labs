# Service Desk Simulation 03 – Marketing Network Drive Access

## Incident Summary

A user was unable to access the Marketing Department network drive. The mapped drive appeared unavailable even though the user was connected to the company VPN.

## User Impact

The user could not access files and templates stored on the Marketing Department shared drive, preventing normal work from being completed.

## Troubleshooting

1. Confirmed that the user was connected to the company VPN.
2. Checked the existing mapped network drive.
3. Tested connectivity to the file server using ping.
4. Reviewed the network drive configuration and UNC path.
5. Identified that the server path being used was incorrect.
6. Corrected the server path from \\FILESERVER01 to \\FILESERV01.
7. Remapped the Marketing Department network drive.
8. Opened the mapped drive in File Explorer and verified access to the shared files.

## Root Cause

The network drive was configured using an incorrect file server UNC path. The correct server name was FILESERV01.

## Resolution

The network drive was remapped using the correct UNC path. The Marketing Department drive became accessible and the user was able to access the required files.

## Verification

Successfully opened the Marketing Department drive and accessed files within the shared folders.

## Skills Demonstrated

- Windows network drive troubleshooting
- UNC path troubleshooting
- VPN connectivity verification
- File server connectivity testing
- Network drive mapping
- Windows File Explorer
- Command-line troubleshooting
- Root cause analysis
- End-user communication
- Incident resolution and verification
