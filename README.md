# House Price Prediction using Machine Learning

## Internship Project – XYlofy AI

### Author

Gajanand L Immannavar

---

## Project Overview

The goal of this project is to predict house prices using different property features such as area, bedrooms, bathrooms, parking, and furnishing status. The project also identifies the factors that have the greatest impact on house prices.

---

## Problem Statement

House prices depend on many factors and can be difficult to estimate accurately. This project uses machine learning techniques to analyze housing data and predict property prices based on their features.

---

## Dataset

* Dataset: Housing Prices Dataset
* Total Records: 545
* Features: Area, Bedrooms, Bathrooms, Stories, Parking, Furnishing Status, and more.
* Target Variable: Price

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn
* Google Colab
* GitHub

---

## Project Workflow

1. Data Loading and Exploration
2. Data Cleaning
3. Handling Categorical Features using One-Hot Encoding
4. Exploratory Data Analysis
5. Model Building
6. Model Evaluation
7. Feature Importance Analysis
8. Insights and Conclusion

---

## Machine Learning Models Used

### Linear Regression

* MAE: 970,043
* RMSE: 1,324,507
* R² Score: 0.653

### Random Forest Regressor

* MAE: 1,021,546
* RMSE: 1,400,566
* R² Score: 0.612

---

## Best Performing Model

Linear Regression achieved the highest R² Score and lower error values compared to Random Forest, making it the best-performing model for this dataset.

---

## Key Insights

* Area is the most important factor affecting house prices.
* Bathrooms also have a strong impact on price.
* Houses with air conditioning and parking generally have higher prices.
* Most houses belong to the medium price range.
* Linear Regression performed better than Random Forest for this dataset.

---

## Visualizations

The project includes:

* Missing Values Heatmap
* House Price Distribution
* Correlation Heatmap
* Area vs House Price
* Actual vs Predicted Prices
* Feature Importance Analysis

---

## Conclusion

This project demonstrates how machine learning can be used to estimate house prices using property features. The analysis showed that area, bathrooms, and amenities play an important role in determining house value. Linear Regression provided the best results and was able to predict house prices with reasonable accuracy.

---

## Future Improvements

* Hyperparameter Tuning
* Cross Validation
* XGBoost Regressor
* Model Deployment using Streamlit
* Real-Time House Price Prediction Application

---

## Repository Structure

```text
HousePricePrediction/

├── HousePricePrediction.ipynb
├── Housing.csv
├── README.md
├── requirements.txt
└── charts/
    ├── price_distribution.png
    ├── correlation_heatmap.png
    ├── area_vs_price.png
    ├── actual_vs_predicted.png
    └── feature_importance.png
```
