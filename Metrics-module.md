## Core Functionality

### GPlibrary Class

#### `GPlibrary`

Main class for storing and computing metrics for Gaussian Process Regression libraries

*   **Parameters**:
    *   `library`: Name/identifier of the GP library being evaluated
    *   `train_x`, `train_y`: Training datasets (loaded automatically from CSV files using Polars)
    *   `test_x`, `test_y`: Test datasets (loaded automatically from CSV files using Polars)
    *   `pred_y`, `pred_var`: Predictions and variances (loaded from parquet results)
    *   `train_time`, `pred_time`: Training and prediction execution times
    *   `train_memory`, `pred_memory`: Memory usage during training and prediction

### Available Metrics

#### Regression Metrics
*   **`mae`**: Mean Absolute Error - average absolute difference between predictions and true values
*   **`mse`**: Mean Squared Error - average squared difference between predictions and true values
*   **`rmse`**: Root Mean Squared Error - square root of MSE, in same units as target variable
*   **`medae`**: Median Absolute Error - median of absolute differences, robust to outliers
*   **`r2`**: R² coefficient of determination - proportion of variance explained by the model

#### Probabilistic Metrics
*   **`nlpd`**: Negative Log Predictive Density - measures quality of predictive uncertainty
*   **`msll`**: Mean Standardized Log Loss - standardized measure of predictive log-likelihood

#### Performance Metrics
*   **`train_time`**: Time taken for model training (seconds)
*   **`pred_time`**: Time taken for making predictions (seconds)
*   **`train_memory`**: Peak memory usage during training (MB)
*   **`pred_memory`**: Peak memory usage during prediction (MB)

#### Additional Properties
*   **`residuals`**: Prediction residuals (test_y - pred_y)

### Methods

#### `print_metrics()`
Displays a formatted table with all computed metrics for the library.

#### `plot_results(path, *, show=False)`

Generates comprehensive visualization plots using the `gphubkit.plotter` module:

*   **Generated Plots**:
    *   **Cross-validation plots**: Predictions vs true values comparison
    *   **Density plots**: Prediction distribution analysis
    *   **Residual plots**: Model diagnostics and error analysis
    *   **Prediction plots**: Uncertainty bands and confidence intervals
*   **Parameters**:
    *   `path`: Directory path where plots will be saved
    *   `show`: Whether to display plots interactively (default: False)

---
