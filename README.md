# US Accidents Data Processing and Analysis Using PySpark

## 1. Project Overview

This project focuses on processing, cleaning, transforming, and analyzing the US Accidents dataset (2016–2023) using Apache PySpark.

The objective is to demonstrate large-scale data processing, data quality analysis, schema validation, feature engineering, and storage of processed data in Parquet format.

## 2. Problem Statement

Real-world datasets often contain missing values, duplicate records, inconsistent data, and large volumes of information.

This project uses PySpark to process a large US road accidents dataset, identify data quality issues, perform meaningful transformations, validate the processed data, and store the final output in Parquet format.

## 3. Dataset Information

- **Dataset Name:** US Accidents (2016–2023)
- **Domain:** Transportation
- **Dataset Source:** [Hugging Face – US Accidents](https://huggingface.co/datasets/ch1khang/us-accidents-2016-2023)
- **Original Dataset Size:** Approximately 3.06 GB
- **Processed CSV Size:** Approximately 650 MB
- **Total Records Processed:** 1,807,142
- **Original Columns:** 46
- **Final Columns:** 53
- **File Format:** CSV

**Note:** A portion of the original dataset (approximately 650 MB) was processed due to download limitations.

## 4. Technologies Used

- Python
- Apache PySpark
- Databricks
- Parquet
- Git
- GitHub

## 5. Project Workflow

1. Downloaded the US Accidents dataset.
2. Uploaded the CSV dataset to Databricks.
3. Read the CSV file into a PySpark DataFrame.
4. Examined column names, schema, record count, and sample records.
5. Performed data quality checks.
6. Identified and removed duplicate records.
7. Detected corrupted records.
8. Identified and handled missing values.
9. Validated data types and invalid values.
10. Performed feature engineering and meaningful transformations.
11. Saved the processed DataFrame in Parquet format.
12. Read the Parquet output back into Spark.
13. Compared the original and final dataset statistics.

## 6. Dataset Understanding – Important Columns

| Column | Purpose |
|---|---|
| ID | Unique identifier for each accident |
| Source | Source of the accident report |
| Severity | Indicates the severity of the accident |
| Start_Time | Date and time when the accident started |
| End_Time | Date and time when the accident ended |
| Start_Lat | Starting latitude of the accident |
| Start_Lng | Starting longitude of the accident |
| Distance(mi) | Length of the road affected |
| Description | Description of the accident |
| City | City where the accident occurred |
| State | State where the accident occurred |
| Temperature(F) | Recorded temperature |
| Weather_Condition | Weather conditions during the accident |

## 7. Data Cleaning and Quality Checks

The following data quality operations were performed:

- Checked for missing values across relevant columns.
- Identified duplicate records.
- Detected corrupted CSV records.
- Checked for invalid values.
- Removed `End_Lat` and `End_Lng` because they contained only NULL values in the processed dataset.
- Replaced missing categorical values with appropriate placeholders.
- Applied median imputation to numerical columns.
- Replaced missing Boolean values with False.
- Retained missing `Weather_Timestamp` values because their actual timestamps were unavailable.

### Corrupted Record Handling

The CSV file was read using PERMISSIVE mode with corrupt record detection.

No corrupted records were found in the processed dataset.

### Duplicate Removal

Duplicate records were checked and removed wherever applicable. The final validation showed zero duplicate records.

### Null Value Handling

Different strategies were used based on the data type and purpose of the columns. Missing values in `Weather_Timestamp` were retained because the actual timestamps could not be recovered.

## 8. Data Transformations and Feature Engineering

Nine new columns were created using PySpark DataFrame operations.

| No. | Transformation | Purpose |
|---|---|---|
| 1 | Accident_Year | Extracts the accident year |
| 2 | Accident_Month | Extracts the accident month |
| 3 | Accident_Day | Extracts the accident day |
| 4 | Accident_Hour | Extracts the accident hour |
| 5 | Accident_DayOfWeek | Identifies the day of the week |
| 6 | Accident_Duration_Minutes | Calculates accident duration |
| 7 | Severity_Level | Creates meaningful severity labels |
| 8 | Duration_Category | Groups accidents by duration |
| 9 | Accident_Time_Category | Categorizes accidents by time of day |

These transformations help make the dataset more useful for further analysis and understanding accident patterns.

## 9. Final Data Validation

After completing the transformations and data cleaning operations, the final DataFrame was validated.

The following checks were performed:

- Final record count.
- Final column count.
- Final schema and data types.
- Duplicate record validation.
- Negative accident duration validation.
- Missing accident duration validation.
- Sample record inspection.

## 10. Parquet Storage

The final processed DataFrame was saved in Parquet format using PySpark.

The output was successfully read back into a DataFrame for validation.

The following results were confirmed:

- Record count matches.
- Column count matches.
- Data types match.
- No negative accident durations.
- No missing accident durations.

### Why Parquet?

Parquet is preferred over CSV for analytical processing because:

- It is a columnar storage format.
- It supports efficient compression.
- It supports schema preservation.
- It allows efficient column-based reading.
- It is well suited for large-scale analytical workloads.

## 11. Challenges Faced and Solutions

**1. Processing a Large Dataset**

Challenge: Handling a large real-world CSV dataset.

Solution: Used Databricks and Apache PySpark for distributed data processing.

**2. Missing Values**

Challenge: Identifying and handling missing values across different columns.

Solution: Applied suitable strategies such as median imputation, placeholder replacement, and retaining unavailable timestamps where appropriate.

**3. Data Quality and Validation**

Challenge: Ensuring that the processed data was consistent and reliable.

Solution: Performed duplicate checks, corrupted record detection, schema validation, and duration validation.

**4. Parquet Conversion**

Challenge: Ensuring that the processed data was stored correctly.

Solution: Saved the final DataFrame in Parquet format and read it back to verify the record count, column count, and data types.

## 12. Final Project Summary

| Description | Result |
|---|---:|
| Processed Records | 1,807,142 |
| Original Columns | 46 |
| Final Columns | 53 |
| New Features Created | 9 |
| Duplicate Records | 0 |
| Corrupt Records | 0 |
| Remaining NULL values in Weather_Timestamp | 20,144 |
| Negative Accident Durations | 0 |
| Missing Accident Durations | 0 |

## 13. Conclusion

This project demonstrates how Apache PySpark can be used to process, clean, transform, validate, and store large-scale real-world datasets efficiently.

The US Accidents dataset was successfully processed using PySpark. Data quality checks and nine feature engineering transformations were performed. The final processed dataset was stored in Parquet format and validated by reading it back into Spark.

This project provided practical experience in large-scale data processing, data cleaning, schema validation, feature engineering, and analytical data storage.

## 14. Repository Contents

- **Jupyter Notebook:** Contains the complete PySpark implementation with code and explanations.
- **README.md:** Contains project information, workflow, transformations, data quality checks, and results.
- **Parquet Output Screenshot:** Demonstrates the generated Parquet output in Databricks.

