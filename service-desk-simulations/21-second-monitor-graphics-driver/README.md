# Service Desk Simulation 21 – Second Monitor / Graphics Driver Issue

## Ticket
Ticket: INC0012862  
User: Laura Santos  
Priority: Medium  
Department: Finance  
Issue: Second monitor showing "No Signal"

## Problem Description
The user's second monitor stopped displaying an image and showed "No Signal."

The monitor powered on but was not being detected by the workstation.

## Troubleshooting Already Performed
The user had:
- Checked all cables
- Tested another display cable
- Tested another video port
- Restarted the computer
- Tested the monitor using another laptop

The monitor worked successfully with another device, confirming that the monitor hardware itself was functional.

## Diagnosis
The issue was isolated to the user's workstation.

A missing/outdated graphics driver was identified through the System Update utility.

## Troubleshooting and Resolution
1. Connected remotely to the user's workstation.
2. Opened the System Update application.
3. Checked for available system and driver updates.
4. Identified an Integrated Graphics Driver update.
5. Installed all required updates.
6. Restarted the workstation to complete installation.
7. Reconnected after restart.
8. Confirmed that the second monitor was detected and operational.
9. User confirmed that the monitor was working normally.

## Root Cause
The workstation's integrated graphics driver required an update, preventing proper detection of the second monitor.

## Resolution
Installed the updated graphics driver and restarted the workstation.

## Verification
The user confirmed that the second monitor returned to normal operation.

## Skills Demonstrated
- Display troubleshooting
- Hardware fault isolation
- Graphics driver troubleshooting
- Driver updates
- Remote support
- Windows system maintenance
- User verification
