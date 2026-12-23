# Linear Regression From Scratch

## Project Overview

This project implements a Simple Linear Regression model from scratch using Python and Gradient Descent to predict bike rental demand based on temperature.

## Project Objectives

- Understand the mathematics behind Linear Regression.
- Implement the Cost Function (MSE).
- Calculate Gradients for Weight and Bias.
- Implement Gradient Descent.
- Make predictions using the trained model.
- Evaluate model performance.

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Model Equation

The model uses the following equation:

\[
\hat{y} = wx + b
\]

Where:

- `x`: Temperature.
- `w`: Weight.
- `b`: Bias.
- `ŷ`: Predicted bike rentals.

## Model Training

The model was trained using Gradient Descent to minimize the Mean Squared Error (MSE).

## Evaluation Metrics

The model was evaluated using:

- MAE (Mean Absolute Error)
- MSE (Mean Squared Error)
- RMSE (Root Mean Squared Error)
- R² Score

**R² Score: 0.388**

## Conclusion

The model demonstrates how Simple Linear Regression works internally without relying on Scikit-learn for model training.

The results show that temperature alone is not sufficient to explain most variations in bike rental demand.

## Future Improvements

- Use multiple features.
- Apply Feature Engineering.
- Experiment with other Regression algorithms.
- Improve model performance.

## Author

Omar Shwaly

[GitHub](https://github.com/omar-shwaly)
