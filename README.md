# Spam Filtering using Logistic Regression

A beginner-friendly machine learning project that classifies text messages as **Spam** or **Not Spam (Ham)** using Logistic Regression.

## Project Overview

This project uses the SMS Spam Collection dataset to train a binary classification model.

### Workflow
1. Load the dataset
2. Clean and encode the labels
3. Split data into training and testing sets
4. Convert message text into numerical features using `CountVectorizer`
5. Train a Logistic Regression classifier
6. Evaluate using accuracy, precision, recall, F1-score, and a confusion matrix
7. Predict whether a new message is spam or not spam

## Technologies Used
- Python
- Pandas
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

## Dataset

Download the **SMS Spam Collection** dataset from the UCI Machine Learning Repository:

https://archive.ics.uci.edu/dataset/228/sms+spam+collection

Extract the dataset. The original data file is usually named `SMSSpamCollection`.

Place it in the same folder as the notebook, or inside a folder named `spam.csv`:

```text
SpamFiltering_GitHub/
├── SpamFiltering_LogisticRegression.ipynb
├── README.md
├── requirements.txt
├── .gitignore
└── spam.csv/
    └── SMSSpamCollection
```

The notebook checks these common locations automatically.

**Dataset note:** The dataset is not included in this ZIP. Download it from the UCI link above. The `.gitignore` excludes the dataset from Git uploads.

## Installation

Open a terminal in the project folder and run:

```bash
python -m pip install -r requirements.txt
```

## Run the Project

1. Open `SpamFiltering_LogisticRegression.ipynb` in VS Code or Jupyter Notebook.
2. Place the dataset as described above.
3. Run each cell in order using **Shift + Enter**.

## Model Details
- **Algorithm:** Logistic Regression
- **Feature extraction:** CountVectorizer
- **Task:** Binary text classification

Labels are encoded as:
- `ham` → `0` (Not Spam)
- `spam` → `1` (Spam)

## Evaluation Metrics
- **Accuracy:** Overall percentage of correct predictions.
- **Precision:** Of messages predicted as spam, how many are actually spam.
- **Recall:** Of actual spam messages, how many the model identifies.
- **F1-score:** Balance between precision and recall.
- **Confusion Matrix:** Shows correct and incorrect predictions for both classes.

## Cost of Errors
- **False Positive:** A genuine message is incorrectly classified as spam.
- **False Negative:** A spam message is incorrectly classified as genuine.

Precision matters for spam filtering because genuine messages should not be incorrectly sent to the spam folder.

## Sample Prediction
The notebook tests a sample message such as:

> Congratulations! You have won a free prize. Claim now!

The model predicts `SPAM` or `NOT SPAM` and displays an estimated spam probability.

## Limitations
- This is an educational project using a relatively small SMS dataset.
- The model may make mistakes on new messages or different writing styles.
- Word-count features do not fully understand message meaning or context.
- Evaluation results depend on the dataset and train/test split.

## Author
Created as a beginner Machine Learning project for learning text classification.
