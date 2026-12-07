# Steam Review Sentiment Classification

Predicts whether a Steam game review **recommends** the game or not, using only the review text. Built with Python and scikit-learn as the final project for AIT 360: Text Mining & Natural Language Processing.

**Notebook:** [`Steam_Review_Analysis.ipynb`](Steam_Review_Analysis.ipynb) | **Rendered version with outputs:** [`Steam_Review_Analysis.html`](Steam_Review_Analysis.html)

## Overview
- **Data:** [Steam Reviews](https://www.kaggle.com/datasets/andrewmvd/steam-reviews) on Kaggle (about 6.4M reviews). I sampled 320,855 reviews and cleaned them to **95,055** (76,044 train / 19,011 test).
- **Task:** Binary classification, positive (recommended) vs. negative (not recommended). The classes are imbalanced (82% / 18%), so models were judged on macro F1 and negative-class performance, not accuracy alone.
- **Preprocessing:** removed missing text, "Early Access Review" placeholders, duplicates, and mostly non-English reviews; lowercased; removed URLs and punctuation; removed stopwords **but kept negation words** ("not", "never"); lemmatized.
- **Vectorization:** Bag of Words and TF-IDF, both with unigrams + bigrams (20,000 features).
- **Models:** Logistic Regression, Multinomial Naive Bayes, Linear SVM (6 combinations).

## Results
| Vectorizer | Model | Accuracy | Macro F1 | Negative F1 |
|---|---|---|---|---|
| BoW | Naive Bayes | 0.881 | **0.805** | 0.684 |
| TF-IDF | Logistic Regression | 0.869 | **0.805** | 0.693 |
| TF-IDF | Linear SVM | 0.867 | 0.796 | 0.675 |
| BoW | Logistic Regression | 0.868 | 0.794 | 0.671 |
| BoW | Linear SVM | 0.856 | 0.771 | 0.632 |
| TF-IDF | Naive Bayes | 0.875 | 0.719 | 0.509 |

Two combinations tied for the best macro F1 (0.805):

| Model | Negative precision | Negative recall |
|---|---|---|
| Naive Bayes + BoW | 0.65 | 0.72 |
| Logistic Regression + TF-IDF | 0.59 | 0.83 |

Naive Bayes was slightly more accurate, while Logistic Regression caught more negative reviews.

![Model comparison](images/model_comparison.png)
![Confusion matrices](images/confusion_matrices.png)

## Key findings
- **TF-IDF helped** Logistic Regression and Linear SVM, but **hurt Naive Bayes**, which then mostly predicted "positive" (negative F1 of only 0.509). Its high accuracy there was misleading.
- **Negation bigrams matter:** "not worth," "not recommend," and "not fun" are strongly negative, while "not bad" is positive. Keeping negation words during preprocessing paid off.
- **Negative reviews are longer** (median 22 vs. 15 words), and negativity varies widely by game (e.g., Nether 72%, Fallout 4 68%, vs. 18% overall).
- **Error analysis:** 1,579 test reviews (8.3%) were misclassified by *both* top models, mostly mixed opinions, sarcasm, and informal spelling such as "didnt" that bypassed negation handling.

![Top predictive words](images/top_predictive_words.png)

## Run it yourself
```bash
git clone https://github.com/jasonshelburne1/steam-review-sentiment-analysis.git
cd steam-review-sentiment-analysis
pip install -r requirements.txt
```
1. Download the dataset and place it at `data/steamReviews.csv` (see [`data/README.md`](data/README.md)).
2. Open `Steam_Review_Analysis.ipynb` in Jupyter and run all cells. NLTK data (stopwords, WordNet) downloads automatically on the first run.

To change the amount of data used, edit `SAMPLE_FRAC` (share of each chunk sampled) and `MAX_ROWS` (cap on modeling rows) in the notebook. Run time is about a few minutes on a laptop.

## Project structure
```
.
├── Steam_Review_Analysis.ipynb     # Full analysis notebook
├── Steam_Review_Analysis.html      # Notebook exported with outputs
├── requirements.txt
├── data/
│   └── README.md                   # How to download the dataset (CSV not included)
└── images/                         # Charts used in this README
```

## Limitations and future work
- The English filter is approximate, and informal spellings, misspellings, and Steam's censored text (♥ symbols) lose some signal.
- Bag-of-words models can't interpret sarcasm or mixed opinions, and results use a single train/test split.
- Next steps: word embeddings or a transformer (e.g., BERT), cross-validated hyperparameter tuning, oversampling or threshold tuning to improve negative recall, and better text normalization.

## Data source
Steam Reviews dataset, Kaggle: https://www.kaggle.com/datasets/andrewmvd/steam-reviews. The reviews were written by Steam users; please check the dataset page for its license and terms.

## Author
Jason Shelburne | [GitHub](https://github.com/jasonshelburne1) | [LinkedIn](https://www.linkedin.com/in/jason-s-31aa59450/)
