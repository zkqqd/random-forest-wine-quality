# Wine Quality Prediction Using Random Forest

## Overview

This project explores the application of the Random Forest algorithm
to wine quality prediction using physicochemical properties.

The project focuses on data exploration, preprocessing, machine
learning implementation, and model evaluation.

A key objective is to explore the Random Forest algorithm and
compare its implementation with the Random Forest model provided
by Scikit-learn.

## Project Objectives

- Explore and understand the wine quality dataset.
- Perform exploratory data analysis (EDA).
- Clean and preprocess data for machine learning.
- Investigate relationships between physicochemical features
  and wine quality.
- Implement and evaluate the Random Forest algorithm.
- Compare the implementation with Scikit-learn's Random Forest.
- Analyze model performance and identify potential improvements.

## Technologies Used

- Python
- Jupyter Notebook
- Scikit-learn
- Data Analysis
- Machine Learning
- Random Forest

## Project Structure

```text
random-forest-wine-quality/
│
├── Dataset/
│   └── # Wine quality datasets
│
├── Source/
│   └── EDA_CLEANED/
│       └── Data_eda_cleaned.ipynb
│
└── README.md
```

## Methodology

### 1. Exploratory Data Analysis (EDA)

Explore the dataset to understand its structure, feature
distributions, and potential relationships.

Key activities include:

- Inspecting dataset characteristics.
- Examining missing values and duplicate records.
- Analyzing feature distributions.
- Investigating correlations between variables.
- Identifying potential outliers.

### 2. Data Preprocessing

Prepare the dataset for machine learning.

Preprocessing activities include:

- Removing duplicate records when appropriate.
- Selecting relevant features.
- Preparing training and testing datasets.

### 3. Random Forest Implementation

Explore the Random Forest algorithm and its underlying principles.

Random Forest is an ensemble learning method that combines
multiple decision trees to generate predictions.

The project investigates how Random Forest can be applied
to wine quality prediction.

### 4. Model Comparison

Compare the project's Random Forest implementation with
Scikit-learn's Random Forest model.

The comparison aims to examine:

- Predictive performance.
- Differences in implementation.
- Model behavior.
- Potential opportunities for optimization.

### 5. Model Evaluation

Evaluate model performance using metrics appropriate
to the prediction task.

The evaluation framework includes:

- Accuracy and F1-score for classification.
- Comparison of training and testing performance.

The final choice of metrics depends on how wine quality
prediction is formulated.

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/zkqqd/random-forest-wine-quality.git
cd random-forest-wine-quality
```

### 2. Set Up the Environment

Create a Python virtual environment:

```bash
python -m venv .venv
```

Activate the environment:

**Windows:**

```bash
.venv\Scripts\activate
```

**macOS / Linux:**

```bash
source .venv/bin/activate
```

### 3. Install Dependencies

Install the libraries required by the notebooks.

For example:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

Additional dependencies may be required depending on
the implementation.

### 4. Run the Notebook

Start Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```text
Source/EDA_CLEANED/Data_eda_cleaned.ipynb
```

Check dataset paths before executing the notebook.

## Results

This section is reserved for verified experimental results.

Future updates may include:

- Model evaluation metrics.
- Comparison between implementations.
- Feature importance analysis.
- Visualizations of prediction performance.
- Discussion of model limitations.

## Future Improvements

- Refine data preprocessing techniques.
- Explore hyperparameter tuning.
- Investigate feature selection.
- Perform cross-validation.
- Compare Random Forest with other machine learning algorithms.
- Improve documentation and experiment reproducibility.

## Contributors

- https://github.com/zkqqd
- https://github.com/Minhthu06-y

## Repository

[GitHub: random-forest-wine-quality](https://github.com/zkqqd/random-forest-wine-quality)
