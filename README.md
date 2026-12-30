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

## 9. Power BI Dashboard

Microsoft Power BI was used to transform the analytical results into interactive dashboards, providing a visual overview of employee attrition patterns across the healthcare organisation.

The dashboard presents key workforce metrics and allows users to examine attrition across different employee categories, including departments, job roles, demographics, compensation, overtime, work-life balance, and career progression.

### 9.1 Dashboard 1: Employee Attrition Analysis

This dashboard provides an overview of the organisation's workforce and overall employee attrition.

**Key Performance Indicators (KPIs):**

- Total Employees: 1,676
- Total Attrition: 199
- Employees Retained: 1,477
- Overall Attrition Rate: 11.9%

**Areas Covered:**

- Employee distribution across departments.
- Attrition by department.
- Attrition by gender.
- Attrition by age group.
- Attrition by job role.
- Attrition by job level.

**Dashboard Preview**

![Employee Attrition Analysis Dashboard](healthcare_attrition_dashboard.png.PNG)

### 9.2 Dashboard 2: Healthcare Attrition Risk Factors

The second dashboard focuses on workplace and career-related characteristics associated with employee attrition.

**Areas Covered:**

- Attrition among employees working overtime.
- Attrition across work-life balance categories.
- Attrition by job satisfaction.
- Attrition across monthly income bands.
- Attrition by tenure.
- Attrition by promotion status.
- Attrition across different job roles.

**Dashboard Preview**

![Healthcare Attrition Risk Factors Dashboard](healthcare_attrition_risk_factors.png.PNG)

### 9.3 DAX Measures

DAX was used to create measures for calculating workforce KPIs and supporting the dashboard visuals.

**Total Employees**

```dax
Total Employees =
COUNTROWS('healthcare_attrition employee_attrition')
```

**Total Attrition**

```dax
Total Attrition =
SUM('healthcare_attrition employee_attrition'[Attrition_Flag])
```

**Total Attrition Percentage**

```dax
Total Attrition % =
DIVIDE([Total Attrition], [Total Employees])
```

**Overtime Attrition Percentage**

```dax
Overtime Attrition % =
CALCULATE(
    [Total Attrition %],
    'healthcare_attrition employee_attrition'[Over_Time] = "Yes"
)
```

**Bad Work-Life Balance Attrition Percentage**

```dax
Bad WLB Attrition % =
CALCULATE(
    [Total Attrition %],
    'healthcare_attrition employee_attrition'[Work_Life_Balance_Label] = "Bad"
)
```

These measures supported the calculation and presentation of the key workforce metrics across the dashboards.
  
## 10. Key Findings

The analysis of 1,676 employee records identified several patterns across the organisation's workforce. A total of **199 employees left the organisation, representing an overall attrition rate of 11.9%**.

The key findings are presented below.

### 10.1 Overall Workforce Attrition

| Metric | Result |
|---|---:|
| Total Employees | 1,676 |
| Employees Who Left | 199 |
| Employees Retained | 1,477 |
| Overall Attrition Rate | 11.9% |

The organisation recorded an overall attrition rate of 11.9%, with 199 employees leaving out of the total workforce.

### 10.2 Attrition by Department

| Department | Attrition Rate |
|---|---:|
| Cardiology | 13.9% |
| Neurology | 7.7% |

Cardiology recorded the highest departmental attrition rate at 13.9%, while Neurology recorded the lowest at 7.7%.

### 10.3 Attrition by Age Group

| Age Group | Attrition Rate |
|---|---:|
| 18–25 | 36.0% |

Employees aged 18–25 recorded the highest attrition rate among the age groups analysed, at 36.0%. This highlights early-career employees as a group requiring further investigation.

### 10.4 Attrition by Gender

| Gender | Attrition Rate |
|---|---:|
| Female | 12.7% |
| Male | 11.3% |

Female employees recorded a slightly higher attrition rate than male employees.

### 10.5 Attrition by Job Role

| Job Role | Attrition Rate |
|---|---:|
| Other | 16.3% |
| Administrative | 0.8% |
| Nurse | 13.0% |

The Other job-role category recorded the highest attrition rate at 16.3%, followed by Nurse at 13.0%. Administrative employees recorded the lowest rate at 0.8%.

### 10.6 Attrition by Job Level

| Job Level | Attrition Rate |
|---|---:|
| Low | 14.3% |
| High | 2.5% |

Employees in the low job-level category recorded a higher attrition rate than those in the high job-level category.

### 10.7 Attrition by Workplace Conditions

| Workplace Factor | Category | Attrition Rate |
|---|---|---:|
| Overtime | Yes | 29.2% |
| Work-Life Balance | Bad | 26.7% |
| Job Satisfaction | Low | 15.8% |

Employees working overtime recorded an attrition rate of 29.2%, while employees with bad work-life balance recorded 26.7%.

Employees with low job satisfaction recorded an attrition rate of 15.8%.

### 10.8 Attrition by Career Progression and Tenure

| Factor | Category | Attrition Rate |
|---|---|---:|
| Years in Current Role | 0–2 years | 19.3% |
| Tenure | 0–2 years | 17.9% |
| Promotion Status | Recently Promoted | 13.6% |

Employees in the early stage of their current roles recorded an attrition rate of 19.3%, while employees with 0–2 years of organisational tenure recorded 17.9%.

Recently promoted employees recorded an attrition rate of 13.6%.

### 10.9 Attrition by Monthly Income

| Income Category | Attrition Rate |
|---|---:|
| Low | 14.7% |
| High | 2.4% |

Employees in the low monthly income category recorded a higher attrition rate than employees in the high-income category.

### 10.10 Summary of Key Observations

The findings highlight several employee groups and workplace conditions with comparatively higher attrition rates:

- Younger employees aged 18–25.
- Employees in the Other job-role category.
- Employees in Cardiology.
- Employees working overtime.
- Employees reporting bad work-life balance.
- Employees with low job satisfaction.
- Employees in their early career or current-role stages.
- Employees in the low monthly income category.

These observations provide areas for further investigation

## 11. Recommendations

Based on the employee attrition patterns identified in the analysis, the following recommendations are proposed to support workforce stability and improve employee retention.

### 11.1 Review Overtime and Workload Distribution

Employees working overtime recorded an attrition rate of **29.2%**, indicating a need to investigate workload distribution and working-hour patterns.

**Recommendations:**
- Review staffing levels and workload distribution across departments.
- Monitor overtime frequency and identify employees consistently working beyond scheduled hours.
- Introduce more balanced shift scheduling.
- Investigate overtime patterns, particularly in departments with higher attrition.

### 11.2 Improve Work-Life Balance

Employees reporting bad work-life balance recorded an attrition rate of **26.7%**.

**Recommendations:**
- Introduce flexible scheduling where operationally possible.
- Review workload expectations and shift arrangements.
- Strengthen employee support initiatives.
- Regularly collect feedback on work-life balance and workplace challenges.

### 11.3 Strengthen Early-Career Employee Retention

Employees with 0–2 years of organisational tenure recorded an attrition rate of **17.9%**, while employees with 0–2 years in their current roles recorded **19.3%**.

**Recommendations:**
- Improve employee onboarding and orientation programmes.
- Introduce mentorship and support programmes for new employees.
- Conduct regular check-ins during the first year of employment.
- Provide clearer career development and progression opportunities.

### 11.4 Review Compensation and Benefits

Employees in the low monthly income category recorded an attrition rate of **14.7%**, compared with **2.4%** among employees in the high-income category.

**Recommendations:**
- Review compensation structures across job roles and levels.
- Assess whether employee compensation aligns with responsibilities and workload.
- Evaluate the competitiveness of existing benefits.
- Investigate whether compensation concerns are contributing to employee dissatisfaction.

### 11.5 Investigate Attrition in the Other Job-Role Category

The Other job-role category recorded the highest job-role attrition rate at **16.3%**.

**Recommendations:**
- Examine the specific positions included in the Other category.
- Investigate workload, compensation, job satisfaction, and career development opportunities.
- Conduct employee feedback sessions to understand possible retention challenges.

### 11.6 Prioritise Departmental Retention Monitoring

Cardiology recorded the highest departmental attrition rate at **13.9%**.

**Recommendations:**
- Investigate staffing and workload conditions within Cardiology.
- Review overtime patterns and employee satisfaction.
- Monitor departmental attrition regularly.
- Compare retention patterns across departments to identify differences requiring attention.

### 11.7 Support Employees After Promotion

Recently promoted employees recorded an attrition rate of **13.6%**.

**Recommendations:**
- Provide support and guidance when employees transition into new roles.
- Ensure newly promoted employees receive adequate training.
- Review role expectations and workload changes following promotion.
- Establish feedback channels to identify challenges during role transitions.

### 11.8 Establish Continuous Workforce Monitoring

The analysis highlights the importance of monitoring employee attrition beyond a single reporting period.

**Recommendations:**
- Track overall attrition rates regularly.
- Monitor attrition by department, job role, age group, and tenure.
- Review overtime, work-life balance, and job satisfaction trends.
- Use workforce dashboards to support regular management reviews and retention planning.

**Overall Recommendation:** Healthcare management should prioritise investigating the employee groups and workplace conditions associated with higher attrition rates. Retention strategies should be guided by further investigation and continuous workforce monitoring rather than assuming that any single factor directly causes employees to leave.

## 12. Project Limitations

Although the project provides useful insights into employee attrition patterns within the healthcare organisation, certain limitations should be considered when interpreting the results.

### 12.1 Dataset Scope

The analysis is based on a dataset containing 1,676 employee records. The findings represent the workforce information available in this dataset and may not reflect employee attrition patterns across all healthcare organisations.

### 12.2 Limited Contextual Information

The dataset contains employee demographics, job information, compensation, satisfaction, and workplace-related variables. However, it does not provide detailed qualitative information explaining why individual employees decided to leave.

### 12.3 Historical Data

The analysis reflects the information contained in the available dataset. It does not establish current workforce conditions or predict future employee attrition.

## 13. Conclusion

The Healthcare Employee Attrition Analysis project examined workforce turnover patterns within a healthcare organisation using a dataset of **1,676 employees across three departments: Cardiology, Maternity, and Neurology**.

The project followed an end-to-end data analytics workflow, involving data preparation in Microsoft Excel, database management and querying in MySQL, and interactive dashboard development in Power BI.

The analysis identified **199 employee departures, representing an overall attrition rate of 11.9%**. Further investigation revealed differences in attrition across employee demographics, departments, job roles, compensation categories, workplace conditions, and career progression groups.

Some notable findings included higher attrition rates among employees aged 18–25 (36.0%), employees working overtime (29.2%), employees reporting bad work-life balance (26.7%), and employees in the Other job-role category (16.3%).

These findings demonstrate how data analytics can help organisations move beyond overall workforce statistics to identify specific employee groups and workplace conditions that deserve further investigation.

The project also strengthened practical experience in data cleaning, database management, SQL querying, KPI calculations, DAX measures, and Power BI dashboard development.

Ultimately, the analysis provides a structured view of employee attrition patterns and demonstrates the value of data-driven insights in supporting workforce monitoring, employee retention planning, and informed management decisions within healthcare organisations.

## 14. Project Structure and Repository Navigation

The GitHub repository contains the project documentation, SQL analysis script, analytical report, and Power BI dashboard previews.

### Repository Structure

```text
Healthcare_Employee_Attrition/
│
├── README.md
│
├── Healthcare _Employee_Attrition.sql
│
├── Healthcare Employee Attrition.pdf
│
├── healthcare_attrition_dashboard.png.PNG
│
└── healthcare_attrition_risk_factors.png.PNG
```

### File Descriptions

| File | Description |
|---|---|
| `README.md` | Provides the project overview, business problem, objectives, methodology, findings, and recommendations. |
| `Healthcare _Employee_Attrition.sql` | Contains the SQL queries used to analyse employee attrition patterns. |
| `Healthcare Employee Attrition.pdf` | Contains the project's analytical report. |
| `healthcare_attrition_dashboard.png.PNG` | Preview image of the Employee Attrition Analysis Dashboard. |
| `healthcare_attrition_risk_factors.png.PNG` | Preview image of the Healthcare Attrition Risk Factors Dashboard. |

### Accessing the Project

To explore the project:

1. Open the SQL file to review the queries and analytical approach.
2. Open the PDF report to examine the documented analysis.
3. View the dashboard images to explore the visual presentation of the findings.
4. Read the README for an overview of the complete project workflow.


