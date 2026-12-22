# US Accidents Data Processing Using PySpark

## 1. Project Overview

This project focuses on processing and cleaning the US Accidents dataset (2016–2023) using Apache PySpark.

The project demonstrates large-scale data processing, data inspection, data cleaning, missing value handling, feature engineering, and Parquet storage.

## 2. Dataset Information

- **Dataset:** US Accidents (2016–2023)
- **Source:** [Hugging Face](https://huggingface.co/datasets/ch1khang/us-accidents-2016-2023)
- **Original Dataset Size:** Approximately 3.06 GB
- **Processed Dataset Size:** Approximately 650 MB
- **Total Records Processed:** 1,807,142
- **Original Columns:** 46
- **Final Columns:** 53

Note: A 650 MB portion of the original dataset was processed due to download limitations.

## 3. Technologies Used

- Python
- Apache PySpark
- Databricks
- Parquet
- Git and GitHub

## 4. Project Workflow

1. Dataset loading using PySpark.
2. Schema and dataset inspection.
3. Duplicate record detection and removal.
4. Missing value detection.
5. Removal of unnecessary columns.
6. Invalid value validation.
7. Corrupt record detection.
8. Missing value handling.
9. Feature engineering.
10. Saving the cleaned dataset in Parquet format.
11. Final validation after reading the Parquet dataset.

## 5. Data Cleaning

- Checked for duplicate records.
- Detected corrupt CSV records.
- Removed `End_Lat` and `End_Lng` because they contained only NULL values in the processed dataset.
- Replaced missing categorical values with appropriate placeholders.
- Applied median imputation to numerical columns.
- Replaced missing Boolean values with False.
- Retained missing `Weather_Timestamp` values because their actual timestamps were unavailable.

## 6. Feature Engineering

Nine new columns were created:

1. Accident_Year
2. Accident_Month
3. Accident_Day
4. Accident_Hour
5. Accident_DayOfWeek
6. Accident_Duration_Minutes
7. Severity_Level
8. Duration_Category
9. Accident_Time_Category

## 7. Parquet Storage and Validation

The cleaned dataset was saved in Parquet format and successfully loaded again using PySpark.

Validation confirmed:
- Record count matches.
- Column count matches.
- Data types match.
- No negative accident durations.
- No missing accident durations.

## 8. Final Project Summary

| Description | Result |
|---|---:|
| Processed Records | 1,807,142 |
| Original Columns | 46 |
| Final Columns | 53 |
| New Features | 9 |
| Duplicate Records | 0 |
| Corrupt Records | 0 |
| Remaining NULL values in Weather_Timestamp | 20,144 |

## 9. Conclusion

This project demonstrates how Apache PySpark can be used to process and clean large datasets efficiently. The cleaned US Accidents dataset was successfully transformed and stored in Parquet format, followed by final validation to ensure data consistency.