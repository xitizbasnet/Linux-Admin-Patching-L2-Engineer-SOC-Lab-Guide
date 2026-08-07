# Quick Reference — Essential L2 Linux Commands

## Overview

This quick reference guide provides commonly used Linux commands for **L2 Linux Administrators, SOC Engineers, and Infrastructure Operations teams** working in enterprise production environments.

The commands are grouped by operational category to support daily troubleshooting, monitoring, administration, security checks, and incident response activities.

> ⚠️ **Important**
>
> Always test commands and operational procedures in a lab or non-production environment before applying changes to production systems. Follow your organization's approved Change Management process for all production activities.

---

# Essential Linux Command Reference

| Category                | Command                                      | Purpose                                                      |
| ----------------------- | -------------------------------------------- | ------------------------------------------------------------ |
| 🖥️ System Information  | `hostnamectl` / `uname -r`                   | Display hostname and kernel version                          |
| ⚙️ CPU Monitoring       | `mpstat -P ALL 2 5`                          | Display per-CPU usage statistics                             |
| 🧠 Memory Monitoring    | `free -h` / `vmstat -s`                      | Review memory and swap usage overview                        |
| 💾 Disk Monitoring      | `df -hT` / `iostat -xz 2 5`                  | Check disk space utilization and I/O performance             |
| 🔄 Process Monitoring   | `ps aux --sort=-%cpu \| head -10`            | Identify top CPU-consuming processes                         |
| 📜 Log Analysis         | `journalctl -xe` / `dmesg -T \| tail -50`    | Review system and kernel error logs                          |
| ⚙️ Service Management   | `systemctl --failed`                         | List all failed system services                              |
| 🌐 Network Checks       | `ss -tlnp` / `netstat -tuln`                 | Display listening ports and network services                 |
| 📦 LVM Management       | `pvs` / `vgs` / `lvs`                        | Display Physical Volumes, Volume Groups, and Logical Volumes |
| 🔄 Patch Management     | `yum check-update` / `apt list --upgradable` | Check available operating system updates                     |
| 🔐 Security Validation  | `getenforce` / `firewall-cmd --list-all`     | Verify SELinux status and firewall configuration             |
| 💿 Backup Monitoring    | `veeamconfig job list`                       | Display backup job status                                    |
| 👤 User Auditing        | `who` / `last` / `grep sudo /var/log/secure` | Review user activity and privileged access usage             |
| 📊 Performance Analysis | `sar -u 1 10` / `iotop -o`                   | Analyze historical and real-time performance metrics         |

---

# Command Usage Categories

## System Administration

### Hostname & Kernel Verification

```bash
hostnamectl
```

```bash
uname -r
```

Used for:

* Confirming server identity
* Validating kernel version
* Supporting patch verification activities

---

## Performance Monitoring

### CPU Analysis

```bash
mpstat -P ALL 2 5
```

Used for:

* Per-CPU utilization analysis
* Identifying CPU imbalance or saturation

---

### Memory Analysis

```bash
free -h
```

```bash
vmstat -s
```

Used for:

* Memory utilization checks
* Swap usage analysis
* Performance troubleshooting

---

## Storage Monitoring

### Disk Space Check

```bash
df -hT
```

### Disk I/O Analysis

```bash
iostat -xz 2 5
```

Used for:

* Filesystem capacity checks
* Storage performance troubleshooting

---

## Process Management

### Identify High CPU Processes

```bash
ps aux --sort=-%cpu | head -10
```

Used for:

* Finding CPU-intensive applications
* Initial performance investigation

---

## Log Investigation

### Review System Errors

```bash
journalctl -xe
```

### Review Kernel Messages

```bash
dmesg -T | tail -50
```

Used for:

* OS troubleshooting
* Hardware issue identification
* Kernel error analysis

---

## Service Management

### Identify Failed Services

```bash
systemctl --failed
```

Used for:

* Service health validation
* Startup failure investigation

---

## Network Troubleshooting

### Check Listening Ports

```bash
ss -tlnp
```

```bash
netstat -tuln
```

Used for:

* Port validation
* Application connectivity checks

---

## Storage Management (LVM)

### Review LVM Configuration

```bash
pvs
```

```bash
vgs
```

```bash
lvs
```

Used for:

* Physical Volume checks
* Volume Group verification
* Logical Volume management

---

## Patch Management

### RHEL/CentOS

```bash
yum check-update
```

### Ubuntu

```bash
apt list --upgradable
```

Used for:

* Identifying available operating system updates
* Patch planning activities

---

## Security Validation

### Check SELinux Status

```bash
getenforce
```

### Check Firewall Configuration

```bash
firewall-cmd --list-all
```

Used for:

* Security compliance checks
* Firewall validation

---

## Backup Operations

### Check Backup Jobs

```bash
veeamconfig job list
```

Used for:

* Backup job verification
* Backup monitoring activities

---

## User Activity Auditing

### Current Logged-In Users

```bash
who
```

### Login History

```bash
last
```

### Sudo Activity Audit

```bash
grep sudo /var/log/secure
```

Used for:

* User activity reviews
* Privileged access auditing

---

## Performance Analysis

### CPU Historical Statistics

```bash
sar -u 1 10
```

### Live Disk I/O Monitoring

```bash
iotop -o
```

Used for:

* Performance trend analysis
* Real-time workload investigation

---

# Operational Guidelines

> 💡 **L2 Linux Operations Best Practices**

* Use this command reference as a troubleshooting aid during daily operational activities.
* Validate commands in a lab environment before production execution.
* Follow approved Change Management procedures before making production changes.
* Capture command outputs as evidence during incident troubleshooting.
* Document all production activities in the appropriate ticketing system.

---

## Intended Audience

This Lab Guide is designed for:

* Linux L2 Engineers
* SOC Engineers
* Infrastructure Operations Teams

operating in **24×7 enterprise support environments**.
