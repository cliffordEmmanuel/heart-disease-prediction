# Research Project Summary

**Title:** Predicting Heart Disease Risk Using Machine Learning Techniques

**Objective:**
To investigate the effectiveness of machine learning algorithms in predicting heart disease from clinical data and evaluate their applicability for early diagnosis.

**Methods:**

* Dataset of **1,025 anonymised patient records** with 13 clinical features was used.
* Applied **Exploratory Data Analysis (EDA)** to identify significant predictors and correlations.
* Preprocessing included feature scaling and categorical encoding.
* Evaluated four classification models: **Logistic Regression, Random Forest, K-Nearest Neighbours (KNN), and Support Vector Machine (SVM)**.
* Conducted **5-fold cross-validation** and **hyperparameter tuning (GridSearchCV)** to ensure robustness.

**Key Results:**

* **Random Forest** achieved the best performance (Accuracy: 99.71%, Precision/Recall/F1 = 1.0).
* **SVM** also performed strongly (Accuracy: 91.7%, ROC AUC \~0.99).
* Significant predictors included chest pain type, number of major vessels, thalassemia, maximum heart rate, and ST depression.

**Contributions & Insights:**

* Demonstrated that ensemble learning methods (Random Forest) provide strong generalisation for medical diagnosis tasks.
* Highlighted the importance of data preprocessing and cross-validation in avoiding bias/overfitting.
* Proposed **future research** directions: integration of **Explainable AI (SHAP, LIME)**, expanding dataset diversity, and exploring **deep learning** approaches.

**Relevance to ML Research:**
This project showcases core research skills: problem formulation, experimental design, algorithm comparison, rigorous evaluation, and critical reflection. The work is directly relevant to **AI for healthcare, explainability, and high-stakes applications of ML**.
