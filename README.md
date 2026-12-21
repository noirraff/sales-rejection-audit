# sales-rejection-audit
Automated data cleaning and quality audit workflow for sales rejection records in Python.
# Sales Rejection Audit

Automated data cleaning and quality audit workflow for sales rejection records in Python.

## What It Does
- Removes duplicate `record_id` entries
- Filters out invalid quantities (`reject_qty <= 0`)
- Standardizes text formatting (trim spaces, uppercase SKU, title case category/reason)
- Fills missing values (`date`, `category`)
- Calculates `total_loss_rm` (`reject_qty * unit_cost_rm`)
- Exports a clean dataset (`cleaned_sales_rejections.csv`)

## Files
- `Untitled0.ipynb` — Google Colab notebook containing the cleaning and audit logic
- `cleaned_sales_rejections.csv` — cleaned output file

## How to Run
1. Open `Untitled0.ipynb` in Google Colab (or run the Python cells with `pandas`).
2. Review the cleaned output table and `cleaned_sales_rejections.csv`.
