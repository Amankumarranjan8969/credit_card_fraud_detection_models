#  Credit Card Fraud Detection System
ML project for detecting fraudulent transactions using classification techniques and imbalanced data handling.
# 💳 Credit Card Fraud Detection System

## 📌 Overview

This project focuses on detecting fraudulent credit card transactions using Machine Learning techniques. The dataset is highly imbalanced, and special techniques like data preprocessing and resampling are used to improve model performance.

---

## 🚀 Features

* Data preprocessing and cleaning
* Handling imbalanced dataset (SMOTE / undersampling)
* Feature scaling
* Model training using ML algorithms
* Performance evaluation using metrics
* Visualization of results

---

## 🧠 Technologies Used

* Python
* NumPy
* Pandas
* Matplotlib / Seaborn
* Scikit-learn
* Imbalanced-learn (SMOTE)

---

## 📂 Project Structure

```
├── dataset/
│   └── creditcard.csv
├── notebook/
│   └── CreditCardFraudDetection.ipynb
├── README.md
```

---

## ⚙️ Installation & Setup

1. Clone the repository:

```bash
git clone https://github.com/your-username/repo-name.git
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Run the notebook:

```bash
jupyter notebook
```

---

## 📊 Models Used

* Logistic Regression
* Decision Tree
* Random Forest

---

## 📈 Evaluation Metrics

* Accuracy
* Precision
* Recall
* F1 Score
* Confusion Matrix

---

## ⚠️ Challenges

* Imbalanced dataset
* Overfitting
* False positives/negatives

---

## 🔍 Future Improvements

* Use Deep Learning models
* Real-time fraud detection system
* Deployment using Flask / Streamlit

---

## 👨‍💻 Author

Aman Kumar Ranjan
B.Tech CSE DS Student

---

## ⭐ Conclusion

This project demonstrates how Machine Learning can effectively identify fraudulent transactions and improve financial security.

---

## Research scope and reproducibility

The notebook explores fraud classification on imbalanced transaction data. Accuracy alone can conceal poor fraud detection. Review precision, recall and the precision-recall curve on a held-out set.

Open `CreditCardFraudDetection.ipynb` in Jupyter. Check the notebook's data loading paths and use the sample CSV only where its schema matches.
