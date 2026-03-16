🔮 User Churn Prediction & Retention Dashboard
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Tableau](https://img.shields.io/badge/Tableau-E97627?style=flat-square&logo=tableau&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)
📌 Project Overview
A machine learning pipeline that predicts user churn using engineered session-level features, paired with an automated real-time Tableau dashboard for retention planning across risk-based user cohorts.
---
🎯 Problem Statement
User churn directly impacts revenue and growth. The goal of this project was to:
Identify users at high risk of churning before they leave
Deliver real-time churn insights to retention teams
Enable data-driven outreach strategies based on user risk segments
---
🛠️ Tech Stack
Layer	Tools
Data Processing	Python, pandas, NumPy
Machine Learning	Scikit-learn (Logistic Regression)
Database	PostgreSQL
Scheduling	SQL scripts + cron jobs
Visualization	Tableau
---
📊 Approach
1. Feature Engineering
Engineered session-level features to capture user behavior patterns:
Frequency — how often users engage with the platform
Click Depth — how deep users navigate per session
Recency — days since last active session
2. Model Building
Trained a Logistic Regression model using Scikit-learn
Applied train/validation split for performance evaluation
Achieved 84% validation accuracy for churn classification
3. Dashboard Automation
Connected model output to PostgreSQL database
Scheduled SQL scripts to refresh churn scores automatically
Built Tableau dashboards with real-time churn insights segmented by risk cohort (High / Medium / Low)
---
📈 Results
Metric	Value
Validation Accuracy	84%
Risk Cohorts	High / Medium / Low
Dashboard Refresh	Real-time via scheduled SQL
---
📁 Project Structure
```
churn-prediction-dashboard/
│
├── data/
│   └── sample_data.csv          # Sample dataset (anonymized)
│
├── notebooks/
│   └── churn_prediction.ipynb   # Full analysis notebook
│
├── sql/
│   └── churn_scoring.sql        # Scheduled SQL scripts
│
├── dashboard/
│   └── tableau_dashboard.png    # Dashboard screenshot
│
└── README.md
```
---
🚀 How to Run
```bash
# 1. Clone the repo
git clone https://github.com/NamithaPadigapati/churn-prediction-dashboard.git

# 2. Install dependencies
pip install -r requirements.txt

# 3. Run the notebook
jupyter notebook notebooks/churn_prediction.ipynb
```
---
💡 Key Takeaways
Session-level behavioral features are strong predictors of churn
Real-time dashboards empower retention teams to act proactively
Risk-based cohort segmentation enables personalized outreach strategies
