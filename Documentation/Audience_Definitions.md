# Audience Definitions – Week 5–6 Audience Dashboard Project

## Purpose

This document defines the intended users of the three Salesforce dashboards and the decisions each dashboard should support. The dashboards use a shared CRM dataset, but present different levels of detail for different responsibilities.

## Audience summary

| Dashboard | Intended audience | Decisions supported | Review frequency | Available time | Required detail |
|---|---|---|---|---|---|
| **Executive – Business Overview** | Business owner, director or senior executive | Revenue health, customer growth and overall service risk | Daily or weekly | Approximately 1–2 minutes | Headline KPIs and overall trends |
| **Manager – Operations Performance** | Customer Operations Manager or Support Team Lead | Assign work, balance workload, improve category performance and resolve overdue tickets | Daily, especially at the start of the working day | Approximately 5–10 minutes | Employee, category, priority and individual exceptions |
| **Frontline – My Work Dashboard** | Individual support executive or customer-service employee | Decide which tickets to handle first, monitor deadlines and review personal work output | Several times a day | Approximately 30 seconds to 2 minutes | Individual ticket-level information |

## 1. Executive – Business Overview

**Audience:** Business owner, director or senior business executive.

**Primary questions:**
- Is the business in a healthy position?
- What is the current active recurring revenue position, where valid monthly pricing data exists?
- How large is the support backlog?
- How many open tickets are overdue?
- Is customer acquisition increasing, decreasing or stable?

**Design implications:**
- Use a maximum of four components.
- Put the most important headline KPIs first.
- Use a line chart for monthly customer acquisition.
- Avoid detailed ticket lists and employee-level operational detail.
- Use clear titles and short subtitles so the dashboard can be interpreted in approximately one to two minutes.

## 2. Manager – Operations Performance

**Audience:** Customer Operations Manager or Support Team Lead.

**Primary questions:**
- Which employee has the highest open-ticket workload?
- Which ticket categories take the longest to resolve?
- How are tickets distributed by category and priority?
- Which overdue or near-due tickets need action this week?
- Which customers have plans renewing in the next 30 days?

**Design implications:**
- Use five components: two actionable tables and three analytical charts.
- Put the attention table first because it supports immediate action.
- Use bar charts for employee and category comparisons.
- Use a stacked column chart to show priority composition within categories.
- Show renewal dates in ascending order.

## 3. Frontline – My Work Dashboard

**Audience:** Individual support executive or customer-service employee.

**Primary questions:**
- How many open tickets are assigned to me?
- Which of my tickets should I handle first?
- Which priority level represents the largest part of my workload?
- How many tickets have I resolved each month?

**Design implications:**
- Use a personalized dashboard running as **The dashboard viewer**, where the Salesforce edition and permissions support it.
- Apply user-specific source-report filters, such as Show Me = My Tickets or Owner = `$USER`, where supported.
- Put the open-work metric and work queue in prominent positions.
- Sort the work queue by Due Date ascending.
- Do not treat a dynamic dashboard as a substitute for record-sharing and object permissions.

## Shared design principles

1. **Audience first:** Every component should answer a question relevant to its audience.
2. **Consistent definitions:** Source report filters and date ranges should be documented and applied consistently.
3. **Correct labels:** A count of active plans is not revenue. Use labels that accurately describe the data.
4. **Actionable information:** Managers and frontline employees need record-level details; executives generally need summary information.
5. **Evidence-based evaluation:** Actual dashboard screenshots and real participant feedback should be retained after implementation and testing.
