# Netflix Data Wrangling Project

## Overview
This project demonstrates a comprehensive data wrangling workflow applied to the Netflix Movies and TV Shows dataset from Kaggle. The process includes data discovery, structuring, cleaning, validation, and export phases.

## Project Details
- **Student**: Nicholas Kibiwot
- **Student ID**: CS-DA02-25060
- **Program**: Cyber Shujaa Data Analytics 2025
- **Date**: December 2, 2025
- **Status**: Complete

## Dataset Information
- **Source**: Kaggle (Netflix Shows Dataset)
- **Initial Records**: 8,807
- **Final Records**: 8,780 (after cleaning)
- **Columns**: 13 (including derived features)
- **File Format**: CSV

## Key Phases Completed

### 1. Data Discovery
- Loaded dataset and explored structure
- Identified data types and quality issues
- Documented 29.9% missing directors, 9.4% missing cast and country data

### 2. Data Structuring
- Converted `date_added` to datetime64[ns] format
- Parsed `duration` field into numeric value and unit components
- Created 13 total columns including derived features

### 3. Data Cleaning
- Removed 0 duplicate records
- Implemented director-cast relationship mapping (17 mappings)
- Used director-country associations to fill 4,288 missing values
- Filled remaining nulls with 'Not Given' placeholder
- Removed 27 anomalous records with date inconsistencies

### 4. Data Validation
- Confirmed 100% completeness (zero missing values)
- Verified correct data types for all columns
- Identified 412 historical records before 1997 (valid)
- Performed visual inspection of sample data

### 5. Data Export
- Exported cleaned dataset to `/kaggle/working/cleaned_netflix.csv`
- File size: 7.05 MB
- Verified integrity: 8,780 rows, 13 columns

## Deliverables

### Code Artifacts
- **Kaggle Notebook**: [Data Wrangling Notebook](https://www.kaggle.com/code/nicholaskibiwot254/data-wrangling)
- **Cleaned Dataset**: `cleaned_netflix.csv` (8,780 records)

### Documentation
- **Report**: Netflix Data Wrangling Assignment Report (Google Docs)
- **GitHub Repository**: [netflix-data-wrangling](https://github.com/NicholasKibiwot/netflix-data-wrangling)

## Technologies Used
- Python 3.x
- pandas - Data manipulation and analysis
- NumPy - Numerical computing
- Regular Expressions - Pattern matching for feature extraction
- Jupyter Notebook - Interactive coding environment

## Learning Outcomes
1. Proficiency in handling missing values through intelligent imputation
2. Data consistency validation and anomaly detection
3. Regular expression usage for feature extraction
4. Data relationship mapping for context-based filling
5. Complete data wrangling workflow from raw to analysis-ready data

## File Structure
```
netflix-data-wrangling/
├── README.md
├── LICENSE
├── .gitignore
├── PROJECT_SUMMARY.md
├── data/
│   └── cleaned_netflix.csv (exported dataset)
└── notebooks/
    └── data-wrangling.ipynb (Kaggle notebook)
```

## Key Statistics
- **Records Removed**: 27 (27 anomalies)
- **Missing Values Handled**: 2,634+ directors, 825+ cast, 831+ countries
- **New Features Created**: 2 (duration_value, duration_unit)
- **Data Completeness**: 100%
- **Data Quality**: Excellent - Ready for analysis

## How to Use
1. Clone this repository
2. Review the cleaned dataset in `cleaned_netflix.csv`
3. Access the Kaggle notebook for detailed code walkthrough
4. Read the assignment report for comprehensive documentation

## Future Applications
The cleaned Netflix dataset can be used for:
- Exploratory data analysis (EDA)
- Statistical modeling
- Machine learning applications
- Data visualization and dashboards
- Content analysis and trend identification

## References
- Dataset: https://www.kaggle.com/datasets/shivamb/netflix-shows
- Kaggle Notebook: https://www.kaggle.com/code/nicholaskibiwot254/data-wrangling

---
*This project was completed as part of the Cyber Shujaa Data Analytics 2025 curriculum.*
