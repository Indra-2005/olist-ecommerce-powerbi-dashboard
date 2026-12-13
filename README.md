# Brazilian E-Commerce (Olist) — Executive Overview Dashboard

An interactive Power BI executive dashboard analyzing sales performance, regional demand, product category revenue, payment behavior, and delivery SLA performance across the Olist Brazilian E-Commerce dataset (Sep 2016 – Sep 2018).

![Executive Overview Dashboard](assets/executive_overview.png)

## Key Metrics Snapshot

| Metric | Value | Benchmark / Context |
| :--- | :---: | :--- |
| **Total Revenue** | $14M | Avg $566K / month |
| **Total Orders** | 99K | Avg 3,978 / month |
| **Average Order Value (AOV)** | $136.68 | +5.1% vs $130 target |
| **On-Time Delivery %** | 91.9% | 92.0% target (Near Target) |
| **Total Payment Value** | $16.01M | Includes item price + freight |

## Dashboard Features

- **Interactive Filtering:** Slicers for `Year`, `Month`, and `Order Status`, paired with a bookmark-driven **Reset Filters** button that preserves visual-level Top 10 and exclusion filters.
- **Monthly Revenue Trend:** Smoothed area chart tracking gross monthly revenue against a `$566,318` monthly average reference line.
- **Regional Concentration (`Orders by State`):** Top 10 Brazilian states ranked by order volume, led by São Paulo (`SP`, 42K), Rio de Janeiro (`RJ`, 13K), and Minas Gerais (`MG`, 12K).
- **Category Performance (`Revenue by Product Category`):** Top 10 revenue-generating categories led by *Health Beauty* (`$1.26M`), *Watches Gifts* (`$1.21M`), and *Bed Bath Table* (`$1.04M`).
- **Payment Mix (`Payment Method Distribution`):** Donut breakdown across payment types, with `Credit Card` (`78.34%`) and `Boleto` (`17.92%`) accounting for over 96% of total payment value.

## Key Insights & Data Notes

- **Geographic Dependency:** São Paulo alone drives over 40% of total orders, and the top three states (SP, RJ, MG) represent the majority of platform volume.
- **Revenue vs. Payment Value:** `Total Revenue` (`$14M`) reflects product/merchandise sales, while `Payment Method Distribution` (`$16.01M`) reflects total `payment_value` including freight and order-level charges.
- **End-of-Period Drop-Off:** The steep drop in `Sep 2018` reflects an incomplete cutoff month in the source Olist dataset rather than a sudden collapse in sales.
- **Currency Note:** Raw Olist values are recorded in Brazilian Reais (BRL) and formatted with `$` consistently across visuals.

## Tech Stack

- **BI & Visualization:** Microsoft Power BI Desktop (`Card (new)`, Area Chart, Bar Charts, Donut Chart, Bookmarks)
- **Data Modeling & Calculations:** Power Query, Star Schema modeling, DAX measures
- **Dataset:** [Brazilian E-Commerce Public Dataset by Olist (Kaggle)](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

## How to Use

1. Clone this repository or download `dashboard/Brazilian_E_Commerce_Dashboard.pbix`.
2. Open the `.pbix` file in **Power BI Desktop**.
3. Use the top slicers to filter by period or status, and `Ctrl + Click` **Reset Filters** to return to the default executive view.