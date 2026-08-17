# Service Desk Simulation 04 – Office-Wide Printer Outage

## Incident Summary

Multiple users across the office were unable to print. All printers in the building appeared offline, creating a high-impact service disruption.

## Business Impact

The Legal team needed to print contracts for signing, while executive presentations also could not be printed. The issue affected multiple departments and required urgent investigation.

## Troubleshooting

1. Connected to the affected environment and reviewed the reported symptoms.
2. Checked Windows services and confirmed the Print Spooler service was running.
3. Tested network connectivity to the print infrastructure.
4. Confirmed the print server was reachable using ping.
5. Opened the Server Room management tools.
6. Checked the server status and identified PRINT01 as down.
7. Rebooted PRINT01.
8. Waited for the server to return online.
9. Asked the user to test printing after service restoration.

## Root Cause

The PRINT01 print server was down, preventing users across the office from accessing network printing services.

## Resolution

Rebooted PRINT01 through the server management interface. The server successfully returned online and network printing functionality was restored.

## Verification

The user confirmed that printing was working correctly again.

## Skills Demonstrated

- Windows print troubleshooting
- Print Spooler service verification
- Network connectivity testing
- Server availability troubleshooting
- Ping diagnostics
- Server reboot and service restoration
- Incident prioritisation
- Root cause analysis
- End-user communication
- Resolution verification
