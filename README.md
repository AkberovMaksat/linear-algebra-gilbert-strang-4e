# Introduction to Linear Algebra (Gilbert Strang, 4th Edition) — Computational Implementations

![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=flat&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-20-00599C?style=flat&logo=cplusplus&logoColor=white)
![Julia](https://img.shields.io/badge/Julia-1.10+-9558B2?style=flat&logo=julia&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green.svg)

## Overview

Computational Linear Algebra & Spectral Theory: From-scratch implementations, numerical stability analysis, and performance benchmarks based on **Gilbert Strang's *Introduction to Linear Algebra* (4th Edition)**.

Every core theorem, matrix factorization, and geometric concept is implemented from scratch and cross-verified against industrial numerical and symbolic computing libraries across **Python**, **C++**, and **Julia**.

## Technology Stack

* **Python (Prototyping, Symbolic Math & Verification):** `numpy`, `scipy`, `sympy`, `matplotlib`, `networkx`, `jupyter`, `pytest`.
* **C++ (High-Performance Core & Build Infrastructure):** `Eigen` (header-only), `CMake`, `GoogleTest` (`gtest`), `vcpkg`.
* **Julia (Scientific Computing & Visualization):** `LinearAlgebra`, `SparseArrays`, `Symbolics.jl`, `Graphs.jl`, `Makie.jl` (`CairoMakie` / `GLMakie`), `Test`.

## Repository Structure

```text
linear-algebra-gilbert-strang-4e/
├── cpp/                        # C++20 implementations (Eigen + GoogleTest)
│   ├── include/                # Header-only custom matrix & solver implementations
│   ├── src/                    # Chapter-by-chapter source files
│   ├── tests/                  # Unit tests verifying custom solvers against Eigen
│   └── CMakeLists.txt          # CMake build configuration
├── julia/                      # Julia implementations & visualizations
│   ├── src/                    # Custom algorithms & benchmarks
│   ├── test/                   # Unit tests using stdlib Test
│   └── Project.toml            # Julia environment dependencies
├── python/                     # Python implementations, notebooks & tests
│   ├── notebooks/              # Jupyter notebooks with derivations and plots
│   ├── src/                    # Clean modular implementations using NumPy
│   ├── tests/                  # Pytest suites (edge cases & numerical stability)
│   └── requirements.txt        # Pinned Python dependencies
├── .gitignore                  # Ignore rules for Python, C++, Julia, and IDEs
├── LICENSE                     # MIT License
└── README.md                   # Project documentation
```

## Quick Start & Verification

### Python
```bash
cd python
pip install -r requirements.txt
pytest
```

### C++20
```bash
cd cpp
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
ctest --test-dir build --output-on-failure
```

### Julia
```bash
julia --project=julia -e 'using Pkg; Pkg.instantiate(); Pkg.test()'
```

## Complete Syllabus & Progress Tracker

### Chapter 1: Introduction to Vectors
- [ ] **1.1** Vectors and Linear Combinations
- [ ] **1.2** Lengths and Dot Products
- [ ] **1.3** Matrices

### Chapter 2: Solving Linear Equations
- [ ] **2.1** Vectors and Linear Equations
- [ ] **2.2** The Idea of Elimination
- [ ] **2.3** Elimination Using Matrices
- [ ] **2.4** Rules for Matrix Operations
- [ ] **2.5** Inverse Matrices
- [ ] **2.6** Elimination = Factorization: $A = LU$
- [ ] **2.7** Transposes and Permutations

### Chapter 3: Vector Spaces and Subspaces
- [ ] **3.1** Spaces of Vectors
- [ ] **3.2** The Nullspace of $A$: Solving $Ax = 0$
- [ ] **3.3** The Rank and the Row Reduced Form
- [ ] **3.4** The Complete Solution to $Ax = b$
- [ ] **3.5** Independence, Basis and Dimension
- [ ] **3.6** Dimensions of the Four Subspaces

### Chapter 4: Orthogonality
- [ ] **4.1** Orthogonality of the Four Subspaces
- [ ] **4.2** Projections
- [ ] **4.3** Least Squares Approximations
- [ ] **4.4** Orthogonal Bases and Gram-Schmidt ($A = QR$)

### Chapter 5: Determinants
- [ ] **5.1** The Properties of Determinants
- [ ] **5.2** Permutations and Cofactors
- [ ] **5.3** Cramer's Rule, Inverses, and Volumes

### Chapter 6: Eigenvalues and Eigenvectors
- [ ] **6.1** Introduction to Eigenvalues
- [ ] **6.2** Diagonalizing a Matrix ($A = S\Lambda S^{-1}$)
- [ ] **6.3** Applications to Differential Equations
- [ ] **6.4** Symmetric Matrices ($A = Q\Lambda Q^T$)
- [ ] **6.5** Positive Definite Matrices
- [ ] **6.6** Similar Matrices
- [ ] **6.7** Singular Value Decomposition ($A = U\Sigma V^T$)

### Chapter 7: Linear Transformations
- [ ] **7.1** The Idea of a Linear Transformation
- [ ] **7.2** The Matrix of a Linear Transformation
- [ ] **7.3** Diagonalization and the Pseudoinverse ($A^+$)

### Chapter 8: Applications
- [ ] **8.1** Matrices in Engineering
- [ ] **8.2** Graphs and Networks
- [ ] **8.3** Markov Matrices, Population, and Economics
- [ ] **8.4** Linear Programming
- [ ] **8.5** Fourier Series: Linear Algebra for Functions
- [ ] **8.6** Linear Algebra for Statistics and Probability
- [ ] **8.7** Computer Graphics

### Chapter 9: Numerical Linear Algebra
- [ ] **9.1** Gaussian Elimination in Practice
- [ ] **9.2** Norms and Condition Numbers
- [ ] **9.3** Iterative Methods and Preconditioners

### Chapter 10: Complex Vectors and Matrices
- [ ] **10.1** Complex Numbers
- [ ] **10.2** Hermitian and Unitary Matrices
- [ ] **10.3** The Fast Fourier Transform (FFT)

### Reference & Synthesis Modules
- [ ] **Matrix Factorizations** (Unified benchmark suite: $LU$, $QR$, $S\Lambda S^{-1}$, $Q\Lambda Q^T$, $U\Sigma V^T$)
- [ ] **Teaching Codes** (Clean reference implementations of Strang's canonical algorithms)
