# Customer Personality Analysis: Spending Patterns and Campaign Response Prediction

This project was created for CSCI 411/CIS 611 Data Science Programming and Visualization. It uses the Kaggle **Customer Personality Analysis** dataset to explore customer spending patterns and build simple models that predict marketing campaign response.

## Dataset Source

Dataset: Kaggle Customer Personality Analysis  
Link: https://www.kaggle.com/datasets/imakash3011/customer-personality-analysis

The dataset is not included automatically from Kaggle. Download it manually and place the file in the same folder as the notebook.

Required file name:

```text
marketing_campaign.csv
```

The Kaggle file is usually tab-separated, so the notebook loads it with `sep="\t"`.

## How to Install Requirements

From this project folder, run:

```bash
pip install -r requirements.txt
```

If you use a virtual environment, activate it before installing the requirements.

## How to Run the Notebook

1. Download `marketing_campaign.csv` from Kaggle.
2. Place `marketing_campaign.csv` in this same folder.
3. Install the requirements.
4. Start Jupyter:

```bash
jupyter notebook
```

5. Open `customer_personality_analysis.ipynb`.
6. Run the notebook from top to bottom.

## Project Summary

The notebook follows the data science lifecycle:

1. Understand the problem
2. Collect data
3. Clean and process data
4. Explore data with descriptive statistics and visualizations
5. Run inferential statistical tests
6. Build introductory supervised machine learning models
7. Interpret and communicate findings

The analysis investigates demographics, income, spending, purchase channels, and campaign response. The machine learning section compares Logistic Regression and a Decision Tree Classifier for predicting whether a customer responded to the most recent campaign.
