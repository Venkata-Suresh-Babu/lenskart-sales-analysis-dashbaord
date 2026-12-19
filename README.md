# Eyewear retail sales | Lenskart case study

I built this four-page Power BI report to examine how location, product mix and discounting affect the sales figures a retail team reviews each month. It uses a Lenskart-themed practice dataset. The figures describe the exercise only.

[Dashboard PDF](lenskart%20sales%20analysis%20dashboard.pdf) · [Written analysis](Lenskart_Sales_Analysis_Dashboard.pdf) · [Power BI file](lenskart%20sales%20analysis%20dashboard.pbix) · [Source data](Lenskart%20India.csv)

## A walkthrough of the report

| Page | Question to explore |
| --- | --- |
| Overview | Which states and channels account for the most revenue? |
| Finance | How much separates gross sales from net sales after discounts? |
| Category | Do changes in monthly sales follow unit volume or product mix? |
| Insights | Which patterns merit a closer look in the underlying orders? |

## Checking the revenue figure

The overview displays **₹784.36 million (₹78.44 crore)**. To reconcile that figure, clear the filters and compare the revenue measure with the sum of `net_sales_amount`. Then select a year and state and repeat the check. For order counts, compare distinct order IDs with the number of rows.

Power Query prepares a single table named `Lenskart India`. If Power BI prompts for a source during refresh, point it to the included CSV.

## Report pages

![Overview dashboard](https://github.com/user-attachments/assets/02d68841-5e90-4097-ae28-9fe4bf04078a)

![Finance dashboard](https://github.com/user-attachments/assets/39f345b4-c8f3-47f9-aa0d-b7ec113dfdc5)

![Category dashboard](https://github.com/user-attachments/assets/3bea8102-7310-4d64-9950-db1405cafc72)

![Insights page](https://github.com/user-attachments/assets/2e216222-d9ab-4755-b86b-b34b84902ad1)
