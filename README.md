Project Workflow
1️⃣ Data Generation
Created a synthetic dataset with realistic transaction features.
Introduced severe class imbalance (~4% fraud cases).
2️⃣ Exploratory Data Analysis (EDA)
Visualized fraud vs legitimate transaction distribution.
Identified imbalance in dataset.
3️⃣ Data Preprocessing
Train-test split with stratification.
Feature scaling using StandardScaler.
4️⃣ Handling Class Imbalance
Applied SMOTE (Synthetic Minority Oversampling Technique).
Used class_weight='balanced' in machine learning models.
5️⃣ Model Training
Two classification models were implemented:
Logistic Regression
Random Forest Classifier
6️⃣ Model Evaluation
Models were evaluated using:
Precision
Recall
F1-Score
Confusion Matrix
ROC-AUC Score
ROC Curve
Accuracy was not considered sufficient due to dataset imbalance.
7️⃣ Feature Importance
Extracted feature importance from Random Forest.
Visualized using multi-color gradient bar chart.
📈 Results
Random Forest outperformed Logistic Regression.
SMOTE improved recall for fraud detection.
ROC-AUC score indicated strong classification capability.
Important features included transaction amount and location risk.
