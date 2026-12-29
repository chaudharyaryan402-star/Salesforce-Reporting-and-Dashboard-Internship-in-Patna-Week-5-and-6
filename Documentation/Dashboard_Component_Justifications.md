# Dashboard Component Justifications – Week 5–6

This document records the intended source reports, visualizations, measures and rationale for each dashboard component.

## A. Executive – Business Overview

**Audience:** Business owner, director or senior executive. **Review time:** approximately 1–2 minutes. **Maximum components:** four.

| # | Component title | Source report | Visualization / measure | Justification |
|---|---|---|---|---|
| 1 | Total Active Monthly Recurring Revenue | Executive - Active MRR | Metric; Sum of a valid monthly recurring price field | Gives executives one prominent recurring-revenue figure without requiring them to inspect individual plans. |
| 2 | Total Open Tickets | Executive - Open Tickets | Metric; overall record count | Communicates the size of the customer-support backlog and whether capacity may need review. |
| 3 | Past-Due Open Tickets | Executive - Past-Due Tickets | Metric; record count | Highlights service risk and possible need for escalation. |
| 4 | Monthly Customer Acquisition Trend | Executive - New Customers by Month | Line chart; calendar month by record count | Shows whether customer acquisition is increasing, decreasing or remaining stable over time. |

### Executive data qualification

The Service Plans dataset previously reviewed did not show an MRR field. Do not display an invented MRR amount. If a genuine Monthly Price or Monthly Fee field exists and represents a monthly recurring amount, summarize it using **Sum** and label it appropriately. If no valid monthly recurring price field exists, use a separately labelled **Active Service Plans** metric based on record count. This alternative measures the number of active plans, not revenue.

## B. Manager – Operations Performance

**Audience:** Customer Operations Manager or Support Team Lead. **Review time:** approximately 5–10 minutes.

| # | Component title | Source report | Visualization / measure | Justification |
|---|---|---|---|---|
| 1 | Tickets Requiring Attention This Week | Manager - Tickets Requiring Attention This Week | Lightning Table; individual records | Gives the manager an actionable exception list, with overdue and upcoming work visible first. |
| 2 | Open Ticket Workload by Employee | Manager - Open Tickets by Owner | Horizontal bar chart; record count by Owner | Makes workload differences and high-volume assignments easy to compare. |
| 3 | Average Resolution Time by Category | Manager - Resolution Time by Category | Horizontal bar chart; average resolution time | Identifies categories that may need process, training or capacity improvements. |
| 4 | Open Tickets by Category and Priority | Manager - Open Tickets by Priority and Category | Stacked column chart; record count | Shows both total volume by category and the priority composition within each category. |
| 5 | Upcoming Customer Renewals | Manager - Renewals Next 30 Days | Lightning Table; customer, plan and renewal date | Supports timely renewal follow-up and visibility into upcoming deadlines. |

### Manager source-report requirements

- **Open tickets:** exclude Closed and Cancelled statuses when those values exist.
- **Workload by Owner:** group rows by the ticket Owner and use Record Count.
- **Resolution time:** include closed tickets with valid numeric resolution-time values. If the field is absent, calculate it using actual Created Date and Closed Date values before averaging. Do not invent sample values in the live report.
- **Category and Priority:** group by Category and Priority; use Record Count.
- **Attention this week:** use Due Date < TODAY and Due Date in the next seven days, combined with a non-closed status. If Cancelled exists, exclude it too. Example filter logic: `(1 OR 2) AND 3 AND 4`, where 3 excludes Closed and 4 excludes Cancelled. Verify how the custom Due Date field interprets the relative date range; include Due Date = TODAY if the chosen relative filter excludes today and today's deadlines are in scope.
- **Renewals:** filter Renewal Date to the next 30 days and, where appropriate, Plan Status = Active. Use a real Renewal Date and actual customer/plan relationship fields.

## C. Frontline – My Work Dashboard

**Audience:** Individual support executive or customer-service employee. **Review time:** approximately 30 seconds to 2 minutes.

| # | Component title | Source report | Visualization / measure | Justification |
|---|---|---|---|---|
| 1 | My Open Tickets | Frontline - My Open Tickets | Metric; record count | Shows the employee's current open-ticket workload immediately. |
| 2 | My Tickets by Priority | Frontline - My Tickets by Priority | Bar chart; record count by Priority | Helps the employee understand the urgency mix of their assigned work. |
| 3 | My Pending Work | Frontline - My Open Work Queue | Lightning Table; ticket number, subject, priority, due date and status | Provides an actionable list of individual assigned tickets. |
| 4 | My Monthly Resolution Performance | Frontline - My Resolved Tickets by Month | Line chart; closing month by record count | Shows monthly ticket-resolution volume over time. |

### Frontline personalization requirements

- Set **View Dashboard As** to **The dashboard viewer** if dynamic dashboards are supported and permitted in the org.
- Also filter all Frontline source reports to the current user, using Show Me = My Tickets/My Records or Owner = `$USER`, where supported.
- A dynamic dashboard applies the viewer's permissions; it does not automatically make records private. Verify object permissions, sharing settings and direct record access.
- For the resolved report, decide whether the measure means tickets currently owned by the user or tickets actually closed by the user. Use Owner = `$USER` for the former; use Closed By = `$USER` if the business definition is work closed by that employee and the field is available.

## Component design guidance

- Use metric components for single headline values.
- Use bar charts for comparisons and rankings.
- Use stacked columns when both category totals and composition matter.
- Use line charts for changes over time.
- Use tables when the user must identify individual records and take action.
- Configure table columns and sort order to match the task. For deadline-driven lists, sort Due Date ascending; for renewals, sort Renewal Date ascending.
