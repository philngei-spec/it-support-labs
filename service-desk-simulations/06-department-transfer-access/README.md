# Service Desk Simulation 06 – Department Transfer Access Modification

## Incident Summary

An employee transferred from the Engineering department to IT Infrastructure and could no longer access the files and folders required for her new role.

The request required updating the user's directory group memberships while ensuring that access associated with the previous department was revoked.

## User

- Employee: Kavita Patel
- Previous Department: Engineering
- New Department: IT Infrastructure
- Request Type: Access Modification / Department Transfer

## Business Impact

The employee required access to IT Infrastructure resources to perform her new role. Her previous Engineering permissions also needed to be removed in accordance with security and least-privilege principles.

## Troubleshooting and Resolution

1. Reviewed the service request and confirmed the employee's department transfer.
2. Opened the Directory administration tool.
3. Located the user's account using the username kpatel.
4. Reviewed the user's existing group memberships.
5. Removed the user from the Engineering group to revoke access associated with the previous role.
6. Added the user to the IT Infrastructure group to provision the required new access.
7. Verified that the directory membership changes were successfully applied.
8. Confirmed that the access modification was completed.

## Resolution

The user's previous Engineering access was revoked and the required IT Infrastructure access was successfully provisioned.

The account was updated according to the employee's new role and departmental responsibilities.

## Security Considerations

Removing access associated with the employee's previous role helps maintain the principle of least privilege and reduces unnecessary access to organisational resources.

## Tools & Technologies

- Directory administration
- User account management
- Group membership management
- Access control
- ServiceDesk Simulator

## Skills Demonstrated

- Identity and access management
- User account administration
- Group-based access control
- Access provisioning and deprovisioning
- Principle of least privilege
- Service request handling
- Security awareness
- Technical documentation

## Outcome

Successfully completed a department-transfer access modification by revoking obsolete permissions and provisioning the access required for the employee's new role.

> This lab was completed in a simulated service desk environment using fictional user information.
