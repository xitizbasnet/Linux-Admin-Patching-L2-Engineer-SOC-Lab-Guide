# LAB 06 — Linux Troubleshooting — OS, Services, LVM, Multipath & File Systems

## Overview

This lab focuses on troubleshooting common Linux operating system issues, including service failures, storage management using LVM and Multipath, file system repair, and emergency disk space recovery. These procedures help ensure system stability and minimize downtime in production environments.

---

## Objective

Diagnose and resolve Linux issues related to OS stability, service failures, storage (LVM, multipath), and file system corruption.

---

## Scope

* Kernel logs
* LVM
* Multipath
* ext4/xfs/NFS
* `fsck`
* Boot troubleshooting

---

# Task 6.1 — OS & Service Troubleshooting

## Step 1 — System Log Analysis

Review system and kernel logs to identify operating system issues.

### Display Recent Kernel Messages

```bash
dmesg -T | tail -50
```

> Displays the kernel ring buffer with human-readable timestamps.

### Display Recent System Journal Entries

```bash
journalctl -xe
```

### Display Logs from the Last Hour

```bash
journalctl --since "1 hour ago"
```

### Monitor System Logs (RHEL)

```bash
tail -f /var/log/messages
```

### Monitor System Logs (Ubuntu)

```bash
tail -f /var/log/syslog
```

> **Important**
>
> Review logs for:
>
> * OOM Killer events
> * Hardware failures
> * Segmentation faults (Segfaults)
> * Disk I/O errors
> * Kernel panic messages

---

## Step 2 — Service Failure Diagnosis

Investigate services that have failed to start or are not functioning correctly.

### Check Service Status

```bash
systemctl status --full <service_name>
```

### Review Service Logs

```bash
journalctl -u <service_name> --since "30 min ago"
```

### Display Service Dependencies

```bash
systemctl list-dependencies <service_name>
```

### Check for Port Conflicts

```bash
ss -tlnp | grep <port>
```

```bash
fuser <port>/tcp
```

> **Tip**
>
> If a service cannot start because the required port is already in use, identify the conflicting process before restarting the service.

---

# Task 6.2 — LVM Administration

## Step 3 — LVM Overview & Status

Review the current Logical Volume Manager (LVM) configuration.

### Display Physical Volumes

```bash
pvs
```

### Display Volume Groups

```bash
vgs
```

### Display Logical Volumes

```bash
lvs
```

### Display Block Device Layout

```bash
lsblk
```

---

## Step 4 — Extend an LVM Volume (Common L2 Task)

### Step 1 — Verify Available Free Space

Check for available Physical Extents (PE) within the Volume Group.

```bash
vgdisplay | grep "Free PE"
```

### Step 2 — Extend the Logical Volume

Increase the logical volume by a fixed size.

```bash
lvextend -L +10G /dev/vg_data/lv_app
```

Or extend the logical volume using all available free space.

```bash
lvextend -l +100%FREE /dev/vg_data/lv_app
```

### Step 3 — Resize the File System

Resize the filesystem without unmounting (supported for ext4 and XFS).

#### ext4

```bash
resize2fs /dev/vg_data/lv_app
```

#### XFS

```bash
xfs_growfs /data
```

> Use the mounted filesystem path for XFS.

### Step 4 — Verify the Extension

```bash
df -h /data
```

> **Important**
>
> Verify that both the logical volume and filesystem have been successfully extended before closing the change request.

---

# Task 6.3 — Multipath Troubleshooting

## Step 5 — Multipath Status & Path Verification

Verify the status of all configured storage paths.

### Display Multipath Information

```bash
multipath -ll
```

### Display Active Paths

```bash
multipathd show paths
```

### Review Multipath Configuration

```bash
cat /etc/multipath.conf
```

> ⚠️ **Warning**
>
> Faulty storage paths often generate **I/O errors** in `dmesg`. Report failed paths to the Storage or SAN team immediately.

### Restart the Multipath Service

```bash
systemctl restart multipathd
```

### Reload Multipath Maps

```bash
multipath -r
```

---

# Task 6.4 — File System Checks & Repair

## Step 6 — File System Check (`fsck`)

> ⚠️ **Warning**
>
> Never run `fsck` on a mounted filesystem. Unmount the filesystem or boot into rescue mode before performing repairs.

### Unmount the Filesystem

```bash
umount /dev/sdb1
```

### Repair an ext4 Filesystem

```bash
fsck -y /dev/sdb1
```

> Automatically repairs detected filesystem errors.

### Repair an XFS Filesystem

```bash
xfs_repair /dev/sdb1
```

### Review Mount Configuration

```bash
cat /proc/mounts
```

```bash
cat /etc/fstab
```

---

## Step 7 — Disk Full Emergency Resolution

Identify files or directories consuming excessive disk space.

### Display Largest Directories

```bash
du -sh /* 2>/dev/null | sort -rh | head -10
```

### Locate Large Files

```bash
find / -xdev -type f -size +500M 2>/dev/null
```

### Truncate Large Log Files

> Clear log contents without deleting the file.

```bash
> /var/log/application.log
```

### Reduce Journal Size

```bash
journalctl --vacuum-size=500M
```

> **Important**
>
> Deleting an open file does **not** immediately free disk space. The space is released only after the process closes the file.

### Identify Deleted Files Still Held Open

```bash
lsof +L1
```

---

# Best Practice Tips

> 💡 **Operational Best Practices**

* Never run `rm -rf` in a production environment. Move files to a temporary location first, verify they are no longer required, and then remove them.
* Document every LVM modification in the change ticket, including:

  * Physical Volume (PV)
  * Volume Group (VG)
  * Logical Volume (LV)
  * Original size
  * New size
* For Multipath-related issues, always involve the Storage or SAN team instead of making configuration changes without validation.
* Configure non-critical filesystem entries in `/etc/fstab` with the `nofail` option to help prevent boot failures.
* Implement `logrotate` for all application logs to prevent `/var/log` from filling up and causing Priority 1 (P1) incidents.
* Maintain a runbook documenting the most common Linux issues and their standard resolution procedures for your environment.

---

## Expected Outcome

After completing this lab, you should be able to:

* Analyze Linux system and kernel logs for troubleshooting.
* Diagnose and resolve service startup failures.
* Review and extend LVM storage safely.
* Verify and troubleshoot Multipath storage configurations.
* Perform filesystem integrity checks and repairs.
* Resolve disk space emergencies using safe operational procedures.
* Apply enterprise best practices for Linux troubleshooting and storage management.
