## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Business Problem](#2-business-problem)
3. [Project Objectives](#3-project-objectives)
4. [Analytical Questions](#4-analytical-questions)
5. [Dataset Overview](#5-dataset-overview)
6. [Data Preparation and Quality Assessment](#6-data-preparation-and-quality-assessment)
7. [Tools and Technologies](#7-tools-and-technologies)
8. [SQL Analysis and Methodology](#8-sql-analysis-and-methodology)
9. [Power BI Dashboard](#9-power-bi-dashboard)
10. [Key Findings](#10-key-findings)
11. [Recommendations](#11-recommendations)
12. [Project Limitations](#12-project-limitations)
13. [Conclusion](#13-conclusion)
14. [Project Structure and Repository Navigation](#14-project-structure-and-repository-navigation)

## 1. Project Overview

The **Healthcare Employee Attrition Analysis** project examines employee turnover patterns within a healthcare organisation using a dataset of **1,676 employees across three departments: Cardiology, Maternity, and Neurology**.

The analysis explores employee demographics, departmental distribution, job roles, job levels, compensation, overtime, work-life balance, job satisfaction, and career progression to identify workforce characteristics associated with employee attrition.

The project follows an end-to-end data analytics workflow, beginning with data preparation in Microsoft Excel, followed by database management and SQL analysis in MySQL, and the development of interactive dashboards in Power BI.

The dataset recorded **199 employee departures out of 1,676 employees, representing an overall attrition rate of 11.9%**. This analysis investigates how attrition is distributed across different employee groups and highlights areas that may require further attention from healthcare workforce management.

### Project Details

| Attribute | Description |
|---|---|
| Project Name | Healthcare Employee Attrition Analysis |
| Industry | Healthcare |
| Project Category | Workforce Analytics |
| Data Source | IBM Watson Healthcare Modified Dataset |
| Dataset Size | 1,676 Employees |
| Number of Columns | 39 |
| Departments | Cardiology, Maternity, Neurology |
| Tools | Microsoft Excel, MySQL, SQL, Power BI, DAX |
| Overall Attrition | 199 Employees (11.9%) |
| Primary Focus | Employee Attrition and Retention Patterns |
| Final Deliverables | SQL Analysis, Analytical Report, Power BI Dashboards |

## 2. Business Problem

Employee attrition is an important workforce management challenge in healthcare organisations. Frequent employee departures can create staffing gaps, increase recruitment and onboarding demands, disrupt departmental operations, and place additional pressure on existing employees.

In a healthcare environment, maintaining a stable workforce is particularly important because departments depend on employees with different professional skills and responsibilities to support daily operations.

The dataset used in this project contains **1,676 employee records, of which 199 employees left the organisation, resulting in an overall attrition rate of 11.9%**.

However, the overall attrition rate alone does not explain which employee groups recorded higher turnover or what workplace characteristics were associated with employee departures.

Without examining factors such as department, job role, job level, overtime, work-life balance, job satisfaction, compensation, and career progression, management may find it difficult to identify areas where employee retention requires attention.

This project therefore uses data analysis to investigate employee attrition patterns, compare turnover across workforce categories, and highlight potential retention concerns that can support more informed workforce management decisions.

## 3. Project Objectives

The primary objective of this project is to analyse employee attrition patterns within a healthcare organisation and identify workforce characteristics associated with employee turnover.

The specific objectives are to:

1. **Measure Overall Attrition:** Calculate the total number and percentage of employees who left the organisation.

2. **Analyse Departmental Attrition:** Compare employee attrition across Cardiology, Maternity, and Neurology to identify departments with higher turnover rates.

3. **Examine Employee Demographics:** Investigate attrition patterns across age groups and gender categories.

4. **Evaluate Job-Related Factors:** Analyse attrition across job roles and job levels.

5. **Assess Workplace Conditions:** Examine the relationship between employee attrition, overtime, work-life balance, and job satisfaction.

6. **Investigate Compensation and Career Progression:** Compare attrition across monthly income bands, tenure groups, and promotion status.

7. **Develop an Interactive Dashboard:** Present key performance indicators and analytical findings through Power BI visualisations.

8. **Provide Data-Driven Recommendations:** Highlight workforce areas that may benefit from targeted employee retention strategies.

## 4. Analytical Questions

The analysis was guided by the following questions:

1. What is the total number of employees in the organisation?
2. How many employees left the organisation, and what is the overall attrition rate?
3. Which department recorded the highest employee attrition rate?
4. How does attrition vary across employee age groups and gender?
5. Which job roles recorded the highest and lowest attrition rates?
6. How does employee attrition differ across job levels?
7. What is the attrition rate across different promotion status categories?
8. How does employee tenure relate to attrition patterns?
9. Is employee attrition higher among employees working overtime?
10. How does work-life balance relate to employee attrition?
11. How does job satisfaction vary among employees who left the organisation?
12. How does attrition differ across monthly income bands?
13. Which employee groups recorded comparatively higher attrition rates and may require further investigation?

## 5. Dataset Overview

The project uses the **IBM Watson Healthcare Modified Dataset**, which contains employee information from a healthcare organisation. The dataset was used to investigate workforce characteristics and identify patterns associated with employee attrition.

### Dataset Summary

| Attribute | Description |
|---|---|
| Dataset Name | IBM Watson Healthcare Modified Dataset |
| Total Records | 1,676 Employees |
| Total Columns | 39 |
| Unit of Analysis | Individual Employee |
| Target Variable | Attrition |
| Departments | Cardiology, Maternity, Neurology |
| Job Roles | Administrative, Nurse, Therapist, Other |

### Data Categories

The dataset contains employee information covering the following areas:

| Category | Variables Examined |
|---|---|
| Employee Demographics | Age, Gender, Education Level |
| Department and Job Information | Department, Job Role, Job Level |
| Compensation | Monthly Income |
| Work Environment | Overtime, Work-Life Balance |
| Employee Experience | Job Satisfaction |
| Career Progression | Years Since Last Promotion, Years in Current Role |
| Employment History | Years at Company, Tenure |
| Attrition | Employee Attrition Status |

### Target Variable

The primary outcome variable for this analysis is **Attrition**, which indicates whether an employee left the organisation.

- **Yes:** Employee left the organisation.
- **No:** Employee remained with the organisation.

The dataset contains **199 employees recorded as having left the organisation**, out of 1,676 employee records.

The dataset served as the foundation for the data preparation, SQL analysis, and Power BI dashboard development.

## 6. Data Preparation and Quality Assessment

Before conducting the analysis, the original dataset was reviewed and prepared in Microsoft Excel to improve consistency, usability, and suitability for analysis.

The data preparation process involved removing unnecessary columns, standardising categorical values, creating additional analytical fields, and preparing the cleaned dataset for import into MySQL.

### 6.1 Removal of Unnecessary Columns

Three columns with constant values and no analytical contribution were removed:

- `Over_18`
- `Employee_Count`
- `Standard_Hours`

These columns were excluded to reduce unnecessary fields in the working dataset.

### 6.2 Standardisation of Job Roles

The `Job_Role` column contained inconsistent naming for the administrative category.

The value `Admin` was standardised to `Administrative` using Excel Find and Replace.

### 6.3 Creation of Additional Analytical Columns

New columns were created to support more detailed analysis and improve the grouping of employee information.

| New Column | Preparation Method | Purpose |
|---|---|---|
| `Education_Level` | Mapped education codes 1–5 to descriptive categories | To make education categories easier to interpret |
| `Attrition_Flag` | Converted Yes to 1 and No to 0 | To support numerical attrition calculations |
| `Age_Band` | Grouped employee ages into age ranges | To compare attrition across age groups |
| `Monthly_Income_Band` | Grouped monthly income into Low, Mid, and High | To examine attrition across income categories |
| `Work_Life_Balance_Label` | Converted numerical ratings into descriptive labels | To make work-life balance results easier to interpret |
| `Promotion_Status` | Categorised employees using years since last promotion | To examine attrition across promotion categories |
| `Tenure_Band` | Grouped employees according to years at the organisation | To compare attrition across employee tenure groups |

### 6.4 Categorisation of Analytical Fields

The following categories were used during data preparation:

**Education Level**

| Code | Category |
|---|---|
| 1 | Below College |
| 2 | College |
| 3 | Bachelor |
| 4 | Master |
| 5 | Doctor |

**Age Band**

- 18–25
- 26–35
- 36–45
- 46–55
- 55+

**Monthly Income Band**

- Low
- Mid
- High

**Work-Life Balance Labels**

- Bad
- Good
- Better
- Best

**Promotion Status**

- Recently Promoted
- Promotion In Progress
- Promotion Due
- Promotion Overdue

**Tenure Band**

- 0–2 years: Early Career Staffs
- 3–5 years: Developing Professionals
- 6–10 years: Experienced Professionals
- 11–20 years: Senior Professionals
- 20+ years: Long Service Professionals

### 6.5 Data Export and Database Preparation

After the preparation process:

1. The cleaned dataset was exported from Excel in CSV format.
2. MySQL was used to create the `healthcare_attrition` database.
3. The cleaned CSV file was imported into MySQL.
4. The employee records were stored in the `employee_attrition` table.
5. The prepared table was used for subsequent SQL queries and analysis.

### 6.6 Data Quality Assessment

Data quality checks were performed to assess the completeness, consistency, and reliability of the dataset before proceeding with the analysis.

The following checks were carried out:

| Quality Check | Assessment |
|---|---|
| Missing Values | Checked for missing or blank values across the dataset. |
| Duplicate Records | Checked for duplicate employee records. |
| Data Validation | Reviewed the dataset to ensure that the values and records were intact and suitable for analysis. |
| Data Consistency | Checked categorical values and standardised inconsistent job-role naming. |
| Column Relevance | Identified and removed unnecessary columns with constant values. |

The assessment confirmed that the dataset was intact, with no missing values or duplicate employee records identified during the checks. The data was therefore considered suitable for the subsequent SQL analysis and Power BI reporting.

## 7. Tools and Technologies

The project used a combination of spreadsheet, database, querying, and business intelligence tools to prepare, analyse, and present employee attrition data.

| Tool | Purpose |
|---|---|
| **Microsoft Excel** | Data cleaning, standardisation, categorisation, and creation of additional analytical columns. |
| **MySQL** | Database creation, CSV data import, and storage of the prepared employee dataset. |
| **SQL** | Data exploration, aggregation, attrition calculations, and analysis across employee categories. |
| **Power BI** | Development of interactive dashboards to visualise employee attrition patterns and risk factors. |
| **DAX** | Creation of measures for employee counts, total attrition, attrition percentages, and filtered attrition metrics. |
| **GitHub** | Version control, project documentation, and repository management. |

## 8. SQL Analysis and Methodology

After completing data preparation in Microsoft Excel, the cleaned dataset was imported into MySQL for structured querying and analysis.

A database named `healthcare_attrition` was created, and the employee records were stored in a table named `employee_attrition`.

SQL was used to examine employee distribution, calculate attrition metrics, and investigate how employee turnover varied across different workforce categories.

### 8.1 Database Setup

The database and employee table used for the analysis were:

| Component | Name |
|---|---|
| Database | `healthcare_attrition` |
| Table | `employee_attrition` |
| Records | 1,676 employees |
| Analysis Tool | MySQL |

### 8.2 SQL Techniques Used

The analysis applied the following SQL statements and functions:

| SQL Technique | Application |
|---|---|
| `SELECT` | Retrieved relevant employee information from the database. |
| `COUNT()` | Counted employee records and attrition cases. |
| `SUM()` | Calculated the total number of employees who left using the attrition flag. |
| `ROUND()` | Rounded calculated attrition percentages for reporting. |
| `GROUP BY` | Grouped employee records by departments, job roles, age bands, and other categories. |
| `ORDER BY` | Sorted analytical results to support comparisons. |
| `CASE WHEN` | Classified and grouped values into analytical categories. |

### 8.3 Key SQL Analysis Performed

The SQL analysis covered the following areas:

| Analysis | Purpose |
|---|---|
| Total Employee Count | Established the total workforce represented in the dataset. |
| Overall Attrition | Calculated the number and percentage of employees who left. |
| Gender Distribution | Examined employee distribution and attrition across gender categories. |
| Departmental Attrition | Compared attrition rates across Cardiology, Maternity, and Neurology. |
| Job Role Attrition | Identified job roles with comparatively higher and lower attrition. |
| Job Level Attrition | Examined attrition across different employee job levels. |
| Promotion Status | Investigated attrition across promotion categories. |
| Tenure Analysis | Compared attrition across employee tenure bands. |
| Work-Life Balance | Examined attrition across work-life balance categories. |
| Job Satisfaction | Analysed attrition across job satisfaction levels. |
| Monthly Income | Compared attrition across income bands. |
| Overtime Analysis | Investigated attrition among employees working overtime and those who did not. |

### 8.4 Key Metrics Calculated

The analysis focused on two primary workforce metrics.

**Total Employees**

The total number of employee records in the dataset.

```sql
SELECT COUNT(*) AS Total_Employees
FROM employee_attrition;
```

**Total Attrition**

The total number of employees who left the organisation, calculated using the binary `Attrition_Flag` column.

```sql
SELECT SUM(Attrition_Flag) AS Total_Attrition
FROM employee_attrition;
```

**Overall Attrition Rate**

The percentage of employees who left the organisation relative to the total workforce.

```sql
SELECT
    ROUND(
        SUM(Attrition_Flag) * 100.0 / COUNT(*), 2
    ) AS Attrition_Rate
FROM employee_attrition;
```

The calculation produced the following results:

| Metric | Result |
|---|---:|
| Total Employees | 1,676 |
| Total Attrition | 199 |
| Employees Retained | 1,477 |
| Overall Attrition Rate | 11.90% |

### 8.5 SQL Analysis Outcomes

The SQL queries provided the numerical results used to investigate employee attrition patterns.

Some notable results included:

- Cardiology recorded the highest departmental attrition rate at **13.9%**.
- The Other job-role category recorded the highest job-role attrition rate at **16.3%**.
- Employees working overtime recorded an attrition rate of **29.2%**.
- Employees reporting bad work-life balance recorded an attrition rate of **26.7%**.
- Employees aged 18–25 recorded the highest age-group attrition rate at **36.0%**.

These results were used to identify workforce categories requiring further investigation and informed the development of the Power BI dashboards.

### 8.6 SQL Script

The SQL queries used for database analysis are available in the project repository:

`Healthcare _Employee_Attrition.sql`

  
  
  
  ## SQL Analysis
  All analysis was performed in MySQL using the healthcare_attrition database

### -- Create Database
CREATE DATABASE healthcare_attrition;
USE healthcare_attrition;

### -- Create Table
CREATE TABLE employee_attrition (
    Employee_ID INT,
    Age INT,
    Age_Band VARCHAR(10),
    Attrition VARCHAR(5),
    Attrition_Flag INT,
    Business_Travel VARCHAR(30),
    Daily_Rate INT,
    Department VARCHAR(20),
    Distance_From_Home INT,
    Education INT,
    Education_Level VARCHAR(20),
    Education_Field VARCHAR(30),
    Environment_Satisfaction INT,
    Gender VARCHAR(10),
    Hourly_Rate INT,
    Job_Involvement INT,
    Job_Level VARCHAR(10),
    Job_Role VARCHAR(20),
    Job_Satisfaction INT,
    Marital_Status VARCHAR(15),
    Monthly_Income INT,
    Monthly_Income_Band VARCHAR(15),
    Monthly_Rate INT,
    Num_Companies_Worked INT,
    Over_Time VARCHAR(5),
    Percent_Salary_Hike INT,
    Performance_Rating INT,
    Relationship_Satisfaction INT,
    Shift INT,
    Total_Working_Years INT,
    Training_Times_Last_Year INT,
    Work_Life_Balance INT,
    Work_Life_Balance_Label VARCHAR(10),
    Years_At_Company INT,
    Tenure_Band VARCHAR(30),
    Years_In_Current_Role INT,
    Years_Since_Last_Promotion INT,
    Promotion_Status VARCHAR(25),
    Years_With_Current_Manager INT
);

### -- Total Employees
SELECT COUNT(*) AS Total_Employee
FROM employee_attrition;

### --  Overall Attrition Rate
SELECT 
    COUNT(*) AS Total_Employees,
    SUM(Attrition_Flag) AS Total_Attrition,
    ROUND(SUM(Attrition_Flag) * 100 / COUNT(*), 1) AS Attrition_Rate
FROM employee_attrition;

### -- Gender Distribution
SELECT 
    Gender,
    COUNT(*) AS Total_Employees,
    SUM(Attrition_Flag) AS Total_Attrition,
    ROUND(SUM(Attrition_Flag) * 100 / COUNT(*), 1) AS Attrition_Rate
FROM employee_attrition
GROUP BY Gender
ORDER BY Attrition_Rate DESC;

### -- Attrition by Department
SELECT 
    Department,
    COUNT(*) AS Total_Employees,
    SUM(Attrition_Flag) AS Total_Attrition,
    ROUND(SUM(Attrition_Flag) * 100 / COUNT(*), 1) AS Attrition_Rate
FROM employee_attrition
GROUP BY Department
ORDER BY Attrition_Rate DESC;

### -- Attrition by Job Role
SELECT 
    Job_Role,
    COUNT(*) AS Total_Employees,
    SUM(Attrition_Flag) AS Total_Attrition,
    ROUND(SUM(Attrition_Flag) * 100 / COUNT(*), 1) AS Attrition_Rate
FROM employee_attrition
GROUP BY Job_Role
ORDER BY Attrition_Rate DESC;

### -- Attrition by Job Level
SELECT 
    Job_Level,
    COUNT(*) AS Total_Employees,
    SUM(Attrition_Flag) AS Total_Attrition,
    ROUND(SUM(Attrition_Flag) * 100 / COUNT(*), 1) AS Attrition_Rate
FROM employee_attrition
GROUP BY Job_Level
ORDER BY Attrition_Rate DESC;

###  -- Attrition by Promotion Status
SELECT 
    Promotion_Status,
    COUNT(*) AS Total_Employees,
    SUM(Attrition_Flag) AS Total_Attrition,
    ROUND(SUM(Attrition_Flag) * 100.0 / COUNT(*), 1) AS Attrition_Rate
FROM employee_attrition
GROUP BY Promotion_Status
ORDER BY Attrition_Rate DESC;

### -- Attrition by Tenure Band
SELECT 
    Tenure_Band,
    COUNT(*) AS Total_Employees,
    SUM(Attrition_Flag) AS Total_Attrition,
    ROUND(SUM(Attrition_Flag) * 100.0 / COUNT(*), 1) AS Attrition_Rate
FROM employee_attrition
GROUP BY Tenure_Band
ORDER BY Attrition_Rate DESC;

### -- Work Life Balance
SELECT 
    Work_Life_Balance_Label,
    COUNT(*) AS Total_Employees,
    SUM(Attrition_Flag) AS Total_Attrition,
    ROUND(SUM(Attrition_Flag) * 100 / COUNT(*), 1) AS Attrition_Rate
FROM employee_attrition
GROUP BY Work_Life_Balance_Label
ORDER BY Attrition_Rate DESC;

### -- Job Satisfaction
SELECT 
    CASE 
        WHEN Job_Satisfaction = 1 THEN 'Low'
        WHEN Job_Satisfaction = 2 THEN 'Medium'
        WHEN Job_Satisfaction = 3 THEN 'High'
        ELSE 'Very High'
    END AS Job_Satisfaction_Label,
    COUNT(*) AS Total_Employees,
    SUM(Attrition_Flag) AS Total_Attrition,
    ROUND(SUM(Attrition_Flag) * 100 / COUNT(*), 1) AS Attrition_Rate
FROM employee_attrition
GROUP BY Job_Satisfaction_Label
ORDER BY Attrition_Rate DESC;

### -- Monthly Income
SELECT 
    Monthly_Income_Band,
    COUNT(*) AS Total_Employees,
    SUM(Attrition_Flag) AS Total_Attrition,
    ROUND(SUM(Attrition_Flag) * 100 / COUNT(*), 1) AS Attrition_Rate
FROM employee_attrition
GROUP BY Monthly_Income_Band
ORDER BY Attrition_Rate DESC; 

### -- Overtime
SELECT 
    Over_Time,
    COUNT(*) AS Total_Employees,
    SUM(Attrition_Flag) AS Total_Attrition,
    ROUND(SUM(Attrition_Flag) * 100 / COUNT(*), 1) AS Attrition_Rate
FROM employee_attrition
GROUP BY Over_Time
ORDER BY Attrition_Rate DESC;

## Key Findings
1. Overall
- Total employees: 1,676
- Employees who left: 199 (11.9%)
2. Department
- Cardiology has the highest attrition at 13.9%
- Neurology has the lowest at 7.7%
3. Demographics
- Employees aged 18–25 have the highest attrition at 36.0%
- Female employees leave at a slightly higher rate (12.7%) than males (11.3%)
4. Job Role & Level
- Other job role has the highest attrition at 16.3%; Administrative the lowest at 0.8%
- Low-level employees leave at 14.3% vs 2.5% for High-level employees

## Risk Factors
### Risk Factor	                   :   Attrition Rate
5. Overtime (Yes)	                 :    29.2%
6. Bad Work-Life Balance	         :    26.7%
7. Early Stage in Role (0–2 yrs)	 :    19.3%
8. Early Career Tenure (0–2 yrs)   :    17.9%
9. Low Job Satisfaction	           :    15.8%
10. Low Income Band	               :    14.7%
11. Cardiology Department	         :    13.9%
12. Recently Promoted	             :    13.6%
13. Nurse Role	                   :    13.0%

## Dashboard Preview
#### Page 1 — Employee Attrition Analysis Dashboard
![Employee Attrition Analysis Dashboard](healthcare_attrition_dashboard.png.PNG)

#### Page 2 — Healthcare Attrition Risk Factors Dashboard
![Healthcare Attrition Risk Factors Dashboard](healthcare_attrition_risk_factors.png.PNG)

## DAX Measures
1. Total Employees = COUNTROWS('healthcare_attrition employee_attrition')

2. Total Attrition = SUM('healthcare_attrition employee_attrition'[Attrition_Flag])

3. Total Attrition % = DIVIDE([Total Attrition], [Total Employees])

4. Overtime Attrition % = CALCULATE('healthcare_attrition employee_attrition'[Total Attrition %],'healthcare_attrition employee_attrition'[Over_Time]="Yes")

5. Bad WLB Attrition % = CALCULATE('healthcare_attrition employee_attrition'[Total Attrition %],'healthcare_attrition employee_attrition'[Work_Life_Balance_Label]="Bad")

## Recommendations
1. Address Overtime Urgently — With a 29.2% attrition rate among overtime workers (nearly 6x the non-overtime rate), management must review staffing levels, redistribute workload, and enforce reasonable working hours especially in Cardiology and Maternity departments.

2. Improve Work-Life Balance Programmes — Employees reporting bad work-life balance leave at 26.7%. Flexible scheduling, mental health support, and workload management initiatives should be prioritized.

3. Strengthen Early Career Retention — Staff in their first 2 years account for the majority of attrition (17.9% tenure rate, 19.3% role rate). Structured onboarding, mentorship programmes, and 90-day check-ins can significantly reduce early exits.
4. Review Compensation for Low-Income Employees — Low-income staff leave at 14.7% vs 2.4% for high-income employees — a 6x gap. A compensation review targeting entry-level and low-band roles is critical for retention.=

5. Investigate the "Other" Job Role Category — At 16.3% attrition, this category requires role-specific breakdown to identify which positions are driving turnover and what targeted interventions are needed.

6. Focus Retention Efforts on Cardiology — With the highest departmental attrition at 13.9%, Cardiology needs department-specific retention strategies including workload review, staff engagement surveys, and career development pathways.

7. Support Newly Promoted Employees — Recently promoted staff show a surprisingly high attrition rate of 13.6%, suggesting they may face increased pressure without adequate support. Transition support and leadership coaching for new promotees is recommended.

## Author
Adesoji Justina Ayomide | Data Analyst | Healthcare Analytics | SQL |Power BI| Excel|  Nigeria 
