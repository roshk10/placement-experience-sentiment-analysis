# Placement Experience Sentiment Analysis

## Overview
This project analyzes student placement and interview experiences using Natural Language Processing (NLP) to classify sentiment as **Positive**, **Neutral**, or **Negative**.
---

## Problem Statement
Colleges receive large amounts of qualitative feedback about placement drives. Manually analyzing this text is time-consuming. This project automates sentiment classification to quickly identify overall student experience.

---

## Dataset
- Custom-created dataset of placement and interview experiences
- Each record contains:
  - `text`: placement experience description
  - `sentiment`: positive / neutral / negative
- Dataset size: ~200+ samples
- Balanced across sentiment classes

---

## Methodology
- Text preprocessing using TF-IDF vectorization
- Train–test split with stratification
- Model: Logistic Regression
- Evaluation using accuracy and classification report

---

## Results
- The model achieves good accuracy on unseen data
- Custom test sentences show meaningful sentiment predictions
- Demonstrates practical NLP classification workflow

---

## 🛠 Technologies Used
- Python
- Pandas
- Scikit-learn
- Google Colab
- GitHub

---

## 🚀 Conclusion
This project demonstrates a complete NLP pipeline—from dataset creation to model evaluation—using a real-world, student-centric problem. It highlights how text data can be transformed into actionable insights using machine learning.

