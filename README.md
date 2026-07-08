# 📧 Spam Email Detector using Machine Learning

A Machine Learning project that classifies SMS messages as **Spam** or **Ham (Not Spam)** using **Natural Language Processing (NLP)** techniques and the **Multinomial Naive Bayes** algorithm.

---

## 📌 Project Overview

Spam messages are a common problem in email and SMS communication. This project uses Natural Language Processing (NLP) and Machine Learning to automatically detect whether a message is spam or legitimate.

The workflow includes data preprocessing, text vectorization using TF-IDF, model training with Naive Bayes, and evaluation using standard classification metrics.

---

## 🚀 Features

- Load and explore SMS spam dataset
- Remove duplicate messages
- Clean and preprocess text
- Remove stopwords
- Convert text into numerical features using TF-IDF
- Train a Multinomial Naive Bayes classifier
- Evaluate the model using:
  - Accuracy Score
  - Confusion Matrix
  - Classification Report
- Predict whether a new message is Spam or Ham

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- NLTK
- Jupyter Notebook

---

## 📂 Project Structure

```
SpamEmailDetector/
│
├── data/
│   └── SMSSpamCollection
│
├── notebook/
│   └── Spam_Detector.ipynb
│
├── app.py
├── requirements.txt
└── README.md
```

---

## 📊 Machine Learning Workflow

1. Load the dataset
2. Explore the data
3. Remove duplicate records
4. Encode labels (Ham → 0, Spam → 1)
5. Clean the text
6. Remove stopwords
7. Convert text into TF-IDF features
8. Split data into training and testing sets
9. Train the Multinomial Naive Bayes model
10. Evaluate model performance
11. Predict custom messages

---

## 📈 Model Evaluation

The model is evaluated using:

- Accuracy Score
- Confusion Matrix
- Precision
- Recall
- F1-Score

> **Accuracy Achieved:** *(Replace with your model's accuracy, for example: **98.4%**)*

---

## 📦 Installation

Clone the repository:

```bash
git clone https://github.com/your-username/SpamEmailDetector.git
```

Go to the project directory:

```bash
cd SpamEmailDetector
```

Install the required libraries:

```bash
pip install -r requirements.txt
```

Run the Jupyter Notebook to explore the project.

---

## 📚 Dataset

**SMS Spam Collection Dataset**

- 5,572 SMS messages
- Labels:
  - Ham (Legitimate)
  - Spam

---

## 🎯 Future Improvements

- Build a Streamlit web application
- Save and load the trained model using Joblib
- Try other machine learning algorithms
- Add lemmatization or stemming
- Deploy the project online

---

## 👩‍💻 Author

**Aanya Choudhary**

B.Tech CSE (AI) Student

Interested in Artificial Intelligence, Machine Learning, Data Science, and Software Development.

---

## ⭐ If you found this project helpful, consider giving it a star!