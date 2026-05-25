# Hospital Readmission Analysis Dashboard (Excel)

## Dashboard Overview
![Hospital Readmission Dashboard](assets/full-dashboard.png)

## Project Overview

This project analyzes hospital patient data to identify key factors associated with 30-day readmissions. The goal is to understand patterns in patient demographics and hospital outcomes.

## Objective

- Measure 30-day hospital readmission rate  
- Identify high-risk patient groups  
- Analyze the impact of age, gender, and discharge type on readmission  
- Build a structured Excel dashboard for data visualization and insights  

## Dataset Description

Key variables used in this analysis:

- age  
- gender  
- time_in_hospital  
- discharge_disposition_id  
- readmitted_30 (target variable)

## Data Cleaning and Preparation

The dataset was cleaned and prepared using Excel:

- Removed unnecessary identifiers such as patient_nbr  
- Handled missing and unknown values  
- Standardized age into grouped categories (e.g., 60–70, 70–80)  
- Created binary target variable: readmitted_30 (Yes/No)  
- Verified consistency across all fields  

## Analysis Performed

### Overall Readmission Rate
Calculated the proportion of patients readmitted within 30 days.  

### Age Group Analysis
Analyzed readmission rates across different age groups.  
Older age groups showed higher readmission tendencies.

### Gender Analysis
Compared readmission rates between male and female patients.  
Differences were relatively small.

### Discharge Impact Analysis
Evaluated how discharge disposition affects readmission rates.  
Certain discharge types showed higher likelihood of readmission.

## Dashboard Features

The Excel dashboard includes:

- KPI card showing overall readmission rate  
- Age group vs readmission rate visualization  
- Gender comparison chart  
- Discharge impact analysis chart  

All visualizations are built using Excel Pivot Tables and Pivot Charts.

## Tools Used

- Microsoft Excel  
  - Pivot Tables  
  - Pivot Charts  
  - Data Cleaning  
  - Dashboard Design  

## Key Insights

- Overall readmission rate is approximately 11%  
- Age is a strong factor influencing readmission risk  
- Gender has minimal impact on readmission outcomes  
- Discharge type significantly affects readmission probability  

## Conclusion

This project demonstrates how Excel can be used for healthcare data analysis to uncover meaningful patterns in patient readmissions and support data-driven decision-making.