# Duka Electronics: Looker Studio Dashboard

[**Live dashboard (public):**](https://datastudio.google.com/reporting/b479145f-2547-4828-a829-22a0daf27455)
Sharing setting: _Anyone with the link can view_. Test it in a private/incognito window before submitting. This setting is acceptable here because the data are synthetic; never use it for real customer data.

## Screenshots

![Dashboard overview: scorecards and trend](figures/dashboard_overview.png)
![Dashboard breakdowns and filter controls](figures/dashboard_filters.png)

## How to use the dashboard

1. **Open the link** at the top of this page. No sign-in is needed. It works on a phone or a computer.
2. **Read the scorecards first.** The three numbers across the top show total revenue (KES), number of orders and average order value for whatever period and channel is selected.
3. **Check the trend.** The monthly chart shows how revenue moved from January to June 2026. Hover over (or tap) a point to see the exact value for that month.
4. **Compare products and branches.** The two bar charts rank revenue by product and by branch, largest first. Hover over a bar for the exact figure.
5. **Filter the data.**
   - **Date range:** click the date control and choose a start and end date, for example April to June to see Q2 only.
   - **Channel:** open the drop-down and pick In-store, Online or Phone order.
   - Every scorecard and chart updates together when you change a filter.
6. **Reset.** Set the date range back to the full period and clear the channel selection to return to the full picture.

**Things to keep in mind**

- The data run from 1 January to 29 June 2026, so June is one day short of a full month.
- The data are synthetic (generated for this course), so no real customer information is shown.
- The dashboard shows what happened. It does not explain why, so use it to decide where to look next, not as proof of a cause.

## Data source

`duka_dashboard_data.csv` (created by `board_report.ipynb`): 1,000 orders, 1 Jan to 29 Jun 2026, with `revenue` (= `quantity` x `unit_price`, in KES) added. Dates are ISO format (YYYY-MM-DD).

## What the dashboard contains

| Element                | Looker Studio component        | Field / setting                                                                                                                                         |
| ---------------------- | ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Scorecards** (3)     | Scorecard                      | Total revenue (SUM `revenue`); Orders (Count Distinct of `order_id`); Average order value (calculated field: `SUM(revenue) / COUNT_DISTINCT(order_id)`) |
| **Trend**              | Time series chart              | Dimension `order_date`, granularity **Month**, metric SUM `revenue`                                                                                     |
| **Breakdown: branch**  | Bar chart, sorted              | Dimension `branch`, metric SUM `revenue`                                                                                                                |
| **Breakdown: product** | Bar chart, sorted              | Dimension `product`, metric SUM `revenue`                                                                                                               |
| **Controls**           | Date-range control + drop-down | Date range on `order_date`; drop-down for `channel` (add `branch` if you like)                                                                          |
| **Source note**        | Text box                       | "Source: Duka POS system, Jan-Jun 2026 (synthetic data). Data to 29 Jun 2026."                                                                          |
