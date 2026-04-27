Mental Illness Severity Recognition using NLP
 Project Overview

This project focuses on **detecting mental illness severity from textual data** using Natural Language Processing (NLP) and Machine Learning techniques. The system analyzes unstructured text such as social media posts and identifies patterns that indicate psychological distress.

---

 Team Members

Mahnoor (25MSDS011)
Kashaf (25MSDS012)
Alina (25MSDS003)

---

 Objectives

* Preprocess raw textual data
* Perform **word cloud** and **POS tagging analysis**
* Extract features using NLP techniques
* Train Machine Learning & Deep Learning models
* Evaluate models using **Accuracy** and **Macro F1-score**

---

## 📊 Dataset Information

| Dataset               | Rows | Columns | Classes | Task                       |
| --------------------- | ---- | ------- | ------- | -------------------------- |
| Binarylabel_Train.csv | 1957 | 3       | 2       | Binary Classification      |
| Multilabel_Train.csv  | 2131 | 3       | 4       | Multi-Class Classification |

**Columns:**

* `unique_id`
* `text`
* `label`

---

## ⚙️ Methodology

### 🔹 Preprocessing

* Text cleaning
* Stopword removal
* Lemmatization

Feature Extraction

* Count Vectorizer
* TF-IDF Vectorizer
* Word Embeddings (for deep learning)

### 🔹 Models Used

#### ✅ Binary Classification

* Logistic Regression
* Linear SVC (+ GridSearch)
* XGBoost
* Count Vectorizer + Classifier
* TF-IDF + Linear SVC
* BiLSTM

#### ✅ Multi-Class Classification

* Logistic Regression
* SVM
* Naive Bayes
* Decision Tree
* Random Forest
* Gradient Boosting
* XGBoost
* KNN
* CNN + GloVe
* BiLSTM & Improved BiLSTM

Optimization Techniques

* Hyperparameter Tuning
* GridSearch
* Threshold Tuning
* Random Oversampling
* SMOTE
* Class Weights
* Data Augmentation
* Early Stopping

---

## 📈 Results

### 🔹 Binary Classification (Top Models)

| Model                   | Accuracy | Macro F1-score |
| ----------------------- | -------- | -------------- |
| Logistic Regression     | 0.80 | 0.70      |
| Linear SVC + GridSearch | 0.79     | 0.69           |
| XGBoost                 | 0.79     | 0.67           |

### 🔹 Multi-Class Classification (Top Models)

| Model                      | Accuracy | Macro F1-score |
| -------------------------- | -------- | -------------- |
| Random Forest (Auto-Tuned) | 0.66     | 0.43     |
| XGBoost (Auto-Tuned)       | 0.65     | 0.43      |
| Gradient Boosting          | 0.70     | 0.42           |

---

Key Findings

* Logistic Regression performed best for **binary classification**
* Random Forest and XGBoost performed best for **multi-class classification**
* Traditional ML models outperformed deep learning for this dataset
* TF-IDF significantly improved model performance

 Future Work

* Use Transformer-based models (e.g., BERT)
* Hybrid ML + Deep Learning approaches
* Incorporate sentiment & psychological features
* Real-time prediction system
* Explainable AI for interpretability


Technologies Used

* Python
* Scikit-learn
* XGBoost
* TensorFlow / Keras
* NLP Libraries (NLTK, etc.)

Conclusion

This project demonstrates that **NLP and Machine Learning can effectively identify mental illness severity from text**, providing valuable support for early detection and data-driven healthcare systems.


Thanks for reviewing this project!

---
