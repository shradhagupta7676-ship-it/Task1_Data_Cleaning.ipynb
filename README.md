Task 1: Data Cleaning & Preprocessing
Dataset: customers-100.csv
Code file: Task1_Data_Cleaning.ipynb
Submitted by:Shradha

Steps Completed [PDF]
Data Ingestion: Loaded CSV with pd.read_csv(). Printed df.head() and df.info().
Deduplication: Checked with df.duplicated().sum(). Removed with drop_duplicates(). Final: 0 duplicates.
Column Management: Dataset has 12 columns. No irrelevant columns found/dropped.
Missing Value Handling: Checked with df.isna().sum(). Result: 0 missing values. Used assert df.isna().sum().sum() == 0 for validation [PDF Pro Tip].
Data Type Correction: Converted Subscription Date to datetime64[ns] using pd.to_datetime().
Format Standardization: Applied str.lower().str.strip() to names, company, city, country.
Notes
customers-100.csv not uploaded as per SoftNexis instructions
All outputs print in terminal when Task1_Data_Cleaning.ipynb is run for evaluator verification
