# Sentiment Analysis on Product Reviews

## 📌 Project Overview

This project performs **Sentiment Analysis** on Amazon Fine Food product reviews using **Natural Language Processing (NLP)** techniques.
The system automatically classifies customer reviews into:

* ✅ Positive
* ❌ Negative
* ⚪ Neutral

The goal is to help businesses understand customer satisfaction and identify common complaints efficiently.

---

## 📂 Dataset

Dataset used: **Amazon Fine Food Reviews**
Source:

* Original dataset contains 500,000+ reviews
* For this project, first **5000 rows** were used for faster processing

---

## 🛠️ Technologies Used

* Python 3.x
* Jupyter Notebook
* Pandas
* TextBlob
* Matplotlib
* Seaborn

---

## 📋 Project Tasks Completed

### ✅ Data Loading & Exploration

* Loaded CSV file using Pandas
* Displayed first rows
* Checked rows and columns
* Identified review text column

### ✅ Data Cleaning

* Removed null values
* Removed duplicate reviews
* Selected useful columns:

  * Review Text
  * Rating Score

### ✅ Sentiment Analysis

Used TextBlob polarity score:

* Positive → score > 0
* Negative → score < 0
* Neutral → score = 0

### ✅ Visualization

Generated charts:

1. Bar Chart of Sentiments
2. Pie Chart of Sentiment Distribution
3. Common Words in Negative Reviews

---

## 📊 Key Insights

* Majority of reviews were **Positive**
* Negative reviews mainly complained about:

  * Packaging issues
  * Bad taste
  * Damaged product
  * Delivery issues
* Customers generally showed high satisfaction

---

## 📁 Project Structure

```text
SentimentAnalysis_Aaryankumar/
│── analysis.ipynb
│── Reviews.csv
│── charts/
│   ├── bar_chart.png
│   ├── pie_chart.png
│   ├── custom_chart.png
│── README.md
```

---

## ▶️ How to Run

```bash
pip install pandas textblob matplotlib seaborn
jupyter notebook
```

Open `analysis.ipynb` and run all cells.

---

## 👨‍💻 Author

**Aaryan Kumar**

GitHub:

---

## ⭐ Future Improvements

* Use Machine Learning models
* Real-time review dashboard
* Web app deployment using Flask / Streamlit
* Advanced NLP models like BERT
