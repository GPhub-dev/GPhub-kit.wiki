## Core Functionality

### Base Benchmark Class

#### `GPhubkitBenchmark`

Abstract base class that provides standard functionality for all benchmark types.

*   **Attributes**:
    *   `id`: Unique benchmark identifier
    *   `scale_x`: Enable feature scaling using `MinMaxScaler` (default: `True`)
    *   `standardize_y`: Enable target standardization using `StandardScaler` (default: `True`)
    *   `train_x`, `test_x`, `train_y`, `test_y`: Raw datasets
    *   `train_x_scaled`, `test_x_scaled`, `train_y_std`, `test_y_std`: Preprocessed datasets
    *   `scaler_x`, `scaler_y`: Fitted scalers for data transformation

*   **Methods**:
    *   `run()`: Execute all library scripts against this benchmark
    *   `postprocess()`: Generate analysis and visualizations from results

### Standard Benchmarks

| Benchmark | Function   | Dimensions | Domain             | Description                                  |
| --------- | ---------- | ---------- | ------------------ | -------------------------------------------- |
| `BM01`    | `fn_BM_01` | 1D         | [0, 1]             | Santner et al. (2003) damped cosine function |
| `BM02`    | `fn_BM_02` | 2D         | [-5, 10] $$\times$$ [0, 15] | Branin (Branin-Hoo) function                 |
| `BM03`    | `fn_BM_03` | 2D         | [-2, 2] $$\times$$ [-2, 2]  | Goldstein-Price function                     |
| `BM04`    | `fn_BM_04` | 3D         | [0, 1]<sup>3</sup>          | Dette & Pepelyshev (2010) curved function    |
| `BM05`    | `fn_BM_05` | 6D         | Mixed bounds       | OTL Circuit function                         |
| `BM06`    | `fn_BM_06` | 8D         | Mixed bounds       | Borehole function                            |
| `BM07`    | `fn_BM_07` | 20D        | [0, 1]<sup>20</sup>         | Morris function                              |

### Toy Functions

#### Mathematical Functions

*   **`fn_BM_01(X)`**: 1D damped cosine function
*   **`fn_BM_02(X)`**: 2D Branin function  
*   **`fn_BM_03(X)`**: 2D Goldstein-Price function
*   **`fn_BM_04(X)`**: 3D Dette & Pepelyshev curved function
*   **`fn_BM_05(X)`**: 6D OTL Circuit function
*   **`fn_BM_06(X)`**: 8D Borehole function
*   **`fn_BM_07(X)`**: 20D Morris function

*   **Parameters**: `X` - `numpy` array of shape (n_samples, n_features)
*   **Returns**: `numpy` array of shape (n_samples, 1) containing function evaluations

### Composite Benchmarks

#### `CompositeShell`

*   **Parameters**:
    *   `dim`: Problem dimensionality
    *   `train_size`: Number of training samples
    *   `id`: Benchmark identifier (default: "`COMPOSITE`")
    *   `scale_x`: Enable feature scaling (default: `True`)
    *   `standardize_y`: Enable target standardization (default: `True`)

### Custom Benchmarks

#### `Custom`

*   **Parameters**:
    *   `id`: Custom benchmark identifier
    *   `scale_x`: Enable feature scaling
    *   `standardize_y`: Enable target standardization
    *   `train_x`, `test_x`, `train_y`, `test_y`: User-provided datasets as `numpy` arrays

---

## Usage Examples

### Command Line Interface

##### Standard Benchmarks

```bash
# Run individual benchmarks
gphubkit run bm --id 1    # 1D Santner function
gphubkit run bm --id 2    # 2D Branin function
gphubkit run bm --id 3    # 2D Goldstein-Price function
gphubkit run bm --id 4    # 3D Dette & Pepelyshev function
gphubkit run bm --id 5    # 6D OTL Circuit function
gphubkit run bm --id 6    # 8D Borehole function
gphubkit run bm --id 7    # 20D Morris function
```

##### Composite Benchmarks
```bash
# Configure dimensions and training size
gphubkit run composite --dim 4 --size 500
gphubkit run composite --dim 8 --size 1000
gphubkit run composite --dim 16 --size 2000

# Available dimensions: 2, 4, 8, 16, 32, 48, 64
# Available sizes: 100, 200, 500, 700, 1000, 2000, 3000
```

##### Custom Benchmarks

```bash
# With automatic test/train split
gphubkit run custom --testsize 0.2

# With pre-split data (no testsize needed)
gphubkit run custom
```

##### Postprocessing

```bash
# Post-process results
gphubkit postprocess
```

### Python API

##### Toy Functions

```python
import numpy as np
import gphubkit as gpk

# Generate test points for Branin function
X_test = np.random.uniform([-5, 0], [10, 15], (100, 2))

# Evaluate the function
y_test = gpk.benchmark.fn_BM_02(X_test)
```

##### Standard Benchmarks

```python
import gphubkit as gpk

# Load a standard benchmark
benchmark = gpk.benchmark.BM02()

# NEW: Run benchmark directly
benchmark.run()           # Execute all library scripts
benchmark.postprocess()   # Generate analysis
```

##### Composite Benchmarks

```python
import gphubkit as gpk

# Create a 5D composite benchmark with 100 training samples
composite_bm = gpk.benchmark.CompositeShell(dim=5, train_size=100)

# NEW: Run and analyze in one workflow
composite_bm.run()
composite_bm.postprocess()
```

##### Custom Benchmarks

```python
import numpy as np
import gphubkit as gpk
from pathlib import Path

# Method 1: Load from CSV files in data directory
train_x, test_x, train_y, test_y = gpk.data.load(file_path=Path("./data"))

# Method 2: Create with manual data split
train_x, test_x, train_y, test_y = gpk.data.split_dataset(
    file_path=Path("./data"), 
    test_size=0.2
)

# Method 3: Prepare your own custom data
train_x = np.random.rand(100, 3)
test_x = np.random.rand(50, 3)
train_y = np.sum(train_x**2, axis=1).reshape(-1, 1)
test_y = np.sum(test_x**2, axis=1).reshape(-1, 1)

# Create custom benchmark
custom_bm = gpk.benchmark.Custom(
    id="MY_CUSTOM_BM",
    scale_x=True,
    standardize_y=True,
    train_x=train_x,
    test_x=test_x,
    train_y=train_y,
    test_y=test_y
)

# NEW: Execute complete workflow
custom_bm.run()
custom_bm.postprocess()
```

##### Synthetic data generation

```python
import gphubkit as gpk
from pathlib import Path

def my_function(X: np.ndarray) -> np.ndarray:
  return (X**2).sum(axis=1).reshape(-1,1)

# Generate synthetic data
train_x, test_x, train_y, test_y = gpk.data.generate_synthetic(
    bounds=bounds,
    fn=my_function,
    data_size=1000,
    train_size=800,
    file_path=data_path,
    method="lhs",
    seed=42
)

benchmark = gpk.benchmark.Custom(
    id="SYNTHETIC_TEST",
    train_x=train_x,
    test_x=test_x, 
    train_y=train_y,
    test_y=test_y
)

benchmark.run()
benchmark.postprocess()
```
