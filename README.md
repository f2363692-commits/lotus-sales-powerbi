# Lotus Sales Dashboard – Power BI

A Power BI project (PBIP format) that analyses sales, returns, customers, branches and staff in Egypt.

لوحة Power BI بالعربية لتحليل المبيعات والمرتجعات والعملاء والفروع والموظفين.

## Pages

1. نظرة عامة وتنفيذية
2. خريطة المبيعات والمحافظات
3. تحليل المنتجات والمبيعات
4. المرتجعات وضمان الجودة
5. العملاء والفروع والمناطق
6. أداء الموظفين والرواتب

## Model

Star schema:

- **Facts:** `fact_orders`, `fact_order_details`, `fact_returns`
- **Dimensions:** `dim_customers`, `dim_date`, `dim_employees`, `dim_products`, `dim_stores`

40 DAX measures cover revenue, cost, profit margin, return rate, average order value and year-over-year growth.

## Open it

The data files are **not** in this repository. The model expects these files in one folder:

`dim_customers.csv` `dim_date.csv` `dim_employees.csv` `dim_products.csv` `dim_stores.csv` `fact_orders_2022_2023.csv` `fact_orders_2024.csv` `fact_order_details.csv` `fact_returns.csv`

1. Open `School_Project_PowerBI.pbip` in Power BI Desktop.
2. Choose **Transform data → Edit parameters** and set `DatasetFolder` to that folder.
3. Refresh.
