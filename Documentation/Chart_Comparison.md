# Chart Comparison – Ticket Workload by Owner

## Objective

Compare a horizontal bar chart and a donut chart using the same report data, filters, grouping and summary value. The aim is to select the visualization that best supports a manager's workload-balancing decisions.

## Source report and controls

**Original source report:** `Manager - Open Tickets by Owner`

| Configuration | Required setting |
|---|---|
| Report type | Tickets |
| Status filters | Exclude Closed and, if present, Cancelled |
| Grouping | Owner / Ticket Owner |
| Summary | Record Count |
| Data | Same ticket records for both versions |

Create comparison copies so the original Manager dashboard source report remains unchanged:

1. `Manager - Open Tickets by Owner - Bar Comparison`
2. `Manager - Open Tickets by Owner - Donut Comparison`

Verify that both copies retain identical filters, grouping and record-count summary.

## Option A – Horizontal bar chart

**Suggested title:** Ticket Count by Employee

- Category: Owner / Employee.
- Value: Record Count.
- Sort: Record Count descending.
- Show employee names and values where supported.

A horizontal bar chart makes category labels easy to read and supports direct comparison of values. Managers can identify the highest workload and rank employees more easily.

## Option B – Donut chart

**Suggested title:** Ticket Distribution by Employee

- Slice by: Owner / Employee.
- Value: Record Count.
- Display values or percentages where supported.

A donut chart communicates each employee's share of the total workload. It is useful for proportions, but it is harder to compare similar-sized segments and establish an exact ranking, especially when there are many employees.

## Comparison

| Evaluation factor | Bar chart | Donut chart |
|---|---|---|
| Employee comparison | Very good | Less effective |
| Exact ranking | Easy | Difficult |
| Many employees | Better | Can become cluttered |
| Share of total | Good | Very good |
| Operational decisions | Better | Less suitable |
| Identifying highest workload | Direct | Less direct |

## Final selection

**Selected visualization: Horizontal Bar Chart.**

The manager's primary task is to compare employee workloads and decide whether tickets should be redistributed. The horizontal bar chart makes employee labels and differences in ticket count easier to compare. The donut chart is retained as comparison evidence because it shows each employee's share of the total.

Keep the horizontal bar chart in `Manager - Operations Performance`. The donut chart is comparison evidence and does not need to appear on the final Manager dashboard.

## Evidence to retain

Save actual Salesforce screenshots in `Screenshots/Chart_Comparison/`:

- `Chart_Comparison_Bar.png`
- `Chart_Comparison_Donut.png`

Screenshots must come from the actual Salesforce reports. Illustrative examples are not evidence of completed implementation.

## Data integrity statement

Do not change the underlying data, report filters, Owner grouping or Record Count summary between chart versions. If report data changes during the exercise, record the refresh date/time and regenerate both screenshots from the same data state.
