# 📊 Customer Analytics & Marketing Campaign Optimization

## 📌 Project Overview

Marketing campaigns often target a broad customer base, leading to low conversion rates and inefficient marketing efforts.

This project performs an end-to-end customer analytics workflow to understand customer behavior, identify the factors influencing campaign response, validate business assumptions using statistical hypothesis testing, and develop a predictive analytics model to support customer targeting.

Unlike a typical machine learning project, the primary focus is on extracting actionable business insights through data analysis, with predictive modeling serving as a decision-support tool.

---

# 🎯 Business Problem

Businesses spend significant marketing budgets without knowing which customers are most likely to respond.

This project answers questions such as:

- Which customers are more likely to accept a marketing campaign?
- Does customer income influence campaign response?
- Do purchasing patterns differ between responders and non-responders?
- Which demographic factors significantly impact campaign effectiveness?
- What customer characteristics should marketers prioritize?

---

# 📂 Dataset

**Dataset:** Marketing Campaign Dataset

**Source:** Kaggle

**Records:** 2,240 Customers

**Target Variable:** Response

**Features:** Customer demographics, purchasing behavior, campaign history, product spending, purchase channels, customer tenure, recency, and income.

---

# 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- SHAP
- Statistical Hypothesis Testing

---

# 📈 Project Workflow

```
Business Understanding
        │
        ▼
Data Cleaning
        │
        ▼
Feature Engineering
        │
        ▼
Exploratory Data Analysis
        │
        ▼
Statistical Hypothesis Testing
        │
        ▼
Predictive Analytics
        │
        ▼
Model Evaluation
        │
        ▼
SHAP Explainability
        │
        ▼
Business Recommendations
```

---

# 🧹 Data Preparation

The dataset was cleaned and transformed by:

- Handling missing values
- Converting date columns
- Creating customer age
- Creating total spending
- Calculating total purchases
- Creating family size
- Computing customer tenure
- Calculating online purchase ratio
- Calculating store purchase ratio
- Engineering accepted campaign count

---

# 📊 Exploratory Data Analysis

The analysis focused on understanding customer behavior through:

- Campaign response distribution
- Income distribution
- Age distribution
- Spending distribution
- Product category analysis
- Purchase channel analysis
- Customer spending patterns
- Education vs spending
- Marital status vs spending
- Response by education
- Campaign acceptance trends
- Correlation analysis
- Top spending customers
- Recency analysis

---

# 📑 Statistical Hypothesis Testing

Business assumptions were validated using statistical techniques.

### Independent T-Test

- Income vs Campaign Response
- Total Spending vs Campaign Response
- Recency vs Campaign Response

### Chi-Square Test

- Education vs Campaign Response

These analyses helped identify statistically significant factors influencing customer response.

---

# 🤖 Predictive Analytics

A baseline Logistic Regression model was developed and compared with an XGBoost classifier.

To address class imbalance, **SMOTE** was applied before model training.

The final XGBoost model was evaluated using:

- Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC
- Confusion Matrix

---

# 📈 Model Performance

| Metric | Score |
|---------|-------|
| Accuracy | 85.9% |
| ROC-AUC | 0.865 |

The model successfully identifies customers with a higher probability of responding to future marketing campaigns.

---

# 🧠 Explainable AI (SHAP)

To improve model interpretability, SHAP (SHapley Additive Explanations) was used.

The analysis explains:

- Feature importance
- Individual customer predictions
- Feature interactions
- Impact of customer characteristics on campaign response

This enables marketing teams to understand *why* predictions are made rather than treating the model as a black box.

---

# 💡 Key Business Insights

- Customer recency strongly influences campaign response.
- Previous campaign acceptance is a strong indicator of future engagement.
- Customer tenure contributes significantly to campaign success.
- Spending behavior varies across customer segments.
- Purchase channels influence customer response patterns.
- Statistical testing confirms significant relationships between customer attributes and campaign acceptance.

---

# 📷 Project Outputs

The notebook includes:

- Customer behavior analysis
- Distribution plots
- Correlation heatmap
- Campaign analysis
- Hypothesis testing results
- ROC Curve
- Confusion Matrix
- Feature Importance
- SHAP Summary Plot
- SHAP Waterfall Plot
- SHAP Dependence Plot

---

# 🚀 Future Improvements

- Develop an interactive Power BI dashboard
- Deploy the solution using Streamlit
- Perform customer segmentation using clustering
- Compare additional machine learning algorithms
- Build recommendation-based customer targeting strategies

---

# 👨‍💻 Author

**Prakher Dwivedi**

B.Tech, Mining Engineering

National Institute of Technology Raipur

- LinkedIn: https://www.linkedin.com/in/prakher-dwivedi-a51995318/
- GitHub: https://github.com/Prakher333
