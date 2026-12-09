# Dataset files

Run `01_web_scraping_sentiment_dataset.ipynb` to create the CSV datasets in the notebook's working directory:

- `data.csv` — raw scraped review text, rating, and review date
- `cleaned_data.csv` — cleaned text and tokenized/processed text
- `labeled_data.csv` — processed text plus rating-derived sentiment labels; this is the input for Experiment 2

Experiment 2 expects `labeled_data.csv` with at least these columns:

- `processed_text`
- `sentiment` (`-1` negative, `0` neutral, `1` positive)

The notebooks currently save outputs to their working directory. If you want them saved in this `data/` folder, update the output/input paths in the notebook cells accordingly.

The source notebook reports 991 extracted reviews. Review data may contain third-party content; check the source website's terms and applicable rules before redistributing a dataset. Consider sharing only the code and documenting how to recreate the dataset instead of committing the full review text.
