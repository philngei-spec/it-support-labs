# Lab 06 - Event Viewer and Log Analysis

## Objective

Use Windows Event Viewer to examine system logs, identify errors and warnings, filter events, and perform basic troubleshooting to verify system and network functionality.

---

## Tools Used

- Windows Server 2025
- Windows Event Viewer
- Command Prompt
- VMware Workstation

---

## Steps Performed

### Step 1 - Opened Event Viewer

Opened Windows Event Viewer and reviewed the available Windows logs, including Application, Security, Setup, and System.

![Event Viewer Overview](screenshots/lab06/01-event-viewer-overview.jpg.png)

### Step 2 - Reviewed System Logs

Navigated to:

Windows Logs > System

Reviewed system events and identified Information, Warning, Error, and Critical events.

### Step 3 - Investigated a System Error

Selected an error event to examine its Event ID, source, severity level, date/time, and description.

The selected TPM-WMI event showed Event ID 1796 relating to Secure Boot.

![System Error Event](screenshots/lab06/02-system-error-event.jpg.png)

### Step 4 - Filtered the System Log

Used "Filter Current Log" to display Critical, Error, and Warning events, making it easier to identify events that may require troubleshooting.

![Filtered System Events](screenshots/lab06/03-filtered-system-events.jpg.png)

### Step 5 - Tested Network Connectivity

Opened Command Prompt and tested external network connectivity using:

```cmd
ping 8.8.8.8
ping google.com
```

Both tests returned successful replies with 0% packet loss.

### step 6 - Verified Network Configuration and Gateway Connectivity

Used ipconfig to review the server's IP configuration and identify the default gateway.

The default gateway was identified as 192.168.107.2

Tested connectivity to the gateway using:

cmd
ping 192.168.107.2

The gateway responded successfully with 0% packet loss

### Verification

Confirmed that Windows Event Viewer could be used to identify and filter system events. Network testing also confirmed successful connectivity to the default gateway, an external IP address, and a domain name.

### Result

Successfully reviewed Windows system logs, identified errors and warnings, filtered relevant events, and performed network connectivity tests to assist with troubleshooting.

### Skills Demonstrated

Windows Event Viewer
Windows Server Administration
System Log Analysis
Event ID Investigation
Network Troubleshooting
Command Prompt
IP Configuration
Ping Testing
Troubleshooting and Documentation