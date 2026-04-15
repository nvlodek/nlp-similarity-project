# NLP Text Similarity Project
**UMSL CMP SCI 4300/5300 | Noah Vlodek | October 2024**

## Overview
This project explores the problem of finding text similarity between thousands of essay pairs using three different NLP methods. The dataset used is the [Automated Essay Scoring 2.0 dataset](https://www.kaggle.com/competitions/learning-agency-lab-automated-essay-scoring-2/rules) from Kaggle, containing approximately 24,000 student essays.

---

## Methods

### Method 1: Word Frequency-Based Cosine Similarity
Converts essays into word count vectors using `CountVectorizer` (sklearn), then computes cosine similarity between all pairs. Finds the top 10 most similar essay pairs.
- **Runtime:** ~4 minutes
- **Library:** `sklearn`

### Method 2: Gensim + TF-IDF Semantic Similarity
Uses `Gensim` with TF-IDF weighting and topic modeling to find semantically similar essays. Preprocessing includes stop word removal, tokenization, and lemmatization via `NLTK`.
- **Runtime:** ~2.5 minutes
- **Libraries:** `gensim`, `nltk`, `spaCy`

### Method 3: Jaccard Similarity
Computes similarity as the ratio of shared words (intersection) to total unique words (union) across essay pairs. Uses a compressed sparse matrix (CSR) for memory efficiency.
- **Runtime:** ~15–20 seconds
- **Library:** `sklearn`, `scipy`

---

## Results Summary

| Method | Top Similarity Score | Runtime |
|---|---|---|
| Cosine Similarity | 0.9691 | ~4 min |
| Gensim TF-IDF | 0.8059 | ~2.5 min |
| Jaccard Similarity | 0.6074 | ~15-20 sec |

---

## Dataset
Download the dataset from Kaggle (not included in this repo due to size):
https://www.kaggle.com/competitions/learning-agency-lab-automated-essay-scoring-2

Once downloaded, place `train.csv` in the root project directory.

---

## Requirements
```
pip install sklearn gensim nltk spacy scipy pandas numpy
```

---

## Report
The full project report is available as `report.pdf` in this repository.

---

## Sources & References
- [Gensim Documentation](https://radimrehurek.com/gensim/intro.html)
- [NLTK WordNetLemmatizer](https://www.nltk.org/api/nltk.stem.WordNetLemmatizer.html)
- [Copyleaks Text Compare](https://app.copyleaks.com/text-compare)
- [Jaccard Similarity in NLP](https://studymachinelearning.com/jaccard-similarity-text-similarity-metric-in-nlp/)
- [CountVectorizer Basics](https://towardsdatascience.com/basics-of-countvectorizer-e26677900f9c)
