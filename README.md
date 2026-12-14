# Cybersecurity-risk-incident-management-system

## Project Objective

The Cybersecurity Risk & Incident Management System is a Microsoft Power Platform solution designed to help organizations centrally manage cybersecurity risks, security incidents, and remediation activities. The solution uses Microsoft Dataverse to store and relate data across risks, incidents, employees, departments, and remediation tasks. A Model-Driven App provides a centralized interface for tracking risks, investigating incidents, assigning owners, and monitoring remediation efforts. Power Automate workflows automate notifications, escalations, and compliance reporting. 【1-f85cc4\|1】

### Key Objectives

- Identify cybersecurity risks
- Report and investigate security incidents
- Assign and track remediation tasks
- Monitor organizational risk levels
- Automate notifications and reporting
- Improve security visibility and accountability 【1-f85cc4\|3】

### Technologies Used

- Microsoft Dataverse
- Microsoft Power Apps (Model-Driven App)
- Microsoft Power Automate
- Business Rules
- Dashboards and Reporting 【1-f85cc4\|4】

---

## Dataverse Database Design

The foundation of the solution is built using Microsoft Dataverse. Multiple tables were created to support governance, risk, and compliance workflows. 【1-f85cc4\|5】

### Department Table

Stores organizational department information.

**Fields**
- Department Name
- Manager
- Description

**Purpose**
- Organize cybersecurity risks and incidents by department. 【1-f85cc4\|7】

### Incident Table

Stores reported cybersecurity incidents.

**Fields**
- Incident ID
- Title
- Description
- Severity
- Status
- Reported By
- Assigned Analyst

**Purpose**
- Track cybersecurity events requiring investigation.

**Examples**
- Phishing Attack
- Malware Infection
- Suspicious Login
- Unauthorized Access 【1-f85cc4\|10】

### Remediation Task Table

Stores corrective actions and remediation activities.

**Fields**
- Task Name
- Assigned To
- Related Risk
- Due Date
- Status

**Purpose**
- Track security improvement activities through completion.

**Examples**
- Patch Vulnerable Server
- Review User Permissions
- Update Firewall Rules 【1-f85cc4\|15】

---

## Data Relationships

Relationships were established to connect organizational data and support incident management workflows. 【1-f85cc4\|20】

### Department → Employee

One department can have many employees.

```text
Department
    |
Employees
```

### Employee → Risks

One employee can own multiple risks.

```text
Employee
    |
Risks
```

### Employee → Incidents

One employee can investigate multiple incidents.

```text
Employee
    |
Incidents
```

### Incident → Remediation Tasks

One incident can generate multiple remediation activities.

```text
Incident
    |
Remediation Tasks
```

【1-f85cc4\|23】

---

## Model-Driven Application

A Model-Driven App named **Cybersecurity Risk Management App** was created to provide a centralized interface for cybersecurity operations. 【1-f85cc4\|43】

### Included Tables

- Risks
- Incidents
- Employees
- Departments
- Remediation Tasks

### Purpose

Provide a single location for users to manage cybersecurity risks, incidents, and remediation efforts. 【1-f85cc4\|47】

---

## Forms

Custom forms were generated for each table to support data entry and management. 【1-f85cc4\|50】

### Risk Form

- Risk Title
- Description
- Category
- Likelihood
- Impact
- Risk Score
- Status

### Incident Form

- Incident Title
- Severity
- Description
- Assigned Analyst
- Status

### Remediation Task Form

- Task Name
- Owner
- Due Date
- Status

【1-f85cc4\|53】

---

## Business Rules

Business Rules were implemented to automate risk classification without requiring custom code. 【1-f85cc4\|59】

### Example Rule

**If:**

```text
Risk Score >= 6
```

**Then:**

```text
High Risk
```

**Purpose**

Automatically identify and prioritize significant cybersecurity risks. 【1-f85cc4\|61】

---

## Power Automate Workflows

Three Power Automate workflows were implemented and tested. 【1-f85cc4\|68】

### 1. Incident Notification Flow

**Purpose**
- Notify security personnel when a new incident is reported.

**Trigger**
- When a new incident record is created.

**Action**
- Send an email notification.

**Testing**
- Successfully tested
- Email notifications received 【1-f85cc4\|70】

### 2. High-Risk Escalation Flow

**Purpose**
- Escalate significant cybersecurity risks to management.

**Trigger**
- When a risk is created or modified.

**Condition**

```text
Risk Score >= 6
```

**Action**
- Send escalation email notification.

**Email Subject**

```text
HIGH RISK ALERT - Immediate Review Required
```

**Testing**
- Successfully tested
- Escalation email received 【1-f85cc4\|83】

### 3. Monthly Compliance Report Flow

**Purpose**
- Provide recurring compliance updates to management.

**Trigger**
- Monthly scheduled workflow.

**Action**
- Deliver automated compliance reports. 【1-f85cc4\|96】

---

## Dashboard

The solution includes a dashboard built into the Model-Driven App. 【1-f85cc4\|101】

### Dashboard Added

**Microsoft Dynamics 365 Overview**

### Benefits

- Quick visibility into operational data
- Continuous monitoring
- Improved decision-making capabilities 【1-f85cc4\|102】

---

## Business Value

This solution delivers measurable governance, risk, and compliance benefits. 【1-f85cc4\|108】

### Visibility

Security teams can monitor risks, incidents, and remediation activities from a single application. 【1-f85cc4\|110】

### Automation

Manual notification and reporting activities are automated through Power Automate workflows. 【1-f85cc4\|112】

### Accountability

Every risk, incident, and remediation task has an assigned owner. 【1-f85cc4\|114】

### Compliance

Management receives recurring compliance reports to support oversight and governance activities. 【1-f85cc4\|116】

### Efficiency

Security analysts spend less time on manual communication and reporting tasks, allowing greater focus on risk management activities. 【1-f85cc4\|118】
