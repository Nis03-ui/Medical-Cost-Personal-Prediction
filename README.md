# Medical Cost Prediction Using Linear, Ridge, and Lasso Regression

This project predicts **medical insurance charges** based on features like age, sex, BMI, number of children, smoking status, and region.  
The project demonstrates Linear Regression and its regularized versions: **Ridge** and **Lasso**.

## Dataset
- Source: Medical Cost Personal Dataset
- Features:
  - age
  - sex
  - bmi
  - children
  - smoker
  - region
- Target:
  - charges

## Models and Results

| Model  | Mean Squared Error (MSE) | R² Score |
|--------|--------------------------|----------|
| Linear | 20,951,575               | 0.8650   |
| Ridge  | 20,865,705               | 0.8656   |
| Lasso  | 20,951,496               | 0.8650   |

- **Linear Regression** explains **86.5% of the variance** in medical charges.
- **Ridge Regression** slightly improves regularization → R² = 0.8656.
- **Lasso Regression** performs similarly to Linear, but can shrink less important features.

## Visualizations
1. **Actual vs Predicted**  
   - Show

