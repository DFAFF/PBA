# PBA
Tugas 1 PBA semester gasal 2025 / 5026221158


This is a sentiment analysis notebook pipeline using google play reviews in the pelni app (https://play.google.com/store/apps/details?id=id.co.pelni.superapp&hl=id) 
Run the notebook according to the order in the file name (1-5) , or run each notebooks independently using the required datasets file 

| No. | Notebook File           | Required Dataset          | Description                                                 |
| --- | ----------------------- | ------------------------- | ----------------------------------------------------------- |
| 1   | `1_ImportDataset.ipynb` | —                         | Load and inspect the raw dataset.                           |
| 2   | `2_Preprocessing.ipynb` | `raw_reviews.csv`         | Perform data cleaning and text preprocessing.               |
| 3   | `3_EDA.ipynb`           | `df_pelni_cleaned.csv`    | Conduct exploratory data analysis (EDA).                    |
| 4   | `4_POSNER.ipynb`        | `df_pelni_normalized.csv` | Perform POS tagging and Named Entity Recognition (NER).     |
| 5   | `5_BOW_TFIDF_SA.ipynb`  | `df_pelni_normalized.csv` | Apply Bag of Words (BoW) and TF-IDF for sentiment analysis with multiple models (LSVM,RF,LR,XGB). |


