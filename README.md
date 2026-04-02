# Loan Portfolio Risk & Collection Strategy Analysis

## 📌 Overview
This project analyzes a simulated loan portfolio to identify risk trends, understand delinquency behavior, and recommend data-driven collection strategies. The objective is to replicate real-world risk analytics performed in lending businesses.

---

## 🎯 Problem Statement
In a lending portfolio, it is critical to monitor delinquency trends and identify high-risk segments to minimize losses. This project aims to:

- Analyze portfolio exposure across multiple dimensions
- Identify high-risk customer segments
- Track delinquency trends over time
- Provide actionable collection strategies

---

## 🛠️ Tools & Technologies
- Python
- Pandas
- NumPy
- Jupyter Notebook

---

## 📊 Dataset
Since real banking data is confidential, a synthetic dataset was created to simulate real-world loan portfolio behavior.

The dataset includes:
- Customer ID
- Loan Amount
- Days Past Due (DPD)
- City
- Date
- Occupation
- Loan Product

---

## 🔍 Key Analysis Performed

### 1. Data Preparation
- Converted date column to datetime format
- Created risk buckets based on DPD
- Generated time-based features for trend analysis

### 2. Exploratory Data Analysis (EDA)
- Loan exposure by city
- Risk bucket distribution
- City vs risk segmentation
- High-risk account analysis

### 3. Time Trend Analysis
- Monthly loan trends
- Monthly delinquency (DPD) trends

### 4. Roll Rate Analysis
- Tracked movement of accounts across risk buckets
- Identified probability of accounts deteriorating or improving

---

## 💡 Key Insights
- Medium-risk segment contributes the highest share of portfolio exposure (~71%), indicating potential future risk
- Cities like Delhi and Chennai show higher delinquency trends
- Risk is concentrated in specific segments rather than uniformly distributed
- Roll rate analysis highlights movement of accounts into higher risk buckets

---

## 🚀 Recommendations
- Focus on high-risk geographies (Delhi, Chennai)
- Proactively manage medium-risk accounts to prevent escalation
- Prioritize high-value accounts in collection strategy
- Implement segmented collection approach based on risk levels
- Continuously monitor portfolio trends for early risk detection

---

## 📌 Conclusion
The analysis highlights that while the portfolio appears stable overall, there are clear pockets of emerging risk. A targeted and data-driven collection strategy can significantly improve portfolio performance and reduce future risk.

---

## 👤 Author
**Vishwas Jain**  
Risk Analytics | Data Analytics Enthusiast
