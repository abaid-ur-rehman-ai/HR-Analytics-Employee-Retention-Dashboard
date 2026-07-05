HR Analytics & Employee Retention Dashboard

Project Overview
This project focuses on uncovering the hidden organizational drivers behind employee attrition (turnover) using a dataset of 1,470 employees. By combining **Python** for exploratory data analysis (EDA) and Power BI for executive dashboarding, this project identifies critical high-risk retention zones and provides actionable, data-driven recommendations for HR leadership.

Tech Stack & Tools
**Data Exploration & Preprocessing:** Python, Pandas, Jupyter Notebook
**Business Intelligence & Visualization:** Power BI Desktop

📊 Key Insights & Discoveries
1. **The Overtime Burnout Factor:** Employees working mandatory overtime experience a massive spike in attrition (around **30.5%**) compared to those who do not work overtime (around **10.4%**). 
2. **The Compensation Risk Threshold:** A clear salary gap was isolated—employees earning **under $5,000/month** represent the highest risk zone for voluntary resignation. The average monthly income of employees who left was significantly lower than those who stayed.
3. **The Satisfaction Gap:** Workplace sentiment plays a massive role; as employee Job Satisfaction scores drop from 4 (Very High) to 1 (Low), the attrition rate multiplies drastically.

## Power BI Dashboard Features
The final interactive dashboard includes:
**OverTime Risk Tracker:** A visual breakdown showcasing the correlation between extra hours and employee exits.
 **Income Analytics Bar Chart:** Spotlighting the average salary difference between retained and departed staff.
**Department Slicer:** An interactive filter allowing HR managers to dynamically slice data across *Sales*, *Research & Development*, and *Human Resources*.

##  Repository Structure
`HR_Attrition_EDA.ipynb` -> The Jupyter Notebook containing the Python cleaning, structural mapping, and `.groupby()` analysis.
`HR_Dashboard.pbix` -> The completed Power BI dashboard file.
`README.md` -> Project documentation.
