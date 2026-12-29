# Employee Wellness Analysis

## 1. Project Overview

This project explores workplace mental health and employee wellness through a survey-based dataset. The analysis focuses on understanding employee experiences, workplace conditions, mental health support, and the relationship between these factors.

The project uses Python for data preprocessing and exploratory analysis, followed by Power BI to develop interactive dashboards that communicate the key findings.

## 2. Business Problem & Objectives

Mental health is an important aspect of employee well-being, and workplace environments can influence how employees experience and discuss mental health concerns.

The objective of this project is to explore the survey responses and identify patterns related to:

- Employee demographics and employment characteristics.
- Mental health conditions and treatment-seeking behaviour.
- Workplace wellness initiatives and available support.
- Employees' comfort discussing mental health at work.
- Perceived and observed workplace consequences.

The analysis aims to provide a data-driven overview of employee wellness and workplace mental health practices.

## 3. Dataset Overview

- **Dataset:** Mental Health in Tech Survey
- **Survey period:** August 2014
- **Original records:** 1,048
- **Records in final analysis:** 1,047
- **Countries represented:** 42
- **Data type:** Survey-based, self-reported responses

The dataset contains information about respondents' demographics, employment conditions, mental health experiences, and workplace support.

*Note: The dataset represents responses collected in 2014 and should not be treated as a direct representation of the current workforce.*

## 4. Tools & Technologies

| Tool / Technology | Purpose |
|---|---|
| Python | Data preprocessing and analysis |
| Pandas & NumPy | Data manipulation and cleaning |
| Matplotlib & Seaborn | Exploratory data visualization |
| Jupyter Notebook | Analysis and documentation |
| Power BI | Interactive dashboard development |
| DAX | Measures and analytical calculations |
| Microsoft Excel | Data inspection and supporting analysis |

## 5. Project Workflow

The project follows a structured data analytics workflow:

1. **Data Understanding:** Examined the dataset, its structure, variables, and data quality.
2. **Data Preprocessing:** Handled missing values, standardized inconsistent entries, and prepared the dataset for analysis.
3. **Exploratory Data Analysis:** Explored respondent demographics, employment characteristics, and workplace mental health responses.
4. **Comparative Analysis:** Examined relationships between selected employment and mental health variables.
5. **Dashboard Development:** Created interactive Power BI dashboards to present the major findings.
6. **Reporting & Presentation:** Documented the analysis, findings, and limitations in a written report and presentation.

## 6. Key Findings

Some of the important observations from the analysis include:

- **Respondent demographics:** The 25–34 age group represented the largest share of respondents (56.87%). The sample was also predominantly male (78.80%).
- **Geographical distribution:** Respondents from the United States accounted for approximately 61.51% of the sample.
- **Treatment-seeking behaviour:** Approximately 48.81% of respondents reported seeking treatment for a mental health condition.
- **Family history:** Respondents reporting a family history of mental health conditions had a higher treatment-seeking proportion (73.02%) than those reporting no family history (33.59%).
- **Work interference:** Among respondents who answered the work-interference question, 60.42% reported that mental health sometimes or often interfered with their work.
- **Workplace wellness:** Only 18.50% of respondents reported that their employer had a wellness program.
- **Workplace discussion:** Respondents who expected negative consequences from discussing mental health were less likely to report willingness to discuss it with their supervisor.

These findings describe patterns within the survey sample and do not establish causal relationships.

## 7. Power BI Dashboards

The Power BI report is organized into three analytical pages:

### Page 1 – Survey Overview
Explores respondent demographics and employment characteristics, including age, gender, country, company size, remote work, and self-employment.
![alt text](image.png)

### Page 2 – Mental Health Insights
Examines treatment-seeking behaviour, family history, and the relationship between work interference and treatment.
![alt text](image-1.png)

### Page 3 – Workplace Environment
Focuses on workplace wellness programs, employer-provided mental health resources, workplace discussions, and perceived or observed negative consequences.
![alt text](image-2.png)

The dashboards include KPI cards and interactive visualizations to support exploration of the survey results.

## 8. Repository Structure

```text
Employee-Wellness-Analysis/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   ├── Preprocessing.ipynb
|   ├── Exploratory_Data_Analysis.ipynb
|   ├── Visualization_Insights.ipynb
│   └── Additional_Visualization_Insights.ipynb
│
├── dashboard/
|   ├── Employee_Wellness_Dashboard_Professional.pbix
|   ├── Employee_Wellness_Dashboard_Styled.pbix
│   └── Employee_Wellness_Dashboard.pbix
│
├── reports/
│   ├── Employee_Wellness_Analysis_Report.docx
|   ├── Employee_Wellness_Analysis.pptx
│   └── Employee_Wellness_Analysis_Report.pdf
│
└── README.md
```

## 9. How to Explore the Project

1. Review the preprocessing notebook to understand how the dataset was prepared.
2. Explore the visualization notebook to understand the exploratory and comparative analysis.
3. Open the Power BI file to interact with the dashboards.
4. Refer to the written report for a more detailed explanation of the methodology, findings, and limitations.
5. Review the PowerPoint presentation for a summarized overview of the project.

## 10. Limitations & Disclaimer

- The survey data was collected in 2014 and may not reflect current workplace conditions.
- The sample is geographically concentrated, with a substantial proportion of respondents from the United States.
- The dataset is self-reported and may contain response bias.
- The findings describe associations and distributions within the available sample; they do not establish causation.
- Results should not be generalized to the entire working population without further representative research.

---

**Project Focus:** Data Cleaning | Exploratory Data Analysis | Comparative Analysis | Data Visualization | Power BI Dashboard Development
