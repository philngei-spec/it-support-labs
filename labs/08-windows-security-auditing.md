# Lab 08 – Windows Security Auditing

## Objective
To investigate Windows Security audit logs and understand how successful and failed logon attempts are recorded using Windows Event Viewer.

## Tools Used
- Windows Event Viewer
- Local Security Policy
- Advanced Audit Policy Configuration

## Practical Tasks

1. Opened Local Security Policy.
2. Navigated to Local Policies → Audit Policy.
3. Investigated the Audit logon events setting.
4. Identified that Success and Failure auditing were initially disabled.
5. Examined Windows Security logs using Event Viewer.
6. Filtered security events to investigate successful and unsuccessful logon attempts.

## Findings

### Event ID 4624 – Successful Logon
Identifies a successful account logon.

### Event ID 4625 – Failed Logon
Identifies an unsuccessful account logon.

The investigated failed logon event showed:
- Account: Setup
- Logon Type: 2 (Interactive logon)
- Failure reason: Unknown user name or bad password.
- Status: 0xC000006D
- SubStatus: 0xC000006A

### Technical Observation
The Audit logon events policy initially had neither Success nor Failure enabled. This explained why the expected audit events were not initially appearing in the investigation.

## Evidence

Screenshots are stored in `screenshots/lab08/`:

- `Failed logon (Event ID 4625).png`
- `Successful logon (Event ID 4624).png`

## Skills Demonstrated
- Windows Event Viewer
- Security log investigation
- Windows authentication troubleshooting
- Security auditing fundamentals
- Event ID identification and analysis
- Technical documentation

## Outcome
Successfully investigated Windows Security audit events and documented the differences between successful and failed logon attempts.
