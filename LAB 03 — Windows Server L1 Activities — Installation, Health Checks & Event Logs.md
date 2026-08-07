# LAB 03 — Windows Server L1 Activities — Installation, Health Checks & Event Logs

## Overview

This lab covers essential **Windows Server L1 operational tasks**, including system health verification, service monitoring, disk management, and event log analysis. These activities help administrators proactively monitor server health, identify potential issues, and maintain stable Windows Server environments.

---

## Objective

Execute Windows Server L1 tasks including installation, health monitoring, disk management, and event log analysis.

---

## Scope

* Windows Server 2016/2019/2022
* Services
* Disk Management
* Event Viewer
* PowerShell

---

# Task 3.1 — Windows Server Health Check

## Step 1 — System Information & Resource Check

Open **PowerShell** as **Administrator** and execute the following commands.

### Display Operating System Information

```powershell
Get-ComputerInfo | Select-Object OsName, OsVersion, CsName, TotalPhysicalMemory
```

### Display Top CPU-Consuming Processes

```powershell
Get-Process | Sort-Object CPU -Descending | Select-Object -First 10
```

### Check Available Disk Space (C:)

```powershell
Get-PSDrive C | Select-Object Used, Free
```

### Verify

* Operating system name and version
* Server hostname
* Total physical memory
* Top CPU-consuming processes
* Available disk space

---

## Step 2 — Service Monitoring

Identify Windows services that are configured to start automatically but are currently stopped.

### Check Stopped Automatic Services

```powershell
Get-Service | Where-Object {$_.Status -eq 'Stopped' -and $_.StartType -eq 'Automatic'}
```

### Restart a Stopped Service

```powershell
Restart-Service -Name 'Spooler' -Force
```

### Review Recent Application Errors

```powershell
Get-EventLog -LogName Application -EntryType Error -Newest 20
```

> **Important**
>
> Before restarting any production service, verify whether a maintenance window or approved change request is required.

---

## Step 3 — Disk Management

Review disk utilization and available storage capacity.

### Display File System Drives

```powershell
Get-PSDrive -PSProvider FileSystem
```

### Display Physical Disks

```powershell
Get-Disk | Format-Table -AutoSize
```

### Display Volume Information

```powershell
Get-Volume | Format-Table DriveLetter, FileSystem, Size, SizeRemaining -AutoSize
```

> ⚠️ **Warning**
>
> Alert if any volume is above **85%** usage. Escalate immediately if utilization exceeds **90%**.

### Extend a Volume

If unallocated space is available, extend the partition using:

```powershell
Resize-Partition -DriveLetter C -Size (Get-PartitionSupportedSize -DriveLetter C).SizeMax
```

> **Note**
>
> Confirm that sufficient unallocated space exists before attempting to extend a partition.

---

## Step 4 — Event Log Analysis

Review Windows event logs to identify system errors, warnings, and authentication issues.

### Open Event Viewer

Run the following command from **Run** (`Win + R`) or PowerShell:

```text
eventvwr.msc
```

### Display Recent System Errors and Warnings

```powershell
Get-EventLog -LogName System -EntryType Error,Warning -Newest 50 | Format-Table -AutoSize
```

### Review Failed Login Attempts

```powershell
Get-EventLog -LogName Security -InstanceId 4625 -Newest 20
```

### Display Critical System Events

```powershell
Get-WinEvent -FilterHashtable @{LogName='System'; Level=2} -MaxEvents 30
```

### Export System Logs

```powershell
Get-EventLog -LogName System -Newest 200 | Export-Csv C:\Logs\syslog.csv -NoTypeInformation
```

> **Tip**
>
> Export event logs before extensive troubleshooting to preserve historical data for analysis and reporting.

---

# Best Practice Tips

> 💡 **Operational Best Practices**

* Always run **PowerShell as Administrator** when performing disk and service operations.
* Filter **Event Viewer** by important Event IDs such as:

  * **7045** — New service installed
  * **4625** — Failed login attempt
  * **41** — Unexpected reboot
* Create a baseline server health report template in Excel and complete it at the beginning of every shift.
* Use `wmic` or `Get-WmiObject` to collect Windows hardware inventory information.
* Never format or shrink a disk partition without a full backup and an approved change ticket.
* Memorize common shutdown-related Event IDs:

  * **1074** — Planned shutdown
  * **6008** — Unexpected shutdown

---

## Expected Outcome

After completing this lab, you should be able to:

* Verify Windows Server health and resource utilization.
* Monitor and manage Windows services.
* Review disk usage and extend partitions when appropriate.
* Analyze Windows Event Logs for errors, warnings, and security events.
* Export event logs for troubleshooting and reporting.
* Follow operational best practices for Windows Server administration.
