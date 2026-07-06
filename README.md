# House Price Prediction using Linear Regression

## Project Overview

This project predicts house prices using the Linear Regression algorithm from Scikit-learn. The model is trained on selected housing features and evaluated using the R² Score.


## Dataset

The project uses the House Prices: Advanced Regression Techniques dataset.

Target Variable:
- SalePrice

Features Used:
- GrLivArea
- BedroomAbvGr
- FullBath

## Machine Learning Algorithm

- Linear Regression

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Workflow

1. Import libraries
2. Load the dataset
3. Explore the dataset
4. Select input features and target variable
5. Split the data into training and testing sets
6. Train the Linear Regression model
7. Predict house prices
8. Evaluate the model using R² Score

## Model Performance

- R² Score: **0.6341**

## How to Run

1. Clone the repository

```bash
git clone https://github.com/08navneetkaur/SCT_ML_1.git
```

2. Install the required libraries

```bash
pip install -r requirements.txt
```

3. Open the notebook

```text
House_Price_Prediction.ipynb
```

4. Run all cells.


## Project Structure

```text
Task_01_House_Price_Prediction/
│
├── House_Price_Prediction.ipynb
├── train.csv
├── test.csv
├── sample_submission.csv
├── data_description.txt
├── README.md
├── requirements.txt
└── .gitignore
```

## Key Learning

- Learned how to build a Linear Regression model.
- Understood the difference between training and testing datasets.
- Learned how to make predictions using unseen data.
- Evaluated the model using the R² Score.
- Practiced organizing an ML project for GitHub.
