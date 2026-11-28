# HR-Analytics-Employee-Attrition
HR Analytics project using Python, Machine Learning and Power BI
# HR Analytics – Predict Employee Attrition

## 1. Project Overview

This project focuses on analyzing employee data to understand employee attrition patterns and predict whether an employee is likely to leave an organization.

The project uses Python, Machine Learning and Power BI to analyze employee information, identify attrition patterns and present meaningful insights through an interactive dashboard.

## 2. Project Objectives

- Analyze employee attrition patterns.
- Identify factors associated with employee attrition.
- Understand the relationship between age, monthly income, job satisfaction and overtime.
- Build a machine learning model to predict employee attrition.
- Develop an interactive HR Analytics dashboard using Power BI.

## 3. Dataset Description

**Dataset:** IBM HR Analytics Employee Attrition & Performance

- Total employee records: 1,470
- Total columns: 35
- Target variable: Attrition
- Attrition categories: Yes and No

The dataset is a fictional HR analytics practice dataset.

## 4. Tools and Technologies

| Tool | Purpose |
|---|---|
| Microsoft Excel | Data cleaning |
| Python | Data analysis |
| Pandas, NumPy | Data manipulation |
| Matplotlib, Seaborn | Data visualization |
| Scikit-learn | Machine Learning |
| Google Colab | Python development |
| Power BI | Interactive dashboard |
| GitHub | Project documentation and version control |

## 5. Project Workflow

1. Dataset collection and loading.
2. Data cleaning and preprocessing using Excel.
3. Exploratory Data Analysis (EDA) using Python.
4. Analysis of attrition by age, income, department, job satisfaction and overtime.
5. Data encoding and feature preparation.
6. Model training using Logistic Regression.
7. Model evaluation using accuracy, precision, recall, F1-score and confusion matrix.
8. Development of an interactive Power BI dashboard.

## 6. Machine Learning Model

**Algorithm:** Logistic Regression

**Model Performance:**

| Metric | Result |
|---|---:|
| Accuracy | 75.17% |
| Precision (Attrition Yes) | 0.35 |
| Recall (Attrition Yes) | 0.62 |
| F1-score (Attrition Yes) | 0.44 |

The model was evaluated using a test dataset of 294 employee records.

### Confusion Matrix

| | Predicted Stayed | Predicted Left |
|---|---:|---:|
| Actual Stayed | 192 | 55 |
| Actual Left | 18 | 29 |

## 7. Key Findings

- Total employees: 1,470.
- Employees who left: 237.
- Employees who stayed: 1,233.
- Overall attrition rate: 16.12%.
- Employees who left had a lower average monthly income.
- Employees working overtime showed a higher attrition percentage.
- Lower job satisfaction was associated with higher attrition percentages.

These findings represent associations in the dataset and do not establish causation.

## 8. Power BI Dashboard

The interactive dashboard includes:

### KPI Cards
- Total Employees
- Employees Left
- Employees Stayed
- Attrition Rate

### Visualizations
- Employee Attrition by Department
- Employee Attrition by Job Role
- Employee Attrition by Age Group
- Employee Attrition by Overtime
- Employee Attrition by Job Satisfaction

### Interactive Filters
- Department
- Gender
- OverTime

## 9. Project Folder Structure

```text
HR-Analytics-Employee-Attrition/
│
├── Dataset/
│   ├── WA_Fn-UseC_-HR-Employee-Attrition.csv
│   └── HR_Analytics_Cleaned.xlsx
│
├── Python/
│   └── HR_Analytics_Employee_Attrition.ipynb
│
├── Attrition_Model/
│   └── HR_Attrition_Model.pkl
│
├── Visualizations/
│   └── HR_Analytics_Charts.png
│
├── Dashboard/
│   └── HR_Analytics_Dashboard.pbix
│
├── Report/
│   └── HR_Analytics_Project_Report.pdf
│
└── README.md
```

## 10. Conclusion

This project demonstrates the use of data analytics, visualization and machine learning techniques to understand employee attrition. The Power BI dashboard provides an interactive way to explore
