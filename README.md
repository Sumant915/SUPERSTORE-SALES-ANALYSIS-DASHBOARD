
# Superstore Sales & Profit Analysis Dashboard (Power BI)

## 🧾 Overview

This repository contains a Power BI dashboard that analyzes Superstore sales and profit performance. The dashboard was built in Power BI Desktop and includes cleaned datasets, the Power BI report file(s), and exported results. It provides interactive visuals and KPIs to help stakeholders understand sales, returns, and profitability across regions, categories, customer segments, and time.

---

## 📌 Data Source

- Primary dataset: "Sample - Superstore" (Kaggle / public Superstore datasets). The raw CSV/Excel used for this project is placed in the `RawData/` folder.

---

## 🧹 Data Cleaning & Preparation

- Tool: Power Query (within Power BI Desktop)
- Actions taken:
	- Trimmed and normalized string columns (e.g., Product Name, Category, Sub-Category, State)
	- Fixed data types (dates, numeric columns)
	- Removed duplicates and handled missing values
	- Extracted Year, Month, and Quarter from order dates
	- Created a cleaned table exported to `cleanData/` (if exported) for reference

Notes: All transformations were done using the Power Query Editor inside Power BI so the ETL steps are stored in the PBIX file and can be refreshed when new raw files are placed in `RawData/`.

---

## 🛠 Editor and Tools

- Power BI Desktop — report authoring and Power Query transformations
- DAX — for calculated measures and KPIs
- Folder layout in this repo:
	- `RawData/` — original CSV/XLSX datasets (source files)
	- `cleanData/` — cleaned/exported datasets (optional exports from Power Query)
	- `result/` — exported artifacts (images, CSVs, screenshots, or exported tables)

---

## � Analysis & What I did (summary)

All analysis and visuals were created in Power BI Desktop. Key steps and outputs:

- Data model: fact table (Orders/Sales) and dimension tables (Date, Product, Customer, Region)
- DAX measures created (examples):
	- Total Sales = SUM([Sales])
	- Total Profit = SUM([Profit])
	- Total Orders = DISTINCTCOUNT([Order ID])
	- Return Count = COUNTROWS(FILTER(Orders, Orders[IsReturned] = TRUE))  (or equivalent logic)
	- Return Rate = DIVIDE([Return Count], [Total Orders])
	- Profit Margin = DIVIDE([Total Profit], [Total Sales])

- Visuals & pages included (high level):
	- Sales Analysis page: total orders, returns, sales by Region, Year, Segment; sales map; Top 10 products by sales
	- Profit Analysis page: total profit, profit by Sub-Category, Yearly profit trend, profit by Region/Segment, Top 10 products by profit
	- Supporting pages: Filters, slicers for Year/Region/Category, and detailed product table

Insights discovered:
- West region contributed the highest sales (in this dataset snapshot)
- Office Supplies and Technology are major revenue categories
- Some sub-categories show negative profit — candidates for pricing or cost review

---

## ▶ How to open / reproduce

1. Install Power BI Desktop (latest stable release).
2. Open the Power BI report file (.pbix) included in the repo (if present) using Power BI Desktop.
3. If you only have raw data and want to recreate the PBIX:
	 - Place the raw CSV/XLSX file(s) into `RawData/`.
	 - Open the PBIX or create a new Power BI Desktop file and use Get Data -> Folder or CSV to point to `RawData/`.
	 - In Power Query Editor, apply the same transformations (see the steps in the file's Power Query Applied Steps pane).
4. Click Refresh to load the cleaned data and refresh visuals.

Optional: export cleaned tables from Power Query to `cleanData/` or export summary tables to `result/` for sharing.

---

## 📂 Files & Structure

- `RawData/` — raw dataset(s) used as source (Kaggle copy)
- `cleanData/` — optional exported cleaned datasets
- `result/` — exported results, screenshots, or CSV summaries used in reports or presentations

---

## ⚙️ Assumptions & Notes

- The original dataset is a standard Superstore sample from Kaggle; specifics (file name and schema) may vary slightly.
- All transformations are embedded in the PBIX Power Query steps. If you change the raw data schema, some steps may need updating.
- Return/Refund logic depends on the dataset having a flag or a separate returns table; if not present, return counts were derived from order status fields.

---

## 📝 Next steps / Improvements

- Add a scheduled refresh (Power BI Service) if you want automated updates from a shared data source.
- Add additional measures for cohort analysis, customer lifetime value (CLV), and product-level margin analysis.
- Add unit tests or sample validation queries exported to `result/` to validate transformations.

---

## License & Credits

This project uses publicly available Superstore sample data (commonly distributed via Kaggle). See `LICENSE` for repository licensing.

If you want me to tailor the README further (add PBIX filename, screenshots, or export a sample cleaned CSV into `cleanData/`), tell me which artifacts to generate and I'll add them.

