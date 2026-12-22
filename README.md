# Hospital Patient Admission, Wait Time & Patients Satisfaction Analysis Dashboard
A dynamic and interactive Microsoft Excel dashboard built to analyze patient experience and satisfaction, identify operational bottleneck, and generate actionable insights for data-driven decision making.

## Business Problem
Hospital receive patients across different demographics and department management need to understand.
- How many patients are being admitted?
- Which department receive the most referal?
- How long are patients waiting?
- Does waiting time affect patient satisfaction?
- Which patient group have lower satisfaction?
- Are admission pattern changing over time?
- Where are operational bottleneck occuring?
The management wants to convert these records into actionable information.  

## Project Objective
The purpose of this project is to analyze hospital patient admission pattern, department referral, waiting time and patient satisfaction in order to identify operational bottleneck understand patient experience and provide data driven insight for improving hospital efficiency and service quality. 

## 🛠️ Teck Stack
- 📊 Microsoft Excel — Data Analysis & Dashboard Creation
- 🧹 Power Query  — Data cleaning and transformation
- 🔄 Power Pivot — Data Modeling and Relationship Management
- 📈 Pivot Tables — Data Summarization and Analysis
- 📉 Excel Charts & Visualizations  — Data Visualization and KPI Reporting
- 🎯 KPIs & Interactive Dashboard

## Data Source 
The Hospital emergency room data csv dataset used in the dashboard contains 9216 rows and 12 columns these columns are:

Patient Id, Patient Admission Date,	Patient First Inital,	Patient Last Name,	Patient Gender,	Patient Age,	Patient Race,	Department Referral,	Patient Admission Flag,	Patient Satisfaction Score,	Patient Waittime,	Patient Admission Flag

The dataset used in this project was sourced from a publicly available YouTube tutorial and is used for educational and portfolio purposes. It contains  Hospital emergency room information, which was analyzed using Microsoft Excel to identify patient experience and satisfaction, generate key business insights.


## Key Features & Insights
📌  KPIs
- The dashboard Hospital patient tracks important KPIs such as:
- Total Patient = 9216
- Admitted Patient = 4612
- Admission Rate = 50%
- Average Wait time = 35.3 min
- Average Satisfaction Score = 5 (out of 10)

🔍 Key Insights
# Dashboard 1
- The hospital handled 9216 patients of 4612 were admitted resulting in a display admission rate of 50%  this indicates the patient admission represents a substancial part of the hospital workload.
- The highest number of patient admissions occurs at 11 PM (436 patients), while the lowest number of admissions occurs at 10 AM (349 patients).
- The admission rise from 431 in february to 988 in april then the admission reach value of 1024 in august before declining to 464 in november.
- General practice account for 1840 patients while orthopedic accounts for 995 however the largest category is None, with 5400 patients and renal 86 only.
- Patients in the 0-15 min waiting time group have the highest satisfaction score of 5.3 , patients waiting time 16-30 min and 31-45 min have lower displayed score of 4.9 however 40-60 min group has a score of 5.0 slightly higher than the two middle group. therefor the relationship is not perfectly linear but shorter wait time associate with the higher patient satisfaction.
- The 60-79 age group has the lowest satisfaction score of 4.8, age group 0-59 have satisfaction score 5.0 to 5.1.
  
# Dashboard 2
- Renal has the lowest waiting time at 34.7 min , Neurology has the highest waiting time at 36.8 min ,followed by Physiotherapy at 36.6 min.
- Renal has the highest admission rate at 53.5% while general practice has the lowest at 48.2%
- Gastroenterology has the highest satisfaction score at 5.8 while renal has the lowest at 4.6 and neurology has 5.3 highlighting an opportunity to investigate differences in patients satisfaction.

# Hospital recommendation
- Hospital management should forecast admission demand and support bed allocation, ensure nursing and medical staff available during late night hours and peak admission months.
- Hospital Management should investigate why so many records fall under None Department it may represent missing information.
- Hospital management should investigate the reasons behind longer waiting times, improve appointment scheduling and patient flow, communicate expected waiting times to patients, and review accessibility and patient support services for the 60–79 age group.
- Hospital management should investigate the reasons behind Renal's low patient satisfaction score (4.6) despite having the shortest waiting time (34.7 minutes) and highest admission rate . They should identify areas for improvement in patient experience and implement service improvements to increase patient satisfaction across departments, particularly in Renal and Neurology.

## Screenshots
https://github.com/AnalysisByShakib/Hospital-Patients-Admission-Wait-Time-Patients-Satisfaction-Analysis/commit/911a1b03ece07123ca0a3a7170ddf63d06efdd98

## Business Impact
- The Hospital management can use these insights and recommendations to monitor patient volume, admission performance, waiting time, department referral pattern and patient satisfaction across age groups and departments.
