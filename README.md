# BBC News Article Classification System

An end-to-end Natural Language Processing (NLP) project that collects BBC News articles through web scraping and automatically classifies them into Business and Technology categories using Machine Learning.

---

Project Overview

This project demonstrates the complete machine learning workflow, from collecting raw web data to building and evaluating a text classification model.

The dataset was created by scraping publicly available BBC News articles using Python. After preprocessing the text, TF-IDF vectorization was applied, and a Logistic Regression classifier was trained to distinguish between Business and Technology articles.

---

Objectives

- Scrape BBC News articles using Python
- Build a structured dataset
- Clean and preprocess text data
- Transform text using TF-IDF
- Train a machine learning classifier
- Evaluate model performance using cross-validation

---

Dataset

- **Source:** BBC News
- **Total Articles:** 80
- **Business:** 46
- **Technology:** 34

---

Technologies Used

- Python
- Requests
- BeautifulSoup
- Pandas
- NumPy
- Scikit-learn
- TF-IDF Vectorizer
- Logistic Regression
- Jupyter Notebook

---

Project Workflow

1. Scrape BBC News articles
2. Store article titles and content
3. Clean and preprocess text
4. Convert text into TF-IDF features
5. Train a Logistic Regression classifier
6. Evaluate the model using 5-fold cross-validation

---

Model Performance

Baseline Model (Dummy Classifier)

- Accuracy: 0.575
- Precision: 0.2875
- Recall: 0.50

Logistic Regression

- Accuracy: 0.7125
- Precision: 0.7883
- Recall: 0.6698

---

Repository Structure

```text
bbc-news-web-scraping-nlp
│
├── BBC articles scrapping.ipynb
├── bbc_articles_cleaned.xlsx
├── README.md
└── .gitignore
```

---

Future Improvements

- Increase the dataset size
- Include additional BBC News categories
- Compare multiple machine learning algorithms
- Explore deep learning approaches for text classification

---

Author
Sarah Bazlamit

Applied Data & Information Science Graduate

Interested in:
- Data Analytics
- Machine Learning
- Natural Language Processing
- Data Visualization
- Python
