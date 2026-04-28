# 🎬 Scene It: IMDb Sentiment Analysis with Machine Learning

This repository contains a comprehensive **Natural Language Processing (NLP)** pipeline designed to classify movie reviews into **Positive** or **Negative** categories using the IMDb dataset.

---

## 🚀 The Workflow
The project implements a clean, end-to-end data science process:

* **Text Preprocessing**: Cleans raw review text by removing HTML tags, filtering out non-alphabetical characters, and applying **Porter Stemming** to reduce words to their root forms.
* **Feature Engineering**: Utilizes **TF-IDF Vectorization** to convert textual data into a numerical format, capturing the top 5,000 most significant features.
* **Model Building**: Implements and compares two high-performing classification algorithms: **Logistic Regression** and **Multinomial Naive Bayes**.

---

## 📊 Performance Results
The models were evaluated on a test set (20% of the data) to determine the most effective classifier:

| Algorithm | Accuracy | Weighted F1-Score |
| :--- | :--- | :--- |
| **Logistic Regression** | **88.61%** | **0.89** |
| Multinomial Naive Bayes | 85.07% | 0.85 |

> **The Verdict:** Logistic Regression outperformed Naive Bayes in this scenario, proving to be slightly more robust for sentiment detection on this specific dataset.

---

## 🛠️ Tech Stack
![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![Scikit-Learn](https://img.shields.io/badge/scikit--learn-%23F7931E.svg?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white)
![NLTK](https://img.shields.io/badge/NLTK-green?style=for-the-badge)

---

## 📂 Getting Started

### 📥 Dataset Access
1. **Download:** Get the dataset from [Kaggle here](https://www.kaggle.com/datasets/lakshmi25npathi/imdb-dataset-of-50k-movie-reviews).
2. **Setup:** Place `IMDb Dataset.csv` in the root folder of this project.

### ⚙️ Installation
Ensure you have the following libraries installed:
```bash
pip install pandas scikit-learn nltk
```
