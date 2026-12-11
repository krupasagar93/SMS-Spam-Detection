# SMS Spam Detection | Machine Learning & NLP

## Project Overview
This project uses Natural Language Processing (NLP) and machine learning to classify SMS messages as Spam or Ham (legitimate messages). It applies text preprocessing, TF-IDF feature extraction, and classification algorithms to identify unwanted messages.

## Objectives
- Analyze and understand SMS message patterns.
- Clean and preprocess text data.
- Convert text into numerical features using TF-IDF.
- Train and compare machine learning classification models.
- Evaluate model performance using classification metrics.
- Predict whether new SMS messages are Spam or Ham.

## Dataset
**Dataset:** SMS Spam Collection

- Original records: 5,572
- Records after duplicate removal: 5,169
- Ham messages: 4,516
- Spam messages: 653
- Training records: 4,135
- Testing records: 1,034

## Technologies Used
- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- NLTK
- Scikit-learn
- TF-IDF
- Joblib

## Project Workflow
1. Data loading and inspection
2. Data cleaning and duplicate removal
3. Exploratory Data Analysis (EDA)
4. Text preprocessing and stopword removal
5. Label encoding (Ham = 0, Spam = 1)
6. Stratified train-test splitting (80:20)
7. TF-IDF feature extraction with 5,000 features
8. Model training and comparison
9. Model evaluation
10. Prediction on new SMS messages
11. Model saving using Joblib

## Machine Learning Models
Two classification algorithms were implemented:

1. Multinomial Naive Bayes
2. Logistic Regression

## Model Performance

The following results were obtained on the held-out test dataset of 1,034 messages.

| Evaluation Metric | Naive Bayes | Logistic Regression |
|---|---:|---:|
| Accuracy | 96.62% | 95.94% |
| Precision | 98.98% | 98.90% |
| Recall | 74.05% | 68.70% |
| F1-score | 84.72% | 81.08% |

### Best Performing Model
**Multinomial Naive Bayes**

- Accuracy: 96.62%
- Precision: 98.98%
- Recall: 74.05%
- F1-score: 84.72%

Naive Bayes achieved better overall results than Logistic Regression on the test dataset, particularly in recall and F1-score.

## Prediction Examples

| SMS Message | Prediction |
|---|---|
| Congratulations! You won a free iPhone. Claim now! | Spam |
| Hey, are you coming to college tomorrow? | Ham |
| URGENT! Your bank account is blocked. Click this link now! | Spam |
| Meeting postponed to 5 PM. Please inform everyone. | Ham |
| FREE entry in a weekly competition. Text WIN now! | Spam |

## Model Saving
The trained Naive Bayes pipeline was saved using Joblib as:

`spam_detection_model.pkl`

The saved pipeline includes TF-IDF vectorization and the trained classifier.

## How to Run the Project

1. Clone this repository.
2. Install dependencies:

   `pip install -r requirements.txt`

3. Download the SMS Spam Collection dataset.
4. Place the dataset in the appropriate local data folder.
5. Open the Jupyter Notebook.
6. Run all cells to train, evaluate, and test the model.

## Limitations
- The dataset contains an imbalance between Ham and Spam messages.
- The model may not recognize new spam patterns or unfamiliar language.
- Performance may change when tested on messages from different sources or time periods.
- Recall of 74.05% means some spam messages were missed.

## Future Improvements
- Improve spam detection recall.
- Experiment with n-gram TF-IDF features.
- Apply hyperparameter tuning.
- Explore advanced NLP models such as BERT.
- Deploy the model using Flask.

## Author
Data Science | Machine Learning | Natural Language Processing
