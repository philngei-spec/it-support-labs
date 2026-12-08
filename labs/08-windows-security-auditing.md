# Lab 08 – Windows Security Auditing

## 1. Objective
The objective of this lab was to configure Windows Security Auditing and investigate successful and failed logon attempts using Windows Event Viewer.

## 2. Tools Used
- Windows 11
- Event Viewer
- Local Security Policy
- Advanced Audit Policy Configuration

## 3. Practical Tasks Completed

### Task 1: Accessing Windows Security Logs
Opened Event Viewer and navigated to:

Windows Logs → Security

Examined the available security audit events.

### Task 2: Investigating Successful Logons
Filtered the Security log using Event ID 4624.

Identified successful logon events and examined their properties.

Findings:
- Event ID: 4624
- Description: An account was successfully logged on.
- Logon Type 2: Interactive logon.
- Logon Type 5: Service logon.

### Task 3: Investigating Failed Logons
Filtered the Security log using Event ID 4625.

Identified a failed interactive logon attempt.

Findings:
- Event ID: 4625
- Account: Setup
- Logon Type: 2
- Failure reason: Unknown user name or bad password.
- Status: 0xC000006D
- Substatus: 0xC000006A

### Task 4: Configuring Audit Logon Events
Opened Local Security Policy and navigated to:

Security Settings → Local Policies → Audit Policy → Audit logon events.

Examined the Success and Failure auditing options.

## 4. Key Learning Outcomes
- Understanding Windows Security Event Viewer.
- Identifying successful and failed authentication attempts.
- Understanding Windows Security Event IDs 4624 and 4625.
- Differentiating interactive and service logon types.
- Understanding how Windows records authentication failures.
- Learning how audit policies support security monitoring and troubleshooting.

## 5. Conclusion
This practical lab provided hands-on experience investigating Windows authentication events and understanding how security auditing helps administrators monitor account access and identify potential authentication problems.

## 6. Evidence
Screenshots of Event Viewer, Security Audit Events and Local Security Policy configuration are retained as practical evidence for this lab.
