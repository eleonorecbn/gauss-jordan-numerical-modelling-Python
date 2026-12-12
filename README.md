# gauss-jordan-numerical-modelling
Numerical modelling using Gauss–Jordan elimination in Python, with computational complexity and scalability analysis.

# Numerical Modelling and Computational Complexity: Gauss–Jordan Elimination in Python

## Project Overview

This project explores the application of numerical methods, linear algebra and computational modelling to a real-world decision-making problem.

Using the Gauss–Jordan elimination algorithm, the project investigates how systems of linear equations can be represented and solved computationally in Python, using urban traffic flow management as a case study.

Beyond the mathematical solution, the project examines algorithmic efficiency, computational complexity, scalability, model assumptions and limitations, and the implications of these factors for the reliability of quantitative models.

The project was completed as part of the Computational Thinking module at University College London (UCL).

## Project Objectives

- Translate a real-world problem into a mathematical and computational framework.
- Represent interconnected variables through systems of linear equations and matrices.
- Implement and adapt numerical algorithms in Python.
- Evaluate computational complexity using Big O notation.
- Investigate the relationship between input size and execution time.
- Assess model assumptions, limitations and potential sources of numerical error.
- Explore alternative numerical methods and opportunities for computational optimisation.

## Technical Skills

| Area | Skills and Concepts |
|---|---|
| Programming | Python, functions, nested loops, list comprehensions |
| Mathematics | Linear algebra, systems of equations, matrix operations |
| Numerical methods | Gauss–Jordan elimination, row reduction, pivoting |
| Computational analysis | Big O notation, time complexity, scalability |
| Data analysis | Synthetic data generation and performance testing |
| Data visualisation | Matplotlib |
| Performance measurement | Python time and timeit libraries |
| Model assessment | Assumptions, limitations and numerical reliability |

## Mathematical Framework

The Gauss–Jordan elimination algorithm is a numerical method used to solve systems of linear equations.

A system of linear equations can be represented in matrix form as:

$$
AX = B
$$

Where:

- $A$ is the coefficient matrix.
- $X$ is the vector of unknown variables.
- $B$ is the vector of known values.

The algorithm applies elementary row operations to transform the augmented matrix into reduced row echelon form.

The principal operations include:

1. Selecting a pivot element.
2. Interchanging rows where necessary.
3. Normalising the pivot row.
4. Eliminating the corresponding entries in other rows.
5. Repeating the process across successive columns.
6. Interpreting the resulting system and its solutions.

Depending on the properties of the coefficient matrix, a system may have a unique solution, infinitely many solutions or no solution.

## Case Study: Urban Traffic Flow Modelling

The algorithm is applied to a simplified urban road network consisting of four interconnected intersections.

The objective is to estimate unknown internal traffic flows using assumed observations of vehicles entering and leaving the network.

The original project represents the relationships between traffic flows through the following system of linear equations:

$$
x_1 + x_4 = 1500
$$

$$
x_1 + x_2 = 1300
$$

$$
x_2 + x_3 = 1800
$$

$$
x_3 + x_4 = 2000
$$

This system is represented in matrix form as:

$$
A =
\begin{bmatrix}
1 & 0 & 0 & 1 \\
1 & 1 & 0 & 0 \\
0 & 1 & 1 & 0 \\
0 & 0 & 1 & 1
\end{bmatrix}
$$

$$
B =
\begin{bmatrix}
1500 \\
1300 \\
1800 \\
2000
\end{bmatrix}
$$

The case study illustrates how interconnected variables can be represented through a structured mathematical framework and analysed computationally.

As the coefficient matrix is singular, the system does not have a unique unconstrained solution. Additional constraints, such as non-negative traffic flows, must be considered when interpreting the results.

The consistency of the equations with the physical direction of traffic flows must also be verified before applying the model in a real-world setting.

## Python Implementation

The implementation uses core Python programming techniques to perform matrix operations and row reduction without relying on built-in numerical solvers.

The principal components include:

- Matrix creation and initialisation.
- Matrix copying and manipulation.
- Matrix multiplication.
- Pivot row normalisation.
- Elementary row operations.
- Zero-pivot detection.
- Intermediate and final result visualisation through formatted output.
- Verification of candidate solutions through matrix multiplication.

The implementation provides transparency into the underlying mathematical operations rather than treating numerical algorithms as black-box functions.

This approach supports a deeper understanding of how numerical results are generated and where computational or modelling errors may arise.

## Computational Complexity and Scalability

An important component of the project is the evaluation of computational efficiency.

The theoretical time complexity of the standard Gauss–Jordan elimination algorithm for an n × n system is:

$$
O(n^3)
$$

The computational requirements increase rapidly as the number of variables and equations grows.

### Complexity of Individual Operations

| Operation | Time Complexity |
|---|---|
| Matrix initialisation | O(n²) |
| Matrix copying | O(n²) |
| Matrix printing | O(n²) |
| Individual row operation | O(n) |
| Standard square matrix multiplication | O(n³) |
| Gauss–Jordan elimination | O(n³) |

The cubic complexity of Gauss–Jordan elimination highlights the importance of algorithm selection when working with increasingly large datasets and interconnected systems.

## Empirical Performance Analysis

The project investigates computational scalability by measuring the execution time of matrix operations for different input sizes.

The original matrix multiplication benchmark produced the following results:

| Matrix Dimensions | Execution Time |
|---|---:|
| 1,000 × 1,000 | 90.63 seconds |
| 2,000 × 2,000 | 860.80 seconds |

Doubling the matrix dimensions resulted in an approximately 9.5-fold increase in execution time.

For an algorithm with cubic time complexity, doubling the input dimension would theoretically increase the number of operations by a factor of eight:

$$
\frac{(2n)^3}{n^3} = 8
$$

The observed increase illustrates the computational cost associated with larger matrices.

Differences between theoretical complexity and observed execution times may arise from hardware characteristics, memory management, Python implementation overhead and other runtime conditions.

These measurements relate specifically to matrix multiplication and should not be interpreted as direct empirical benchmarks of the complete Gauss–Jordan elimination algorithm.

## Model Assumptions

The traffic flow model relies on several simplifying assumptions:

- Traffic flows can be represented through linear relationships.
- Input traffic volumes are assumed to be known.
- Traffic observations are treated as fixed over the relevant measurement period.
- Vehicle flows must be non-negative.
- The road network has a fixed structure.
- External factors such as weather, accidents and behavioural changes are excluded.
- Synthetic data are used to illustrate the mathematical and computational framework.

These assumptions simplify the problem but restrict the model's ability to capture the complexity of real-world traffic networks.

## Model Limitations

### Numerical Stability

Row reduction may be sensitive to floating-point arithmetic, rounding errors and small pivot values.

More robust pivoting strategies and numerical tolerances could improve the reliability of the implementation.

### Singular and Ill-Conditioned Matrices

A singular coefficient matrix prevents the identification of a unique unconstrained solution.

Ill-conditioned matrices may also produce solutions that are highly sensitive to small changes in input values.

The current implementation would benefit from more comprehensive handling of singular matrices, inconsistent systems and numerical precision.

### Computational Scalability

The cubic time complexity of Gauss–Jordan elimination limits its efficiency when applied to large systems.

A pure Python implementation involving nested loops may introduce additional computational overhead.

### Data Representativeness

The model is tested using synthetic rather than observed traffic data.

Although synthetic data provide control over testing conditions, they do not establish the model's reliability under real-world conditions.

### Model Simplification

The linear framework does not explicitly capture nonlinear relationships, changing environmental conditions or behavioural interactions.

Consequently, mathematical consistency alone is insufficient to establish the practical validity of the model.

## Alternative Methodologies

Several alternative numerical methods and modelling techniques were considered:

| Method | Potential Application |
|---|---|
| Gaussian elimination | Solving linear systems using back substitution |
| LU decomposition | Efficiently solving multiple systems with a common coefficient matrix |
| Cholesky decomposition | Solving suitable symmetric positive-definite systems |
| Jacobi method | Iterative approximation of linear systems |
| Gauss–Seidel method | Iterative solutions for suitable large systems |
| NumPy linear algebra | Optimised numerical computation |
| Multiple linear regression | Statistical estimation of traffic flows |
| Random forests | Modelling nonlinear relationships and traffic patterns |

The suitability of each approach depends on the mathematical properties of the system, computational requirements and available data.

## Key Findings

- Linear algebra provides a structured framework for modelling interconnected variables and constraints.
- Numerical algorithms can translate mathematical models into computational solutions.
- Computational efficiency becomes increasingly important as the dimensionality of a problem grows.
- Algorithmic correctness does not automatically guarantee numerical stability or real-world validity.
- Model assumptions, data quality and implementation choices influence the reliability of quantitative results.
- Singular matrices and insufficient constraints can prevent the identification of unique solutions.
- Understanding an algorithm's limitations is as important as understanding its outputs.

## Relevance to Market Risk Management

Although the original application concerns traffic flow management, the mathematical and computational techniques developed in this project are transferable to quantitative finance and financial risk management.

Relevant applications include:

| Project Concept | Potential Market Risk Application |
|---|---|
| Matrix operations | Portfolio covariance and correlation matrices |
| Linear algebra | Multifactor risk models and factor exposures |
| Interconnected variables | Cross-asset risk relationships |
| Numerical methods | Quantitative risk calculations |
| Computational scalability | Large-scale portfolio risk aggregation |
| Sensitivity to inputs | Risk factor sensitivity analysis |
| Model assumptions | Assessment of risk model limitations |
| Numerical stability | Reliability of quantitative risk calculations |
| Output verification | Independent review and challenge of model results |

The project demonstrates the importance of understanding the mathematical foundations of quantitative models, assessing their computational reliability and critically evaluating the assumptions underpinning their outputs.

These principles are particularly relevant to independent Market Risk oversight, where understanding and challenging quantitative results is essential to effective risk management.

## Potential Improvements and Future Development

Potential extensions to this project include:

- Implementing a more robust Gauss–Jordan solver with partial pivoting and numerical tolerances.
- Adding comprehensive input validation and exception handling.
- Testing singular, inconsistent and ill-conditioned systems.
- Comparing pure Python performance against NumPy and SciPy implementations.
- Benchmarking the complete solver across different matrix dimensions.
- Conducting sensitivity analysis to assess the impact of changes in input values.
- Introducing automated tests and residual-based solution verification.
- Testing the model using real-world datasets.
- Extending the mathematical framework to portfolio covariance matrices, factor exposures and financial risk modelling.

## Technologies

- Python
- Matplotlib
- NumPy
- time
- timeit
- Linear algebra
- Numerical analysis
- Computational complexity analysis

## References and Acknowledgements

The original matrix operations and numerical solver implementation were substantially adapted from:

- Thom Ives (2018), [Solving a System of Equations in Pure Python without NumPy or SciPy](https://integratedmlai.com/system-of-equations-solution/).

Additional references:

- [Harvard University – Linear Algebra: Gauss–Jordan Elimination](https://people.math.harvard.edu/~knill/teaching/math22b2022/handouts/lecture02.pdf)
- [Gaussian Elimination – Mathematical Foundations and Computational Complexity](https://en.wikipedia.org/wiki/Gaussian_elimination)
- [Gauss–Jordan Elimination Method](https://brilliant.org/wiki/gauss-jordan-elimination/)
- [An Experimental Urban Case Study with Various Data Sources and a Model for Traffic Estimation](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8747668/)

My contribution focused on the application of the numerical method to traffic flow modelling, adaptation and documentation of the implementation, computational complexity analysis, performance testing, and critical assessment of model assumptions and limitations.

## Academic Context

University College London (UCL)

BSc Management Science

Module: Computational Thinking

## Author

Eleonore Chamboredon
