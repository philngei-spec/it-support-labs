# Service Desk Simulation 20 – Printer Offline / IP Reconfiguration

## Ticket
Ticket: INC275496  
User: Priya Sharma  
Priority: High  
Department: Engineering  
Printer: Floor1-Printer-A  
Issue: Printer showing offline and unable to print

## Problem Description
The user reported that Floor1-Printer-A had been showing as offline since weekend maintenance. Restarting the workstation did not resolve the issue.

The user needed to print important reports for a Monday morning meeting.

## Initial Assessment
Because the issue began after infrastructure maintenance and restarting the user's computer had no effect, the printer's network configuration was investigated.

## Troubleshooting and Resolution
1. Reviewed the internal Print Server documentation.
2. Identified the correct IP address for Floor1-Printer-A as 10.0.2.50.
3. Connected remotely to the user's workstation.
4. Opened Windows printer/device settings.
5. Removed the existing offline printer configuration.
6. Re-added the printer using its documented TCP/IP address.
7. Configured Floor1-Printer-A using 10.0.2.50.
8. Printed a test page.
9. Confirmed normal printing functionality with the user.

## Root Cause
The workstation was using an outdated or incorrect network configuration for the printer following weekend maintenance.

## Resolution
The existing printer was removed and reconfigured using the correct TCP/IP address from the organisation's Print Server documentation.

## Verification
- Printer displayed correctly
- Test page printed successfully
- User confirmed printing was restored

## Skills Demonstrated
- Network printer troubleshooting
- TCP/IP printer configuration
- IP address troubleshooting
- Remote support
- Internal documentation usage
- Windows printer administration
- Incident verification
