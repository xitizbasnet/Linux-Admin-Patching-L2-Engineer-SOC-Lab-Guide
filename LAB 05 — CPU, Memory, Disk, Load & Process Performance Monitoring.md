# LAB 05 — CPU, Memory, Disk, Load & Process Performance Monitoring

## Overview

This lab focuses on proactively monitoring and analyzing Linux system performance. It covers CPU, memory, disk, I/O, load, and network performance using standard Linux monitoring utilities to identify bottlenecks and prevent service degradation.

---

## Objective

Monitor and analyse system performance metrics proactively to identify and resolve performance bottlenecks.

---

## Scope

* Linux performance commands
* `top`, `vmstat`, `iostat`, `sar`
* Alerting thresholds
* Proactive identification

---

# Task 5.1 — CPU Performance Analysis

## Step 1 — Real-Time CPU Monitoring

Monitor overall CPU utilization and per-core performance.

### Monitor CPU Usage

```bash
top -d 2
```

> Refreshes the display every **2 seconds**.

### Interactive Process Viewer

```bash
htop
```

> Interactive process viewer (install if needed).

### Display Per-CPU Statistics

```bash
mpstat -P ALL 2 5
```

> Collects per-CPU statistics every **2 seconds** for **5 intervals**.

### Monitor CPU Utilization

```bash
sar -u 1 10
```

> Captures **10 CPU utilization snapshots** at **1-second intervals**.

> ⚠️ **Warning**
>
> * If **%iowait > 20%**, suspect a disk I/O bottleneck.
> * If **%sy (system CPU)** is consistently high, investigate kernel activity or excessive system calls.

---

## Step 2 — Identify CPU-Intensive Processes

Identify processes consuming excessive CPU resources.

### Display Top CPU Consumers

```bash
ps aux --sort=-%cpu | head -10
```

### Monitor Per-Process CPU Usage

```bash
pidstat -u 2 5
```

> Requires the **sysstat** package.

### Display Active Processes

```bash
top -bn1 | grep -v '^top' | head -20
```

---

# Task 5.2 — Memory Analysis

## Step 3 — Memory Usage Check

Review system memory utilization and swap activity.

### Display Memory Usage

```bash
free -h
```

### Display Memory Statistics

```bash
vmstat -s
```

### View Detailed Memory Information

```bash
cat /proc/meminfo
```

> ⚠️ **Warning**
>
> If **available memory** falls below **10%** of total system memory, escalate immediately and investigate for possible memory leaks.

### Check Swap Usage

> Swap utilization greater than **50%** indicates a potential memory issue.

```bash
swapon --show
```

### Monitor Swap Activity

```bash
vmstat 1 10
```

> Monitor the **si** (swap-in) and **so** (swap-out) columns for excessive paging activity.

---

## Step 4 — Find Memory-Heavy Processes

Identify processes consuming the most memory.

### Display Top Memory Consumers

```bash
ps aux --sort=-%mem | head -10
```

### Monitor Per-Process Memory Usage

```bash
pidstat -r 2 5
```

### Display Actual Memory Consumption (PSS)

```bash
smem -t -k -c pss -s pss | tail -10
```

> Shows **Proportional Set Size (PSS)**, which more accurately reflects actual memory usage per process.

---

# Task 5.3 — Disk & I/O Performance

## Step 5 — Disk Space & Usage Check

Review filesystem utilization and identify large directories.

### Display Filesystem Usage

```bash
df -hT
```

### Display Largest Directories Under `/var`

```bash
du -sh /var/* | sort -rh | head -10
```

### Display Block Devices

```bash
lsblk
```

> ⚠️ **Warning**
>
> * Generate an alert when disk usage exceeds **80%**.
> * Escalate immediately when utilization exceeds **90%**.
> * Filesystems such as **`/`**, **`/var`**, and **`/tmp`** reaching capacity are common causes of **P1 incidents**.

---

## Step 6 — Disk I/O Analysis

Analyze storage performance and identify disk latency issues.

### Display Extended I/O Statistics

```bash
iostat -xz 2 5
```

### Monitor Per-Process Disk I/O

```bash
iotop -o
```

> Requires **root privileges**.

### Display Combined System Statistics

```bash
dstat -cdngy 2
```

> Displays combined **CPU**, **disk**, **network**, **memory**, and **system** statistics.

### Key Performance Indicators

| Metric  | Threshold | Interpretation    |
| ------- | --------- | ----------------- |
| `%util` | > 90%     | Disk saturation   |
| `await` | > 20 ms   | High disk latency |

---

# Task 5.4 — Load & Network Performance

## Step 7 — Load Average & System Activity

Review overall system load and network activity.

### Display System Load

```bash
uptime
```

### Monitor Queue Length and Load

```bash
sar -q 1 10
```

### Display Network Interface Statistics

```bash
sar -n DEV 1 5
```

### Display Socket Summary

```bash
ss -s
```

> Provides an overview of active socket connections.

### Display Listening Ports

```bash
netstat -tuln
```

---

# Best Practice Tips

> 💡 **Operational Best Practices**

* Configure automated alerts for:

  * CPU utilization **> 90%** for **5 minutes**
  * Free memory **< 10%**
  * Disk utilization **> 85%**
  * Automatically generate an incident or ticket when thresholds are exceeded.
* Use historical `sar` data (`/var/log/sa/`) to compare current performance against historical trends.
* High **iowait** combined with low CPU utilization usually indicates a storage bottleneck. Investigate disk, SAN, or NFS performance.
* Maintain baseline performance metrics for every server. Significant deviations from the baseline should trigger further investigation.
* For Java-based applications, high memory utilization combined with **Out Of Memory (OOM)** errors often indicates incorrect JVM heap configuration.
* Always review `dmesg` for hardware-related warnings in addition to software performance metrics.

---

## Expected Outcome

After completing this lab, you should be able to:

* Monitor CPU utilization and identify resource-intensive processes.
* Analyze memory usage and detect swap or memory pressure.
* Monitor filesystem capacity and disk I/O performance.
* Evaluate system load and network activity.
* Interpret key performance metrics and identify potential bottlenecks.
* Apply proactive monitoring techniques to maintain system stability and performance.
