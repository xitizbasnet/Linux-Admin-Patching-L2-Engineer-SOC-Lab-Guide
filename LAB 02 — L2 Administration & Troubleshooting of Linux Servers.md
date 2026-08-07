# LAB 02 — L2 Administration & Troubleshooting of Linux Servers

## Overview

This lab focuses on performing **L2-level Linux administration and troubleshooting** in enterprise production environments. It covers system health validation, operating system verification, service management, authentication auditing, secure remote access, file management, and process administration across **RHEL**, **CentOS**, and **Ubuntu** servers.

---

## Objective

Perform L2-level administration, configuration, and troubleshooting on **RHEL**, **CentOS**, and **Ubuntu** production servers.

---

## Scope

* RHEL 7/8/9
* CentOS 7/8
* Ubuntu 20.04/22.04
* Production & customer environments

---

# Task 2.1 — Server Health Check Procedure

## Step 1 — System Uptime & Load Check

Verify the server uptime, logged-in users, and system load averages.

### Check System Uptime

```bash
uptime
```

### Display Logged-In Users

```bash
w
```

### Verify

* System uptime
* Number of users currently logged in
* Load averages for:

  * 1 minute
  * 5 minutes
  * 15 minutes

> ⚠️ **Warning**
>
> Load average greater than the number of available CPU cores indicates that the server is under stress. Investigate immediately.

---

## Step 2 — OS & Kernel Version Verification

Verify the operating system version, kernel version, and hostname.

### Display Operating System Information

```bash
cat /etc/os-release
```

### Display Kernel Version

```bash
uname -r
```

### Display Host Information

```bash
hostnamectl
```

### Verify

* Operating system version
* Kernel version
* Hostname

> **Important**
>
> Confirm that the operating system version, kernel version, and hostname match the Configuration Management Database (CMDB) records.

---

## Step 3 — Check Running Services

Review the status of active services and identify failed services.

### List Running Services

```bash
systemctl list-units --type=service --state=running
```

### Check Service Status

```bash
systemctl status
```

### Display Failed Services

```bash
systemctl --failed
```

### Restart a Failed Service

> Perform this action **only after confirming an approved change record**.

```bash
systemctl restart <service_name>
```

### Review Service Logs

```bash
journalctl -u <service_name> -n 50 --no-pager
```

---

## Step 4 — User & Authentication Audit

Review active users, login history, and authentication failures.

### Display Logged-In Users

```bash
who
```

### View Recent Login History

```bash
last | head -20
```

### Display Interactive User Accounts

```bash
cat /etc/passwd | grep -v nologin | grep -v false
```

### Review Failed Login Attempts (RHEL/CentOS)

```bash
grep 'Failed password' /var/log/secure | tail -20
```

### Review Failed Login Attempts (Ubuntu)

```bash
grep 'Failed password' /var/log/auth.log | tail -20
```

> **Note**
>
> Investigate unexpected user activity, repeated authentication failures, or unauthorized root login attempts.

---

# Task 2.2 — Remote Access & Basic Administration

## Step 5 — Secure SSH Access

Connect securely to the target Linux server using an SSH key.

### Connect Using SSH

```bash
ssh -i ~/.ssh/id_rsa username@server_ip
```

### Verify SSH Daemon Status

```bash
ss -tlnp | grep sshd
```

### Review SSH Configuration

```bash
cat /etc/ssh/sshd_config | grep -E 'Port|PermitRoot|PasswordAuth'
```

> **Important**
>
> Verify that the SSH daemon is running and listening on the correct port before troubleshooting connectivity issues.

---

## Step 6 — File & Directory Management

Review log directories and identify large or outdated log files.

### List Log Directory Contents

```bash
ls -lath /var/log/
```

### Find Old Large Log Files

```bash
find / -name '*.log' -mtime +30 -size +100M 2>/dev/null
```

### Display Largest Log Directories

```bash
du -sh /var/log/* | sort -rh | head -10
```

> ⚠️ **Warning**
>
> Never delete files without confirming with the application team. Move them to an archive instead.

### Archive Application Logs

```bash
tar -czf /backup/old_logs_$(date +%F).tar.gz /var/log/app/
```

---

## Step 7 — Process Management

Review running processes and manage system resource utilization.

### Display Top CPU-Consuming Processes

```bash
ps aux --sort=-%cpu | head -15
```

### View Active Processes

```bash
top -bn1 | head -20
```

### Terminate a Process

> ⚠️ Use only after receiving the necessary approval.

```bash
kill -9 <PID>
```

### Lower Process Priority

```bash
nice -n 10 <command>
```

### Change the Priority of a Running Process

```bash
renice -n 15 -p <PID>
```

---

# Best Practice Tips

> 💡 **Operational Best Practices**

* Never restart production services without a valid change ticket or explicit manager approval.
* Always capture screenshots or save command outputs before making changes. Operational evidence is critical.
* Use `sudo -i` sparingly; prefer `sudo <command>` for individual privileged actions.
* Validate the operating system patch level and kernel version against the client's approved baseline before performing maintenance.
* Check the server's CMDB entry for any maintenance window restrictions before rebooting a system.
* Use `screen` or `tmux` for long-running tasks to prevent interruptions caused by session disconnections.

---

## Expected Outcome

After completing this lab, you should be able to:

* Perform routine Linux server health checks.
* Verify operating system and kernel information.
* Monitor and manage system services.
* Audit user authentication and login activity.
* Establish secure remote SSH connections.
* Manage files, directories, and log archives.
* Monitor and control Linux processes using enterprise best practices.

---

> **Training Material**
>
> **Linux L2 Admin & Patching — SOC Lab Guide**
> **For SOC / Linux L2 Engineers | Internal Training Material | All Rights Reserved**
