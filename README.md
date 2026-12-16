
# CardioLens – Heart Failure & Patient Survival Analytics

## Project Overview

CardioLens is an interactive healthcare analytics dashboard developed using Power BI to explore heart failure patient records, clinical conditions and patient survival outcomes.

The project transforms raw clinical data into meaningful visual insights through data cleaning, transformation, DAX calculations and interactive data visualization.

## Project Objectives

- Analyze patient survival and mortality outcomes.
- Explore the relationship between clinical conditions and patient outcomes.
- Compare clinical measurements across patient groups.
- Identify patterns across age groups and follow-up durations.
- Develop an interactive and user-friendly healthcare dashboard.

## Tools and Technologies

- Microsoft Power BI Desktop
- Power Query
- DAX (Data Analysis Expressions)
- CSV Dataset
- GitHub

## Dataset

The dataset contains 299 heart failure patient records with clinical attributes including:

- Age and Gender
- Diabetes
- Anaemia
- High Blood Pressure
- Smoking Status
- Ejection Fraction
- Serum Creatinine
- Serum Sodium
- Follow-up Duration
- Death Event

Dataset Source: UCI Machine Learning Repository

https://archive.ics.uci.edu/dataset/519/heart+failure+clinical+records

## Dashboard Pages

### 1. Patient Overview

Provides an overall summary of patient demographics and survival outcomes.

Features:
- Total patient count
- Survival and mortality rates
- Patient outcomes by age group
- Survival distribution
- Diabetes and patient outcomes
- Ejection fraction vs. serum creatinine
- Interactive filters and reset button

![Patient Overview](Screenshots/patient_overview.png)

### 2. Clinical Factor Analysis

Explores observed patient outcomes across different clinical conditions.

Features:
- Hypertension and patient outcomes
- Anaemia and patient outcomes
- Smoking and patient outcomes
- Mortality rate comparison across clinical factors

![Clinical Factor Analysis](Screenshots/clinical_factor_analysis.png)

### 3. Patient Survival Analysis

Analyzes follow-up duration and clinical measurements across patient outcome groups.

Features:
- Average patient age
- Average follow-up duration
- Average ejection fraction
- Average serum creatinine
- Patient outcomes by follow-up duration
- Clinical measurement comparisons

![Patient Survival Analysis](Screenshots/patient_survival_analysis.png)

## Key Findings

| Metric | Value |
|---|---:|
| Total Patients | 299 |
| Surviving Patients | 203 |
| Death Events | 96 |
| Survival Rate | 67.89% |
| Mortality Rate | 32.11% |
| Average Age | 60.83 years |
| Average Follow-up | 130.26 days |

### Clinical Factor Analysis

| Clinical Factor | Observed Mortality Rate |
|---|---:|
| Hypertension | 37.14% |
| Anaemia | 35.66% |
| Diabetes | 32.00% |
| Smoking | 31.25% |

### Clinical Measurement Comparison

| Measurement | Survived | Deceased |
|---|---:|---:|
| Ejection Fraction (%) | 40.27 | 33.47 |
| Serum Creatinine (mg/dL) | 1.18 | 1.84 |
| Serum Sodium (mEq/L) | 137.22 | 135.38 |

### Analytical Insights

- Hypertension had the highest observed mortality proportion among the four clinical groups examined.
- Surviving patients had a higher average ejection fraction.
- Deceased patients had a higher average serum creatinine level.
- Recorded patient outcomes varied across age groups and follow-up durations.

## Technical Implementation

- Data cleaning and transformation using Power Query.
- Calculated columns for patient categorization.
- DAX measures for KPIs and mortality percentages.
- SWITCH and CALCULATE functions for analytical calculations.
- Interactive slicers for dynamic filtering.
- Reset functionality for clearing filters.
- Page navigation for a seamless dashboard experience.
- Consistent dark-themed dashboard design.

## Project Structure

    CardioLens/
    ├── CardioLens.pbix
    ├── dataset/
    │   └── heart_failure_clinical_records_dataset.csv
    ├── screenshots/
    │   ├── patient_overview.png
    │   ├── clinical_factor_analysis.png
    │   └── patient_survival_analysis.png
    └── README.md

## How to Run

1. Download or clone this repository.
2. Install Microsoft Power BI Desktop.
3. Open the CardioLens.pbix file.
4. Explore the three dashboard pages using navigation buttons.
5. Use interactive slicers to explore patient groups.

If refreshing the dataset, update the CSV source path in Power Query to match your local dataset location.

## Skills Demonstrated

- Data Cleaning
- Data Transformation
- Data Analysis
- DAX
- Power Query
- KPI Development
- Data Visualization
- Dashboard Development
- Business Intelligence
- Analytical Thinking

## Conclusion

CardioLens demonstrates how business intelligence tools can transform clinical records into accessible and meaningful analytical insights. This project strengthened my practical understanding of Power BI, DAX, data visualization and interactive dashboard development.

## Disclaimer

This project is developed for educational and exploratory data analysis purposes. The findings represent observed associations within the dataset and do not establish causation or provide medical predictions.

## Author

Jiya Jain

Artificial Intelligence and Data Science Student

Interested in Data Analytics, Artificial Intelligence and Software Development.
