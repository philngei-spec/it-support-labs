# Lab 07 – Windows Disk & Storage Troubleshooting

## Objective

Troubleshoot a Windows system experiencing low disk space, identify the source of excessive storage usage, safely remove the unnecessary data, and verify that disk capacity has been restored.

## Environment

- Windows Server 2025 Virtual Machine
- VMware Workstation
- Windows PowerShell
- NTFS File System
- Administrative Privileges

## Scenario

A Windows system is experiencing low disk space on the system drive.

In this controlled lab, a large test file was created to simulate excessive disk usage. The objective was to investigate the storage problem as an IT Support Technician, identify the root cause, safely resolve the issue, and verify that storage capacity returned to normal.

---

## 1. Establishing the Storage Baseline

PowerShell was opened with administrative privileges and the available volumes were checked using:

```powershell
Get-Volume
```

The Windows system drive was identified as **C:**.

Initial findings:

- Total capacity: approximately **58.34 GB**
- Available space: approximately **35.93 GB**
- File system: **NTFS**
- Health status: **Healthy**
- Operational status: **OK**

This established the normal storage baseline before introducing the simulated issue.

![Initial disk status](screenshots/lab07/01-initial-disk-status.png)

---

## 2. Simulating a Low Disk Space Issue

A dedicated directory was created for the controlled test:

```powershell
New-Item -ItemType Directory -Path C:\LabStorage -Force
```

A large test file was then created:

```powershell
fsutil file createnew C:\LabStorage\large-test-file.dat 30000000000
```

The C: drive was checked again:

```powershell
Get-Volume -DriveLetter C
```

Available storage had fallen to approximately **7.96 GB** from the original **35.93 GB**.

The volume still reported:

- Health Status: **Healthy**
- Operational Status: **OK**

This indicated that the problem was related to storage consumption rather than an obvious disk-health failure.

![Low disk space](screenshots/lab07/02-low-disk-space.png)

---

## 3. Investigating the Storage Problem

Rather than immediately deleting files, the directories located at the root of the C: drive were inspected:

```powershell
Get-ChildItem C:\ -Force -ErrorAction SilentlyContinue |
Where-Object { $_.PSIsContainer } |
Select-Object Name, FullName
```

The investigation displayed the main directories on the system drive, including:

```text
C:\LabStorage
C:\Program Files
C:\Program Files (x86)
C:\ProgramData
C:\Users
C:\Windows
```

The `C:\LabStorage` directory was selected for further investigation.

![Storage directories investigation](screenshots/lab07/03-storage-directories-investigation.png)

---

## 4. Root Cause Analysis

The contents of the suspected directory were measured:

```powershell
Get-ChildItem C:\LabStorage -File -Recurse |
Measure-Object -Property Length -Sum
```

The command returned a total size of:

```text
30000000000 bytes
```

The file size was then converted into gigabytes for easier analysis:

```powershell
Get-ChildItem C:\LabStorage |
Select-Object Name, @{Name="SizeGB";Expression={[math]::Round($_.Length/1GB,2)}}
```

The investigation identified:

```text
Name                    SizeGB
----                    ------
large-test-file.dat      27.94
```

### Root Cause

The `large-test-file.dat` file was consuming approximately **27.94 GB** of disk capacity.

This accounted for the significant reduction in available storage on the Windows system drive.

![Large file root cause](screenshots/lab07/04-large-file-root-cause.png)

---

## 5. Resolution

After confirming that the identified file was the controlled test file and was safe to remove, it was deleted using PowerShell:

```powershell
Remove-Item "C:\LabStorage\large-test-file.dat" -Force
```

The now-empty test directory was also removed:

```powershell
Remove-Item "C:\LabStorage" -Force
```

This removed the unnecessary storage consumption from the system drive.

---

## 6. Post-Resolution Verification

The C: drive was checked again using:

```powershell
Get-Volume -DriveLetter C
```

The results showed:

- Total capacity: approximately **58.34 GB**
- Available space: approximately **35.95 GB**
- File system: **NTFS**
- Health status: **Healthy**
- Operational status: **OK**

Available disk space had therefore increased from approximately **7.96 GB to 35.95 GB**.

![Storage recovered in PowerShell](screenshots/lab07/05-storage-recovered-powershell.png)

---

## 7. GUI Verification

Windows File Explorer was opened and **This PC** was used as a secondary verification method.

The Windows C: drive displayed:

```text
35.9 GB free of 58.3 GB
```

This independently confirmed that the disk space had been successfully recovered.

![Storage recovered in File Explorer](screenshots/lab07/06-storage-recovered-file-explorer.png)

---

## Troubleshooting Summary

| Stage | Finding |
|---|---|
| Initial State | C: had approximately 35.93 GB available |
| Reported Issue | Available storage reduced significantly |
| Low-Space Reading | Approximately 7.96 GB remaining |
| Disk Health | Healthy / OK |
| Investigation | PowerShell used to inspect directories and file sizes |
| Root Cause | `large-test-file.dat` consuming approximately 27.94 GB |
| Resolution | Unnecessary test file and directory removed |
| Final Verification | Approximately 35.95 GB available |
| Result | Storage successfully restored |

---

## Commands Used

```powershell
Get-Volume

New-Item -ItemType Directory -Path C:\LabStorage -Force

fsutil file createnew C:\LabStorage\large-test-file.dat 30000000000

Get-Volume -DriveLetter C

Get-ChildItem C:\ -Force -ErrorAction SilentlyContinue |
Where-Object { $_.PSIsContainer } |
Select-Object Name, FullName

Get-ChildItem C:\LabStorage -File -Recurse |
Measure-Object -Property Length -Sum

Get-ChildItem C:\LabStorage |
Select-Object Name, @{Name="SizeGB";Expression={[math]::Round($_.Length/1GB,2)}}

Remove-Item "C:\LabStorage\large-test-file.dat" -Force

Remove-Item "C:\LabStorage" -Force

Get-Volume -DriveLetter C
```

---

## Skills Demonstrated

- Windows disk and storage troubleshooting
- PowerShell administration
- Disk capacity analysis
- Windows volume management
- File and directory investigation
- `Get-Volume`
- `Get-ChildItem`
- `Measure-Object`
- PowerShell pipeline usage
- Root cause analysis
- Safe file remediation
- Command-line troubleshooting
- GUI and CLI verification
- Technical documentation

---

## Key Learning

This lab demonstrated that low disk space does not necessarily indicate a failing disk.

A structured troubleshooting process was used to first establish the condition of the volume, investigate storage consumption, identify the specific file responsible for excessive usage, safely remove it, and verify that the expected capacity was restored.

The exercise also demonstrated the importance of **investigating and confirming the root cause before deleting data**, which is an important principle when supporting users and production systems.

---

## Result

**Issue successfully resolved.**

The Windows C: drive recovered from approximately **7.96 GB available space to 35.95 GB**, while remaining **Healthy** and operationally **OK**.
