# Support Ticket Classification System

## Project Overview

The Support Ticket Classification System is a Machine Learning and Natural Language Processing (NLP) project that automatically categorizes customer support tickets into predefined categories such as:

* Login Issues
* Payment Issues
* Performance Issues
* Bug Reports
* Account Management

The system helps organizations automate ticket routing, reduce manual effort, and improve customer support efficiency.

---

## Problem Statement

Customer support teams receive a large number of tickets daily. Manually categorizing these tickets is time-consuming and prone to errors.

This project uses Machine Learning techniques to automatically classify support tickets based on their textual content.

---

## Features

* Automated ticket categorization
* NLP-based text processing
* TF-IDF Vectorization
* Multiclass Classification
* Interactive prediction system
* Model evaluation using accuracy and classification reports

---

## Technologies Used

* Python
* Pandas
* Scikit-learn
* TF-IDF Vectorizer
* Multinomial Naive Bayes
* Jupyter Notebook

---

## Project Structure

```text
Support-Ticket-Classification/
│
├── support_tickets.csv
├── ticket_classifier.py
├── README.md
└── requirements.txt
```

---

## Dataset

The dataset contains support ticket descriptions and their corresponding categories.

Example:

| Ticket                         | Category          |
| ------------------------------ | ----------------- |
| Unable to login to account     | Login Issue       |
| Payment failed during checkout | Payment Issue     |
| Website loading very slowly    | Performance Issue |
| Application crashes on startup | Bug Report        |

---

## Machine Learning Workflow

1. Load Dataset
2. Text Preprocessing
3. Convert Text to Numerical Features using TF-IDF
4. Split Dataset into Training and Testing Sets
5. Train Multinomial Naive Bayes Model
6. Evaluate Model Performance
7. Predict Categories for New Tickets

---

## Installation

Clone the repository:

```bash
git clone https://github.com/your-username/support-ticket-classification.git
```

Move into the project directory:

```bash
cd support-ticket-classification
```

Install dependencies:

```bash
pip install pandas scikit-learn
```

---

## Usage

Run the classifier:

```bash
python ticket_classifier.py
```

Example:

```text
Enter Support Ticket:
My payment was deducted twice

Predicted Category:
Payment Issue
```

---

## Model Used

### Multinomial Naive Bayes

Reasons for selection:

* Fast training
* Works well for text classification
* Efficient for small and medium-sized datasets
* Widely used in NLP applications

---

## Evaluation Metrics

The model is evaluated using:

* Accuracy Score
* Precision
* Recall
* F1-Score
* Classification Report

---

## Future Enhancements

* Deep Learning based classification using LSTM/BERT
* Support Ticket Priority Prediction
* Sentiment Analysis
* Real-time ticket routing
* Web application using Flask or Spring Boot
* Dashboard for analytics and monitoring

---

## Learning Outcomes

Through this project, learners can understand:

* Natural Language Processing (NLP)
* Text Classification
* Feature Extraction using TF-IDF
* Machine Learning Pipelines
* Model Evaluation Techniques

---

## Author

Tarakram Palli

GitHub: https://github.com/Tarakram-1234
