# SMS Spam Detection Using Machine Learning

## Project Overview
This project uses Natural Language Processing (NLP) and Machine Learning to classify SMS messages as **Spam** or **Ham (Legitimate)**.

The SMS Spam Collection dataset contains more than 5,500 labeled messages, with approximately 13% spam messages.

## Objectives
- Detect spam and legitimate SMS messages.
- Perform text preprocessing and cleaning.
- Convert text into numerical features using TF-IDF.
- Train and compare Machine Learning models.
- Evaluate model performance using classification metrics.
- Build a reusable SMS prediction system.

## Dataset
**Dataset:** SMS Spam Collection

**Source:** [Kaggle – SMS Spam Collection Dataset](https://www.kaggle.com/datasets/uciml/sms-spam-collection-dataset)

**Features:**
- `label`: Spam or Ham
- `message`: SMS text

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- NLTK
- Scikit-learn
- TF-IDF Vectorizer
- Jupyter Notebook
- Joblib

## Machine Learning Algorithms
1. Multinomial Naive Bayes
2. Logistic Regression

## Project Workflow
1. Dataset loading
2. Data inspection and cleaning
3. Exploratory Data Analysis (EDA)
4. Text preprocessing
5. Label encoding
6. Train-test splitting
7. TF-IDF feature extraction
8. Model training
9. Model evaluation
10. SMS spam prediction
11. Model saving

## Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

## Project Structure

```text
SMS-Spam-Detection/
│
├── dataset/
│   └── spam.csv
│
├── notebooks/
│   └── spam_detection.ipynb
│
├── src/
│   └── train.py
│
├── requirements.txt
├── README.md
└── spam_detection_model.pkl
```

## Installation

Clone the repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## How to Run

Open the Jupyter Notebook:

```bash
jupyter notebook
```

Run the notebook cells sequentially to preprocess the data, train models, evaluate performance, and test SMS predictions.

## Model Performance

Actual model results will be added after training.

| Metric | Naive Bayes | Logistic Regression |
|---|---|---|
| Accuracy | To be updated | To be updated |
| Precision | To be updated | To be updated |
| Recall | To be updated | To be updated |
| F1-score | To be updated | To be updated |

## Sample Predictions

| SMS Message | Expected Category |
|---|---|
| Congratulations! You won a free prize. | Spam |
| Hey, are you coming tomorrow? | Ham |
| Claim your free cash reward now! | Spam |
| Meeting starts at 10 AM. | Ham |

## Future Improvements
- Develop a Flask web application.
- Add real-time SMS classification.
- Improve model performance through hyperparameter tuning.
- Explore additional NLP techniques.

## Author
Data Science and Machine Learning Project

---

**Note:** Model performance values will be updated after actual evaluation.
