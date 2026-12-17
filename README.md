# Tweet sentiment: word list or trained model?

Compares two ways of telling whether a tweet is positive or negative, on 10,278 labelled tweets from Kaggle.

| Method | Weighted F1 |
|---|---|
| VADER (word list, no training) | 0.87 |
| Logistic regression (trained on labelled tweets) | 0.97 |

The trained model is clearly better. VADER needs no training, so it was used for the last part: tweets are read from the
file in small batches, as if they were arriving live, and a chart follows the mood over time.

**Skills shown:** PySpark, text cleaning, NLP, model comparison.

## Good to know

- The live part is a **simulation** from a file. Access to the Twitter API was closed to the project.
- The notebook contains the cleaning, VADER and the simulation. The logistic regression is described in the report.

Report: [`RapportProjetSentiment.pdf`](RapportProjetSentiment.pdf). Notebook: `Sentiment_Analysis_Spark_v2.ipynb`.

Individual project, data mining course, University of Rijeka (Croatia), 2024-2025.
