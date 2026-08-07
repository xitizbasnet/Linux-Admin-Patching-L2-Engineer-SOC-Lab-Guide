# LAB 12 — Daily Shift Reports, Handover Notes & RCA Inputs

## Overview

This lab provides guidelines for preparing professional daily shift reports, structured handover documentation, and high-quality Root Cause Analysis (RCA) documents for Priority 1 (P1) and Priority 2 (P2) incidents.

Accurate operational reporting ensures effective communication, audit readiness, knowledge sharing, and continuous service improvement.

---

## Objective

Prepare professional daily shift reports, structured handover notes, and high-quality RCA documents for P1/P2 incidents.

---

## Scope

* Shift report templates
* RCA methodology
* 5-Why analysis
* Incident timeline documentation
* Known Error Database (KEDB)
* Stakeholder communication

---

# Task 12.1 — Daily Shift Report Preparation

## Step 1 — Shift Report Structure

A daily shift report must contain the following sections:

---

## 1. Shift Summary

Include:

* Date
* Shift type:

  * Day
  * Evening
  * Night
* Engineer name
* Support team

---

## 2. Incidents Handled

Document all incidents managed during the shift.

Required information:

| Field           | Details                   |
| --------------- | ------------------------- |
| Incident Number | INC number                |
| Server          | Affected server           |
| Issue           | Incident description      |
| Priority        | P1/P2/P3/P4               |
| Status          | Current state             |
| Resolution Time | Time taken for resolution |

---

## 3. Changes Executed

Record all changes performed during the shift.

Required information:

| Field          | Details                   |
| -------------- | ------------------------- |
| Change Request | CRQ number                |
| Server         | Affected system           |
| Change Type    | Standard/Normal/Emergency |
| Outcome        | Success/Failure           |

---

## 4. Backup Status

Document backup activities.

Include:

* Job name
* Server name
* Backup status:

  * Success
  * Failure
* Backup size

---

## 5. Monitoring Alerts

Capture monitoring activity.

Include:

* Alert count by severity:

  * Critical
  * Warning
  * Information
* Significant alerts
* Actions performed

---

## 6. Pending Items

Document incomplete activities.

Include:

* Pending tasks
* Reason for pending status
* Handover owner/team

---

## 7. Remarks

Record additional observations:

* Unusual system behaviour
* Early warning indicators
* Potential risks
* Areas requiring attention

---

# Step 2 — Submit Shift Report

## Email Distribution

Send report to:

```text
To: shift-reports@company.com
CC: team-lead@company.com
```

---

## Email Subject Format

Use the standard format:

```text
[SHIFT REPORT] Day/Eve/Night | DD-MMM-YYYY | Engineer Name
```

---

## Submission Timeline

Submit the shift report:

```text
Within 30 minutes of shift end
```

---

## Report Archiving

Archive completed shift reports in the shared team folder for:

* Audit compliance
* Operational tracking
* Historical reference

---

# Task 12.2 — Root Cause Analysis (RCA) Document

## Step 3 — RCA Structure for P1/P2 Incidents

A complete RCA document must contain the following sections:

---

## 1. Incident Summary

Include:

* Incident number (INC#)
* Affected server
* Business impact
* Incident duration

---

## 2. Timeline of Events

Document all events chronologically.

Include:

* Exact timestamps
* Detection time
* Actions performed
* Escalations
* Resolution time

---

## 3. Root Cause

Provide a technical explanation describing:

* What caused the incident
* Why the issue occurred
* Contributing factors

---

## 4. 5-Why Analysis

Use the 5-Why methodology to systematically identify the root cause.

---

## 5. Immediate Fix

Document:

* Recovery actions performed
* Steps taken to restore service

---

## 6. Permanent Fix

Document:

* Long-term corrective actions
* Prevention measures
* Improvements implemented

---

## 7. Action Items

Define SMART action items.

Include:

* Owner
* Required action
* Due date

---

## 8. Lessons Learned

Document:

* Process improvements
* Technical improvements
* Preventive measures
* Team recommendations

---

# Step 4 — 5-Why Analysis Example — Disk Full P1

## Incident Scenario

**Issue:** `/var` filesystem reached 100% capacity.

---

### Why 1

**Question:** Why did the `/var` filesystem reach 100% usage?

**Answer:**

Application logs consumed all available filesystem space.

---

### Why 2

**Question:** Why did application logs consume all available space?

**Answer:**

Application logs were not rotated.

---

### Why 3

**Question:** Why were application logs not rotated?

**Answer:**

The `logrotate` configuration did not include the application log path.

---

### Why 4

**Question:** Why was the `logrotate` configuration missing?

**Answer:**

The post-deployment checklist did not include log rotation verification.

---

### Why 5

**Question:** Why was log rotation verification missing?

**Answer:**

No standard post-deployment checklist existed for this application.

---

## Root Cause

Absence of a standardized post-deployment checklist.

---

## Permanent Fix

Create and enforce a post-deployment checklist that includes:

* Application log configuration
* `logrotate` validation
* Monitoring verification

---

# Step 5 — KEDB: Known Error Database Entry

After RCA approval, create a Known Error Database entry in ServiceNow.

Navigation:

```text
Problem → Known Error → Create
```

---

## KEDB Entry Example

### Known Error Title

```text
[APP] Disk Full due to missing logrotate config
```

---

### Workaround

* Manually truncate logs.
* Temporarily extend Logical Volume (LV).

---

### Permanent Fix

Deploy standard `logrotate` configuration using Ansible.

---

### Related Incidents

Example:

```text
INC001234
INC001567
```

---

## KEDB Linking

Link the KEDB article to future incidents with the same issue type to enable faster resolution.

---

# Best Practice Tips

> 💡 **Operational Best Practices**

* Submit RCA documents within:

  * **24 hours** for P1 incidents.
  * **48 hours** for P2 incidents.
* Perform 5-Why analysis as a team exercise. Involve all relevant resolver groups instead of preparing RCA documentation individually.
* Treat shift reports as compliance documents. Never skip reporting, even during a quiet shift.
* Use RCA documents as improvement tools to prevent repeat incidents.
* Maintain standardized templates for:

  * Shift reports
  * RCA documents
* Track RCA action items in ServiceNow as tasks with:

  * Assigned owners
  * Target completion dates
* Share post-incident learnings during weekly lessons-learned meetings to improve team knowledge.

---

## Expected Outcome

After completing this lab, you should be able to:

* Prepare structured daily shift reports.
* Create effective handover documentation.
* Develop professional RCA documents for major incidents.
* Apply the 5-Why methodology for root cause identification.
* Maintain KEDB entries for recurring issues.
* Improve operational maturity through documentation and knowledge sharing.
