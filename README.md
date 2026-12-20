# Sentiment Analysis

A machine learning project that analyzes social media text and predicts its sentiment.

The notebook explores the dataset, cleans text, converts it into TF-IDF features, and trains and compares four classifiers:
- Logistic Regression
- Multinomial Naive Bayes
- Linear SVC
- Random Forest

The best-performing model is selected and evaluated. Example predictions are also tested using new text.

## Files

- `Sentimental_Analysis.ipynb` — data exploration, preprocessing, model training, evaluation, and testing.
- `best_model.pkl` — saved best-performing sentiment classifier.
- `tfidf_vectorizer.pkl` — saved TF-IDF vectorizer used to prepare text for the model.

## Dataset

The notebook uses the [Social Media Sentiments Analysis dataset on Kaggle](https://www.kaggle.com/datasets/kashishparmar02/social-media-sentiments-analysis-dataset).
