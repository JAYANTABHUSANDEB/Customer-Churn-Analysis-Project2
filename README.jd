# Telecom Customer Churn Prediction

Explore churn in a sample telecom dataset, compare classifiers in the model-building notebook, and use the Streamlit form to try the supplied class-weighted AdaBoost model.

| File | Purpose |
| --- | --- |
| `Churn_Analysis_EDA.ipynb` | Data cleaning, descriptive analysis, and visualization |
| `ML_Model_Building.ipynb` | Classifier experiments and AdaBoost export |
| `Customer-Churn.csv` | Sample data required by the notebooks and app |
| `streamlit_app.py` | Interactive prediction form |
| `ada_boost_churn_model.pkl` | Supplied fitted AdaBoost model |

Place your copy of `Customer-Churn.csv` in the repository root before running the project.

Run the app using Python 3.11 or 3.12. See [Deployment.txt](Deployment.txt) for commands. Run the notebooks from the repository root to reproduce the workflow.

The supplied model was serialized with scikit-learn 1.6.1. The training notebook fits a scaler on its training split, while the app reconstructs a scaler from the supplied data because the original training scaler was not included. App scores therefore may differ from scores produced with the original training scaler.
