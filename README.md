# Smartphones Sales Research Dashboard

Developed by Ali Imran

An interactive, fully responsive research dashboard built with plain HTML, CSS and JavaScript. It explores a dataset of 600 smartphone retail transactions (December 2024 to December 2026) through 9 summary cards and 23 charts.

## Files

| File | Purpose |
|------|---------|
| `smartphones_sales_dashboard.html` | The complete dashboard. Data, styles, background and scripts are all inside this one file. |
| `smartphones_sales_dataset.csv` | Source dataset (already embedded in the HTML; not needed to run it). |

## How to use

1. Open `smartphones_sales_dashboard.html` in any modern browser (Chrome, Edge, Firefox, Safari), on desktop or mobile.
2. Stay online on first load: the page fetches Chart.js 4.4.1 from the cdnjs CDN.
3. Hover (or tap) any chart element for exact values. Click a legend entry to hide or show that series.

No build step, server or installation is required. To host it, upload the single HTML file to any static host (GitHub Pages, Cloudflare Pages, Netlify, etc.).

## What is on the dashboard

**Summary cards:** transactions, units sold, phone revenue, phone profit, average margin, accessory revenue, average rating, return rate, top brand.

**Trends over time**
- Monthly revenue, profit and units sold (bar + line combo)
- Sales by day of week (bar + line combo)
- Sales by hour of day (area + line combo)
- Monthly units by operating system, Android vs iOS (stacked area)

**Composition**
- Revenue share by brand, by sales channel (doughnuts)
- Payment methods (doughnut), customer gender (pie), accessory upsell (doughnut)
- Colour popularity (polar area)
- Units by brand and price tier, storage by RAM configuration (stacked bars)
- Revenue and profit for all 20 models (horizontal bars)
- Customer type economics: revenue, profit and average basket (bar + line combo)
- Customer age distribution by gender (stacked bar)

**Relationships**
- Retail price vs profit per unit, coloured by price tier (scatter)
- Discount % vs profit margin %, split by promotion (scatter)
- Average price vs average rating by model, bubble size = units sold, colour = brand (bubble)
- Return rate and average rating by brand (bar + line combo)
- Customer rating bands split by returned or kept (stacked bar)
- Device condition: average margin and units (bar + line combo)
- Feature adoption by operating system: 5G, promotion, warranty, trade-in, returns (grouped bar)
- Brand performance profile (radar, each metric scaled so the best brand = 100)

Every chart has a legend.

## Dataset fields

`Transaction_ID`, `Date`, `Time`, `Day_of_Week`, `Brand`, `Model`, `Price_Tier`, `Storage`, `RAM`, `OS`, `Is_5G`, `Color`, `Condition`, `Stock_Before_Sale`, `Stock_After_Sale`, `Quantity_Sold`, `Unit_Cost_USD`, `Unit_Retail_Price_USD`, `Promotion_Applied`, `Discount_Percent`, `Discount_Amount_USD`, `Net_Phone_Revenue_USD`, `Total_Cost_USD`, `Net_Phone_Profit_USD`, `Profit_Margin_Percent`, `Accessory_Upsell`, `Accessory_Revenue_USD`, `Extended_Warranty`, `Trade_In_Used`, `Sales_Channel`, `Payment_Method`, `Customer_Type`, `Customer_Age`, `Customer_Gender`, `Customer_Rating`, `Returned`.

## Notes

- **Revenue** and **profit** mean net phone revenue and net phone profit. Accessory revenue is reported separately and is not included in them.
- **Profit per unit** in the price scatter is the transaction profit divided by the quantity sold.
- Transactions with no accessory are grouped as **No accessory**.
- Only the fields the dashboard uses are embedded: 30 of the 36 columns. `Transaction_ID`, `Stock_Before_Sale`, `Stock_After_Sale`, `Unit_Cost_USD`, `Discount_Amount_USD` and `Total_Cost_USD` are left out, and `Time` is stored as the hour only.
- Dates are stored as ISO text (`YYYY-MM-DD`) and sorted ascending.

## Updating the data

The dataset is stored as a JSON array of arrays in the `D` constant near the top of the `<script>` block, in the column order given by the `H` list. To use a different CSV with the same columns, regenerate that array and replace it. Short keys are used per record, for example `b` = brand, `m` = model, `t` = price tier, `p` = retail price, `rv` = net revenue, `pf` = net profit, `mg` = margin %, `rt` = rating, `rn` = returned.

## Tech

- HTML5, CSS3 (grid, flexbox, media queries, light and dark mode), vanilla JavaScript
- [Chart.js](https://www.chartjs.org/) 4.4.1 via cdnjs
- Background: inline SVG smartphone illustration with a semi-transparent overlay

## License and credits

© 2026 Fifth Insights. Public access is granted for viewing and informational purposes only.
