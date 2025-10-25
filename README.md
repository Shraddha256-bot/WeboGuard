# WebGuard: Fake Website Detection

**Description:**  
WebGuard is a machine learning project that detects fake/phishing websites using a Random Forest classifier. The model achieves 91% threshold-adjusted accuracy and 0.94 F1-score.

**Features:**  
- Binary classification (Legit vs Phishing)  
- Data preprocessing and scaling  
- Random Forest with hyperparameter tuning  
- Threshold tuning using Precision-Recall curve  
- Cross-validation and feature importance analysis  
- SHAP-based explainability

**Usage:**  
1. Clone the repository: `git clone <repo-link>`  
2. Install dependencies: `pip install -r requirements.txt`  
3. Run Jupyter Notebook `notebooks/WebGuard_Colab.ipynb` to train/evaluate the model.  
4. Use saved model in `models/fake_site_final.pkl` for predictions.

**Dataset:**  
- CSV file with website features and binary labels (`Result` column)
