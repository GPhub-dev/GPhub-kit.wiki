## Core Functionality

### Cross-Validation Plotting

#### `crossvalidation.plot(pred_y, test_y, library)`

Creates dual-panel cross-validation plots comparing predictions with true values.

*   **Parameters**:
    *   `pred_y`: Predicted values as `numpy` array
    *   `test_y`: True/test values as `numpy` array
    *   `library`: Library name for plot title
*   **Output**: Two-panel figure with:
    *   Left panel: Actual vs predicted scatter plot with perfect prediction line
    *   Right panel: Residuals vs predicted values with zero-line reference

#### `crossvalidation.plot_density(pred_y, test_y, library, bins=50)`

Generates overlapping histograms comparing prediction and true value distributions.

*   **Parameters**: Same as `plot()` with optional `bins` parameter
*   **Returns**: Tuple of `(figure, axes)` objects

#### `crossvalidation.plot_residuals(residuals, library, nbins=30)`

Creates a histogram visualization of prediction residuals.

*   **Parameters**:
    *   `residuals`: Residual values (test_y - pred_y)
    *   `library`: Library name for plot title
    *   `nbins`: Number of histogram bins (default: `30`)
*   **Returns**: Tuple of `(figure, axes)` objects

### Prediction Visualization

#### `prediction.plot(gplib, *, show_train_points=True, show_test=True)`

Intelligent plotting based on input dimensionality with automatic format selection.

*   **Parameters**:
    *   `gplib`: `GPlibrary` instance containing model and data
    *   `show_train_points`: Display training points on plots (default: `True`)
    *   `show_test`: Show test data (1D only, default: `True`)
*   **Automatic Plotting**:
    *   **1D**: Line plot with uncertainty bands and training points
    *   **2D**: Three-panel contour plots (true, predicted, variance) + 3D surface plots

#### 1D Prediction Features

*   95% confidence intervals with shaded uncertainty bands
*   Training data overlay as scatter points
*   Optional true function overlay
*   Sorted x-axis for clean line visualization

#### 2D Prediction Features

*   **2D Contour Plots**: True model, predictions, and variance contours
*   **3D Surface Plots**: Interactive surface visualization with custom colormap
*   **Training Point Overlay**: Red markers on prediction surfaces
*   **Cubic Interpolation**: Smooth contour generation via `griddata`

### Radar Chart Analysis

#### `radar._adimensional_metrics_by_library(gp_libs, path)`

Creates normalized multi-metric radar charts for library comparison.

*   **Parameters**:
    *   `gp_libs`: Dictionary of `{library_name: GPlibrary_instance}`
    *   `path`: Output directory path
*   **Metrics Included**:
    *   Normalized accuracy metrics (MSE*, RMSE*, MAE*, MedAE*)
    *   R² coefficient
    *   Probabilistic metrics (NLPD*, MSLL*)
    *   Performance metrics (training/test time and memory)
*   **Features**:
    *   All metrics normalized to [0,1] scale for comparison

#### `radar._metrics(gp_libs, path)`

Generates individual metric radar charts showing raw values. 

*   **Parameters**: Same as `adimensional_metrics_by_library`
*   **Output**: Separate radar chart for each metric across all libraries
*   **Metrics**: MAE, RMSE, MSE, MedAE, R², NLPD, MSLL, execution times, memory usage

---
