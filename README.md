# Linear Regression from Scratch

Simple linear regression built step by step in NumPy, with the reasoning behind each formula, then checked against scikit-learn.

![Best-fit line with residuals](images/best_fit_line.png)

## What's covered

| Step | Content |
|---|---|
| 1–2 | The data (hours studied vs exam score) and the line equation *y = m·x + c* |
| 3 | **Slope**, computed two ways that give the same answer: *r × σ_y / σ_x* and the covariance (least-squares) formula |
| 4 | **Intercept**, *ȳ − m·x̄*, because the best-fit line passes through the means |
| 5–6 | Predictions (and why extrapolation is risky), and a plot with residuals |
| 7 | Evaluation from first principles: MAE, MSE, RMSE and R² |
| 8 | **Check against scikit-learn**: identical slope and intercept |
| 9 | A reusable `SimpleLinearRegression` class with `fit` / `predict` / `score` |
| 10 | Business example: marketing spend vs sales, with causation and extrapolation caveats |
| 11 | Common mistakes: fitting a line to curved data, and outliers dragging the slope |

**Example result:** score = 4.81 × hours + 45.93 (R² = 0.99). Each extra hour of study adds about 4.8 marks.

![Common mistakes](images/common_mistakes.png)

## Run
```bash
pip install numpy matplotlib scikit-learn jupyter
jupyter notebook linear_regression_from_scratch.ipynb
```

## Author
**Doreen Wathimu Gitari**, Data Analyst · [GitHub](https://github.com/Love-Reen)
