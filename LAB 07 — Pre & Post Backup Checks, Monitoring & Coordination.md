# LAB 07 — Pre & Post Backup Checks, Monitoring & Coordination

## Overview

This lab covers the operational procedures for backup preparation, job monitoring, post-backup verification, and coordination with backup teams. Proper execution of these activities helps ensure backup reliability, data integrity, and timely escalation of backup-related issues.

---

## Objective

Perform systematic pre-backup preparation, monitor backup jobs, verify post-backup integrity, and coordinate with backup teams.

---

## Scope

* Backup tools
* Pre/post backup checks
* Job monitoring
* Restore verification
* Escalation

---

# Task 7.1 — Pre-Backup Checks

## Step 1 — Verify Backup Agent Is Running

Ensure that the appropriate backup agent is running before the backup window begins.

### Check Veeam Agent Status

```bash
systemctl status veeam-agent
```

### Check Veritas NetBackup Service

```bash
systemctl status netbackup
```

### Check Commvault Service

```bash
systemctl status commvault-simpana
```

### Verify Connectivity to the Backup Server

#### Test NetBackup Port Connectivity

```bash
telnet backup-server.company.com 1556
```

> NetBackup default communication port.

#### Verify Network Connectivity

```bash
ping -c 4 backup-server.company.com
```

> **Important**
>
> Resolve any connectivity or backup agent issues before the scheduled backup window begins.

---

## Step 2 — Disk Space Pre-Check

Verify that sufficient disk space is available for backup operations.

### Check Filesystem Utilization

```bash
df -h
```

> ⚠️ **Warning**
>
> Backing up data to the same storage device as the source increases the risk of data loss. Confirm that the backup destination is separate storage.

### Check for Active Database Processes

Verify whether applications requiring backup consistency are currently running.

```bash
ps aux | grep -E 'oracle|mysql|postgres'
```

> **Note**
>
> Some applications may require quiescing or application-aware backups before backup jobs are initiated.

---

# Task 7.2 — Monitor Backup Jobs

## Step 3 — Check Backup Job Status

Monitor backup jobs using the appropriate backup platform.

### Veritas NetBackup — Display Job Summary

```bash
/usr/openv/netbackup/bin/admincmd/bpdbjobs -summary
```

### Veritas NetBackup — Display Failed Jobs

```bash
/usr/openv/netbackup/bin/admincmd/bpdbjobs -report | grep -i failed
```

### Veeam Agent — List Configured Jobs

```bash
veeamconfig job list
```

### Veeam Agent — Display Job Sessions

```bash
veeamconfig session list --jobName 'Linux_Backup'
```

### Review Generic Backup Logs

```bash
tail -100 /var/log/backup/backup.log | grep -iE 'error|fail|warn'
```

---

## Step 4 — Alert on Backup Failure

If a backup job fails:

* Raise a **P2** or **P3** incident in ServiceNow immediately.
* Capture the backup logs and attach them to the incident.
* Notify the backup team distribution list with:

  * Job ID
  * Server name
  * Error message

### Retry the Backup Job

Retry the backup only if it is within the approved maintenance window.

```bash
veeamconfig job start --name 'Linux_Backup'
```

> ⚠️ **Warning**
>
> Do not repeatedly restart failed backup jobs without identifying the root cause of the failure.

---

# Task 7.3 — Post-Backup Verification

## Step 5 — Verify Backup Completion & Integrity

After the backup completes, verify that it completed successfully and that the backup data is usable.

### Confirm Backup Status

* Verify that the backup job status is **SUCCESS** in the backup management console.
* Confirm that the backup file size is within the expected range.

  * A significant reduction in backup size may indicate incomplete or failed backups.

### Veritas NetBackup — View Detailed Job Information

```bash
# Veritas: bpdbjobs -jobid <job_id> -all_columns
```

### Display Available Restore Points (Veeam)

```bash
veeamconfig restore point list
```

> **Important**
>
> Perform a sample file restore periodically (typically as a monthly task) to verify backup integrity and recoverability.

### Update Operational Documentation

Record the backup outcome in the shift report using the following information:

| Server | Job | Status | Duration | Size |
| ------ | --- | ------ | -------- | ---- |

---

# Best Practice Tips

> 💡 **Operational Best Practices**

* Treat every failed backup as a **P2 incident** by default because of the potential risk of data loss.
* Verify that the backup target has sufficient available storage before the backup window begins.
* Perform restore drills on a quarterly basis. A backup that has never been restored cannot be fully trusted.
* Coordinate backup schedules with application teams to prevent backups from running during peak business hours.
* Maintain a backup compliance dashboard containing:

  * Server
  * Last successful backup
  * Retention period
  * Backup policy name
* Never cancel a running backup job without explicit approval from the Backup Team Lead.

---

## Expected Outcome

After completing this lab, you should be able to:

* Verify backup agent health and connectivity.
* Perform pre-backup validation checks.
* Monitor backup jobs across enterprise backup platforms.
* Respond appropriately to backup failures and escalations.
* Verify backup completion and integrity.
* Document backup activities and coordinate effectively with backup teams.
