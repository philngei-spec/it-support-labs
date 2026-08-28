# Service Desk Simulation 19 – Employee Offboarding & Account Deprovisioning

## Ticket
**Requested by:** David Wu  
**Employee:** Sarah Mitchell  
**Department:** Marketing  
**Issue:** Employee leaving – account and company resources need to be deprovisioned

## Problem Description
HR requested the secure offboarding of an employee whose employment was ending. The request required the employee's account access, licences, group memberships and assigned company device to be handled according to the organisation's offboarding procedure.

The request had been approved by the HR Director and the employee's manager had been notified.

## Initial Assessment
Because employee offboarding affects organisational security and access control, the request was verified as authorised before making any account changes.

The employee account was identified using the supplied username and HR information.

## Resolution

1. Opened the Directory administration tool.
2. Located the employee account using the username provided in the authorised request.
3. Verified that the correct employee account had been selected.
4. Disabled the account rather than deleting it.
5. Reset the account password to prevent further authentication.
6. Removed assigned software licences.
7. Removed the employee from organisational groups while retaining the required Domain Users membership.
8. Opened Asset Management and located the device assigned to the employee.
9. Processed the device return using the appropriate return procedure.
10. Confirmed that the device was returned to available inventory.
11. Verified that the employee account had been successfully deprovisioned.

## Root Cause
This was a planned employee offboarding request rather than a technical fault. Access needed to be securely revoked following the employee's departure.

## Resolution Summary
The employee account was disabled, credentials were reset, unnecessary licences and group memberships were removed, and the assigned company device was returned to inventory.

## Verification
Confirmed that:
- The user account was disabled.
- The password had been reset.
- Software licences were removed.
- Unnecessary group memberships were removed.
- The assigned device was returned to stock.
- The offboarding requirements were completed successfully.

## Security Considerations
The account was disabled rather than deleted to preserve organisational records while preventing further access. Account changes were performed only after confirming that the offboarding request had appropriate HR authorization.

## Skills Demonstrated
- User account administration
- Account deprovisioning
- Identity and access management
- Access control
- Password administration
- Group membership management
- Software licence management
- IT asset management
- Employee offboarding
- Security compliance
- Following authorised change procedures
