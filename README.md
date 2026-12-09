# 🎬 IMDB Movie Review Sentiment Analysis

## 📌 Project Overview

This project uses Natural Language Processing (NLP) and Machine Learning
techniques to classify IMDB movie reviews as either **Positive** or
**Negative**.

The model is trained on the IMDB Movie Reviews Dataset containing 50,000
reviews and uses text preprocessing, feature extraction, and Naive Bayes
classification algorithms.

------------------------------------------------------------------------

## 🚀 Features

-   Text cleaning and preprocessing
-   Sentiment label encoding
-   Count Vectorization
-   TF-IDF Vectorization
-   Multinomial Naive Bayes Model
-   Bernoulli Naive Bayes Model
-   Model evaluation using:
    -   Accuracy Score
    -   Classification Report
    -   Confusion Matrix
-   Exploratory Data Analysis (EDA)

------------------------------------------------------------------------

## 📂 Dataset

**Dataset:** IMDB Movie Reviews Dataset

-   Total Reviews: 50,000
-   Positive Reviews: 25,000
-   Negative Reviews: 25,000

### Dataset Columns

  Column        Description
  ------------- ---------------------------
  `review`      Movie review text
  `sentiment`   Positive / Negative label

------------------------------------------------------------------------

## 🛠️ Technologies Used

-   Python
-   Pandas
-   NumPy
-   Matplotlib
-   Scikit-Learn
-   Natural Language Processing (NLP)
-   Google Colab

------------------------------------------------------------------------

## 📊 Data Preprocessing

The following preprocessing steps were applied:

1.  Convert text to lowercase.
2.  Remove punctuation.
3.  Clean review text.
4.  Convert sentiment labels:
    -   Positive → `1`
    -   Negative → `0`

------------------------------------------------------------------------

## 🔍 Exploratory Data Analysis

The project includes:

-   Dataset inspection
-   Sentiment distribution analysis
-   Review length analysis
-   Histogram visualization of review lengths

------------------------------------------------------------------------

## ⚙️ Model Building

### 1. CountVectorizer + Multinomial Naive Bayes

``` python
CountVectorizer(stop_words='english')
MultinomialNB()
```

**Accuracy: 85.97%**

### 2. TF-IDF + Bernoulli Naive Bayes

``` python
TfidfVectorizer()
BernoulliNB()
```

**Accuracy: 86.09%**

------------------------------------------------------------------------

## 📈 Performance Metrics

  Model                     Vectorization         Accuracy
  ------------------------- ----------------- ------------
  Multinomial Naive Bayes   CountVectorizer         85.97%
  Bernoulli Naive Bayes     TF-IDF              **86.09%**

**Best-performing model:** TF-IDF + Bernoulli Naive Bayes, based on the
reported accuracy.

### Evaluation Methods

-   Accuracy Score
-   Precision
-   Recall
-   F1-Score
-   Confusion Matrix

Example accuracy output:

``` text
Accuracy: 0.8609
```

------------------------------------------------------------------------

## 📁 Project Structure

``` text
IMDB-Sentiment-Analysis/
│
├── IMBD.ipynb
├── IMDB Dataset.csv
├── README.md
│
└── outputs/
    ├── confusion_matrix.png
    └── graphs.png
```

------------------------------------------------------------------------

## ▶️ How to Run

### 1. Clone the Repository

Replace `yourusername` with your GitHub username.

``` bash
git clone https://github.com/yourusername/IMDB-Sentiment-Analysis.git
cd IMDB-Sentiment-Analysis
```

### 2. Install Dependencies

``` bash
pip install pandas numpy matplotlib scikit-learn
```

### 3. Run the Notebook

``` bash
jupyter notebook IMBD.ipynb
```

Alternatively, open the notebook directly in Google Colab.

------------------------------------------------------------------------

## 🎯 Future Improvements

-   Experiment with Logistic Regression.
-   Try Random Forest and Support Vector Machine (SVM) classifiers.
-   Explore deep learning approaches such as LSTM.
-   Experiment with transformer models such as BERT.
-   Deploy the model using Streamlit or Flask.

------------------------------------------------------------------------

## 📚 Learning Outcomes

Through this project, I learned:

-   NLP fundamentals
-   Text preprocessing techniques
-   Feature extraction using CountVectorizer and TF-IDF
-   Naive Bayes classification
-   Model evaluation metrics
-   The end-to-end sentiment analysis workflow

------------------------------------------------------------------------

## 👨‍💻 Author

**Piyush Sharma**\
B.E. Computer Science Student \| Aspiring AI Engineer

-   **LinkedIn:**
    [linkedin.com/in/piyushsharma-ai](https://www.linkedin.com/in/piyushsharma-ai)
-   **GitHub:** [yourusername](https://github.com/yourusername)

------------------------------------------------------------------------

⭐ If you found this project useful, please give it a star!
