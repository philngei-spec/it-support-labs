# Service Desk Simulation 05 – Incorrect Time Zone

## Incident Summary

A user reported that the clock on their workstation was incorrect, causing Microsoft Teams meetings and timestamps to display approximately one hour off schedule.

## Business Impact

The incorrect system time was disrupting the user's meeting schedule and creating confusion around appointment and communication times.

## Troubleshooting

1. Reviewed the reported symptoms and confirmed the issue affected the workstation's system time.
2. Confirmed that restarting the computer had not resolved the issue.
3. Remotely accessed the user's workstation with permission.
4. Reviewed the Windows date and time settings.
5. Identified that the workstation was configured for the wrong time zone.
6. Changed the time zone from Eastern Time to Central Time (UTC-06:00).
7. Synchronised the workstation clock with the configured time server.
8. Confirmed that the time synchronisation completed successfully.

## Root Cause

The workstation was configured with the incorrect time zone, causing the system clock and Microsoft Teams meeting times to display one hour incorrectly.

## Resolution

Changed the workstation's time zone to Central Time (UTC-06:00) and synchronised the system clock.

## Verification

Confirmed that Windows successfully synchronised the clock after the time-zone correction and asked the user to verify that the system time and Teams meetings were displaying correctly.

## Skills Demonstrated

- Windows 11 troubleshooting
- Date and time configuration
- Time-zone troubleshooting
- System clock synchronisation
- Microsoft Teams support
- Remote user support
- Root cause analysis
- End-user communication
- Incident resolution
