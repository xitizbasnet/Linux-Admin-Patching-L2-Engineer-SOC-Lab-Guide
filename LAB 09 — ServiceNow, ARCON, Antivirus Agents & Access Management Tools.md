# LAB 09 — ServiceNow, ARCON, Antivirus Agents & Access Management Tools

## Overview

This lab covers operational procedures for managing enterprise IT service management, privileged access, endpoint security agents, and Linux user access administration.

The activities include ServiceNow incident management, ARCON privileged access management, antivirus agent validation, and user provisioning and auditing procedures.

---

## Objective

Operate and maintain integrations with ITSM (ServiceNow), PAM (ARCON), endpoint security, and access management tools.

---

## Scope

* ServiceNow ITSM
* ARCON PAM
* Antivirus agents (CrowdStrike/McAfee)
* AD/LDAP access

---

# Task 9.1 — ServiceNow Incident & Request Management

## Step 1 — Create an Incident in ServiceNow

Navigate to:

```text id="q8m5ef"
Incident → Create New
```

Complete all mandatory fields:

* Caller
* Category:

  * Linux
  * Windows
* Short Description
* Priority

### Incident Assignment Details

| Field            | Value                     |
| ---------------- | ------------------------- |
| Assignment Group | Linux L2 Support          |
| Impact           | 1-High / 2-Medium / 3-Low |
| Urgency          | 1-High / 2-Medium / 3-Low |

### Attach Supporting Evidence

Attach relevant information including:

* Log files
* Screenshots
* Monitoring alerts
* Troubleshooting evidence

### Configure SLA Timer

Navigate to:

```text id="2k7m2k"
SLA → Applicable SLA → Start
```

The SLA timer can start automatically or manually depending on the configured process.

> **Important**
>
> Ensure all incident details are complete before assigning or escalating the ticket.

---

## Step 2 — Work Notes vs Customer Notes

Understand the difference between internal and external communication fields.

| Field               | Purpose                     | Visibility                     |
| ------------------- | --------------------------- | ------------------------------ |
| Work Notes          | Internal team communication | Not visible to customers       |
| Additional Comments | Customer-facing updates     | Visible to end users/customers |

### Incident Documentation Requirements

For active **P1/P2 incidents**:

* Update work notes every **30 minutes**.
* Record:

  * Commands executed
  * Outputs observed
  * Troubleshooting decisions
  * Actions performed

> **Best Practice**
>
> Maintain a complete timeline of all troubleshooting activities to support incident review and RCA activities.

---

# Task 9.2 — ARCON PAM Operations

## Step 3 — Privileged Access via ARCON

Access the ARCON PAM portal:

```text id="p9t7yh"
https://arcon.company.internal
```

### Request Privileged Access

Navigate to:

```text id="f0h3kv"
My Requests → Request Privileged Account
```

After approval:

1. Launch the SSH session through ARCON.
2. Perform required administrative activities.
3. Ensure all actions remain within the approved scope.

> ⚠️ **Warning**
>
> ARCON records keystrokes and screen activity. Always perform administrative tasks professionally and only perform approved activities.

### Session Management

* Session timeout is automatic.
* If disconnected:

  * Reconnect through ARCON.
  * Document the interruption in ServiceNow work notes.

### Close Session

After completing the activity:

* Release the privileged account.
* Close the ARCON session properly.

---

# Task 9.3 — Antivirus Agent Management

## Step 4 — CrowdStrike Falcon Agent — Linux

Verify the CrowdStrike Falcon sensor status.

### Check Real-Time Protection Status

```bash id="7jpxd8"
/opt/CrowdStrike/falconctl -g --rfm-state
```

### Check Falcon Sensor Service

```bash id="t7xq2a"
systemctl status falcon-sensor
```

### Verify Cloud Connection

```bash id="w1j4p9"
/opt/CrowdStrike/falconctl -g --aid
```

### Restart Agent if Disconnected

```bash id="m5v6f4"
systemctl restart falcon-sensor
```

> **Important**
>
> CrowdStrike quarantined files are stored in:
>
> ```text
> /var/log/crowdstrike/
> ```
>
> Review files carefully before releasing them.

---

## Step 5 — Access Management: User Provisioning & Audit

Manage Linux user accounts and privileged access.

### Create a User Account

```bash id="8x2c1n"
useradd -m -s /bin/bash -c 'John Doe' jdoe
```

### Set User Password

```bash id="2u1z2c"
passwd jdoe
```

### Grant Sudo Access (RHEL)

```bash id="f4m7pa"
usermod -aG wheel jdoe
```

### Grant Sudo Access (Ubuntu)

```bash id="c8r3vh"
usermod -aG sudo jdoe
```

---

## Lock and Unlock User Accounts

### Lock User Account

```bash id="b4l3ut"
usermod -L jdoe
```

### Unlock User Account

```bash id="7m6x1r"
usermod -U jdoe
```

---

## Audit Sudo Usage

### RHEL

```bash id="6j1qzw"
grep sudo /var/log/secure | tail -30
```

### Ubuntu

```bash id="8wq9sk"
grep sudo /var/log/auth.log | tail -30
```

---

# Best Practice Tips

> 💡 **Operational Best Practices**

* Every privileged action must be covered by an approved ServiceNow ticket — no exceptions.
* ARCON sessions are fully recorded. Never type passwords for other systems inside the ARCON terminal session.
* Review the CrowdStrike console weekly for security detection events on managed servers.
* Remove user accounts within **24 hours** of employee off-boarding. Delayed removal creates security risks.
* Use the ServiceNow CMDB to track service accounts and their associated applications.
* Never share privileged accounts. Every engineer must use an individually assigned named account for complete audit traceability.

---

## Expected Outcome

After completing this lab, you should be able to:

* Create and manage ServiceNow incidents effectively.
* Maintain proper incident documentation and SLA tracking.
* Use ARCON PAM securely for privileged access.
* Verify and manage antivirus agents on Linux servers.
* Perform Linux user provisioning and access auditing.
* Follow enterprise security and compliance requirements for privileged operations.
