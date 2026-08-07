# LAB 10 — OEM Vendor Coordination (HP,Dell) & Internal Resolver Groups

## Overview

This lab covers the procedures for coordinating with hardware OEM vendors and internal resolver teams for infrastructure-related issues.

The activities include hardware health monitoring using Dell iDRAC and HP iLO, raising vendor support requests, coordinating hardware replacements, and managing escalations through internal resolver groups.

---

## Objective

Coordinate with HP and Dell OEM vendors and internal resolver groups for hardware, OS, and platform-related issues.

---

## Scope

* HP iLO
* Dell iDRAC
* Hardware failures
* Vendor SRs
* Internal escalation paths

---

# Task 10.1 — Hardware Health Monitoring

## Step 1 — Check Server Hardware Health (Dell iDRAC)

Access the Dell iDRAC interface:

```text id="3q5m2z"
https://<idrac-ip-address>
```

> **Note**
>
> Default credentials:
>
> ```text
> Username: root
> Password: calvin
> ```
>
> Change default credentials in production environments.

---

## iDRAC Hardware Health Review

Navigate to:

```text id="x5a8rw"
Dashboard → Hardware Overview
```

Check for:

* 🟠 Amber indicators
* 🔴 Red indicators
* Hardware component alerts

---

## Dell iDRAC Command-Line Checks

### Check LED Status

```bash id="9sh7d1"
racadm getled
```

### Check Physical Disk Status

```bash id="6d1m8q"
racadm raid get pdisks -o
```

### Display Complete System Information

```bash id="u3x0wm"
racadm getsysinfo
```

---

## Review Hardware Logs

### Display System Event Log (SEL)

```bash id="0x1z4k"
racadm getsel
```

> **Important**
>
> Review hardware event logs before opening an OEM support request. Include relevant logs with the vendor ticket.

---

# Step 2 — Check Server Hardware Health (HP iLO)

Access the HP iLO interface:

```text id="k8v5rm"
https://<ilo-ip-address>
```

Navigate to:

```text id="6d7q1p"
Information → Health Summary
```

Review:

* CPU health
* Memory health
* Storage health
* Power subsystem status
* Fan status

---

## HP iLO Command-Line Checks

### Display iLO Configuration

```bash id="q9n4kw"
hponcfg -g
```

### Display HP Hardware Activity Log

```bash id="8h3n7v"
hplog -a
```

---

## Check Hardware Using OS-Level HP Tools

> Requires HP server management agents to be installed.

### Check RAID Controller Status

```bash id="2g6r5s"
hpacucli ctrl all show status
```

### Display Physical Disk Status

```bash id="f8j2yx"
hpacucli ctrl slot=0 pd all show
```

---

# Task 10.2 — Raising OEM Vendor Support Requests

## Step 3 — Log a Dell Support Request

Before opening a vendor ticket, collect all required information.

### Required Information

Gather:

* Service Tag
* iDRAC logs
* Operating system logs
* Detailed symptom description

---

## Dell Support Portal

Access:

```text id="r7z4k9"
https://www.dell.com/support
```

Process:

```text
Dell Support → Enter Service Tag → Create Service Request
```

---

## Dell ProSupport Contact

Phone:

```text
Dell ProSupport — 1800-XXX-XXXX
```

> Region-specific contact numbers should be maintained in the operational runbook.

---

## P1 Hardware Failure Process

For **Priority 1 hardware failures**:

* Call the vendor directly.
* Do not rely only on online ticket creation.

Provide:

* Service Tag
* Error code
* SEL logs
* Physical server location

> ⚠️ **Warning**
>
> For hardware part replacement, confirm approval with the Change Manager and obtain a CRQ before allowing vendor access.

---

# Step 4 — Coordinate with Internal Resolver Groups

Engage the appropriate resolver teams based on the issue category.

| Resolver Group | Responsibility                                           |
| -------------- | -------------------------------------------------------- |
| Storage Team   | SAN issues, multipath failures, disk allocation          |
| Network Team   | Switch ports, VLANs, NIC bonding, routing                |
| DBA Team       | Database service issues, tablespace, listener            |
| App Team       | Application-level errors, deployment issues              |
| Security Team  | Access violations, antivirus alerts, compliance findings |

---

## P1 Incident Bridge Call

For Priority 1 incidents:

* Create a bridge call using:

  * Microsoft Teams
  * Zoom
* Include all required resolver groups.
* Coordinate troubleshooting activities in real time.

### Post-Incident Communication

After resolution:

* Send a **Bridge Call Summary** email.
* Include:

  * Incident summary
  * Root cause (if available)
  * Actions completed
  * Pending action items
  * Ownership details

---

# Best Practice Tips

> 💡 **Operational Best Practices**

* Maintain OEM vendor contact numbers and support portal URLs in a shared team wiki for quick access.
* Configure iDRAC/iLO email alerts for automatic hardware event notifications.
* Always obtain a vendor Service Request (SR) number before allowing any vendor engineer physical data center access.
* Hardware part replacement requires a Change Request. Emergency changes must also be documented according to process.
* Maintain a resolver group contact matrix in the team wiki containing:

  * Team names
  * Contact persons
  * Email addresses
  * Escalation paths
* Record every vendor interaction in the shift log, including:

  * Timestamp
  * Vendor representative details
  * SR/reference number
  * Actions performed

---

## Expected Outcome

After completing this lab, you should be able to:

* Monitor server hardware health using Dell iDRAC and HP iLO.
* Collect hardware diagnostics and event logs.
* Raise and manage OEM vendor support requests.
* Coordinate effectively with internal resolver groups.
* Follow proper escalation and change management procedures.
* Maintain accurate operational records during hardware incidents.
