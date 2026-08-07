# LAB 11 — Incident, Problem & Change Management + Shift Handovers

## Overview

This lab covers ITIL-based operational processes for managing incidents, problems, changes, and shift transitions in a 24×7 production support environment.

The activities focus on effective incident lifecycle management, root cause analysis, change control procedures, and structured shift handovers to ensure operational continuity.

---

## Objective

Apply ITIL-based incident, problem, and change management processes and conduct effective shift handovers in a 24×7 environment.

---

## Scope

* ITIL v4
* ServiceNow ITSM
* Incident lifecycle
* Root Cause Analysis (RCA)
* Change CAB
* Handover templates

---

# Task 11.1 — Incident Management Lifecycle

## Step 1 — Incident Identification & Logging

Incidents can be identified from multiple sources:

* SolarWinds alerts
* User calls
* Monitoring emails
* Shift engineer observations

### Incident Logging Requirements

Create the incident in ServiceNow within:

```text
5 minutes of detection
```

Assign the correct values:

* Priority
* Category
* Assignment Group
* Affected CI (Configuration Item) from CMDB

> **Best Practice**
>
> Accurate incident classification ensures correct routing, SLA tracking, and faster resolution.

---

## Step 2 — Incident Investigation & Diagnosis

Perform structured troubleshooting to identify the cause of the issue.

### Root Cause Investigation

Apply the **5-Why technique** to identify the underlying cause systematically.

Review:

* Recent changes:

  * Last 24–48 hours
* Patch history
* Monitoring baseline deviations
* System logs
* Application behaviour

---

## Incident Progress Updates

Maintain regular ticket updates:

| Priority | Update Frequency |
| -------- | ---------------- |
| P1       | Every 30 minutes |
| P2       | Every 1 hour     |

Document:

* Investigation progress
* Findings
* Commands executed
* Actions performed
* Next steps

> ⚠️ **Important**
>
> Engage resolver groups early. Do not wait until the SLA breach risk increases before escalating.

---

## Step 3 — Resolution & Closure

After applying the fix:

1. Verify resolution using monitoring tools.
2. Confirm service recovery with the end user/customer.
3. Update the incident record.

### Required Resolution Information

Include:

* Resolution Notes
* Root Cause
* Actions Taken
* Updated CI information

### Closure Process

* Send resolution notification to stakeholders.
* Close the incident only after customer/user confirmation.

---

# Task 11.2 — Problem Management

## Step 4 — Convert Recurring Incident to Problem

Identify recurring incidents that require permanent resolution.

### Problem Identification Criteria

Create a Problem ticket when:

```text
3+ occurrences of the same issue within 30 days
```

---

## Create a Problem Record

Navigate to:

```text
Problem → Create New
```

Link all related incidents.

Assign the Problem record to the appropriate specialist team.

---

## Workaround vs Permanent Fix

Document:

* Temporary workaround
* Permanent resolution plan
* Technical investigation details

Maintain the Known Error Database (KEDB) entry for approved workarounds.

---

# Task 11.3 — Change Management

## Step 5 — Raise a Change Request (CRQ)

Select the appropriate change type based on risk and approval requirements.

| Change Type      | Description                     | Example                |
| ---------------- | ------------------------------- | ---------------------- |
| Standard Change  | Pre-approved, low-risk activity | Routine patching       |
| Normal Change    | Requires CAB approval           | Server reconfiguration |
| Emergency Change | Urgent production fix           | P1 incident resolution |

---

## CRQ Mandatory Information

Every Change Request must include:

* Implementation plan
* Rollback plan
* Test plan
* Risk assessment

---

## Change Scheduling

Schedule changes during approved maintenance windows.

Notify stakeholders:

```text
48–72 hours before implementation
```

---

## Post-Change Update

After completion, update the CRQ with:

* Actual start time
* Actual end time
* Outcome:

  * Successful
  * Failed

> **Important**
>
> All changes must have complete implementation and outcome records for audit compliance.

---

# Task 11.4 — Shift Handover Procedure

## Step 6 — Effective Shift Handover

Begin preparing handover notes:

```text
30 minutes before shift end
```

A proper handover ensures operational continuity between outgoing and incoming engineers.

---

## Mandatory Handover Information

Include:

### Active Incidents

* Active P1/P2 incidents
* Current status
* Last action performed

### Pending Activities

* Pending tasks
* Deadlines
* Ownership details

### Change Activities

Include:

* Ongoing maintenance windows
* Active changes in progress

### Escalations

Document:

* Resolver groups contacted
* Escalation contacts notified
* Pending responses

### Monitoring Watch Items

Include:

* Known issues
* Systems requiring observation during the next 2 hours

---

## Handover Communication Process

Send handover email to:

* Incoming engineer
* Team Lead
* Group mailbox

For active P1 incidents:

* Conduct verbal handover through:

  * Microsoft Teams
  * Phone call

> ⚠️ **Warning**
>
> Do not rely only on email for active Priority 1 incidents. Critical issues require direct communication.

---

# Best Practice Tips

> 💡 **Operational Best Practices**

* P1 incidents require a bridge call within **15 minutes**. Do not attempt to resolve critical incidents alone.
* A complete handover normally takes **10–15 minutes**. Rushing handovers can result in missed actions and dropped incidents.
* Use a standardized handover template to maintain consistency and prevent information loss.
* Every resolved P1 incident must produce an RCA document within **24–48 hours** after resolution.
* Maintain a shift incident log containing:

  * Time
  * Server
  * Issue
  * Action taken
  * Resolution
* Understand organizational change freeze periods, including:

  * Month-end blackout windows
  * Year-end blackout windows

---

## Expected Outcome

After completing this lab, you should be able to:

* Manage incidents through the complete ITIL lifecycle.
* Perform structured troubleshooting and root cause analysis.
* Create and manage problem records for recurring issues.
* Follow enterprise change management procedures.
* Prepare effective shift handovers for 24×7 operations.
* Maintain accurate operational documentation and audit records.
