# Data Lineage 

## Project 
Employee Data Analysis

## Objective 
Map the complete lifecycle of employee data from its source to the final report.

## Data Source
| Source | Description | Update Frquency |
|--------|-------------|-----------------|
|employee.csv| Employee dataset containing department, salary, age, gender and experience| Monthly|

## Data Lifecycle
1. Data collection: 'employees.csv'
2. Data Loading: Load data using Python (Pandas)
3. Data Validation: *Check for missing values
*Check for duplicate records 
*Verify data types
4. Data cleaning: *Remove duplicate records
*Handle missing values
*Correct invalid data 
5. Data Transformation: *Calculate average salary
*Count employees by department
*Group employees by gender 
6. Data Analysis: *Salary analysis
*Department-wise analysis
*Experience analysis
7. Final output: *Tables
*Charts 
*Business Insights

## Data Owners

| Stage | Owner |
|--------|-------|
| Raw Data | HR Department |
| Validation | Data Analyst |
| Cleaning | Data Analyst |
| Transformation | Data Analyst |
| Analysis | Data Analyst |
| Final Report | Business Manager |

## Retention Policy

- Raw data: 1 year
- Processed data: 6 months
- Reports: Permanent

## Privacy

- Employee IDs are for internal use only.
- Personal employee information should not be shared publicly.

## Validation Example

Average Salary
employees.csv
⬇️
Salary Column
⬇️
Validation
⬇️
Cleaning
⬇️
Average Salary Calculation
⬇️
Final Report