

## Core Functionality

### Cross-Language Executors

The module provides executors for running GP libraries in different programming environments:

#### `python_executor(script_path, train_x, train_y, test_x, logger)`

Executes Python-based GP libraries using dynamic module loading.

*   **Parameters**:
    *   `script_path`: Path to the Python script containing the GP library implementation
    *   `train_x`, `train_y`: Training datasets as numpy arrays
    *   `test_x`: Test features as numpy array
    *   `logger`: Logger object for capturing script output
*   **Returns**: Tuple of `(pred_y, pred_var, train_time, train_memory, pred_time, pred_memory)`
*   **Requirements**: Python scripts must implement a subclass of `PythonGPLibrary`

#### `matlab_executor(script_path, train_x, train_y, test_x, logger)`

Executes MATLAB-based GP libraries using the MATLAB Engine API.

*   **Parameters**: Same as python_executor
*   **Returns**: Same as python_executor
*   **Requirements**: MATLAB scripts must handle `ACTION` variable ("init", "train", "test")

#### `julia_executor(script_path, train_x, train_y, test_x, logger)`

Executes Julia-based GP libraries using JuliaCall integration.

*   **Parameters**: Same as python_executor
*   **Returns**: Same as python_executor
*   **Requirements**: Julia scripts must handle `ACTION` variable ("init", "train", "test")

#### `r_executor(script_path, train_x, train_y, test_x, logger)`

Executes R-based GP libraries using rpy2 integration.

*   **Parameters**: Same as python_executor
*   **Returns**: Same as python_executor
*   **Requirements**: R scripts must handle `ACTION` variable ("init", "train", "test")

### Python GP Library Interface

#### `PythonGPLibrary` (Abstract Base Class)

Abstract base class that Python GP library implementations must inherit from.

*   **Abstract Methods**:
    *   `__init__(train_x, train_y)`: Initialize the library with training data
    *   `train()`: Train the GP model
    *   `predict(test_x)`: Make predictions and return `(predictions, variances)`

### Benchmark Runner

#### `run(benchmark)`

Main function that orchestrates the execution of all GP libraries against a benchmark.

*   **Parameters**:
    *   `benchmark`: A `GPhubkitBenchmark` instance containing the datasets

### Post-Processing

#### `postprocess()`

Processes benchmark results and generates comprehensive reports and visualizations with rich console output.

---

## Script Implementation Requirements

#### Python Scripts

```python
from gphubkit.launcher.executor import PythonGPLibrary
import numpy as np

class YourGPLibrary(PythonGPLibrary):
    def __init__(self, train_x: np.ndarray, train_y: np.ndarray) -> None:
        # Initialize your GP library
        pass

    def train(self) -> None:
        # Train the GP model
        pass

    def predict(self, test_x: np.ndarray) -> tuple[np.ndarray, np.ndarray]:
        # Return predictions and variances
        return predictions, variances
```

#### R Scripts

```r
# R script structure
if (ACTION == "init") {
    # Load required libraries
    library(your_gp_library)
}

if (ACTION == "train") {
    # Train model using train_x, train_y
    model <- your_training_function(train_x, train_y)
}

if (ACTION == "test") {
    # Make predictions using test_x
    results <- predict(model, test_x)
    pred_y <- results$mean
    pred_var <- results$var
}
```

#### Julia Scripts

```julia
# Julia script structure
if ACTION == "init"
    # Load required packages
    using YourGPPackage
end

if ACTION == "train"
    # Train model using train_x, train_y
    global model = fit_gp(train_x, train_y)
end

if ACTION == "test"
    # Make predictions using test_x
    pred_y, pred_var = predict(model, test_x)
end
```

#### MATLAB Scripts

```matlab
% MATLAB script structure
if strcmp(ACTION, 'init')
    % Initialize required toolboxes
end

if strcmp(ACTION, 'train')
    % Train model using train_x, train_y
    model = your_training_function(train_x, train_y);
end

if strcmp(ACTION, 'test')
    % Make predictions using test_x
    [pred_y, pred_var] = predict(model, test_x);
end
```

---
