# Task 03 - Data Lifecycle Mapping

## Objective

This project maps the complete data lifecycle of an employee dataset, showing how data flows from its source to the final report.

## Project Structure

```
TASK-03-Data-Lifecycle/
│
├── data/
│   └── employees.csv
│
├── diagrams/
│   └── lifecycle_diagram.drawio
│
├── README.md
├── Data_Lineage.md
└── Source_of_Truth.md
```

## Dataset

The project uses **employees.csv** as the primary dataset.

## Data Lifecycle

1. Raw Data Source
2. Data Loading
3. Data Validation
4. Data Cleaning
5. Data Transformation
6. Data Analysis
7. Final Report

## Source of Truth

The **employees.csv** dataset is the source of truth for all project metrics.

## Tools Used

- Python
- Pandas
- Draw.io
- Markdown

## Key Metrics

- Total Employees
- Average Salary
- Department Count
- Gender Distribution
- Average Experience

## Retention Policy

- Raw Data: 1 Year
- Processed Data: 6 Months
- Reports: Permanent