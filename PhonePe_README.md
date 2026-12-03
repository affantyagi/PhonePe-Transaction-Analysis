# PhonePe Transaction Analysis | Power BI

An independent portfolio project exploring digital payment activity, transaction values, user demographics, and payment outcomes. This is not an official PhonePe report. Figures describe the project dataset, not verified company-wide performance.

## Dashboard preview

![Dashboard](screenshots/Dashboard.png)

## Objectives

- Monitor transaction volume, value, unique transacting users and payment success rate.
- Compare monthly transaction value and service categories.
- Identify the top five users by transaction value and weekday versus weekend usage.
- Explore age segments and interactive month and payment-status filters.

## Key metrics (unfiltered dashboard, rounded)

| Metric | Displayed value |
|---|---:|
| Total transactions | 300K |
| Total transaction value | 3.47 billion |
| Unique users | 101K |
| Payment success rate | 96% |

## Observations

- Weekdays account for 71.6% of transactions.
- Loans lead in transaction value among the displayed services.
- July has the highest displayed monthly transaction value.
- Month and payment status filters update the transaction KPIs and several charts.

## Data model

![Data model](screenshots/Data_Model.png)

The Excel workbook contains `All_Users` and `All_Transactions`. The Power BI model also contains a date table and a dedicated measures table. The model screenshot shows two one-to-many relationships from the user and date tables to the transactions table.

## DAX

The following measure is confirmed by the supplied formula screenshot:

```dax
Total Users = DISTINCTCOUNT(All_Transactions[User_ID])
```

Other measures cover transaction count, transaction value, successful transactions, success rate and month-over-month comparisons. Their exact expressions have not been independently verified.

## Tools

Microsoft Power BI Desktop, Excel, DAX, data modeling, interactive visualization.

## Validation and limitations

- Age segment counts currently do not respond to transaction filters; verify the intended population and measure before interpreting them as active users.
- Verify the percentage indicators below the transaction KPIs before interpreting them as growth.
- Insights are static full-dataset observations, not dynamically recalculated text.
- Top users are displayed by name; use anonymized IDs for a public report unless the names are confirmed synthetic or authorized.

## Files and usage

The source PBIX and Excel workbook are intentionally excluded from this documentation bundle pending confirmation of data-sharing rights and privacy. Add authorized, sanitized versions if available. Open the PBIX in Power BI Desktop and update the Excel source path if prompted. Refresh and clear all filters for the overview.

Design assets are supplied by the project author; confirm permission to redistribute any third-party graphics before publishing them. PhonePe branding belongs to its respective owner.
