# Car Price Prediction using Linear Regression

A Machine Learning project that predicts the prices of used Ford cars based on features such as model, year, mileage, fuel type, transmission, tax, MPG, and engine size.

The project also compares two categorical encoding techniques: One-Hot Encoding and Label Encoding.

## Dataset

- File: `ford.csv`
- Rows: 17,966
- Columns: 9
- Missing Values: 0

| Column | Type | Description |
|---|---|---|
| model | Categorical | Car model (Fiesta, Focus, Kuga, etc.) |
| year | Numeric | Year of registration |
| price | Numeric | Target variable |
| transmission | Categorical | Manual, Automatic, Semi-Auto |
| mileage | Numeric | Distance driven |
| fuelType | Categorical | Petrol, Diesel, Hybrid, etc. |
| tax | Numeric | Road tax |
| mpg | Numeric | Miles per gallon |
| engineSize | Numeric | Engine size in litres |

## Tools & Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Steps

1. **Data Understanding:** Used `head()`, `shape`, `info()`, `describe()`, and checked missing values.

2. **Exploratory Data Analysis (EDA):** Analyzed price distribution, correlation heatmap, and relationships between price and different car features using visualizations.

3. **Feature Selection:** Separated independent variables (X) and dependent variable (y). Price was selected as the target variable.

4. **Categorical Encoding:**
   - One-Hot Encoding using `pd.get_dummies()` with `drop_first=True`.
   - Label Encoding using `LabelEncoder()`.

5. **Train-Test Split:** Split the dataset into 67% training data and 33% testing data using `random_state=42`.

6. **Feature Scaling:** Applied `StandardScaler` to numerical features.

7. **Model Building:** Trained a Linear Regression model using both encoding approaches.

8. **Model Evaluation:** Evaluated the model using R² Score, Adjusted R², MAE, MSE, and RMSE.

## Results

Compared the performance of Linear Regression using two encoding techniques.

| Metric | One-Hot Encoding | Label Encoding |
|---|---:|---:|
| R² Score | 0.7301 | 0.7301 |

**Note:** The Label Encoding R² Score is 0.7300739102501911. Other evaluation metrics are reported for the One-Hot Encoding model only.

## Key Learnings

- Categorical features need to be converted into numerical values before applying Linear Regression.
- One-Hot Encoding creates separate binary columns for categorical values.
- Label Encoding assigns numerical labels to categories.
- One-Hot Encoding is generally more suitable for nominal categorical features in Linear Regression because Label Encoding can introduce an artificial order.
- StandardScaler helps bring numerical features to a common scale.
- R² Score is used to evaluate regression models, while accuracy is commonly used for classification models.

## Future Improvements

- Experiment with other regression algorithms such as Random Forest and XGBoost.
- Handle outliers to improve model performance.
- Apply cross-validation for more reliable evaluation.
- Perform feature engineering to create additional useful features.

## How to Run

Clone the repository:

```bash
git clone https://github.com/Shitalpatidar/car-price-prediction.git
```

Navigate to the project folder:

```bash
cd car-price-prediction
```

Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

Run Jupyter Notebook:

```bash
jupyter notebook
```

Open the project notebook and run the cells.

## Author

Shital Patidar
Shital Patidar
[LinkedIn](https://linkedin.com/in/shital-patidar-b99370271) | [GitHub](https://github.com/Shitalpatidar)
