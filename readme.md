Email Spam Detection using Machine Learning

 Project Overview

This project builds a Machine Learning model to classify SMS/Email messages as:

- Spam (1)
- Ham (0)

The project covers the complete ML workflow from data cleaning to model evaluation.

---

Dataset

- File: spam.csv
- Encoding: ISO-8859-1
- Original Columns:
  - v1 → Category
  - v2 → Message

---

Technologies & Libraries Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- WordCloud
- Scikit-learn

---

 Project Workflow

Data Exploration
- Checked dataset shape and structure
- Checked null values
- Identified duplicate records
- Analyzed unique values

Data Cleaning & Preprocessing
- Renamed columns:
  - v1 → Category
  - v2 → Message
- Removed unnecessary columns
- Created new binary column:
  - Spam = 1
  - Ham = 0

---

Exploratory Data Analysis (EDA)
- Pie chart showing Spam vs Ham distribution
- WordCloud visualization of most frequent words

---

 Train-Test Split

- 75% Training Data
- 25% Testing Data
- Random State = 42

---

 Model Building (Pipeline)

The model pipeline includes:

- CountVectorizer → Converts text into numerical features
- Multinomial Naive Bayes → Classification model

Example:

Pipeline([
    ("vectorizer", CountVectorizer()),
    ("naive_bayes", MultinomialNB())
])

---

Custom Model Evaluation Function

The evaluation function calculates:

- ROC AUC Score (Train & Test)
- ROC Curve
- Confusion Matrix
- Classification Report
- Precision
- Recall
- F1 Score
- Accuracy

This helps compare training and testing performance to detect overfitting.

---

Model Evaluation Metrics

The model was evaluated using:

- Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC Score

Both Train and Test metrics were compared.

---

Visualizations

- ROC Curve (Train vs Test)
- Confusion Matrix (Train & Test)
- WordCloud
- Spam vs Ham Distribution

---

Key Learnings

- Text vectorization using CountVectorizer
- Building ML pipelines
- Evaluating classification models
- Understanding ROC Curve and Confusion Matrix
- Comparing train and test performance

---

 Future Improvements

- Build and deploy a REST API using FastAPI
- Create an endpoint to predict Spam or Ham in real time
- Load trained model using joblib
- Test API using Postman
- Deploy the API on cloud platform (Render / Railway)


