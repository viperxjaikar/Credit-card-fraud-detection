# Credit Card Fraud Detection System

A machine learning system that detects fraudulent credit card transactions using feature engineering, class imbalance handling, and ensemble models, with a Streamlit interface for real-time predictions.

---

## 🚀 What This Actually Solves

Fraud detection systems must:
- Handle highly imbalanced data  
- Detect fraud with minimal false negatives  
- Avoid excessive false positives  

This system provides:
- High-recall fraud detection  
- Balanced performance using SMOTE  
- Real-time prediction via web interface  

---

## ⚙️ Core Features

### Fraud Detection Model
- Random Forest classifier for robust predictions  
- Logistic Regression as baseline comparison  

### Data Processing
- Feature scaling using StandardScaler  
- Outlier handling using IQR capping  
- Class imbalance handled using SMOTE  

### Feature Engineering
- Distance-based behavioral features  
- Transaction risk scoring  
- Purchase category encoding  

### Web Interface
- Streamlit app for real-time predictions  
- User input-based fraud detection  

---

## 🏗️ System Flow

Raw Data → Preprocessing → Feature Engineering → Model Training → Prediction → UI Output

---

## 📊 Dataset

- ~1M transactions  
- Imbalanced dataset (~8.7% fraud)  
- Features include:
  - Distance metrics  
  - Transaction behavior  
  - Payment methods  

---

## 🛠️ Tech Stack

- Python  
- Pandas, NumPy  
- Scikit-learn  
- SMOTE (imbalanced-learn)  
- Streamlit  

---

## 🚀 How to Run

pip install -r requirements.txt  

streamlit run app.py  

---

## 🧪 Results

- Accuracy: ~94%  
- Fraud Recall: ~99%  
- Reduced false negatives significantly  

(Random Forest outperformed Logistic Regression)

---

## ⚠️ Limitations

- Model trained on static dataset  
- No real-time streaming data  
- Limited feature set  
- Not production-ready (no API/backend layer)  

---

## 💡 Future Improvements

- Add XGBoost / LightGBM  
- Deploy as API service  
- Integrate real-time transaction stream  
- Add explainability (SHAP)  

---

## 📌 Why This Project Matters

This project demonstrates:
- Handling imbalanced datasets  
- Feature engineering for fraud detection  
- Model comparison and evaluation  
- ML deployment with Streamlit  

---

## 👤 Author

Jaikar Ramu  
https://github.com/viperxjaikar  

---

## ⭐ Star if useful
