# Executive Dashboard Restraint Note

## Purpose

The Executive – Business Overview dashboard is intentionally limited to four components. This is a design choice, not an omission. Senior executives typically need a rapid view of business health and major risks, rather than detailed operational records.

## Four-component limit

| Component | Executive question answered | Why it belongs on the dashboard |
|---|---|---|
| Active MRR (only when valid monthly recurring price data exists) or clearly labelled Active Service Plans | What is the recurring-revenue or active-plan position? | Provides one headline financial or plan-volume indicator. |
| Total Open Tickets | How large is the current support backlog? | Signals operational pressure and potential resource needs. |
| Past-Due Open Tickets | How much open work is already overdue? | Highlights service risk requiring attention or escalation. |
| Monthly Customer Acquisition Trend | Is customer acquisition increasing, decreasing or stable? | Shows the direction of customer growth over time. |

## Why not add more components?

Additional operational charts, employee rankings, ticket-level tables and renewal lists belong on the Manager dashboard. Adding them to the Executive dashboard would increase visual density and slow down interpretation.

The Executive dashboard is intended to be reviewed in approximately one to two minutes. The top row should contain three headline KPIs, with the monthly customer acquisition chart below them and using the wider available space.

## Visual hierarchy

1. Put the three most important KPIs at the top.
2. Use short, unambiguous titles and subtitles.
3. Use a line chart for monthly customer acquisition.
4. Keep the chart large enough to read month labels and the trend.
5. Avoid adding record-level detail unless an executive decision genuinely requires it.

## Data restraint and accuracy

The Service Plans dataset previously reviewed did not contain an MRR field. Do not label a plan count or a non-recurring amount as MRR. Use a valid monthly recurring price field, if one is available and verified. Otherwise, use a separate metric titled **Active Service Plans** and describe it as a count, not revenue.

Likewise, do not populate the dashboard with invented values. Every displayed KPI and trend must come from a saved source report and actual project records. Any mock-up or illustrative chart must be clearly marked as illustrative.

## Decision boundary

The Executive dashboard communicates headline business health and trends. It is not intended to explain why an individual ticket is overdue, which employee owns a case, or which customer renewal needs a call today. Those actions are supported by the Manager dashboard and, for personal work, the Frontline dashboard.

## Design statement for the project report

The Executive – Business Overview dashboard is deliberately constrained to four components to support rapid executive comprehension. Three headline metrics communicate financial/plan position, support backlog and overdue service risk. A wider line chart shows monthly customer acquisition. Detailed employee, category, priority, ticket and renewal information is kept on the Manager and Frontline dashboards, where users have the time and responsibility to act on that detail.
