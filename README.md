# 📊 Linear Regression with MLflow Tracking

This project demonstrates how to train, evaluate, and track a **Linear Regression / ElasticNet Regression** model using **MLflow**.  
It includes experiment logging, metrics visualization, and a simple ML pipeline for reproducible machine learning experiments.

---

## 🚀 Features
- Train a regression model on sample dataset (e.g., `wine-quality.csv`).
- Log parameters, metrics, and models using **MLflow Tracking**.
- Compare multiple runs using the **MLflow UI**.
- Save models for later use (loading and predictions).
- Demonstrates best practices for experiment tracking.
- ---

## 📂 Project Structure
MLFLOW-LR-PROJECT/
│
├── data/
│ └── wine-quality.csv # Example dataset
│
├── app.py # Main script (train + log model)
├── requirements.txt # Python dependencies
├── README.md # Project documentation
└── venv/ # Virtual environment (ignored in GitHub)

yaml
Copy code

---

## ⚙️ Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/mlflow-linear-regression.git
   cd mlflow-linear-regression
Create and activate virtual environment

python -m venv venv
# On Windows
venv\Scripts\activate
# On Linux/Mac
source venv/bin/activate


Install dependencies

pip install -r requirements.txt

▶️ Usage

Run training with hyperparameters (example: alpha=0.3, l1_ratio=0.7):

python app.py 0.3 0.7


You will see model metrics in the console:

Elasticnet model (alpha=0.300000, l1_ratio=0.700000):
  RMSE: 0.7747
  MAE: 0.6080
  R2: 0.1496

📈 Tracking Experiments with MLflow

To launch the MLflow UI:

python -m mlflow ui


Then open your browser at http://127.0.0.1:5000
 to visualize:

Parameters used

Evaluation metrics (RMSE, MAE, R²)

Saved models

Run comparisons

📊 Example Experiment Workflow

Run multiple experiments with different hyperparameters:

python app.py 0.1 0.5
python app.py 0.3 0.7
python app.py 0.5 0.9


Open MLflow UI and compare runs visually.

Select the best-performing model for deployment.

📦 Requirements

Python ≥ 3.10

MLflow

Scikit-learn

Pandas, NumPy

🏗️ Future Improvements

Add Dockerfile for containerization

Integrate with a database for remote MLflow tracking

Add CI/CD pipeline for automated experiments

🙌 Contributing

Pull requests are welcome! If you find a bug or want to add a feature, feel free to open an issue.




---

👉 Do you want me to also create a **`requirements.txt`** file for your project (with `mlflow`, `scikit-learn`, etc.) so that it’s ready for GitHub?
















