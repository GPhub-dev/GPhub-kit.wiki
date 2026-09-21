## Template Generation System

*   **Language-Specific Syntax**: Proper syntax and conventions for each language
*   **Action-Based Architecture**: Consistent `init`/`train`/`test` workflow
*   **Variable Handling**: Proper data passing from `Python` to the target language

### Multi-Language Template Support

The `templates.py` module provides comprehensive code templates for GP library implementations across four programming languages.

#### `tmpl_py(lib_name: str) -> str`

Generates `Python` GP library template with PythonGPLibrary inheritance.

*   **Template Structure**:
    *   **Class Definition**: Inherits from `PythonGPLibrary`
    *   **Constructor**: `__init__(train_x, train_y)` method
    *   **Training**: `train()` method implementation
    *   **Prediction**: `predict(test_x)` returning predictions and variances
*   **CLI Usage**: Generated via `gphubkit add --language python`

#### `tmpl_m(lib_name: str) -> str`

Generates `MATLAB` GP library template with ACTION-based execution.

*   **Template Structure**:
    *   **Switch Statement**: Handles '`init`', 'train', '`test`' actions
    *   **Initialization**: Library loading and setup
    *   **Training**: Model training with `MATLAB` syntax
    *   **Prediction**: Returns `pred_y` and `pred_var` variables
*   **CLI Usage**: Generated via `gphubkit add --language matlab`

#### `tmpl_jl(lib_name: str) -> str`

Generates `Julia` GP library template with conditional execution blocks.

*   **Template Structure**:
    *   **Conditional Blocks**: `if ACTION == "..."` for different phases
    *   **Global Variables**: `Julia` global variable handling
    *   **Package Loading**: `using` statements for library imports
    *   **Prediction Output**: Global variable assignment for results
*   **CLI Usage**: Generated via `gphubkit add --language julia`

#### `tmpl_r(lib_name: str) -> str`

Generates `R` GP library template with switch-case execution.

*   **Template Structure**:
    *   **Switch Statement**: R-style switch for action handling
    *   **Library Loading**: `library()` calls for package imports
    *   **Data Conversion**: Proper `R` matrix and vector conversion
    *   **Global Assignment**: `<<-` operator for global variable assignment
*   **CLI Usage**: Generated via `gphubkit add --language r`

---
