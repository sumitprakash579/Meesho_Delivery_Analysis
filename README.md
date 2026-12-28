# Meesho_Delivery_Analysis
An end-to-end E-commerce Delivery &amp; RTO Analysis project using Microsoft Excel. Analyzed 6,000 orders to evaluate delivery performance, Return-to-Origin (RTO), courier partner efficiency, payment methods (COD vs Prepaid), customer behavior, delivery delays, product categories, and city-tier performance.
### Data Cleaning & Preprocessing (Microsoft Excel)

Started with a raw dataset of 6,000 delivery records and performed data cleaning and preprocessing to make the data accurate, consistent, and ready for analysis.

**Steps Performed:**

1. **Data Inspection:** Examined the raw dataset, identified inconsistencies, blank cells, formatting issues, and incorrect or inconsistent entries.

2. **Handling Missing Values:** Used Go To Special → Blanks to identify empty cells and filled genuinely missing categorical values with `N/A` using Ctrl + Enter.

3. **Date Standardization:** Used Text to Columns to handle mixed date formats (DMY, MDY, YMD) and standardized dates into DD-MM-YYYY format.

4. **Text Cleaning:** Used TRIM to remove unwanted leading and trailing spaces and improve text consistency.

5. **Filtering & Removing Empty Rows:** Applied filters to identify blank records and unwanted empty rows while preserving the actual dataset.

6. **City & State Mapping:** Created a separate City-State mapping table, standardized city names (e.g., Bombay to Mumbai), removed duplicate city entries in the mapping table, and used XLOOKUP to map cities with their corresponding states.

7. **City Tier Classification:** Used city mapping to categorize locations into Tier 1, Tier 2, and Tier 3 for geographical performance analysis.

8. **Data Validation:** Reviewed cleaned columns, checked mapping results, and ensured consistent formatting across the dataset.

**Final Outcome:**

Converted the raw dataset into a structured and standardized dataset, making it suitable for KPI calculations, pivot tables, delivery performance analysis, RTO analysis, and dashboard development.
