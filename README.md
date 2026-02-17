# Bellabeat-Case-Study
Data analysis of fitness tracker usage to uncover trends in activity, sleep, and calories, providing actionable insights for Bellabeat’s marketing strategy.

This repository contains a **data analysis case study** for **Bellabeat**, a high-tech wellness company focused on women's health. The goal of this project was to analyse fitness tracker data to uncover patterns in activity, sleep, and calories burned, and provide **actionable insights** for Bellabeat's marketing and engagement strategies.

---

## **Project Overview**

Bellabeat manufactures smart wellness products such as:

- **Leaf**: a wellness tracker for activity, sleep, and stress.

- **Time**: a smart watch tracking daily wellness.

- **Spring**: a smart water bottle tracking hydration.

- **Bellabeat App**: connects all devices and provides health insights.

The case study uses **public Fitbit fitness tracker data** from Kaggle to simulate how users engage with smart devices, which helps inform Bellabeat's product and marketing strategy.

---

## Tools & Technologies Used

- Python (Pandas, NumPy, Matplotlib, Seaborn)
- Excel
- Jupyter Notebook
- Git & GitHub
- Statistical Analysis (Correlation)
- Data Cleaning & Transformation

---

## **Analysis Steps**

1. **Ask**
- Understand Bellabeat's business goals and define key questions:
  - What are the trends in smart device usage?
  - How can these trends inform Bellabeat customers?
  - How can this guide marketing strategy?

2. **Prepare**
   - Cleaned and merged datasets, including activity, sleep, steps, calories, and user information.
   - Handled missing values, standardised date/time formats, and verified data integrity.

3. **Process**
   - Aggregated hourly and daily data.
   - Created categories for **light, moderate and heavy activity users**.

4. **Analyse**
    - Explored trends in activity (peak hours, weekday vs weekend).
    - Investigated sleep trends.
    - Calculated correlation between steps and calories.
    - Segmented users for tailored marketing.

---

## **Key Findings**

### 1. Activity Trends
- Peak hours: **12 PM - 2 PM** and **5 PM - 7 PM**.
- Weekday steps slightly higher than weekends (≈7,587 vs 7,536).

**Insights:** Schedule app notifications and campaigns during peak activity hours. Focus weekday campaigns on step engagement.

### 2. Sleep Trends
- Users sleep slightly more on weekends (≈7.26 hrs) than on weekdays (≈6.88 hrs).

**Insights:** Promote weekday sleep improvement tips and weekday recovery routines in marketing campaigns.

### 3. Steps vs Calories Correlation
- Moderate positive linear correlation (**r ≈ 0.58**) between steps and calories burned.

**Insights:** Use "Step More, Burn More" messaging to motivate users.

### 4. User Segmentation:
- Light Activity: 8 users
- Moderate Activity: 18 users
- Heavy Activity: 7 users

**Insights:** Tailor marketing campaigns for each segment to increase engagement.

--- 

## **Visualisations**

### **1. Peak Activity Hours**
<img width="2085" height="1374" alt="peak_activity_hours" src="https://github.com/user-attachments/assets/006f74ff-3f38-47bc-9d80-77ef80ce76eb" />

Average hourly step counts, showing clear activity peaks around midday and early evening, indicate optimal times for engagement notifications.

### **2. Weekday vs Weekend Steps**
<img width="600" height="400" alt="steps_weekdayvsweekend" src="https://github.com/user-attachments/assets/c9ef6819-bc8d-4f31-b01a-38b0b0ccbbd9" />

Comparison of average daily steps shows slightly higher activity levels during weekdays compared to weekends.

### **3. Weekday vs Weekend Sleep**
<img width="600" height="400" alt="SleepTrends" src="https://github.com/user-attachments/assets/671595a8-a89b-4c19-aa4f-87d949dd72dc" />

Bar chart illustrating longer average sleep duration on weekends compared to weekdays.

### **4. Steps vs Calories Correlation**
<img width="800" height="600" alt="Correlation Step and Calories" src="https://github.com/user-attachments/assets/7191b0e2-04e3-4ee5-8e46-70c4e2fe6c0e" />

Scatter plot with regression line demonstrating a **moderate positive linear correlation (r ≈ 0.58)** between total steps and calories burned.

### **5. User Segmentation**
<img width="600" height="600" alt="useractivitysegemtation" src="https://github.com/user-attachments/assets/7411cce1-4142-4e3f-bc68-36937d613813" />

Pie chart showing distribution of users across light, moderate, and heavy activity levels to support personalised marketing strategies.

## **Recommendations**

- Send app notifications during **peak activity hours**.
- Encourage **weekday sleep improvement** and highlight weekend recovery routines.
- **Segment users** and provide personalised challenges.
- Integrate additional data (nutrition, hydration, sleep debt, mindfulness) for deeper personalisation.

---

## **Next Steps**

- Apply insights to **Bellabeat app, email, and social media campaigns**.
- Use additional wellness data to **enhance personalisation and engagement**.
- Track impact of marketing campaigns based on user segmentation and activity trends.

---

## **Portfolio Note**

This project demonstrates the ability to:
- Clean and process real-world datasets.
- Explore trends and correlations in user behaviour.
- Visualise findings for clear communication.
- Derive actionable insights for business strategy.

---

**Created by Bindiya V** 







