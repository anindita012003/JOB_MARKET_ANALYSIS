# JOB_MARKET_ANALYSIS
# 📊 Job Market Analysis Dashboard

## 📌 Project Overview

The **Job Market Analysis Dashboard** is an industry-level Data Analytics project designed to analyze job market trends for data-related roles such as **Data Analyst, Business Analyst, BI Analyst, and Data Scientist**.

This project focuses on identifying:

- Most demanded skills
- Hiring trends
- Salary patterns
- Top hiring companies
- City-wise opportunities
- Remote vs Hybrid work trends
- Fresher job opportunities

The project uses **Python, SQL, EDA, Data Visualization, and Power BI** to generate business insights from job market datasets.

---

## 🎯 Problem Statement

The job market is continuously evolving, making it difficult for candidates to understand:

- Which skills are currently in demand
- Which cities offer better opportunities
- Salary trends based on experience
- Which companies hire the most
- Best skill combinations for analyst roles

This project solves these challenges through data-driven analysis.

---

## 🛠️ Tech Stack

### Programming Language
- Python

### Python Libraries
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SQLite3

### Database
- SQL

### Dashboard Tool
- Power BI

### IDE
- Jupyter Notebook

---

## 📂 Project Structure

```text
job-market-analysis-dashboard/
│
├── dataset/
│   ├── jobs.csv
│   ├── skills.csv
│   └── companies.csv
│
├── notebook/
│   └── job_market_analysis.ipynb
│
├── sql/
│   └── analysis_queries.sql
│
├── dashboard/
│   └── powerbi_dashboard.pbix
│
├── images/
│   └── dashboard_screenshots.png
│
└── README.md
```

---

## 📊 Dataset Information

This project uses a **multi-level relational dataset**.

### 1. Jobs Dataset (`jobs.csv`)
Contains job-related information.

| Column Name | Description |
|-------------|-------------|
| job_id | Unique job ID |
| company_name | Company name |
| job_title | Job role |
| location | Job city |
| salary_min | Minimum salary |
| salary_max | Maximum salary |
| experience_level | Required experience |
| job_type | Full-time/Internship |
| remote_type | Remote/Hybrid/Onsite |
| education | Required qualification |
| posting_date | Job posting date |

---

### 2. Skills Dataset (`skills.csv`)
Contains job-skill relationships.

| Column Name | Description |
|-------------|-------------|
| job_id | Job ID |
| skill_name | Required skill |
| skill_category | Skill category |

Example:

| job_id | skill_name |
|---------|------------|
| 1001 | SQL |
| 1001 | Python |
| 1001 | Excel |

---

### 3. Companies Dataset (`companies.csv`)
Contains company-related information.

| Column Name | Description |
|-------------|-------------|
| company_id | Company ID |
| company_name | Company name |
| industry | Industry type |
| company_size | Company size |

---

## 🔍 Data Cleaning Process

Data preprocessing steps performed:

✔ Missing value handling  
✔ Duplicate removal  
✔ Data type conversion  
✔ Salary feature engineering  
✔ Date formatting  
✔ Dataset merging

Example:

```python
jobs.drop_duplicates(inplace=True)

jobs['avg_salary'] = (
    jobs['salary_min']
    + jobs['salary_max']
) / 2
```

---

## 📈 Exploratory Data Analysis (EDA)

The following analysis was performed:

### ✔ Top Hiring Companies
Identified companies hiring the most analyst professionals.

### ✔ Most Demanded Skills
Analyzed frequently required skills like:
- SQL
- Python
- Excel
- Power BI
- Tableau

### ✔ Salary Analysis
Studied:
- Salary distribution
- Salary by experience
- Highest paying cities

### ✔ Remote vs Hybrid Analysis
Compared work models:
- Remote
- Hybrid
- Onsite

### ✔ Fresher Opportunities
Analyzed cities with highest fresher hiring.

### ✔ Skill Combination Analysis
Found the most valuable skill combinations for analyst jobs.

---

## 📌 Business Questions Solved

1. Which city has the highest hiring demand?
2. Which companies hire the most?
3. Which skills are most demanded?
4. What salary trends exist?
5. Which cities offer better fresher opportunities?
6. Which work model is more popular?
7. Which skill combinations increase employability?
8. How does experience impact salary?

---

## 📉 Key Business Insights

### 🔹 Insight 1
**SQL and Python are the most demanded skills** across analyst roles.

### 🔹 Insight 2
**Hybrid jobs dominate the market**, showing increasing workplace flexibility.

### 🔹 Insight 3
**Bengaluru, Hyderabad, and Pune** have the highest analyst hiring demand.

### 🔹 Insight 4
**Freshers with SQL + Python + Excel skills** have stronger job opportunities.

### 🔹 Insight 5
**Enterprise companies generally offer higher salaries** compared to smaller firms.

---

## 🗃️ SQL Analysis

Performed SQL queries to analyze:

- Top hiring cities
- Salary trends
- Company-wise hiring
- Fresher jobs
- Skill demand

Example SQL Query:

```sql
SELECT company_name,
COUNT(*) AS total_jobs
FROM jobs
GROUP BY company_name
ORDER BY total_jobs DESC;
```

---

## 📊 Dashboard Features

The Power BI dashboard includes:

✅ KPI Cards  
✅ Salary Analysis  
✅ Hiring Trends  
✅ Skill Demand Analysis  
✅ City-wise Hiring  
✅ Company-wise Hiring  
✅ Experience Level Analysis  
✅ Remote vs Onsite Distribution

---

## 🚀 Future Improvements

Future enhancements include:

- Real-time job scraping
- Predictive salary analysis
- Machine Learning integration
- NLP-based job description analysis

---

## 💡 Learning Outcomes

Through this project, I gained hands-on experience in:

- Data Cleaning
- Exploratory Data Analysis
- SQL Querying
- Business Insight Generation
- Data Visualization
- Dashboard Building
- Storytelling with Data

---

## 👩‍💻 Author

**Anindita Sarkar**  
Aspiring Data Analyst | Python | SQL | Power BI | Data Analytics

📧 Email: sarkaranindita190@gmail.com

---

## ⭐ If you found this project useful, feel free to star the repository.
