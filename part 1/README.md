1. Problem Definition  — Example: Predicting student dropout

Problem: Predict whether a student will drop out within the next semester.
Three objectives

Identify at-risk students before the semester ends so targeted interventions can be offered.

Reduce dropout rate by at least X% over one academic year.

Prioritize interventions by predicted risk score (so limited resources are used where they matter most).

Two stakeholders

University Student Support Office (policy & interventions).

Students (beneficiaries) and their guardians.

One KPI

Precision@top-10%: fraction of true dropouts among the top 10% highest risk students selected for intervention.

2. Data Collection & Preprocessing 

Two data sources

University databases / Student Information System (grades, attendance, enrollment history).

LMS logs and engagement metrics (logins, assignment submissions, forum participation).

One potential bias

Socioeconomic bias: students from lower-income backgrounds may have less internet access → fewer LMS interactions → model may wrongly classify them as “disengaged” even when they’re studying offline.

Three preprocessing steps

Handle missing data: separate missingness (create is_missing flags) and impute (median for numeric, most frequent for categorical) or use models that handle missing values.

Normalize numeric features (z-score) or scale for distance-based models.

Encode categorical variables: target/ordinal encoding for high-cardinality features (e.g., program code) or one-hot for small cardinalities.

3. Model Development 

Model choice & justification

Example: Random Forest (or Gradient Boosted Trees e.g., XGBoost/LightGBM). Justification: strong performance on tabular data, handles mixed feature types, robust to outliers, and provides feature importance for interpretability.

Data split strategy

Stratified split (keep same dropout prevalence across sets): 70% training, 15% validation, 15% test. Use time-aware split if data has temporal order (train on earlier semesters, test on later semesters).

Two hyperparameters to tune

max_depth (tree depth) — controls complexity and overfitting.

n_estimators (number of trees) or learning_rate (if gradient boosting) — balances bias/variance and training time.

4. Evaluation & Deployment

Two evaluation metrics & why

AUC-ROC — measures separability across thresholds; useful if class imbalance.

Precision & Recall (or Precision@k) — in interventions, high precision reduces wasted resources; high recall finds many at-risk students.

What is concept drift & monitoring

Concept drift: when the statistical relationship between features and target changes over time (e.g., new teaching methods change patterns of engagement).

Monitoring: track distributions of input features and model outputs over time (population stability index, KS tests), monitor prediction performance on labelled recent data, and set thresholds to trigger model retraining.

One technical deployment challenge

Scalability & latency: serving model predictions in real time for many users may require autoscaling, model quantization, or batching predictions to meet latency and cost targets.