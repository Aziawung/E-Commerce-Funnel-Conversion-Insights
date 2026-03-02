# E-Commerce Funnel & Conversion Insights – SQL Analysis Project

Analyzed user behavior and sales performance to identify funnel drop-offs and high-value traffic sources.

## Project Overview
- Defined a **5-stage sales funnel** (View → Cart → Checkout → Payment → Purchase)
- Calculated **step-by-step conversion rates** to identify "leaky" stages
- Segmented performance by **traffic source** (Direct, Social, etc.)
- Measured **Time-to-Conversion** (average minutes from first view to purchase)
- Computed **Revenue KPIs** including Average Order Value (AOV) and Revenue Per Visitor (RPV)

## Tools & Techniques
- **MySQL / SQL Workbench**
- **Common Table Expressions (CTEs)** for multi-stage calculations
- **Conditional Aggregation** (`CASE WHEN`) for event-based funneling
- **Time-Series Analysis** (`TIMESTAMPDIFF` and `INTERVAL`)
- **Metric Normalization** (Rounding and Ratio calculations)

## Files in this repository

- `conversion_rate_analysis.sql` – Complete analysis script (funnel, traffic, time, and revenue)
- `README.md` – This file

## How to run / reproduce

1. Create a database/schema: `portfolio_project`
2. Ensure your event data is in a table named `user_events`
3. The table should contain: `user_id`, `event_type`, `event_date`, `traffic_source`, and `amount`
4. Run the script `conversion_rate_analysis.sql` to generate the insights

## Main Analysis Steps

1. **Funnel Leakage:** Identified which stage has the highest user drop-off rate.
2. **Channel Attribution:** Evaluated which traffic sources drive the highest purchase conversion vs. simple browsing.
3. **Behavioral Velocity:** Calculated the average duration (in minutes) of a successful customer journey.
4. **Financial Impact:** Linked user behavior to revenue to determine the monetary value of each visitor.

## Dataset Source
Sample e-commerce event data (simulating standard Google Analytics 4 or Segment event schemas).

Made with ❤️ by Aime
