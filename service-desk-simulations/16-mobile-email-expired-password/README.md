# Service Desk Simulation 16 – Mobile Email Access / Expired Password

## Ticket
**Ticket:** INC327447  
**User:** Michael Brown  
**Priority:** Medium  
**Issue:** Cannot access work email on mobile device

## Problem Description
The user reported that work email had stopped working on their phone and displayed a "Cannot connect to server" message.

Unlike a device-specific email problem, the user also confirmed that email was inaccessible from both their laptop and webmail.

## Initial Assessment
The following checks were already known:

- The phone had internet access.
- Other applications on the phone worked normally.
- Email failed on the phone.
- Email also failed on the laptop.
- Webmail access was also unavailable.

Because the problem affected multiple devices, the issue was isolated to the user's account or authentication rather than the mobile device itself.

## Troubleshooting and Resolution

1. Contacted the user and confirmed that they had not recently changed their password and had not received a visible lockout message.
2. Opened the Directory administration tool.
3. Located Michael Brown's user account.
4. Verified the user's identity using the required verification process.
5. Checked the account status.
6. Identified that the user's password had expired.
7. Reset the account password.
8. Provided the user with the temporary/new credentials through the approved support channel.
9. Asked the user to sign in again and verify access to work email.
10. Confirmed that email access was restored.

## Root Cause
The user's domain password had expired.

Because the same account credentials were used across the mobile email client, laptop, and webmail, the expired password prevented authentication on all devices.

## Resolution
The user's identity was verified and the expired password was reset through the Directory administration tool.

After signing in with the updated credentials, the user regained access to work email.

## Skills Demonstrated
- Account troubleshooting
- Authentication troubleshooting
- Cross-device fault isolation
- Identity verification
- Password reset procedures
- Directory administration
- Email support
- Security-conscious account management
- User communication
- Incident verification and closure

## Outcome
Successfully identified an account-level authentication problem, reset the expired password after verifying the user's identity, and restored email access across the user's devices.
