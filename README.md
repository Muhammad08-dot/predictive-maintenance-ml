<div align="center">
  <h1>🏭 Predictive Maintenance ML</h1>
  <p><strong>Machine Learning pipeline for predicting industrial equipment failures before they happen.</strong></p>
</div>

## 🚀 Overview
Predictive Maintenance ML analyzes real-time IoT sensor data (vibration, temperature, RPM) from heavy machinery to predict potential failures. By shifting from reactive to predictive maintenance, this tool helps minimize costly downtime and optimize maintenance schedules.

## ✨ Features
- **Failure Prediction:** Predicts time-to-failure using Random Forest and XGBoost classifiers.
- **Live Sensor Dashboard:** Simulates real-time telemetry from industrial equipment.
- **Anomaly Detection:** Flags irregular patterns and parameter spikes dynamically.
- **Feature Importance Tracking:** Identifies which sensors (e.g., vibration vs temperature) are the strongest indicators of imminent failure.

## 🛠️ Tech Stack
- **Machine Learning:** [Scikit-learn](https://scikit-learn.org/), [XGBoost](https://xgboost.readthedocs.io/)
- **Data Processing:** Pandas, NumPy
- **Frontend UI:** [Streamlit](https://streamlit.io/)
- **Visualizations:** Streamlit native charts & Altair

## 📦 Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Muhammad08-dot/predictive-maintenance-ml.git
   cd predictive-maintenance-ml
   ```

2. **Install dependencies:**
   ```bash
   pip install scikit-learn xgboost pandas numpy streamlit
   ```

3. **Run the application:**
   ```bash
   streamlit run streamlit_app.py
   ```

## 📄 License
This project is licensed under the MIT License.
