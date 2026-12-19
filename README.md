# Review Sentiment Analysis

KNIME workflows that work out whether store reviews are positive or negative, and which topics they talk about.

## Workflows
| File | What it does |
|---|---|
| `sentiment_analysis.knwf` | Compares Decision Tree, Random Forest and XGBoost models |
| `sentiment_analysis_cross_validation.knwf` | Tests an XGBoost model with cross-validation |
| `topic_modelling.knwf` | Finds common topics and shows them in charts and a tag cloud |

The text is cleaned, stemmed and turned into TF-IDF scores. SMOTE balances the positive and negative reviews before training.

## Tools used
KNIME Analytics Platform with the Text Processing and XGBoost extensions

## How to run it
1. In KNIME, choose **File > Import KNIME Workflow** and pick a file from `workflows`.
2. Add your own review data, which isn't included. It needs the columns `reviewer_id`, `store_address`, `review_time`, `review` and `rating`. For the topic workflow, use an Excel file with a sheet named `reviews`.
3. Open the reader nodes and point them to your data, and to `data/stopwords.txt` where a stop word list is needed.
4. Run the workflow.

## About
Made by Darrek Poh in July and August 2023.
