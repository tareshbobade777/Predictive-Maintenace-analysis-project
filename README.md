# Predictive-Maintenace-analysis-project
Project Overview

This project develops a Predictive Maintenance System that forecasts potential failures in industrial equipment.
By analyzing historical sensor readings, failure logs, and operational data, the model predicts upcoming failures, enabling proactive maintenance and minimizing downtime.

🎯 Objectives

Collect and preprocess equipment data (real or synthetic).

Engineer features such as lagged values, rolling averages, and time-based signals.

Build and evaluate ML models for predicting equipment failures.

Demonstrate usage of predictive models for real-time maintenance decision support.

📂 Dataset

Option 1: Synthetic dataset generated in the script.

Option 2: Replace with real-world datasets (e.g., NASA Turbofan Engine Degradation Dataset).

Columns typically include:

unit → Equipment ID

timestamp → Date & time of observation

temp, vibration, pressure, … → Sensor readings

failure_event → Binary label (1 = failure)

⚙️ Features & Labels

Feature Engineering:

Rolling mean & standard deviation

Lagged values (1h, 3h, 6h, 12h)

Cyclical time features (hour of day: sine/cosine)

Labeling Strategies:

Event-based: Use actual failure logs

Horizon-based: Predict failures within N hours before they occur

Threshold-based: Define failure by exceeding sensor thresholds

🧠 Models

Implemented baseline models:

Random Forest Classifier

XGBoost Classifier

Evaluation Metrics:

Accuracy

Precision, Recall, F1-score

ROC-AUC

Confusion Matrix

📊 Results (Example from synthetic dataset)

Random Forest ROC-AUC: ~0.91

XGBoost ROC-AUC: ~0.94

Important features: vibration rolling std, temperature lag values, pressure trends

(Results vary with dataset)

🚀 How to Run
1. Clone Repository
git clone https://github.com/YourUsername/predictive-maintenance.git
cd predictive-maintenance

2. Install Dependencies
pip install -r requirements.txt

3. Run Training Script
python predictive_maintenance_easy_replace.py

4. Use Saved Model

Models and scaler are saved in the artifacts/ folder.
Example:

import joblib, pandas as pd
rf = joblib.load("artifacts/rf_model.joblib")
scaler = joblib.load("artifacts/scaler.joblib")

# Prepare sample row of features (as DataFrame)
# Example: df_feat.iloc[[0]]
prob = rf.predict_proba(scaler.transform(sample))[0,1]
print("Failure Probability:", prob)

📈 Visualizations

Failure rate trends over time

Sensor correlations with failures

Confusion matrix of predictions

Feature importance from models

🔮 Future Work

Integrate deep learning models (LSTM for time-series).

Deploy model with FastAPI/Flask for real-time inference.

Extend to Remaining Useful Life (RUL) prediction.

Add dashboard (Streamlit / Dash) for visualization.

🤝 Contribution

Feel free to fork this repo, open issues, or submit pull requests to improve the pipeline.


Author: Taresh Praful Bobade
GitHub: tareshbobade777

LinkedIn: [Your LinkedIn Profile]

📝 License

This project is licensed under the MIT License – feel free to use and adapt.
