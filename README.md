# ☕ Customer Churn Prediction

A machine learning project focused on predicting customer churn for Happy Beans Coffee, a coffee delivery service.

The goal is to identify customers who are likely to stop using the service within the next month and support data-driven customer retention strategies.

## 📊 Key Results

The final Logistic Regression model achieved the following results on the held-out test dataset.

| Metric | Score |
|---|---:|
| ROC-AUC | 0.9229 |
| Average Precision (AP) | 0.7139 |
| Accuracy | 96.12% |
| Precision | 95.92% |
| Recall | 37.30% |
| F1-score | 0.5371 |

Average Precision was selected as the primary evaluation metric due to significant class imbalance.

## 🎯 Business Problem

Customer churn directly affects recurring revenue, customer lifetime value, and marketing efficiency.

By identifying customers at risk of churn, the company can:

- Develop targeted retention campaigns.
- Optimize marketing expenditure.
- Prioritize high-risk customers.
- Reduce potential revenue losses.
- Improve customer lifetime value.

## 📁 Dataset

The dataset contains customer activity and behavioral information collected over a four-week period.

| Characteristic | Value |
|---|---:|
| Customers | 10,450 |
| Original columns | 27 |
| Training set | 8,360 |
| Test set | 2,090 |
| Churn rate | Approximately 6% |
| Prediction horizon | 1 month |

The dataset includes information about:

- Customer demographics
- Purchase frequency
- Customer spending
- Coffee preferences
- Mobile application usage
- Subscription status
- Discount usage
- Customer engagement

**Data source:** Yandex Practicum educational dataset.

## 🛠️ Technology Stack

- **Programming Language:** Python
- **Data Analysis:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-learn
- **Statistical Analysis:** PhiK
- **Model Serialization:** Joblib
- **Development Environment:** Jupyter Notebook, VS Code

## 🔍 Project Workflow

### 1. Data Preparation

- Data loading and initial inspection
- Missing value analysis
- Duplicate detection
- Outlier analysis
- Data quality assessment

### 2. Exploratory Data Analysis (EDA)

- Customer behavior analysis
- Feature distribution analysis
- Target variable distribution
- Correlation analysis
- Customer churn pattern identification

### 3. Data Preprocessing

- Numerical feature scaling
- Categorical feature encoding
- Training and test data splitting
- Preprocessing pipeline development

### 4. Feature Engineering

Additional features were created to capture customer purchasing behavior and engagement.

- Monthly spending transformations
- Weekly spending transformations
- Order frequency ratio
- Average-to-median order value ratio
- Subscription and notification interaction
- Customer inactivity transformations

### 5. Machine Learning

- Baseline Logistic Regression
- Scikit-learn pipelines
- Five-fold cross-validation
- Feature evaluation
- Hyperparameter optimization using GridSearchCV
- L2 regularization

### 6. Model Evaluation

The model was evaluated using multiple classification metrics, with Average Precision as the primary optimization metric.

- Average Precision
- ROC-AUC
- Precision
- Recall
- F1-score
- Accuracy
- Confusion Matrix

## 📈 Model Comparison

| Model | Cross-Validation Average Precision |
|---|---:|
| Baseline Logistic Regression | 0.6549 |
| Logistic Regression with Engineered Features | 0.6529 |
| Tuned Logistic Regression | **0.6722** |

Hyperparameter optimization improved cross-validation performance, while the additional engineered features provided limited predictive value.

## 🏆 Final Model

**Logistic Regression with L2 Regularization**

- Regularization parameter (C) = 0.01
- Five-fold cross-validation
- Automated preprocessing pipeline
- Model serialization using Joblib

The trained model and preprocessing pipeline are saved together in a single Joblib file.

## 💡 Business Insights

The test dataset contained 2,090 customers, including 126 customers who actually churned.

At the default classification threshold, the model achieved:

- 47 correctly identified churners
- 2 incorrectly flagged customers
- 79 missed churners
- 1,962 correctly identified retained customers

The model demonstrates high precision, making it potentially useful for targeted retention campaigns with limited marketing budgets.

However, its relatively low recall means that many customers at risk remain unidentified.

## 🚀 Business Recommendations

- Prioritize customers with the highest predicted churn probabilities.
- Develop personalized retention offers.
- Optimize the classification threshold based on campaign costs.
- Evaluate retention effectiveness through A/B testing.
- Monitor model performance and customer behavior over time.

## 📂 Repository Structure

```text
customer-churn-prediction/
├── customer_churn_prediction.ipynb
├── requirements.txt
├── README.md
└── .gitignore
```

## ⚙️ How to Run

### 1. Clone the repository

```bash
git clone https://github.com/Kenny-AFK9/customer-churn-prediction.git
cd customer-churn-prediction
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Open the notebook

```bash
jupyter notebook customer_churn_prediction.ipynb
```

Run all cells sequentially to reproduce the analysis and train the model.

The dataset is loaded directly from its online source.

## 🔮 Future Improvements

- Evaluate alternative classification algorithms.
- Explore gradient boosting models.
- Optimize the classification threshold.
- Perform probability calibration.
- Implement SHAP-based model interpretation.
- Develop an interactive customer churn dashboard.
- Deploy the model through a REST API.

## 👨‍💻 Author

**Denis Silaev**

Data Analyst | Data Science | Machine Learning

📍 Chicago, Illinois, USA

- [GitHub](https://github.com/Kenny-AFK9)

---

Developed as part of the Data Science program at Yandex Practicum.