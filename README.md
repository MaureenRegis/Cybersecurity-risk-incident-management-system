# Cybersecurity-risk-incident-management-system

## 1. Project Objective

The **Cybersecurity Risk & Incident Management System** is a Microsoft Power Platform solution designed to help organizations centrally manage cybersecurity risks, security incidents, and remediation activities.

Using **Microsoft Dataverse**, I created and related tables for risks, incidents, employees, departments, and remediation tasks. A **Model-Driven App** was developed to provide users with forms, dashboards, views, and reports for tracking risks, investigating incidents, assigning owners, and monitoring remediation efforts.

**Power Automate** workflows were implemented to automate key business processes, including:

- Incident notification alerts
- High-risk issue escalations
- Compliance reporting
- Remediation tracking

This project simulates a real-world enterprise application that improves visibility, accountability, and operational efficiency while providing hands-on experience with Microsoft Power Platform technologies.

### Key Objectives

- Identify cybersecurity risks
- Report and investigate security incidents
- Assign remediation tasks
- Monitor risk levels
- Automate notifications and reporting
- Improve security visibility and accountability

### Technologies Used

- Microsoft Dataverse
- Microsoft Power Apps (Model-Driven App)
- Microsoft Power Automate
- Business Rules
- Dashboards and Reporting

---

## 2. Dataverse Database Design

The first phase of the project involved designing the data model in Dataverse.

### Department Table

Stores organizational department information.

#### Fields

- Department Name
- Manager
- Description

#### Purpose

Organize cybersecurity risks and incidents by department.

---

### Incident Table

Stores reported cybersecurity incidents.

#### Fields

- Incident ID
- Title
- Description
- Severity
- Status
- Reported By
- Assigned Analyst

#### Purpose

Track cybersecurity events requiring investigation.

#### Examples

- Phishing Attack
- Malware Infection
- Suspicious Login
- Unauthorized Access

---

### Remediation Task Table

Stores corrective actions and remediation activities.

#### Fields

- Task Name
- Assigned To
- Related Risk
- Due Date
- Status

#### Purpose

Track security improvement activities through completion.

#### Examples

- Patch Vulnerable Server
- Review User Permissions
- Update Firewall Rules

---

## 3. Relationships Between Tables

Relationships were established to connect business data and support cybersecurity workflows.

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

---

## 4. Model-Driven App Development

A Model-Driven App named **Cybersecurity Risk Management App** was created.

### Included Tables

- Risks
- Incidents
- Employees
- Departments
- Remediation Tasks

### Purpose

Provide users with a single interface to manage cybersecurity risks, incidents, and remediation activities.

---

## 5. Forms

Custom forms were created for each table to support data entry and management.

### Risk Form

Contains:

- Risk Title
- Description
- Category
- Likelihood
- Impact
- Risk Score
- Status

### Incident Form

Contains:

- Incident Title
- Severity
- Description
- Assigned Analyst
- Status

### Remediation Task Form

Contains:

- Task Name
- Owner
- Due Date
- Status

---

## 6. Business Rules

Business Rules were implemented to automate risk classification without requiring custom code.

### Example Rule

**If:**

```text
Risk Score >= 6
```

**Then:**

```text
High Risk
```

### Purpose

Automatically identify and prioritize significant cybersecurity risks.

---

## 7. Power Automate Flows

Three automated workflows were designed, implemented, and tested.

### Flow 1: Incident Notification Flow

#### Purpose

Notify security personnel when a new incident is reported.

#### Trigger

```text
When a new Incident record is created
```

#### Action

```text
Send Email Notification
```

#### Example Email

```text
New Incident Reported

Please review the new security incident.
```

#### Testing

✅ Tested Successfully

✅ Notification Email Received

---

### Flow 2: High-Risk Escalation Flow

#### Purpose

Escalate serious cybersecurity risks to management.

#### Trigger

```text
When a Risk is created or modified
```

#### Condition

```text
Risk Score >= 6
```

#### Action

```text
Send Escalation Email
```

#### Email Subject

```text
HIGH RISK ALERT - Immediate Review Required
```

#### Testing

✅ Tested Successfully

✅ Escalation Email Received

---

### Flow 3: Monthly Compliance Report Flow

#### Purpose

Provide management with recurring compliance and governance reporting.

#### Trigger

```text
Monthly Scheduled Flow
```

#### Action

```text
Generate and Send Compliance Report
```

#### Testing

✅ Tested Successfully

✅ Compliance Report Email Received

---

## 8. Dashboard Creation

A dashboard was added to the Model-Driven App to enhance visibility and reporting.

### Dashboard Added

```text
Microsoft Dynamics 365 Overview
```

### Purpose

Provide a centralized overview of organizational cybersecurity information.

### Benefits

- Quick visibility into operational data
- Continuous monitoring of risks and incidents
- Improved decision-making capabilities

---

## 9. Business Value

This solution delivers significant Governance, Risk, and Compliance (GRC) benefits.

### Visibility

Security teams can view all risks, incidents, and remediation activities from a single application.

### Automation

Manual notification and reporting processes have been replaced with automated workflows.

### Accountability

Every risk, incident, and remediation task has an assigned owner.

### Compliance

Management receives recurring compliance reports that support governance and oversight activities.

### Efficiency

Security analysts spend less time on manual communication and reporting tasks, allowing greater focus on risk management and incident response.
