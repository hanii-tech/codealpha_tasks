# CodeAlpha Data Science Internship Projects

<p align="center">
  <img src="image.png" alt="CodeAlpha internship projects" width="700">
</p>

This repository contains three data science and machine learning projects completed during the **CodeAlpha Data Science Internship**.

## Projects

| Task | Project | Area |
|---|---|---|
| 1 | [Iris Flower Classification](./CodeAlpha_Iris_Flower_Classification/) | Classification |
| 2 | [Unemployment Analysis](./CodeAlpha_Unemployment_Analysis/) | Data Analysis |
| 3 | [Car Price Prediction](./CodeAlpha_Car_Price_Prediction/) | Regression |

## Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## 1. Iris Flower Classification

### Overview

A supervised machine learning project that classifies Iris flowers as **Setosa**, **Versicolor**, or **Virginica** using sepal and petal measurements.

### Dataset

- 150 samples
- 50 samples per species
- Features: sepal length, sepal width, petal length, and petal width
- Target: species

### Workflow

- Loaded and explored the dataset
- Checked for missing values and duplicates
- Performed exploratory data analysis
- Split the data into training and testing sets
- Trained a Decision Tree Classifier
- Generated predictions and evaluated model performance

### Model and Evaluation

- **Model:** Decision Tree Classifier
- **Train/Test split:** 80% / 20%
- **Test accuracy:** 100%
- **Metrics:** accuracy, precision, recall, F1-score, and confusion matrix

### Conclusion

The model correctly classified all test samples and demonstrates the fundamentals of supervised classification.

---

## 2. Unemployment Analysis

### Overview

An analysis of unemployment trends in India, including regional differences, urban-rural comparisons, labour participation, and the impact of COVID-19.

### Dataset

- Source file: `Unemployment in India.csv`
- Period: May 2019 to June 2020
- 740 valid records after cleaning
- Key fields: region, date, unemployment rate, employed population, labour participation rate, and area

### Data Cleaning

- Removed whitespace from column names
- Converted dates to datetime format
- Removed empty rows
- Reset the dataframe index
- Standardized categorical values
- Checked for missing values

### Analysis

- Overall monthly unemployment trend
- Regional unemployment comparison
- Urban versus rural unemployment
- Labour participation analysis
- Pre-COVID versus COVID period comparison

### Key Results

| Area | Average Unemployment |
|---|---:|
| Rural | 10.32% |
| Urban | 13.17% |

| Period | Average Unemployment |
|---|---:|
| Pre-COVID (May 2019-February 2020) | 9.51% |
| COVID (March 2020-June 2020) | 17.77% |

- The COVID period saw an average increase of approximately **8.26 percentage points**.
- Urban unemployment was approximately **2.84 percentage points** higher than rural unemployment.
- Tripura and Haryana had the highest average unemployment rates.
- Meghalaya had the lowest average unemployment rate.

### Visualizations

- Unemployment rate over time
- Unemployment rate by region
- Urban versus rural unemployment
- Pre-COVID versus COVID comparison
- Labour participation versus unemployment

---

## 3. Car Price Prediction

### Overview

A regression project that predicts the selling price of used cars from vehicle attributes.

### Dataset

- 299 rows after removing duplicate records
- 9 columns

| Feature | Description |
|---|---|
| `Car_Name` | Name of the car |
| `Year` | Manufacturing year |
| `Selling_Price` | Target variable |
| `Present_Price` | Current showroom price |
| `Driven_kms` | Kilometers driven |
| `Fuel_Type` | Fuel type |
| `Selling_type` | Dealer or individual seller |
| `Transmission` | Manual or automatic |
| `Owner` | Number of previous owners |

### Feature Selection

`Car_Name` was excluded because it is high-cardinality, has 98 unique values, and would create too many encoded features for the small dataset.

### Workflow

- Cleaned the dataset
- Performed exploratory data analysis
- Encoded categorical features
- Split the data into training and testing sets
- Trained and compared regression models
- Evaluated predictions using standard regression metrics

### Preprocessing

- Encoded `Fuel_Type`, `Selling_type`, and `Transmission` with `OneHotEncoder`
- Used `drop='first'` and `handle_unknown='ignore'`
- Applied preprocessing through `ColumnTransformer`
- Used an 80%/20% train-test split with `random_state=42`

### Models

- Linear Regression
- Random Forest Regressor with 200 estimators

### Evaluation

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Linear Regression | 1.47 | 2.52 | 0.753 |
| Random Forest | 1.53 | 3.67 | 0.477 |

**Linear Regression** achieved the best test-set performance.

### Conclusion

The project demonstrates a complete regression workflow for predicting used-car prices and includes actual-versus-predicted price analysis.

---

## Repository Structure

```text
codealpha-tasks/
├── README.md
├── image.png
├── CodeAlpha_Iris_Flower_Classification/
│   ├── data/
│   ├── notebooks/
│   └── README.md
├── CodeAlpha_Unemployment_Analysis/
│   ├── data/
│   ├── notebook/
│   └── README.md
└── CodeAlpha_Car_Price_Prediction/
    ├── data/
    ├── notebook/
    ├── requirements.txt
    └── README.md
```

## Getting Started

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd codealpha-tasks
```

### 2. Install Dependencies

Install project requirements:

```bash
pip install -r CodeAlpha_Car_Price_Prediction/requirements.txt
pip install -r CodeAlpha_Iris_Flower_Classification/requirements.txt
pip install -r CodeAlpha_Unemployment_Analysis/requirements.txt
```

### 3. Open the Notebooks

```bash
jupyter notebook
```

Open the notebook for a project and run all cells in sequence.

## Author

**Harini T**  
Data Science Intern at CodeAlpha