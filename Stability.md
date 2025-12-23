# Stability in Numerical Methods

This document introduces the concept of **stability** in numerical methods for solving partial differential equations (PDEs).
Stability determines whether numerical errors remain bounded or grow uncontrollably during a simulation and is a fundamental requirement for obtaining meaningful numerical solutions in AST5110.

---

## What Is Numerical Stability?

A numerical scheme is said to be **stable** if small perturbations—arising from truncation errors, round-off errors, or initial data—do not grow without bound as the computation proceeds.

An unstable scheme can produce results that diverge rapidly from the physical solution, even if the discretization is formally accurate.

---

## Sources of Instability

Instability can arise from several sources, including:

- Inappropriate choice of time step
- Inconsistent spatial and temporal discretization
- Explicit treatment of stiff terms
- Poor handling of boundary conditions

Stability is therefore a property of the **numerical method as a whole**, not just of individual operators.

---


## Stability and Time Integration

For time-dependent problems, stability is strongly influenced by the time integration scheme.

Explicit methods are generally conditionally stable and require time steps below a certain limit.
Implicit methods can be unconditionally stable for some classes of equations but are more computationally expensive.

---

## Linear Stability Analysis

Stability is often analyzed using **linear stability analysis**, in which small perturbations are introduced and their evolution is studied.

For linear problems, this analysis provides precise stability criteria and guides the choice of time step and discretization parameters.

---

## von Neumann Stability Analysis

The most common technique used in this course is **von Neumann stability analysis**.

In this approach:
- is local
- Errors are decomposed into Fourier modes
- Each mode is analyzed independently
- Stability requires that the amplification factor of each mode has magnitude less than or equal to one

This method is particularly useful for periodic boundary conditions and linear problems.

The von Neumann analysis is local: Imagine that the coefficients of the different equations are so slowly varying as to be considered constant in space and time. In that case, the independent solutions, or eigenmodes, of the different equations are all of the form:

$$ u^n_j = \xi^n e^{ikj \Delta x}, \tag{1} $$

where $k$ is a real spatial wavenumber (which can have any value) and $\xi = \xi(k)$ is a complex number that depends on $k$. The key fact is that the time dependence of a single eigenmode is nothing more than successive integer powers of the complex number $\xi$. Therefore, the difference equations are unstable (have exponentially growing modes) if $|\xi(k)| > 1$ for _some_ $k$. The number is called the amplification _factor_ at a given wavenumber $k$.

Exercise [Ex 4](https://github.com/AST-Course/AST5110/blob/main/notebooks/ex_4.ipynb) is meant to deduce the Courant-Friedrichs-Lewy (CFL) condition stability for the FTCS and Lax methods.


---

## Stability vs. Accuracy

Stability is a necessary but not sufficient condition for accuracy.

- A scheme can be stable but highly inaccurate
- An accurate scheme can still be unstable if stability conditions are violated

Both stability and accuracy must be considered when designing numerical methods.


---

## Stability for Various Operators

In section [PDE classification](https://github.com/AST-Course/AST5110/wiki/Introduction-to-PDEs-and-classifications), we classified the PDEs in different ways accordingly, if it is a numerical or mathematical approach. Here, we will subclassify the Cauchy problems of PDEs according to their result from applying von Neumann's stability analysis.

Let's consider the following three terms on the right-hand side of this expression:

$$\frac{\partial u}{\partial t} = - a\, u - b\,\frac{\partial u}{\partial x} - c\, \frac{\partial^2 u}{\partial x^2} \tag{2}$$

where $a$, $b$, and $c$ are constant. The first term on the right-hand side is a source term, the second is an advective term, and the last is a diffusive one. We already deduced the CFL condition in [Ex 4](https://github.com/AST-Course/AST5110/blob/main/notebooks/ex_4.ipynb). Let's do the same for a source term or a diffusive term:

---

### Stability of Source Operators

$$\frac{\partial u}{\partial t} = - S(u) \tag{3}$$

For instance, for a 2nd order cell-centered scheme, the Courant condition is:

$$dt\, S'(u) \leq 1 \tag{4}$$

i.e., the Courant-Friedrichs-Lewy condition for the source term in expression (2) is:

$$dt\, a \leq 1 \tag{5}$$

---

### Stability of Advection Operators

See [Ex 4](https://github.com/AST-Course/AST5110/blob/main/notebooks/ex_4.ipynb)

---

### Stability of Diffusive Operators


Diffusive terms place strong constraints on time step size for explicit methods.
For second-order diffusion, stability typically requires:

$$\frac{\partial u}{\partial t} = - \frac{\partial ^2 G(u)}{\partial x^2}  \tag{6}$$

For instance, for a 2nd order cell-centered scheme, the Courant condition is:

$$\frac{dt\, G'(u)}{dx^2} \leq 1 \tag{7}$$

i.e., the Courant condition for the diffusive term in expression (2) is:

$$\frac{dt\, c}{dx^2} \leq 1 \tag{8}$$

---


Note that the stability criteria depend differently on the grid size ($dx$) in these three terms. Consequently, the maximum time-step size in which the method is stable is invariant with $dx$ for a source term. On the contrary, the maximum time-step will decrease linearly with $dx$ for the advection term and quadratically with a diffusive term. As a result, a diffusive term is highly stiff, and increasing the spatial resolution largely decreases the step size. For more details, please look at the exercise [Ex 5](https://github.com/AST-Course/AST5110/blob/main/notebooks/ex_5.ipynb).


---


## Relation to Course Exercises

Stability analysis is a recurring theme throughout the course:

- Stability of finite difference schemes in early exercises
- CFL constraints for advection equations
- Stability of Lax-type schemes
- Interaction between stability and diffusion or hyper-diffusion

Important: to solve the full eq. (2), it is required to perform the von Neumann instability of the entire expression unless each term is solved using an [operation splitting](https://github.com/AST-Course/AST5110/wiki/Operator-splitting).

In exercises 2 and 3, we learned that some numerical discretization methods are stable and others are not. To further understand this, let's introduce von Neumann's stability analysis.

See:
https://github.com/AST-Course/AST5110/wiki/Notebooks-and-concepts

---

## Key Points

- Stability controls the growth of numerical errors
- Explicit schemes are typically conditionally stable
- von Neumann analysis is a key diagnostic tool
- CFL conditions are central for hyperbolic problems
- Stability and accuracy must be considered together

---


