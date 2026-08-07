# LAB 08 — SolarWinds Monitoring, Alert Handling & ITIL Escalation

## Overview

This lab covers enterprise monitoring operations using the **SolarWinds Orion platform**, including dashboard management, node health validation, alert triage, incident creation, and ITIL-based escalation procedures.

The objective is to ensure monitoring alerts are reviewed, classified, documented, and escalated according to operational support processes.

---

## Objective

Use SolarWinds Orion platform for enterprise monitoring, handle alerts systematically, and escalate per ITIL processes.

---

## Scope

* SolarWinds Orion
* NPM, SAM, APM
* Alert triage
* ITIL Incident & Escalation process

---

# Task 8.1 — SolarWinds Dashboard Operations

## Step 1 — Login & Dashboard Review

Access the SolarWinds Orion Web Console:

```text
https://solarwinds.company.com
```

### Review Dashboard Information

Navigate to **My Dashboard** and review:

* Node status
* Alert summary
* Event logs

### Filter Alerts

Apply filters based on:

* Severity:

  * Critical
  * Warning
* Assigned Group:

  * Linux L2
* Status:

  * Active

> ⚠️ **Important**
>
> Do not acknowledge an alert until you have reviewed and understood the condition being reported.

---

## Step 2 — Node Health Check via SolarWinds

Navigate to:

```text
Manage → Nodes
```

Filter nodes by:

* Down status
* Warning status

### Review Node Health Metrics

Select the affected node and review:

* CPU utilization
* Memory usage
* Disk percentage
* Packet loss
* Response time

### Review Node Events

Open the **Events** tab and check recent status changes.

### Validate Server State

Cross-check the SolarWinds alert by connecting to the affected server:

```bash id="r8b8tr"
ssh username@server_ip
```

Confirm the actual system condition before taking corrective action.

> **Best Practice**
>
> Always validate monitoring alerts against the actual server state to prevent unnecessary escalations.

---

# Task 8.2 — Alert Triage & Response

## Step 3 — Alert Classification

Classify alerts based on severity and required response time.

| Severity       | Description         | Example Conditions                    | Required Action               |
| -------------- | ------------------- | ------------------------------------- | ----------------------------- |
| 🔴 Critical    | Immediate impact    | CPU > 95%, Disk > 95%, Node Down      | Immediate P1/P2 response      |
| 🟡 Warning     | Potential issue     | CPU > 80%, Disk > 85%, High Memory    | Investigate within 30 minutes |
| 🔵 Information | Informational event | Service restart, configuration change | Log and monitor               |

### Alert Handling Process

After reviewing the alert:

1. Acknowledge the alert in SolarWinds.
2. Create a ServiceNow incident.
3. Link the incident with the SolarWinds alert reference ID.

---

## Step 4 — ITIL-Based Escalation Path

Follow the standard ITIL escalation workflow.

```text
L1 → L2 → L3
```

### L1 Support (0–15 Minutes)

Responsibilities:

* Acknowledge alert.
* Perform basic checks.
* Create incident ticket.

---

### L2 Support (15–60 Minutes)

Responsibilities:

* Perform detailed diagnosis.
* Attempt resolution.
* Update incident ticket every 30 minutes.

---

### L3 Support (60+ Minutes)

Escalate when:

* Issue exceeds L2 expertise.
* SLA breach risk is identified.

### Escalation Channels

Use:

* Phone call
* Microsoft Teams / Slack message
* ServiceNow escalation button

### Required Escalation Information

Always include:

* Server name
* IP address
* Alert details
* Troubleshooting steps already performed
* Time of escalation

> ⚠️ **Warning**
>
> Never skip an escalation level without documenting the reason. A complete escalation audit trail is mandatory.

---

## Step 5 — Custom Alert Configuration (For L2)

Create custom monitoring alerts in SolarWinds.

### Navigation Path

```text
Alerts & Activity → Manage Alerts → Create New Alert
```

### Configure Alert Condition

Example:

```text
Node → CPU Load > 90% for > 5 minutes
```

### Configure Notification

Set notification actions:

* Email:

  * [ops-team@company.com](mailto:ops-team@company.com)
* Automatically create a ServiceNow ticket

### Testing

Test the alert by simulating the condition in a **non-production environment**.

> **Important**
>
> Never perform alert testing directly on production systems.

---

# Best Practice Tips

> 💡 **Operational Best Practices**

* Acknowledge every alert, even if it automatically resolves. This confirms that the alert was reviewed.
* Configure alert suppression windows in SolarWinds during planned patching or maintenance activities.
* Use SolarWinds Network Atlas to visualize node topology and accelerate root cause isolation.
* Customize dashboards to display only managed nodes to reduce unnecessary alerts and alert fatigue.
* Correlate SolarWinds alerts with application logs before creating incidents to avoid unnecessary P1 escalations.
* Always record the SolarWinds Alert ID in the ServiceNow incident for complete traceability.

---

## Expected Outcome

After completing this lab, you should be able to:

* Navigate and operate the SolarWinds Orion monitoring dashboard.
* Review and validate infrastructure alerts.
* Classify alerts based on severity and business impact.
* Follow ITIL incident escalation procedures.
* Configure and test custom monitoring alerts.
* Maintain proper alert and incident traceability.
