**💳 Credit Card Classification & Fraud Detection with MLflow 🚀**

This project demonstrates end-to-end machine learning workflows for both:

Credit Card Approval Prediction – whether a credit card application should be approved or denied.

Credit Card Fraud Detection – identifying fraudulent transactions.

The project uses MLflow for tracking experiments, logging parameters/metrics, and managing model versions, making it easy to compare models and optimize performance.

✨ Features

📂 Works with credit card approval dataset and fraud detection dataset

🤖 Implements ML models like Random Forest, Logistic Regression, and more

📝 Logs parameters, metrics, dataset info, and trained models with MLflow

📊 Generates performance reports (Accuracy, Precision, Recall, F1-score, ROC-AUC)

🌐 MLflow UI integration for experiment tracking & visualization

🔁 Modular & extendable for additional models/datasets

🛠 Tech Stack

Python 3.9+

scikit-learn – modeling & evaluation

MLflow – experiment tracking & model registry

Pandas / NumPy – data preprocessing & handling

Matplotlib / Seaborn – visualization

🚀 Getting Started

Clone this repo:

git clone <your-repo-url>
cd credit-card-mlflow


Install dependencies:

pip install mlflow scikit-learn pandas numpy matplotlib seaborn


Start MLflow UI (optional):

mlflow ui


Open http://localhost:5000

Run the scripts:

# Credit Card Approval Classification
python credit_card_approval.py  

# Credit Card Fraud Detection
python credit_card_fraud.py  

📊 Example Outputs

Approval Prediction: Accuracy, Precision, Recall, F1-score

Fraud Detection: ROC-AUC, Confusion Matrix, Classification Report

Feature Importance Analysis

Experiment history & artifacts in MLflow UI

🔮 Future Enhancements

Add XGBoost / LightGBM / Neural Networks

Automate hyperparameter tuning with Optuna

Deploy fraud detection model via FastAPI / Flask

Integrate with real-time streaming data
