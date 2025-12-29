Customer Churn Prediction with Logistic Regression

A machine learning project to predict customer churn using logistic regression, built as a learning exercise in binary classification.

📊 Project Overview

This project analyzes customer churn patterns using a Kaggle dataset. I built and compared two logistic regression models:



Full Model: Uses all features including monthly subscription customers

Balanced Model: Excludes monthly subscription customers (who showed 100% churn rate)



🎯 Key Findings

Validation Performance



Full Model: 89.6% accuracy, 0.96 ROC-AUC

Balanced Model: 87.0% accuracy, 0.94 ROC-AUC



Test Performance

The models experienced significant performance drops on the test set due to class distribution shift:



Training set: 57% churn rate

Test set: 47% churn rate



This revealed an important lesson about model generalization and data distribution differences.

🛠️ Tech Stack



Python 3.x

Libraries:



pandas, numpy (data manipulation)

scikit-learn (modeling, preprocessing, metrics)

matplotlib, seaborn (visualization)







📁 Project Structure

ML\_PROJECT/

├── notebooks/

│   ├── model\_training.ipynb          # Clean version

│   └── model\_training\_with\_outputs.ipynb  # Version with all outputs

├── figures/

│   ├── fig1\_class\_distribution.png

│   ├── fig2\_performance\_comparison.png

│   └── fig3\_confusion\_matrices.png

├── data/

│   ├── customer\_churn\_dataset-training-master.csv

│   └── customer\_churn\_dataset-testing-master.csv

├── .gitignore

└── README.md

🚀 Getting Started

Prerequisites

bashpip install pandas numpy scikit-learn matplotlib seaborn

Data

Download the Customer Churn dataset from Kaggle and place the CSV files in the data/ folder.

Running the Analysis



Clone this repository

Place dataset files in the data/ folder

Open notebooks/model\_training.ipynb in Jupyter Notebook

Run all cells sequentially



📈 Model Pipeline



Data Preprocessing



Removed duplicate/invalid records

Created two datasets (full and balanced)

One-hot encoded categorical variables

Min-Max scaled numerical features





Train/Validation Split



70% training, 30% validation

Separate scalers for each dataset





Model Training



Logistic Regression with max\_iter=1000

Separate models for full and balanced datasets





Evaluation Metrics



Accuracy, Precision, Recall, F1-Score

ROC-AUC for probability predictions

Confusion matrices







📊 Features Used

Numerical Features:



Age, Tenure, Usage Frequency

Support Calls, Payment Delay

Total Spend, Last Interaction



Categorical Features (One-Hot Encoded):



Gender

Subscription Type (Basic, Standard, Premium)

Contract Length (Monthly, Quarterly, Annual)



🎓 Lessons Learned



Data Distribution Matters: Class imbalance differences between train and test sets significantly impacted performance

Feature Engineering: Removing monthly contracts (100% churn) created a more generalizable model

Evaluation: Always test on truly unseen data - validation performance doesn't guarantee test performance

Threshold Tuning: Adjusting prediction thresholds can balance precision and recall based on business needs



🔮 Future Improvements



&nbsp;Explore other algorithms (Random Forest, XGBoost, Neural Networks)

&nbsp;Perform feature importance analysis

&nbsp;Implement SMOTE or other resampling techniques

&nbsp;Cross-validation for more robust evaluation

&nbsp;Hyperparameter tuning with GridSearchCV

&nbsp;Create an interactive dashboard for predictions



📝 Notes

This is my first machine learning project, built while learning logistic regression and the scikit-learn library. The code includes detailed comments explaining each step for future reference.

📧 Contact

Feel free to reach out if you have questions or suggestions!



Built with 🧠 while learning machine learning fundamentals

