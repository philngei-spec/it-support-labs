# Service Desk Simulation 09 – Department Head Access Provisioning

## Incident Summary

A user had been promoted to Department Head and required the same management-level access previously assigned to the former manager.

The user already had standard Engineering department access, but could not access management resources such as budget reports, purchase approval tools, or team management functions.

## User

- User: Tom Wilson
- Department: Engineering
- Priority: High
- Request Type: Access Modification / Promotion
- Required Group: Management

## Business Impact

The user was unable to approve pending purchase orders or access management tools required for the new role.

The lack of access was delaying team approvals and affecting departmental operations.

## Authorisation

Before making the access change, the request was reviewed and confirmed to be authorised:

- HR had approved the promotion
- The department VP had approved management access
- The ticket explicitly requested membership in the `Management` group

## Troubleshooting and Resolution

1. Reviewed the ticket details and business impact.
2. Confirmed that the promotion and elevated access had been authorised.
3. Opened the Directory administration tool.
4. Located Tom Wilson’s user account.
5. Reviewed the existing group memberships.
6. Confirmed that the user currently had standard departmental access.
7. Added the user to the `Management` group.
8. Verified that the Management group membership was successfully applied.
9. Contacted the user and asked them to test the required management resources.
10. Received confirmation that the required access was working successfully.

## Root Cause

The user’s account had not yet been updated with the additional group membership required following the promotion to Department Head.

## Resolution

The user was added to the `Management` group after confirming the appropriate authorisation.

The user then successfully verified access to the required management resources and approval tools.

## Security Considerations

Elevated access was only provisioned after confirming that the promotion and management permissions had been formally authorised.

Existing standard departmental access was retained because the ticket did not request its removal.

This follows the principle of granting only the access required for the user’s approved role.

## Tools & Technologies

- Directory administration
- User account management
- Group membership management
- Role-based access control
- ServiceDesk Simulator
- Team Chat

## Skills Demonstrated

- Identity and access management
- Role-based access control
- Group membership administration
- Access request validation
- Privilege management
- Security awareness
- Incident prioritisation
- End-user communication
- Verification before ticket closure
- Technical documentation

## Verification

The user confirmed that the required management resources and approval tools were accessible after the account was added to the Management group.

## Outcome

Successfully provisioned authorised management-level access for a newly promoted Department Head and verified the change with the user.

> This lab was completed in a simulated service desk environment using fictional user information.
