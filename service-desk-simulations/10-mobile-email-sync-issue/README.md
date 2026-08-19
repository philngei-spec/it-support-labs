# Service Desk Simulation 10 – Mobile Email Sync Issue

## Incident Summary

A remote Engineering user reported that work email had stopped syncing on their mobile device and displayed a "Cannot connect to server" message.

The user confirmed that the phone had internet connectivity, other mobile applications were working normally, and work email remained accessible from their laptop.

## Ticket Details

- Ticket: INC837873
- User: David Wu
- Department: Engineering
- Location: Remote
- Priority: Medium
- Issue Type: Mobile Email / Application Support

## Business Impact

The user was unable to check work email while away from their laptop and was at risk of missing urgent messages.

## Initial Troubleshooting

The following information was reviewed:

- The mobile device had a working internet connection.
- Other applications on the phone were functioning normally.
- Work email remained accessible from the user's laptop.
- The issue was therefore isolated to the mobile email application rather than the user's account or general network connectivity.

## Diagnosis

Because the same email account worked successfully on another device, the account and underlying email service were operational.

The fault was isolated to the mobile email application, which appeared to be in a corrupted or failed application state.

## Resolution

The user was instructed to:

1. Uninstall the email application from the mobile device.
2. Reinstall the application from the app store.
3. Sign back in using the work account.
4. Check whether email synchronisation resumed.

After completing these steps, the user confirmed that the mobile email application was working again.

## Root Cause

The mobile email application was in a faulty application state that prevented it from communicating correctly with the email service.

Reinstalling the application restored its configuration and connectivity.

## Verification

The user tested the application after reinstalling it and confirmed that email was working and syncing normally again.

The incident was therefore resolved following successful user verification.

## Skills Demonstrated

- Service desk incident management
- Mobile device troubleshooting
- Email troubleshooting
- Application troubleshooting
- Fault isolation
- Connectivity assessment
- Logical troubleshooting
- Remote user support
- End-user communication
- User verification before closure
- Technical documentation

## Troubleshooting Approach

This incident demonstrated an important troubleshooting principle: isolate the affected component before applying a fix.

Because internet connectivity and email access from another device were both working, unnecessary changes to the user's account, password, network configuration, or email service were avoided.

## Outcome

Successfully restored mobile email access by isolating the issue to the mobile application, guiding the remote user through application reinstallation, and obtaining confirmation that email synchronisation had been restored.

> This lab was completed in a simulated service desk environment using fictional user information.
