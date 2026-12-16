# CODSOFT MACHINE LEARNING INTERNSHIP

## Task 4: Spam SMS Detection Using Machine Learning

### 1. Project Overview
Spam SMS Detection is a machine learning project that identifies whether a text message is Spam or Ham (Legitimate message).

The main objective of this project is to automatically classify SMS messages and help users identify unwanted or fraudulent messages.

### 2. Objective
- To build a machine learning model for SMS classification.
- To identify spam and legitimate messages.
- To convert text messages into numerical features using TF-IDF.
- To train and evaluate a Naive Bayes classifier.

### 3. Dataset
**Dataset Name:** SMS Spam Collection Dataset

**Source:** Kaggle

**Dataset Link:** https://www.kaggle.com/datasets/uciml/sms-spam-collection-dataset

The dataset contains SMS messages labelled as:
- Ham (0): Legitimate messages.
- Spam (1): Unwanted or promotional messages.

### 4. Technologies Used
- Python
- Google Colab
- Pandas
- Scikit-learn
- TF-IDF Vectorizer
- Multinomial Naive Bayes
- Joblib

### 5. Project Workflow
1. Import the required Python libraries.
2. Load the SMS dataset.
3. Select the required columns and clean the data.
4. Convert labels into numerical values.
5. Split the dataset into training and testing data.
6. Convert text messages into numerical features using TF-IDF.
7. Train the Multinomial Naive Bayes model.
8. Predict whether messages are spam or legitimate.
9. Evaluate the model using accuracy, classification report and confusion matrix.
10. Save the trained model and TF-IDF vectorizer.

### 6. Machine Learning Algorithm
**TF-IDF (Term Frequency–Inverse Document Frequency):**

TF-IDF converts text messages into numerical values based on the importance of words in the messages.

**Multinomial Naive Bayes:**

This classification algorithm learns from labelled messages and predicts whether a new message is Spam or Ham.

### 7. Model Performance

**Model Accuracy: 96.86%**

Classification results:

| Class | Precision | Recall | F1-Score |
|---|---:|---:|---:|
| Ham (0) | 0.97 | 1.00 | 0.98 |
| Spam (1) | 1.00 | 0.77 | 0.87 |

**Confusion Matrix:**

```text
[[966   0]
 [ 35 114]]
```

The model correctly classified 966 legitimate messages and 114 spam messages in the test dataset.

### 8. Sample Predictions

| SMS Message | Prediction |
|---|---|
| Congratulations! You won a free prize. Call now! | SPAM |
| Hey, are we meeting tomorrow? | HAM |

### 9. Project Files

- `CODSOFT_TASK4_SPAM_SMS_DETECTION.ipynb` – Complete Python implementation.
- `spam_model.pkl` – Saved trained machine learning model.
- `tfidf_vectorizer.pkl` – Saved TF-IDF vectorizer.

### 10. How to Run the Project
1. Download or clone this GitHub repository.
2. Open the `.ipynb` notebook using Google Colab.
3. Download the dataset from the Kaggle link provided above.
4. Upload `spam.csv` into Google Colab.
5. Run all notebook cells to train and evaluate the model.

### 11. Conclusion
This project successfully demonstrates the use of machine learning for Spam SMS Detection. The Multinomial Naive Bayes classifier with TF-IDF achieved an accuracy of 96.86% on the test dataset. The project demonstrates how text classification can help identify unwanted SMS messages.

### 12. Internship Details
**Organization:** CODSOFT  
**Internship Domain:** Machine Learning  
**Task Number:** Task 4  
**Project:** Spam SMS Detection

---

**#CODSOFT #MachineLearning #Python #SpamDetection #NLP**
