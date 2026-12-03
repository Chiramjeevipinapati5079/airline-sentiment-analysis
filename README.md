Airline Customer Sentiment Analysis Using NLP and Machine Learning

1. Project Overview

This project focuses on analyzing customer opinions about airlines using Natural Language Processing (NLP) and Machine Learning techniques. The objective is to classify airline-related customer tweets into three sentiment categories: Positive, Negative, and Neutral.

The project uses text preprocessing, TF-IDF feature extraction, and machine learning classification algorithms to identify customer sentiment and evaluate model performance.

2. Objectives

Analyze customer feedback about different airlines.

Clean and preprocess raw Twitter text.

Convert text data into numerical features using TF-IDF.

Build and evaluate multiple machine learning models.

Identify the best-performing sentiment classification model.

Predict sentiment for new customer reviews.

3. Dataset

Dataset: Twitter US Airline Sentiment

Source: Kaggle – Twitter Airline Sentiment Dataset

The original dataset contains 14,640 records and 15 columns. This project uses two important columns:

text: Customer tweet or feedback.

airline_sentiment: Sentiment label (positive, negative, or neutral).

Sentiment Distribution

Sentiment

Number of Records

Negative

9,178

Neutral

3,099

Positive

2,363

Total

14,640

4. Technologies Used

Python

Pandas and NumPy

NLTK

Scikit-learn

Matplotlib and Seaborn

Jupyter Notebook

TF-IDF Vectorization

Natural Language Processing (NLP)

5. Project Workflow

Load the airline sentiment dataset.

Explore the dataset and examine sentiment distribution.

Select relevant columns and check missing values.

Clean text by removing URLs, mentions, punctuation, and unnecessary characters.

Apply tokenization, stopword removal, and lemmatization.

Convert text into numerical features using TF-IDF.

Split the dataset into training and testing sets using an 80:20 ratio.

Train three machine learning classification models.

Evaluate model performance using accuracy, precision, recall, and F1-score.

Select the best-performing model and predict sentiment for new reviews.

6. Machine Learning Algorithms

The following algorithms were implemented:

Multinomial Naive Bayes: A probabilistic classification algorithm commonly used for text classification.

Logistic Regression: A supervised learning algorithm used to classify text into sentiment categories.

Linear Support Vector Machine (SVM): A classification algorithm that identifies decision boundaries between sentiment categories.

7. Model Performance

The models were evaluated using the test dataset containing 2,928 records.

Model

Accuracy

Weighted Precision

Weighted Recall

Weighted F1-Score

Naive Bayes

71.45%

73.71%

71.45%

65.67%

Logistic Regression

75.96%

78.33%

75.96%

76.72%

Linear SVM

76.71%

76.92%

76.71%

76.77%

Linear SVM achieved the highest accuracy and weighted F1-score among the three models. Therefore, it was selected as the best-performing model for this project.

8. Sample Predictions

The selected Linear SVM model was tested using new customer reviews.

Customer Review

Predicted Sentiment

The flight was excellent and the staff were very helpful.

Positive

My flight was delayed and the customer service was terrible.

Negative

The flight experience was average.

Negative

The third example shows that the model can sometimes misclassify neutral or ambiguous statements.

9. Project Structure

airline-sentiment-analysis/
│
├── src/
│   └── sentiment_analysis.py
│
├── notebooks/
│   └── airline_sentiment_analysis.ipynb
│
├── results/
│   ├── sentiment_model_comparison.csv
│   ├── preprocessed_reviews.csv
│   ├── classification reports
│   └── evaluation charts
│
├── README.md
├── requirements.txt
└── .gitignore

The results/ directory is generated when the analysis script runs.

10. Installation and Execution

Step 1: Clone the Repository

git clone https://github.com/YOUR-USERNAME/airline-sentiment-analysis.git

Step 2: Navigate to the Project Folder

cd airline-sentiment-analysis

Step 3: Install Required Libraries

pip install -r requirements.txt

Step 4: Download the Dataset

Download Tweets.csv from the Kaggle dataset link provided above.

Place the downloaded file in the project root directory or inside a data/ folder, according to the input path configured in the Python script.

Step 5: Run the Project

python src/sentiment_analysis.py

Alternatively, open and execute the Jupyter Notebook:

jupyter notebook notebooks/airline_sentiment_analysis.ipynb

11. Results and Findings

The experimental results show that machine learning algorithms can effectively classify airline customer feedback using NLP and TF-IDF features. Linear SVM achieved the highest accuracy of 76.71% and weighted F1-score of 76.77%.

The results also indicate that identifying neutral sentiment is more challenging because neutral customer statements can contain words that resemble positive or negative opinions.

12. Limitations

The dataset contains more negative reviews than positive and neutral reviews.

Informal language, spelling mistakes, and ambiguous expressions can affect classification.

The models use TF-IDF features and do not fully understand the context of sentences.

The dataset represents a particular collection of airline-related tweets and may not represent all airline customers.

13. Future Enhancements

Experiment with advanced models such as LSTM, BERT, and other transformer-based architectures.

Improve neutral sentiment classification.

Apply hyperparameter tuning and cross-validation.

Develop a web application for real-time sentiment prediction.

Analyze customer feedback for individual airlines.

14. Conclusion

This project demonstrates how Natural Language Processing and Machine Learning can be applied to airline customer sentiment analysis. Three classification algorithms were implemented and compared. Linear SVM achieved the best overall performance based on accuracy and weighted F1-score. The project provides a foundation for understanding customer opinions and supporting data-driven improvements in airline services.

15. Author

Project: Airline Customer Sentiment Analysis Using NLP and Machine Learning
Language: Python
Domain: Natural Language Processing and Machine Learning
