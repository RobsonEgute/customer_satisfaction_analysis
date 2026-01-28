# 📊 Customer Support Complaint Analysis  
*A Data Science Project*

---

## 🧩 Project Overview

This project explores and analyzes **e-commerce customer support complaints** to uncover patterns in:
- Complaint channels
- Complaint categories and sub-categories
- Response times
- Geographic distribution of complaints

The goal is to generate **actionable insights** that can help businesses improve customer support efficiency, prioritize issues, and allocate resources more effectively.

---

## 🛠️ Tools & Technologies

- **Python**
- **Pandas** – data cleaning and transformation
- **NumPy** – numerical operations
- **Matplotlib** – core plotting
- **Seaborn** – statistical visualization and styling
- **KaggleHub** – dataset access

---

## 📂 Dataset

- **Source:** Kaggle  
- **Dataset Name:** *E-commerce Customer Service Satisfaction*  
- **File Used:** `Customer_support_data.csv`

The dataset contains customer support interactions, including:
- Complaint channels
- Categories and sub-categories
- Timestamps for issue reporting and response
- Customer location information

---

## 🔄 Data Loading & Preparation

### 1. Data Ingestion
The dataset is loaded directly from Kaggle using `kagglehub` and imported into a Pandas DataFrame.

### 2. Column Cleaning
To improve usability and consistency:
- Column names are converted to lowercase
- Spaces are replaced with underscores

This ensures easier referencing and avoids syntax issues during analysis.

---

## 🔍 Exploratory Data Analysis (EDA)

Seaborn’s default theme is applied for clean and consistent visual styling.

---

## 📞 Complaint Distribution by Channel
!["complaint distribution by channel"](images/customer_complaints_by_channel.png)

A **pie chart** is used to visualize how customers submit complaints (e.g., email, chat, phone).

**Insights:**
- Identifies the most frequently used customer support channels
- Helps prioritize staffing and automation for high-volume channels

---

## 🧾 Complaint Distribution by Reason (Category)
!["complaint distribution by Reason"](images/customer_complaints_by_reason.png)

Customer complaints are grouped by category and visualized using a **pie chart with percentage-based legends**.

**Why this matters:**
- Highlights the most common customer pain points
- Enables targeted improvements for dominant complaint types

---

## 🗂️ Complaints by Sub-Category
!["complaint distribution by channel"](images/customer_complaints_by_sub_category.png)

A **horizontal bar chart** displays complaint counts by sub-category.

**Key advantages of this approach:**
- Easier comparison across many sub-categories
- Helps pinpoint highly specific recurring issues

---

## ⏱️ Complaint Resolution Time Analysis
!["complaint distribution by channel"](images/complaint_distribution_of_response_times.png)

### Data Processing
- Issue report and response timestamps are converted to datetime format
- Resolution time is calculated in **days**
- Negative response times (data inconsistencies) are corrected using absolute values

### Visualization
A **Kernel Density Estimate (KDE) plot** shows the distribution of response times:
- Median response time is marked with a vertical reference line
- Distribution shape highlights variability and potential bottlenecks

**Insights:**
- Reveals how quickly issues are typically resolved
- Identifies long-tail delays in customer support responses

---

## 🏙️ Geographic Analysis: Cities with Most Complaints

A **horizontal bar chart** highlights the top 20 cities with the highest number of customer complaints.

**Business value:**
- Detects regional trends or operational weaknesses
- Supports location-based resource planning and service optimization

---

## 📌 Key Takeaways

- Certain channels dominate customer complaints, signaling where support efforts should be focused
- A small number of categories and sub-categories account for a large share of issues
- Response times vary widely, with clear opportunities to reduce delays
- Complaints are geographically concentrated, suggesting region-specific challenges

---

## 🚀 Conclusion

This project demonstrates an end-to-end **data analysis workflow**, including:
- Data ingestion from external sources
- Cleaning and preprocessing
- Exploratory data analysis
- Insight-driven visualization

The analysis provides practical recommendations for improving customer support operations and showcases strong skills in Python-based data analysis and visualization—making it well-suited for a **data science portfolio**.

---

## 📁 Possible Extensions

- Sentiment analysis on complaint descriptions
- Predicting response times using machine learning
- Correlating complaint volume with customer satisfaction scores
- Time-series analysis of complaints over months or seasons

---

Project owner: Robson Egute
Linkenin Profile: https://www.linkedin.com/in/robson-egute-7464a7383/
email: eguteapono@yahoo.com