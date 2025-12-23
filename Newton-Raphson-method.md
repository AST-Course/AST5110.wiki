# 1. Newton-Raphson method

Here we introduce the **Newton–Raphson method**, a widely used iterative technique for solving **nonlinear algebraic equations** and systems of equations. In numerical modeling, Newton–Raphson methods are a central tool for solving the nonlinear systems that arise from **implicit discretizations** of partial differential equations (PDEs).

In AST5110, the Newton–Raphson method is used primarily in the context of implicit time integration.

---

## Nonlinear Systems in Numerical Methods

In general, in implicit methods, one is striving to solve a set of PDEs on a mesh covering $N$ points where ${\bf f}$ which are functions of the unknowns at timestep $n + 1$ (as well as the variables at timestep $n$ or earlier) such that

$${\bf f} (...,\rho_{j-1}^{n+1},u_{j-1}^{n+1},\rho_j^{n+1},u_j^{n+1},\rho_{j+1}^{n+1},u_{j+1}^{n+1},...) = 0$$

and the set of equations $f_i$ covers the entire numerical grid $1,...,N$ with one equation for each variable at every grid point; _i.e._ the equation of mass conservation, momentum conservation, energy conservation, etc.

Such systems cannot be solved directly and require iterative methods.

--- 

## Basic Idea of the Newton–Raphson Method

The Newton–Raphson method is based on linearizing the nonlinear system around a current approximation and iteratively improving the solution.

Define now the solution vector $v \equiv (\rho^{n+1}, u^{n+1},...)$ and assume that we are close to the correct solution, i.e., that we can write

$$v = v' + \delta v$$

We can now do a Taylor expansion around $v$

$${\bf f} (v) = 0 = {\bf f}(v')+\sum\frac{\partial f_i}{\partial v_j}\delta v_j + O(\delta v^2)$$

To arrive at the correct solution, we must therefore solve for $\delta v$

$$ -{\bf f}(v') = \sum \frac{\partial f_i}{\partial v_j}\delta v_j$$

by inverting the matrix $\sum_{ij}\frac{\partial f_i}{\partial v_j}$ if our operator ${\bf f}$ is linear in ${\bf v}$ we will find the solution directly, if not we will need to solve this equation iteratively at every timestep. In practice, this means that we guess at a solution $v'$; typically, when solving for a time-evolving problem using the solution from the last time step, and then solving for a correction and adding this correction to our original guess, continuing until the correction is "small enough". It can then pay off to solve for $\delta v/v$ instead by multiplying every row $i$ by ${\bf v}$.

$$ -{\bf f}(v') = \sum v_j\frac{\partial f_i}{\partial v_j}({\delta v_j/v_j})$$

This makes checking for convergence much easier. In cases where a valid value for the variable $v_j$ (i.e., the velocity $u$) could be zero, it is better to multiply by a _typical_ value, _e.g.,_ use the speed of sound when solving for the velocity. We can invert the matrix $\sum v_j\frac{\partial f_i}{\partial v_j}$ using standard methods, the one chosen depending on the structure of the matrix: diagonal, tridiagonal, pentadiagonal, etc., which in turn depends on the order and structure of the scheme used to discretize the equations being solved.


## Convergence Properties

When the initial guess is sufficiently close to the true solution, the Newton–Raphson method exhibits **quadratic convergence**, meaning that the error decreases very rapidly with each iteration.

However:
- Convergence is not guaranteed for poor initial guesses
- The method may diverge if the Jacobian is ill-conditioned or singular

Careful implementation and monitoring are therefore required.


---

## Jacobian Matrix

The Jacobian matrix contains the partial derivatives of the system with respect to the unknowns.
It encodes how changes in the solution affect the residual.

In practice, the Jacobian may be:
- Computed analytically
- Approximated numerically using finite differences
- Approximated or reused between iterations (quasi-Newton methods)

The choice affects both robustness and computational cost.

---

## Linear Solvers within Newton–Raphson

Each Newton iteration requires solving a linear system involving the Jacobian.
Common approaches include:

- Direct solvers for small or banded systems
- Iterative solvers for large systems
- Exploiting matrix structure (e.g. sparsity)

The efficiency of the Newton–Raphson method depends strongly on the efficiency of this linear solve.

---

## Stopping Criteria

The iteration is typically terminated when one or more of the following conditions are met:

- The norm of the residual \(\|\mathbf{F}\|\) falls below a tolerance
- The update \(\|\delta \mathbf{u}\|\) becomes sufficiently small
- A maximum number of iterations is reached

Proper stopping criteria are essential to ensure both accuracy and efficiency.

---

## Damping and Line Search

To improve robustness, especially for difficult nonlinear problems, the Newton update may be damped:

\[
\mathbf{u}^{(k+1)} = \mathbf{u}^{(k)} + \alpha \, \delta \mathbf{u}
\]

with \(0 < \alpha \le 1\).

Damping or line-search strategies can prevent divergence and improve convergence from poor initial guesses.

---

## Relation to Implicit Time Integration

In implicit time-stepping schemes, the Newton–Raphson method is used to solve the nonlinear system arising at each time step.

Typical applications include:
- Implicit diffusion solvers
- Nonlinear advection–diffusion equations
- Operator-split implicit stages


To give a practical example, let us consider a system of two equations and two unknowns, _i.e.,_ the equations of mass and momentum conservation in one dimension (in this case, $z$).

$$\frac{\partial\rho}{\partial t}+\frac{\partial(\rho u_z)}{\partial z}=0$$

$$\frac{\partial\rho u_z}{\partial t}+\frac{\partial(\rho u_zu_z)}{\partial z}+\frac{\partial p(\rho)}{\partial z}-\rho g=0$$

Since we are not solving the energy equation, we will need to assume a relation between $p$ and $\rho$, _e.g.,_ that $p=p(\rho)$ (usually something like $p\propto \rho^\gamma$).

1. Discretise these equations on a 1D grid that spans $1,\ldots,N$
using an implicit method. How many equations will you need? What do the equations look like in central points? And what about the boundary points? Is this system linear or non-linear?

2. To solve the equations using the Newton-Raphson method, one will need
to compute the Jacobi matrix. Then, compute the coefficients of the matrix, and explain its structure. At some point, the expression ${\partial p}/{\partial\rho}$ will arise. What does that quantity signify?

3. Devise an algorithm that, given an initial state, advances the variables in time.

4. Implement the above in Python.


The Newton–Raphson method is therefore a key component of many implicit numerical schemes.

---

## Relation to Course Exercises

The Newton–Raphson method is implemented and tested in the course exercises, particularly in connection with implicit methods.

Students are expected to:
- Implement Jacobian construction
- Apply Newton–Raphson iteration
- Analyze convergence behavior

See:
https://github.com/AST-Course/AST5110/wiki/Notebooks-and-concepts

---

## Key Points

- Newton–Raphson is an iterative method for nonlinear systems
- Requires computation of the Jacobian matrix
- Converges rapidly near the solution
- Robustness depends on good initial guesses and damping
- Central to implicit numerical methods
