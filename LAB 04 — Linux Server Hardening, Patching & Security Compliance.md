# LAB 04 — Linux Server Hardening, Patching & Security Compliance

## Overview

This lab covers the procedures for patching and securing enterprise Linux servers. It includes pre-patching preparation, operating system updates, post-patch validation, Linux hardening based on CIS Benchmarks, firewall configuration, and SELinux verification to ensure systems remain secure and compliant with organizational standards.

---

## Objective

Apply OS patches, implement server hardening configurations, and perform security compliance checks per client standards.

---

## Scope

* RHEL/CentOS (`yum`, `dnf`)
* Ubuntu (`apt`)
* CIS Benchmarks
* Ansible Patching
* Vulnerability Management

---

# Task 4.1 — Pre-Patching Preparation

## Step 1 — Snapshot / Backup Before Patching

Before applying any patches, complete the following prerequisites:

* Raise a **Change Request** in ServiceNow with complete patch details and a documented rollback plan.
* Take a virtual machine snapshot (if the server is virtualized).
* Verify that a successful backup exists before proceeding.

### VMware Snapshot

```bash
# VMware: Use vSphere Client or CLI — vmware-cmd snapshot
```

### AWS EBS Snapshot

```bash
# AWS: aws ec2 create-snapshot --volume-id vol-XXXXXX --description 'pre-patch'
```

> ⚠️ **Warning**
>
> Confirm that the backup or snapshot has completed successfully and verify its integrity before installing any updates.

---

## Step 2 — Check Available Updates

### RHEL / CentOS

Check for available package updates.

```bash
yum check-update
```

```bash
dnf check-update
```

### Ubuntu

Update package information and display available upgrades.

```bash
apt update && apt list --upgradable
```

### Check Security Updates Only

#### RHEL

```bash
yum updateinfo list security
```

#### Ubuntu

```bash
apt list --upgradable | grep -i security
```

> **Note**
>
> Review available updates carefully and identify security-related patches before beginning the maintenance window.

---

# Task 4.2 — Applying Patches

## Step 3 — Apply Security Updates (RHEL/CentOS)

### Apply Security Updates Only

```bash
yum update --security -y
```

### Apply All Available Updates

> Perform only after receiving maintenance window approval.

```bash
yum update -y
```

```bash
dnf upgrade -y
```

### Check Whether a Reboot Is Required

```bash
needs-restarting -r
```

---

## Step 4 — Apply Patches (Ubuntu)

### Refresh Package Repository

```bash
apt update
```

### Install Available Upgrades

```bash
apt upgrade -y
```

### Perform Distribution Upgrade

```bash
apt dist-upgrade -y
```

### Preview Automatic Upgrade Changes

```bash
unattended-upgrades --dry-run
```

### Verify Whether a Reboot Is Required

```bash
ls /var/run/reboot-required 2>/dev/null && echo 'REBOOT NEEDED'
```

---

## Step 5 — Post-Patch Verification

After the server has rebooted, validate the patch installation.

### Verify Running Kernel Version

```bash
uname -r
```

### List Installed Kernels (RHEL)

```bash
rpm -q kernel
```

### Check for Failed Services

```bash
systemctl --failed
```

### Verify Application Health Endpoint

```bash
curl -sk https://app.internal/health | python3 -m json.tool
```

### Finalize the Change

* Verify that all critical services are running successfully.
* Confirm that application endpoints are functioning normally.
* Update the ServiceNow change ticket with the post-patch status.
* Close the change request after successful validation.

> **Important**
>
> Do not close the change request until all validation checks have completed successfully.

---

# Task 4.3 — Linux Server Hardening (CIS Benchmark)

## Step 6 — Disable Unused Services

Disable unnecessary services to reduce the attack surface.

```bash
systemctl disable avahi-daemon cups rpcbind --now
```

### Audit Enabled Services

```bash
systemctl list-unit-files --type=service | grep enabled
```

---

## Step 7 — SSH Hardening

Modify the SSH daemon configuration to improve server security.

### Disable Root Login

```bash
sed -i 's/^#PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config
```

### Disable Password Authentication

```bash
sed -i 's/^#PasswordAuthentication.*/PasswordAuthentication no/' /etc/ssh/sshd_config
```

### Configure Maximum Authentication Attempts

```bash
echo 'MaxAuthTries 3' >> /etc/ssh/sshd_config
```

### Configure Client Timeout

```bash
echo 'ClientAliveInterval 300' >> /etc/ssh/sshd_config
```

### Restart the SSH Service

```bash
systemctl restart sshd
```

> ⚠️ **Warning**
>
> Verify SSH access from another session before disconnecting your current session after modifying SSH configuration.

---

## Step 8 — Firewall & SELinux Configuration

### Verify Firewall Status

```bash
firewall-cmd --state
```

### Display Active Firewall Configuration

```bash
firewall-cmd --list-all
```

### Allow SSH Through the Firewall

```bash
firewall-cmd --permanent --add-service=ssh --zone=public
```

### Reload Firewall Rules

```bash
firewall-cmd --reload
```

### Verify SELinux Status

```bash
getenforce
```

```bash
sestatus
```

> ⚠️ **Warning**
>
> Never disable SELinux in production. Set SELinux to **Permissive** only for temporary troubleshooting, then restore it to **Enforcing** mode as soon as the issue is resolved.

---

# Best Practice Tips

> 💡 **Operational Best Practices**

* Always test patches in a staging or UAT environment before deploying them to production.
* Maintain a documented rollback plan within the change ticket before every patch cycle.
* Use **Ansible** to automate patch deployment across large server environments, reducing manual effort and minimizing human error.
* After every patch cycle, perform a vulnerability scan (for example, Nessus or Qualys) to verify that the applied patches have remediated known vulnerabilities.
* Maintain a patch compliance matrix containing:

  * Server name
  * Patch date
  * Patch level
  * Approval or sign-off
* Implement **CIS Benchmark Level 1** as the minimum security baseline for all production Linux servers.
* Never apply kernel patches without scheduling an approved reboot window and coordinating with the application team.

---

## Expected Outcome

After completing this lab, you should be able to:

* Prepare Linux servers for maintenance by validating backups and snapshots.
* Identify and install operating system and security updates.
* Verify successful patch installation and service availability.
* Harden Linux servers according to CIS Benchmark recommendations.
* Configure SSH, firewall rules, and SELinux securely.
* Follow enterprise patch management and security compliance best practices.
