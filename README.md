# 🧠 Natural Language Processing (NLP) Projects

A collection of hands-on NLP projects built from scratch using Python — covering everything from basic text processing to spam detection and sentiment analysis.

---

## 📁 Projects Overview

### 1. Tokenization
Breaking raw text into tokens (words, sentences, subwords) — the first and most fundamental step in any NLP pipeline.

**Concepts covered:**
- Word tokenization
- Sentence tokenization
- Stopword removal

---

### 2. Spam vs Ham Classifier
A binary text classifier that detects whether an SMS message is spam or legitimate (ham).

**Techniques used:**
- Text preprocessing & cleaning
- Bag of Words / TF-IDF vectorization
- Naive Bayes / ML classifier
- Model evaluation (accuracy, precision, recall)

---

### 3. Spam vs Ham with Word2Vec
Same spam detection task but using **Word2Vec embeddings** to represent words as dense vectors that capture semantic meaning.

**Why Word2Vec?**
- Words with similar meanings have similar vector representations
- Captures context better than simple Bag of Words

---

### 4. Sentiment Analysis
Classifying product/movie reviews as **positive** or **negative** using real-world review data.

**Concepts covered:**
- Text cleaning & preprocessing
- Feature extraction
- Sentiment classification
- Model evaluation

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| Python | Core language |
| NLTK | Tokenization, stopwords |
| Scikit-learn | ML models, TF-IDF |
| Gensim | Word2Vec embeddings |
| Pandas | Data handling |
| Matplotlib | Visualization |
| Jupyter Notebook | Development environment |

---

## 📂 File Structure

```
NLP/
├── tokenization.ipynb          ← Text tokenization basics
├── dataset.ipynb               ← Dataset exploration & EDA
├── ham_spam.ipynb              ← Spam classifier (TF-IDF)
├── ham_spam_word2vec.ipynb     ← Spam classifier (Word2Vec)
├── sentiment.ipynb             ← Sentiment analysis
├── reviews.csv                 ← Reviews dataset
└── s.csv                       ← SMS spam dataset
```

---

## 🚀 How to Run

```bash
# Clone the repo
git clone https://github.com/Rohith45-web/NLP.git
cd NLP

# Install dependencies
pip install nltk scikit-learn gensim pandas matplotlib jupyter

# Launch Jupyter
jupyter notebook
```

---

## 📌 Key Learnings

- How raw text is cleaned and converted into a format ML models can understand
- The difference between frequency-based (TF-IDF) and meaning-based (Word2Vec) text representations
- How context matters in language — the same word can carry different meaning depending on where it appears
- Building and evaluating text classifiers on real-world datasets

---

## 👤 Author

**Rohith Oleti**
- GitHub: [Rohith45-web](https://github.com/Rohith45-web)
- LinkedIn: [rohith-oleti-468a23318](https://www.linkedin.com/in/rohith-oleti-468a23318)
