# BlinkIT Grocery Sales Analysis (Sapphire IQ)

Python-based retail and grocery sales analysis turning raw outlet and SKU records into actionable business insights across products, store formats, locations, and customer ratings.

## Project Structure

- `BlinkIT_Grocery_Sales_Analysis.ipynb` — Complete, executed Jupyter Notebook structured around all **4 Objectives and 16 Tasks** with tables, Matplotlib/Seaborn charts, and markdown interpretations.
- `BlinkIT_Grocery_Sales_Analysis.html` — Static HTML report exported from the executed notebook for instant browser viewing.
- `data/BlinkIT_Grocery_Data.xlsx` — Raw dataset (`8,523` records across `12` columns, `1,559` unique SKUs, `16` categories, and `10` outlets).
- `requirements.txt` — Pinned Python dependencies for `.venv`.

## Analysis Flow & Objectives Covered

1. **Objective 1 — Understand the Business & Sales Performance (`Tasks 1.1–1.4`):** Assortment breadth, outlet footprint (`Tier 1–3`, `Supermarket Type1–3`, `Grocery Store`), overall sales KPIs (`$1,201,681.49` total, `$140.99` average), and customer rating baseline (`3.97 / 5.00`).
2. **Objective 2 — Data Reliability & Cleaning (`Tasks 2.1–2.4`):** Missing `Item Weight` audit & SKU-based imputation (`1,463` rows in `OUT019` and `OUT027`), duplicate verification (`0` duplicates), `Item Visibility == 0` anomaly imputation (`526` rows), `Outlet Size` multi-tag inspection, and `Item Fat Content` standardization (`Low Fat`, `Regular`).
3. **Objective 3 — Sales Drivers & Comparisons (`Tasks 3.1–3.4`):** Category revenue vs. ticket-size drivers, outlet format/location comparisons, numeric correlations, and high- vs. low-performing SKUs and stores.
4. **Objective 4 — Management Decision Support (`Tasks 4.1–4.4`):** Pareto contribution (`59.03%` from top 5 categories), outlet/tier benchmarks, improvement quadrant matrix, and actionable business recommendations.

## How to Run Locally

```powershell
.\.venv\Scripts\activate
jupyter lab BlinkIT_Grocery_Sales_Analysis.ipynb
```
