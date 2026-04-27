# Connecticut Real Estate Market Analysis: ETL Pipeline

## 📌 Project Overview
This repository contains an automated Extract, Transform, Load (ETL) pipeline engineered to process over two decades of municipal real estate transactions across Connecticut (2001–2022). 

Raw municipal data often contains fragmented categorizations, non-market transfers, and extreme outliers. I built this Python-based pipeline to clean, validate, and standardize the dataset, preparing it for high-level diagnostic and spatial visualization in Business Intelligence tools.

## 🛠 Tech Stack
* **Language:** Python
* **Libraries:** Pandas, NumPy
* **Environment:** Jupyter Notebook
* **Downstream BI Tool:** Tableau

## ⚙️ Pipeline Architecture & Business Logic
I designed the pipeline (`RealEstate_ETL_Pipeline.ipynb`) to execute the following critical data engineering tasks:

1. **Categorical Standardization:** Extracted and normalized string columns (Title Casing, whitespace trimming) to prevent fragmentation in downstream Tableau slicers.
2. **Numeric Type-Casting & Boundaries:** Enforced strict integer and float data types. Filtered out nominal transfers (sales < $10,000) and zero-value assessments to isolate genuine market activity.
3. **Time-Logic Validation:** Extracted date features (Year, Month) and applied time-bound logic to ensure `Sale Year` did not chronologically precede the `List Year`.
4. **Feature Engineering & Outlier Control:** Calculated `Sales Ratio` (Assessed Value / Sale Amount) and capped extreme anomalies (ratios outside the 0.1 to 2.5 bounds) to protect the scaling of visualization axes.
5. **Composite-Key Deduplication:** Safely removed identical concurrent data-entry duplications matching on `[Address, Date Recorded, Sale Amount]` while purposefully preserving valid historical sales records for the same properties.

## 🚀 Next Steps
The output of this pipeline (`RealEstate_Cleaned_Portfolio.csv`) is connected to an interactive Tableau dashboard designed to answer key diagnostic questions regarding geographic sales volume and categorical property valuations.
