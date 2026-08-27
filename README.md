# customer-churn-ann
# Customer Churn Prediction Using ANN

## Project Overview

This project predicts whether a bank customer is likely to churn using an Artificial Neural Network (ANN).

The project uses the **Churn Modelling** dataset and follows a complete machine learning workflow:

* Data loading
* Data exploration
* Data quality checking
* Exploratory Data Analysis
* Feature selection
* Train-test splitting
* One-Hot Encoding
* Feature scaling
* ANN model building
* Model training
* Model evaluation
* Confusion matrix analysis
* Classification report

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* TensorFlow / Keras
* Jupyter Notebook

## Model Architecture

The ANN contains:

```text
Input Layer
     ↓
Dense Layer — 32 neurons — ReLU
     ↓
Dense Layer — 16 neurons — ReLU
     ↓
Dense Layer — 8 neurons — ReLU
     ↓
Output Layer — 1 neuron — Sigmoid
```

## Preprocessing

Categorical variables:

* Geography
* Gender

are processed using **One-Hot Encoding**.

Numerical variables:

* CreditScore
* Age
* Tenure
* Balance
* EstimatedSalary

are standardized using **StandardScaler**.

## Evaluation

The model is evaluated using:

* Accuracy
* Precision
* Recall
* F1-score
* Confusion Matrix

A classification threshold of **0.30** is also explored to improve the model's ability to identify customers who are likely to churn.

## Project Files

| File                       | Description                 |
| -------------------------- | --------------------------- |
| `customer_churn_ann.ipynb` | Complete ANN implementation |
| `Churn_Modelling.csv`      | Dataset                     |
| `requirements.txt`         | Python dependencies         |
| `README.md`                | Project documentation       |

## How to Run

Clone the repository:

```bash
git clone YOUR_REPOSITORY_URL
```

Move into the project directory:

```bash
cd customer-churn-ann
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```text
customer_churn_ann.ipynb
```

and run the cells.

## Future Improvements

* Hyperparameter tuning
* Early stopping
* Dropout regularization
* Threshold optimization
* ROC-AUC analysis
* Precision-Recall curve
* Model deployment using Streamlit
* Save and load the trained ANN model
