# Gold Price Prediction using Machine Learning

## Overview

This project predicts the price of gold using Machine Learning techniques. The model is built using the Random Forest Regression algorithm and trained on historical gold price data along with related financial indicators.

The project includes data preprocessing, exploratory data analysis, correlation analysis, visualization, model training, evaluation, and prediction of future gold prices.

---

## Features

* Data preprocessing and cleaning
* Correlation analysis using Heatmaps
* Data visualization using Matplotlib and Seaborn
* Gold price prediction using Random Forest Regression
* Model evaluation using R² Score
* Predict gold prices from custom user inputs

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn

---

## Dataset Features

The model uses the following features:

| Feature | Description                     |
| ------- | ------------------------------- |
| SPX     | S&P 500 Index                   |
| USO     | United States Oil Fund Price    |
| SLV     | Silver Price                    |
| EUR/USD | Euro to US Dollar Exchange Rate |

### Target Variable

* GLD (Gold Price)

---

## Project Workflow

1. Load and inspect the dataset
2. Handle missing values
3. Perform exploratory data analysis
4. Analyze feature correlations
5. Split data into training and testing sets
6. Train Random Forest Regression model
7. Evaluate model performance
8. Predict gold prices

---

## Installation

Clone the repository:

```bash
git clone https://github.com/anjith66/gold-price-prediction.git
```

Move into the project directory:

```bash
cd gold-price-prediction
```

Install required packages:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

---

## Usage

Run the Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```text
Gold price prediction.ipynb
```

---

## Model Training

```python
from sklearn.ensemble import RandomForestRegressor

model = RandomForestRegressor(n_estimators=100)

model.fit(X_train, Y_train)
```

---

## Model Evaluation

```python
from sklearn import metrics

training_prediction = model.predict(X_train)

score = metrics.r2_score(Y_train, training_prediction)

print(score)
```

---

## Sample Prediction

```python
input_data = [1447.160034, 78.470001, 15.18, 1.471692]

prediction = model.predict(
    np.asarray(input_data).reshape(1, -1)
)

print(prediction)
```

---

## Visualization

### Correlation Heatmap

* Understand relationships between features.
* Identify positively and negatively correlated variables.

### Actual vs Predicted Prices

* Compare model predictions against real gold prices.
* Visualize model performance.

---

## Results

The Random Forest Regression model achieves a high R² score, indicating strong predictive performance on historical gold price data.

---

## Future Improvements

* Hyperparameter tuning
* Feature engineering
* Time-series forecasting models
* Deployment using Flask or Streamlit
* Real-time gold price prediction API

---

## Author

Anjith Shetty

---

## License

This project is licensed under the MIT License.
