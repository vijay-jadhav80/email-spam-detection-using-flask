Email Spam Detection Project

Project Overview

This project focuses on detecting whether an email/message is **Spam** or **Ham (Not Spam)** using data preprocessing and visualization techniques in Python.

The dataset contains labeled SMS messages classified as spam or ham.

---

Dataset Information

- File Name: `spam.csv`
- Encoding: ISO-8859-1
- Columns:
  - v1 → Category (Spam / Ham)
  - v2 → Message
  - Unnamed columns (dropped during preprocessing)

---

Libraries Used

- numpy
- pandas
- matplotlib
- seaborn
- wordcloud

---

 Steps Performed

 Data Loading
- Loaded dataset using Pandas
- Checked shape, info, and description

Data Cleaning
- Renamed columns:
  - v1 → Category
  - v2 → Message
- Removed unnecessary columns
- Checked and counted duplicate values
- Checked null values

 Feature Engineering
- Created new column:
  - Spam → 1 (Spam)
  - Spam → 0 (Ham)

Data Visualization
- Pie chart showing spam vs ham distribution
- Generated WordCloud for most used words in messages

---

Insights

- Majority of messages are Ham.
- Spam messages contain frequently repeated promotional keywords.
- WordCloud visualization helps understand common spam patterns.

---

 Visualizations

- Spam vs Ham Distribution Pie Chart
- WordCloud of Most Used Words

---

Future Improvements

- Text preprocessing (Stopwords removal, Lemmatization)
- TF-IDF Vectorization
- Train ML models (Naive Bayes, Logistic Regression)
- Model evaluation (Accuracy, Precision, Recall, F1 Score)

