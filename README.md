<div align="center">

# 💳🚨 CREDIT CARD FRAUD DETECTION 🚨💳

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=28&pause=1000&color=FF4C4C&center=true&vCenter=true&width=700&lines=Catching+Fraudsters+with+Machine+Learning!;284%2C807+Transactions+Analyzed+%F0%9F%94%8D;Powered+by+Python+%2B+Scikit-learn+%F0%9F%90%8D;Real-World+Fintech+Problem+%F0%9F%92%B0" alt="Typing SVG" />

---

![Python](https://img.shields.io/badge/Python-3.10-blue?style=for-the-badge&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?style=for-the-badge&logo=jupyter&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Sklearn](https://img.shields.io/badge/Scikit--Learn-ML-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-Visualization-4C72B0?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed%20✅-brightgreen?style=for-the-badge)

</div>
<img width="1351" height="755" alt="Screenshot 2026-05-20 034113" src="https://github.com/user-attachments/assets/26e0df3b-11dc-4007-af55-609c93787142" />

---

## 🌟 What Is This Project About?

> **"Every second, thousands of credit card transactions happen worldwide. But hidden among them… are fraudsters."**

This project builds a **Machine Learning model** that can automatically detect **fraudulent credit card transactions** — protecting customers before the damage is done. Using a real-world anonymized dataset of **284,807 transactions**, we train a model to tell apart **legit purchases** from **fraud**, even when fraudulent cases are extremely rare (less than 0.2% of all transactions!).

---

## 🎯 Problem Statement

| 💬 Challenge | 📊 Detail |
|---|---|
| Dataset | Kaggle Credit Card Fraud Dataset |
| Total Transactions | 284,807 |
| Fraudulent Cases | 492 (0.172%) |
| Key Challenge | **Severe Class Imbalance** |
| Goal | Maximize Fraud Detection with Minimal False Alarms |

---

## 🧰 Tech Stack

```python
import numpy as np          # ➜ Numerical computing
import pandas as pd         # ➜ Data manipulation
import matplotlib.pyplot    # ➜ Plotting & visualization
import seaborn as sns       # ➜ Statistical visualizations
from sklearn import *       # ➜ ML models & evaluation
```

---

## 📁 Project Structure

```
📦 credit-card-fraud-detection/
 ┣ 📓 creditcard_fraud.ipynb     ← Main Jupyter Notebook
 ┣ 📊 creditcard.csv             ← Dataset (from Kaggle)
 ┣ 📄 README.md                  ← You're reading it!
 ┗ 📸 images/                    ← Output plots & charts
```

---

## 🔄 Project Workflow

```
📥 Load Data  ──►  🔍 EDA  ──►  ⚖️ Handle Imbalance  ──►  🏗️ Feature Engineering
                                                                      │
                                                                      ▼
📈 Evaluate  ◄──  🧪 Train & Test  ◄──  🤖 Build Model  ◄──  🧹 Preprocessing
```

---

## 📊 Exploratory Data Analysis

- ✅ Checked for **null values** — Dataset is clean!
- 📉 Visualized **class distribution** — Confirmed heavy imbalance
- 🔥 Plotted **correlation heatmap** to identify key features
- 📦 Analyzed **transaction amounts** and **time patterns**

---

## 🤖 Models Used

| 🧠 Model | 🎯 Why It Was Used |
|---|---|
| Logistic Regression | Fast baseline for binary classification |
| Random Forest | Handles imbalance, great feature importance |
| Decision Tree | Interpretable, easy to visualize |
| XGBoost *(if applied)* | Powerful gradient boosting for fraud |

---

## 📈 Results & Metrics

> ⚠️ Accuracy alone is **misleading** here — a model that always says "Not Fraud" would be 99.8% accurate but utterly useless!

We focused on:

| 📐 Metric | 📌 Why It Matters |
|---|---|
| **Precision** | Of all flagged fraud, how many were actually fraud? |
| **Recall** | Of all real frauds, how many did we catch? |
| **F1-Score** | Balance between Precision & Recall |
| **ROC-AUC** | Overall model discrimination power |
| **Confusion Matrix** | Visual breakdown of predictions |

---

## 💡 Key Takeaways & Learnings

- 🏆 Learned how to handle **severely imbalanced datasets**
- 🔍 Understood the difference between **Precision vs Recall tradeoffs**
- 📊 Gained hands-on experience with **real-world financial data**
- 🧪 Practiced end-to-end ML pipeline from **EDA → Model → Evaluation**
- 💼 Built a project that mirrors actual **fintech/banking ML workflows**

---

## 🚀 How to Run This Project

```bash
# 1️⃣ Clone the repository
git clone https://github.com/YOUR_USERNAME/credit-card-fraud-detection.git

# 2️⃣ Navigate into the folder
cd credit-card-fraud-detection

# 3️⃣ Install required libraries
pip install numpy pandas matplotlib seaborn scikit-learn

# 4️⃣ Download the dataset from Kaggle
# https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud
# Place creditcard.csv in the project folder

# 5️⃣ Launch Jupyter Notebook
jupyter notebook creditcard_fraud.ipynb
```

---

## 📚 Dataset Source

> 📎 [Kaggle — Credit Card Fraud Detection Dataset](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)

The dataset contains transactions made by European cardholders in September 2013. Features V1–V28 are PCA-transformed for confidentiality. Only `Time`, `Amount`, and `Class` are in original form.

---

## 🙋‍♂️ Author

<div align="center">

**Made with 💻 + ☕ + 🔥 by Edmund Eric Gah 

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/https://www.linkedin.com/in/edmund-eric-gah-7432a7213/)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Eddiegah)

⭐ *If you found this project helpful, drop a star!* ⭐

</div>

---

<div align="center">
<sub>Built as part of a Machine Learning portfolio | 2025</sub>
</div>
