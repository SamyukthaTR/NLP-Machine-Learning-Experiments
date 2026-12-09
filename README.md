# NLP Sentiment Analysis: Review Scraping and Machine Learning

A two-experiment NLP project that collects customer reviews from a public review webpage, prepares a rating-labeled sentiment dataset, explores the text, and trains supervised machine-learning classifiers using TF-IDF features.

**Author:** Samyuktha T R  
**Program:** Integrated M.Sc. Data Science, Amrita Vishwa Vidyapeetham, Coimbatore

## Project Overview

This project demonstrates a text analytics workflow from data collection and preprocessing through model training, cross-validation, evaluation, and saving a prediction pipeline.

## Experiments

### Experiment 1 — Web Scraping for NLP: Building a Sentiment Analysis Dataset

Notebook: [`01_web_scraping_sentiment_dataset.ipynb`](01_web_scraping_sentiment_dataset.ipynb)

- Retrieves HTML from the SmartCustomer Etsy review page using Requests.
- Parses webpage content using BeautifulSoup.
- Extracts review text, rating, and review date across paginated pages.
- Removes duplicate review records.
- Cleans text by removing HTML, URLs, punctuation, and unnecessary characters.
- Tokenizes review text using NLTK.
- Removes English stopwords while preserving negation words.
- Assigns sentiment labels based on customer ratings.
- Performs exploratory analysis using sentiment distributions, frequent-word charts, and word clouds.

**Dataset:** 991 customer reviews collected across 78 pages.

### Sentiment Label Mapping

| Rating | Sentiment | Label |
|---|---|---:|
| 4–5 stars | Positive | 1 |
| 3 stars | Neutral | 0 |
| 1–2 stars | Negative | -1 |

**Recorded sentiment distribution:**

| Sentiment | Count |
|---|---:|
| Negative | 774 |
| Neutral | 47 |
| Positive | 170 |
| Total | 991 |

**Generated files:**

- `data.csv`
- `cleaned_data.csv`
- `labeled_data.csv`
- `sentiment_distribution.png`
- `top_word_frequencies.png`
- `wordcloud.png`

### Experiment 2 — Machine Learning for Sentiment Classification

Notebook: [`02_ml_sentiment_classification.ipynb`](02_ml_sentiment_classification.ipynb)

This experiment uses the labeled dataset generated in Experiment 1 to develop a multiclass sentiment classification system.

**Workflow:**

- Loads `labeled_data.csv`.
- Uses `processed_text` as input and `sentiment` as the target label.
- Splits the dataset into 75% training and 25% testing data using stratified sampling.
- Extracts text features using TF-IDF.
- Uses unigram and bigram representations with up to 10,000 features.
- Trains and compares eight machine learning classifiers.
- Performs hyperparameter tuning using stratified cross-validation.
- Selects the best model based on cross-validation Macro F1-score.
- Evaluates the selected model using accuracy, macro precision, macro recall, macro F1-score, classification report, and confusion matrix.
- Saves the trained TF-IDF and classifier pipeline using Joblib.
- Demonstrates sentiment prediction on a new review.

**Classifiers evaluated:**

1. Multinomial Naive Bayes
2. Complement Naive Bayes
3. Logistic Regression
4. Linear Support Vector Machine (SVM)
5. Ridge Classifier
6. SGD Classifier
7. Random Forest
8. Extra Trees

## Model Evaluation Results

The recorded experiment selected the **Ridge Classifier** based on its highest cross-validation Macro F1-score.

| Metric | Score |
|---|---:|
| Cross-validation Macro F1 | 0.5746 |
| Test Accuracy | 0.8871 |
| Test Macro Precision | 0.5779 |
| Test Macro Recall | 0.5708 |
| Test Macro F1 | 0.5727 |

The results demonstrate the importance of evaluating multiclass sentiment models using macro-averaged metrics in addition to accuracy.

**Generated files:**

- `model_performance.csv`
- `model_performance.png`
- `confusion_matrix.png`
- `best_sentiment_model.joblib`

## Technologies Used

- Python
- Pandas
- NumPy
- Requests
- BeautifulSoup
- NLTK
- Matplotlib
- Seaborn
- WordCloud
- Scikit-learn
- TF-IDF
- Joblib
- Jupyter Notebook

## Repository Structure

```text
NLP-Sentiment-Analysis/
│
├── 01_web_scraping_sentiment_dataset.ipynb
├── 02_ml_sentiment_classification.ipynb
├── README.md
├── requirements.txt
├── .gitignore
│
├── data/
│   └── README.md
│
└── results/
    └── README.md
```

## How to Run

**1. Clone the repository**

```bash
git clone https://github.com/SamyukthaTR/NLP-Sentiment-Analysis-.git
cd NLP-Sentiment-Analysis-
```

**2. Create a virtual environment**

```bash
python -m venv .venv
```

Activate it on Windows:

```bash
.venv\Scripts\activate
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

**4. Launch Jupyter Notebook**

```bash
jupyter notebook
```

**5. Run Experiment 1**

Open `01_web_scraping_sentiment_dataset.ipynb` and execute all cells in order.

This notebook generates the raw, cleaned, and labeled datasets.

**6. Run Experiment 2**

Open `02_ml_sentiment_classification.ipynb` and execute all cells in order.

Ensure `labeled_data.csv` is available in the notebook's working directory.

The second notebook generates model evaluation results, visualizations, and a saved classification pipeline.

## Limitations

- Sentiment labels are inferred from star ratings and may not accurately represent the emotional tone of review text.
- The dataset is imbalanced, particularly for the neutral sentiment class.
- The recorded classification report shows that the selected model did not identify the neutral class in the held-out test split.
- The results reflect the collected dataset and do not establish generalization to other websites, products, or domains.
- Web scraping and redistribution of third-party review content should comply with the source website's terms and applicable data-use rules.

## Skills Demonstrated

Web Scraping · HTML Parsing · Data Cleaning · NLP Preprocessing · Exploratory Data Analysis · TF-IDF · Machine Learning · Scikit-learn Pipelines · Stratified Cross-Validation · Hyperparameter Tuning · Multiclass Classification · Model Evaluation · Model Serialization

---

**Developed as part of NLP experimentation and practical Data Science learning.**
