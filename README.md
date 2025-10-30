# Linear Regression Deep Dive: From Scratch Implementation

A comprehensive, educational Jupyter notebook that implements standard linear regression, Ridge (L2), and Lasso (L1) regularization from first principles using minimal libraries.

## What's Inside

This notebook provides a complete understanding of linear regression techniques by building everything step-by-step:

### 1. **Data Generation with Collinearity**
- Generate synthetic data with controllable collinearity
- Visualize correlation matrices to understand feature relationships

### 2. **Standard Linear Regression**
- **Normal Equation**: Closed-form analytical solution
- **Gradient Descent**: Iterative optimization approach
- Understanding when standard regression fails (collinearity problems)

### 3. **Understanding Regularization**
- Why we need regularization
- Geometric interpretation of L1 vs L2 penalties
- Visualizations showing constraint regions

### 4. **Ridge Regression (L2)**
- Closed-form solution with regularization
- Gradient descent implementation
- Regularization path visualization
- How Ridge handles collinearity

### 5. **Lasso Regression (L1)**
- Coordinate descent with soft-thresholding
- Proximal gradient descent
- Understanding sparsity and feature selection
- Lasso path showing automatic feature elimination

### 6. **Visualizations**
- Loss surface plots (3D)
- Contour plots of loss landscapes
- Regularization paths
- Side-by-side method comparisons
- Correlation matrices

### 7. **Interactive Experimentation**
- Pre-configured functions to test different scenarios
- Compare high vs low collinearity
- Test with many features vs few samples
- Adjustable parameters for exploration

## Key Learning Outcomes

By working through this notebook, you'll understand:

1. **Linear Algebra**: Matrix operations, matrix inversion, condition numbers
2. **Optimization**: Gradient descent, coordinate descent, proximal methods
3. **Loss Functions**: MSE, L1 penalty, L2 penalty
4. **Regularization**: Why it works, when to use each type
5. **Soft-Thresholding**: The key operation that makes Lasso work
6. **Sparsity**: Why L1 creates sparse solutions and L2 doesn't

## Installation

```bash
# Install dependencies
pip install -r requirements.txt

# Launch Jupyter
jupyter notebook linear_regression_deep_dive.ipynb
```

## Usage

1. **Run all cells sequentially** to see the complete workflow
2. **Experiment with parameters** in the data generation functions
3. **Uncomment scenario cells** at the end to test different conditions
4. **Modify visualization functions** to explore different aspects

## Educational Philosophy

This notebook uses **minimal libraries** (only NumPy and Matplotlib) so you can:
- See exactly what each algorithm is doing
- Understand the mathematics behind each step
- Build intuition through implementation
- Have complete control over every parameter

No "black box" machine learning libraries - everything is implemented from scratch!

## Structure

```
├── Setup & Data Generation
│   ├── Collinearity creation
│   └── Correlation visualization
│
├── Standard Linear Regression
│   ├── Normal equation (closed-form)
│   ├── Gradient descent
│   └── Loss visualization
│
├── Regularization Concepts
│   └── L1 vs L2 geometric interpretation
│
├── Ridge Regression
│   ├── Closed-form solution
│   ├── Gradient descent
│   └── Regularization path
│
├── Lasso Regression
│   ├── Soft-thresholding
│   ├── Coordinate descent
│   ├── Proximal gradient
│   └── Regularization path
│
├── Comparisons & Visualizations
│   ├── 3D loss surfaces
│   ├── Contour plots
│   └── Method comparisons
│
└── Interactive Experimentation
    └── Configurable scenarios
```

## Next Steps

After mastering this notebook, consider:

1. Implementing cross-validation for λ selection
2. Adding feature standardization
3. Implementing Elastic Net (L1 + L2 combined)
4. Creating train/test splits for evaluation
5. Comparing with scikit-learn implementations
6. Extending to logistic regression

## Notes

- All equations are written in LaTeX for clarity
- Each code cell has extensive comments
- Visualizations are designed to build intuition
- Functions are reusable for your own experiments

Enjoy your journey into the mathematics of machine learning! 🚀

