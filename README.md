# IBM HR Analytics: Employee Attrition Analysis

## Power BI Dashboard
![Dashboard](ibm_dashboard.png)

Exploratory data analysis of the IBM HR dataset to understand **why employees leave**
and which groups are most at risk. The cleaned output feeds a Power BI dashboard.

## Business question
Attrition is costly. Which employee groups leave the most, and what drives it?

## Dataset
- 1,470 employee records, 35 columns (3 constant columns removed, leaving 32)
- No missing values, no duplicates

## What the notebook does
1. **Data cleaning:** missing values, duplicates, constant columns, outlier check
2. **Statistical baseline:** skewness of key numeric features, correlation with attrition
3. **EDA by theme:**
   - Department and job role
   - Tenure
   - Compensation gap
   - Overtime and work-life balance
   - Demographics (age, gender, marital status, commute distance)
   - Satisfaction and a simple high-risk employee flag
4. **Export:** `IBM_HR_Cleaned.csv` for the Power BI dashboard

## Key findings
- Overall attrition rate: **16.1%** (237 of 1,470 employees)
- **Overtime** is the strongest signal: **30.5%** attrition vs **10.4%** without overtime
- **Young employees (18 to 25):** 34.8% attrition, the highest age group
- **Early tenure:** employees with 0 to 2 years at the company leave at 29.8%
- **Pay gap:** median monthly income of leavers is 3,202 vs 5,204 for stayers
- **Single employees:** 25.5% attrition vs 10.1% for divorced
- **Sales** has the highest department attrition (20.6%)
- A flag for overtime + low job satisfaction + 3 or more years since last promotion
  covered 39 employees, with a **33.3%** attrition rate (about twice the company average)

## Recommendations
- Review overtime policy and workload in high-overtime teams
- Strengthen onboarding and support in the first two years
- Review pay for low-income and long-unpromoted employees
- Track satisfaction scores as an early warning signal

## Limitations
- This is descriptive analysis; it shows association, not cause
- The dataset is a standard public benchmark dataset, not a real company's records

## Tech stack
Python, Pandas, NumPy, Matplotlib, Seaborn, Power BI

## Author
Shravani Holkar, M.Sc. Data Science
