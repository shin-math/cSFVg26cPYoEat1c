# Customer Happiness Prediction

## Overview
This project builds a machine learning model to predict customer happiness for a logistics and delivery company based on survey responses. Multiple models were explored, and a Random Forest classifier achieved the best performance with 76% accuracy after hyperparameter tuning. Feature importance analysis was conducted to identify the key drivers of customer satisfaction.

---

## Problem Statement
The goal of this project is to predict whether a customer is happy (1) or unhappy (0) based on their responses to six survey questions related to delivery experience, order accuracy, pricing, courier service, and app usability.

---

## Dataset Description
The dataset contains 126 records with the following features:

- **Y**: Target variable (0 = Unhappy, 1 = Happy)
- **X1**: Order delivered on time  
- **X2**: Order contents as expected  
- **X3**: Ordered everything wanted  
- **X4**: Paid a good price  
- **X5**: Satisfaction with courier  
- **X6**: App makes ordering easy  

All feature values range from 1 (low satisfaction) to 5 (high satisfaction).

---

## Approach

### 1. Data Exploration
- Verified no missing values
- Dataset is relatively balanced (happy vs unhappy customers)
- All features are numeric and ordinal

### 2. Model Building
The following models were explored:
- Gradient Boosting Classifier
- Logistic Regression
- Random Forest Classifier

### 3. Model Optimization
- Initial models achieved ~65% accuracy
- Performance improved by removing tree depth constraints in Random Forest
- Hyperparameter tuning was applied

### 4. Final Model
- **Random Forest Classifier**
- Achieved **76% accuracy**, exceeding the required 73% benchmark

---

## Results

| Model | Accuracy |
|------|---------|
|Gradient Boosting Classifier | 0.43 |
| Logistic Regression | 0.61 |
| Random Forest (before tuning) | 0.65 |
| Random Forest (after tuning) | ** 0.76 ** |

---

## Feature Importance

Feature importance analysis revealed the following ranking:

1. **X3 (Order completeness)** – Most important  
2. **X2 (Order accuracy)**  
3. **X1 (Delivery timeliness)**  
4. **X5 (Courier satisfaction)**  
5. **X4 (Price satisfaction)**  
6. **X6 (App usability)** – Least important  

---

## Key Insights

- Customer happiness is primarily driven by **order accuracy and completeness**
- **Delivery performance and courier experience** are critical factors
- **Price and app usability** have relatively lower impact
- Ensuring operational efficiency has a greater impact than improving UI or pricing

---

## Conclusion

The project demonstrates that machine learning can effectively predict customer satisfaction and provide actionable business insights. Improving order fulfillment and delivery operations will significantly enhance customer happiness.

---

## Future Improvements

- Use a larger dataset for better generalization
- Explore advanced models such as XGBoost
- Perform cross-validation for more robust evaluation
- Deploy the model as a real-time prediction system

---
