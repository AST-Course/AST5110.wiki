# Errors


This document introduces the concept of **errors in numerical methods**, with emphasis on how errors arise, how they are quantified, and how they propagate in numerical solutions of partial differential equations (PDEs).

Understanding numerical errors is essential for interpreting simulation results and for designing stable and accurate numerical schemes in AST5110.

Exercises [ex_1](https://github.com/AST-Course/AST5110/blob/main/notebooks/ex_1.ipynb) and [ex_3](https://github.com/AST-Course/AST5110/blob/main/notebooks/ex_3.ipynb) summarizes the most common errors we can find in any numerical code. Here, we classified those types of errors with a brief description of each.

---

## Sources of Numerical Error

Numerical errors arise because continuous mathematical problems must be approximated using finite numerical representations.
The most important sources of error are:

- **Discretization error**
- **Truncation error**
- **Round-off error**
- **Accumulation and propagation of error**

These error sources are present in all numerical simulations and must be analyzed explicitly.

## Discretization Error

Discretization error is the difference between the exact solution of the continuous problem and the exact solution of the discrete equations.

It depends on:
- Grid spacing ($$\Delta x, \Delta t$$)
- Order of the numerical scheme
- Smoothness of the solution

Discretization error typically decreases as the grid is refined.

---

## Truncation Error

Truncation error arises when an infinite mathematical process is approximated by a finite one.
In numerical differentiation, this typically occurs when a Taylor expansion is truncated.

For example, the forward difference approximation of a derivative:


$$\frac{f_{i+1} - f_i}{\Delta x}$$

approximates the exact derivative with an error proportional to $\Delta x$.

Truncation error determines the **order of accuracy** of a numerical scheme.

---

## Order of Accuracy

A numerical approximation is said to be of order $$p$$ if the leading truncation error scales as:

$$\mathcal{O}(\Delta x^p)$$

Higher-order methods generally provide more accurate results for smooth solutions, but they may also be more sensitive to noise, boundaries, and discontinuities.

---

## Round-Off Error

Round-off error arises because computers represent real numbers with finite precision.

Characteristics of round-off error:
- Errors are typically very small individually
- Errors accumulate over many operations
- Effects become important for very long simulations or extremely fine grids

Round-off error is usually dominated by truncation error in well-designed numerical schemes.

---

## Error Propagation

Errors introduced at one time step can propagate and grow as the simulation evolves.
The behavior of error propagation depends on:

- The numerical scheme
- The type of PDE being solved
- Stability properties of the method

An unstable numerical scheme can amplify small errors exponentially.

###  Conservation 

Other varieties of error propagation are phase errors, which shift our concern to accuracy rather than stability.

---

## Consistency, Stability, and Convergence

Three key concepts are used to assess numerical methods:

- **Consistency:** the discrete equations approach the continuous equations as the grid spacing goes to zero.
- **Stability:** errors do not grow uncontrollably during time integration.
- **Convergence:** the numerical solution approaches the exact solution as the grid is refined.

The **Lax equivalence theorem** states that for linear initial-value problems, consistency and stability imply convergence.

### Stability or amplitude errors

The methods can be unstable. In this case, the roundoff error is magnified exponentially. These are also known as amplitude errors.


### Conservation or Phase errors

Other varieties of error are phase errors, which shift our concern to accuracy rather than stability.

---

## Measuring Errors

Errors are often quantified using norms, such as:

- $L_1$ norm
- $L_2$ norm
- $L_\infty$ norm

These norms provide different measures of the magnitude and distribution of errors across the computational domain.

---

## Relation to Course Exercises

Error analysis is introduced and explored in several exercises:

- **Exercise 1:** truncation error and finite difference accuracy
- **Exercise 1 Extended:** convergence tests and order verification
- **Later exercises:** stability-driven error growth and damping

See:
https://github.com/AST-Course/AST5110/wiki/Notebooks-and-concepts

---

## Key Takeaways

- Numerical errors are unavoidable and must be quantified
- Truncation error determines order of accuracy
- Stability controls error growth
- Convergence ensures physical relevance of numerical results

