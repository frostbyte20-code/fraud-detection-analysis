# 💳 Credit Card Fraud Detection Analysis

## 📌 Project Overview
This project analyzes a dataset of [X] European credit card transactions to uncover patterns in fraudulent activity. The goal is to understand *when* and *how* fraudsters operate so that banks can enhance their monitoring systems.

## 🧹 Data Cleaning
- **Dataset Size**: 284,807 transactions.
- **Missing Values**: 0. The data was clean and ready to analyze.
- **Key Columns**: `Amount` (transaction value), `Time` (seconds since first transaction), `Class` (0 = Legitimate, 1 = Fraud).

## 🔍 Key Insights
1. **Rarity**: Only **0.17%** of transactions are fraudulent. This is highly imbalanced, meaning detection requires careful modeling.
2. **The "Greedy" Pattern**: Fraudsters steal **higher amounts** on average compared to legitimate users. However, they keep individual amounts low (under ~$2,500) to avoid immediate bank alerts.
3. **The "Night Owl" Pattern**: Fraudulent transactions cluster heavily between **10 PM and 2 AM**, suggesting fraudsters exploit reduced oversight during nighttime hours.

## 📊 Visualizations
- **Boxplot**: Used to compare transaction amounts, proving fraudsters are greedier on average.
- **Time Series Chart**: Revealed the specific "hot hours" (10 PM – 2 AM) where fraud spikes.

## 🛠️ Tools Used
- **Python** (Pandas, Matplotlib)
- **Jupyter Notebook**
- **Kaggle** (Dataset source)

## 🚀 Business Recommendation
Based on this analysis, I recommend that banks implement stricter real-time monitoring and increased human verification during **late-night hours** to catch fraud before it happens.