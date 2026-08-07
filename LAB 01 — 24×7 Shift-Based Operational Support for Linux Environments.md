# LAB 01 — 24×7 Shift-Based Operational Support for Linux Environments

## Overview

This lab introduces the operational procedures required to provide **24×7 shift-based Linux infrastructure support**. It covers shift roster management, SLA compliance, operational readiness, monitoring tools, and communication practices required to maintain uninterrupted production support.

---

## Objective

Understand shift roster management, SLA adherence, and operational readiness for round-the-clock Linux support.

---

## Scope

* Linux environments
* Weekend & holiday coverage
* Shift handover
* SLA tracking

---

# Task 1.1 — Shift Roster Setup & SLA Understanding

## Step 1 — Receive & Review Shift Roster

Receive the weekly or monthly shift roster from your **Team Lead** or **NOC Manager**.

Confirm your assigned shift:

* 🌅 **Day Shift:** 06:00–14:00
* 🌇 **Evening Shift:** 14:00–22:00
* 🌙 **Night Shift:** 22:00–06:00

### Required Actions

* Mark weekend and holiday shifts in a shared calendar (Google Calendar or Outlook).
* Ensure coverage for all **three shifts**—never leave a gap without a cover engineer.

> **Important**
>
> Continuous operational coverage is mandatory. Any uncovered shift must be reported immediately to the Shift Lead.

---

## Step 2 — Understand the SLA Document

Read the **SLA/OLA (Operational Level Agreement)** document provided by your client or manager.

### SLA Response & Resolution Matrix

| Priority | Severity | Response Time | Resolution Time |
| -------- | -------- | ------------- | --------------- |
| **P1**   | Critical | 15 min        | 2–4 hrs         |
| **P2**   | High     | 30 min        | 4–8 hrs         |
| **P3**   | Medium   | 1 hr          | 24 hrs          |
| **P4**   | Low      | 4 hrs         | 72 hrs          |

> ⚠️ **Warning**
>
> SLA breach must be escalated immediately to the Shift Lead. Document all breaches.

---

## Step 3 — Shift Login & System Readiness Check

Log in to the jump server (bastion host) **15 minutes before** the scheduled shift start.

### Connect to the Bastion Host

```bash
ssh ops_engineer@bastion.company.internal
```

### Verify Tool Access

Confirm access to the following monitoring platforms:

* SolarWinds
* Nagios
* Zabbix
* Grafana

### Verify VPN Connectivity

Ensure the VPN connection is active and stable before performing operational tasks.

### Verify Internal Network Reachability

```bash
ping -c 4 10.0.0.1   # Check network reachability to internal hosts
```

> **Tip**
>
> Resolve VPN or connectivity issues before accepting any production tickets.

---

## Step 4 — Check Ongoing Alerts & Open Tickets

Log in to **ServiceNow** or **JIRA** and review all active incidents inherited from the previous shift.

### Required Activities

* Review all open **P1** and **P2** incidents.
* Read every update and investigation note before taking ownership.
* Acknowledge all monitoring alerts assigned to your queue.

### ServiceNow Example Filter

```text
Assignment Group = Linux L2
State = In Progress
```

> **Best Practice**
>
> Always understand the current status of an incident before making any operational changes.

---

## Step 5 — Shift Communication & Tool Verification

At the beginning of every shift:

* Send a shift-start notification through Slack, Microsoft Teams, or Email.
* Verify that all monitoring dashboards are operational and receiving live data.
* Confirm the on-call escalation contact list is current and accessible.

> **Checklist**
>
> * Shift notification sent
> * Monitoring dashboards verified
> * Alert queue reviewed
> * Escalation contacts confirmed
> * VPN connected
> * Bastion host accessible

---

# Best Practice Tips

> 💡 **Operational Best Practices**

* Always arrive **10–15 minutes early** to receive handover from the outgoing shift engineer.
* Maintain a personal shift log (Notepad or Microsoft OneNote) of every action taken during your shift.
* Never work on a **P1 incident** alone—always involve your Shift Lead within **10 minutes**.
* Update the SLA timer immediately after acknowledging a ticket. The SLA clock starts from **ticket creation**, not acknowledgment.
* Document all actions in tickets **in real time**, rather than at the end of the shift.
* Use a standard shift checklist (printed or digital) during every shift without exception.

---

## Expected Outcome

After completing this lab, you should be able to:

* Understand 24×7 operational support responsibilities.
* Interpret SLA and OLA requirements.
* Prepare systems before the start of a production shift.
* Review inherited incidents and monitoring alerts.
* Verify operational tools and communication channels.
* Apply industry-standard shift management best practices.

---

