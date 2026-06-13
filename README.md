# Building Your First End-to-End Machine Learning Pipeline

This repository contains the workshop materials for **Building Your First End-To-End Machine Learning Pipeline**, a beginner-friendly machine learning workshop created for **LingHacks VII**.

[LingHacks VII](https://www.linghacks.tech/programs/linghacks-vii) is a virtual computational linguistics hackathon for high school students. This workshop is designed for students who are new to machine learning and want to understand how a real ML project flows from raw data to evaluated predictions.

## Workshop Goal

By the end of this workshop, you will understand the basic workflow of an end-to-end machine learning project:

1. Load a dataset
2. Understand the prediction problem
3. Explore the data
4. Handle missing values
5. Create simple engineered features
6. Split data into training and test sets
7. Preprocess numerical and categorical features
8. Train a baseline model
9. Train and compare multiple machine learning models
10. Evaluate results using accuracy, classification reports, and confusion matrices
11. Use a trained model to make a prediction on a new example

## Dataset

We use the **Palmer Penguins** dataset, a beginner-friendly dataset containing measurements for three penguin species: Adelie, Chinstrap, and Gentoo.

Each row represents one penguin, and the goal is to predict the penguin's species using features such as:

- island
- bill length
- bill depth
- flipper length
- body mass
- sex

The dataset is loaded directly through the `seaborn` Python library, so no Kaggle account or manual dataset download is required.

## Notebooks

### 1. Student Starter Notebook

Use this notebook if you want to follow along during the workshop.

[Open Student Starter Notebook in Colab](https://colab.research.google.com/github/trulyness/ml-pipeline-workshop/blob/main/notebooks/01_student_starter.ipynb)

### 2. Completed Solution Notebook

Use this notebook after the workshop to review the full solution.

[Open Completed Solution Notebook in Colab](https://colab.research.google.com/github/trulyness/ml-pipeline-workshop/blob/main/notebooks/02_completed_solution.ipynb)

## Running Locally

For most students, opening the notebooks in Google Colab is the easiest option.

You can also run the notebooks locally if you already have Python and Jupyter installed:

```bash
git clone https://github.com/trulyness/ml-pipeline-workshop.git
cd ml-pipeline-workshop
pip install -r requirements.txt
jupyter notebook
```

## Libraries Used

This workshop uses:

- [pandas](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.html) for working with tabular data
- [NumPy](https://numpy.org/doc/2.4/reference/module_structure.html) for numerical operations
- [seaborn](https://seaborn.pydata.org/generated/seaborn.objects.Plot.html) and matplotlib for visualization
- [scikit-learn](https://scikit-learn.org/stable/api/index.html) for preprocessing, machine learning models, pipelines, and evaluation metrics

## Topics Covered

- Supervised learning
- Classification
- Features and target variables
- Exploratory Data Analysis
- Missing value handling
- Feature engineering
- Train/test split
- Overfitting and underfitting
- Preprocessing pipelines
- One-hot encoding
- Scaling numeric features
- Baseline models
- Logistic Regression
- Decision Trees
- Random Forests
- Accuracy, precision, recall, and F1-score
- Confusion matrices
- Feature importance
- Making predictions on new data

## Optional Extensions

After the workshop, you can try:

- Removing the engineered features and comparing results
- Using only numeric features
- Trying a different model
- Tuning hyperparameters
- Using cross-validation
- Saving the trained model
- Building a small Streamlit app
- Applying the same workflow to a cybersecurity or NLP dataset
- Trying a noisier dataset where models do not get perfect accuracy

## About the Workshop

This workshop was created for **LingHacks VII**, a virtual computational linguistics hackathon for high school students.

Workshop: **Building Your First End-To-End Machine Learning Pipeline**  
Instructor: **Vedangi Mukadam**
