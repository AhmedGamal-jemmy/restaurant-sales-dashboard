# Restaurant Sales Dashboard — Power BI

An end-to-end (dynamic) sales dashboard for a restaurant: menu performance, orders, customers and operations, built in Power BI from a raw Excel dataset.

## What it answers

- Which dishes sell most, and where the revenue comes from
- How orders and average order value move day to day and month to month
- Who the repeat customers are and what they are worth
- How revenue, profit and cost react to changes in price, quantity and customers

## Overview

Revenue, profit, margin, top dishes and daily revenue.

![Overview](images/overview.png)

## Orders

Average order value, monthly revenue trend and items sold.

![Orders](images/orders.png)

## Customers

Revenue by membership tier, cohorts, top customers and CLV.

![Customers](images/customers.png)

## Operations

What-if analysis on revenue, profit, cost and nutrition.

![Operations](images/operations.png)

## Key figures

| Metric | Value |
| --- | --- |
| Revenue | 91.28K |
| Profit | 73.46K |
| Profit margin | 80.48% |
| Items sold | 582 |
| Orders | 96 |
| Customers | 200 |
| Repeat rate | 29% |

## Built with

- **Power BI Desktop** — data modelling, DAX measures, report design
- **Excel** — source data
- **Photoshop and Illustrator** — visual assets

## Data model and DAX

The report is built on a related data model with DAX measures rather than a single flat table.

## Data cleaning

The source data went through a cleaning step before modelling, so the measures are built on consistent names, types and categories.

## Files

- `images/` — the four page screenshots
- `dashboard.pdf` — full export
