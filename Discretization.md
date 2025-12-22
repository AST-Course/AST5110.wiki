# Discretization

This document introduces the concept of **discretization**, which is fundamental to all numerical methods used in this course.
Discretization is the process of approximating continuous mathematical expressions—such as functions, derivatives, and differential equations—by discrete representations that can be evaluated numerically.

Physical laws are typically expressed in continuous form, for example as differential equations involving functions of space and time.
Computers, however, can only operate on finite sets of numbers.

Discretization bridges this gap by:

- Replacing continuous variables with values on a discrete grid
- Approximating derivatives using algebraic expressions
- Reducing differential equations to systems of algebraic equations

When we _sample_, or _discretize_ a function of $n$ variables, we convert it into an $n$-dimensional array. It is then easy to operate on that array using the matrix calculus capabilities of various computer languages (e.g., C, Fortran, IDL, Matlab, Python, etc.). For instance, a function of two variables $h(x, y)$ after discretization turns into a 2-dimensional array. Once a function has been sampled, finite differencing permits the calculation of derivatives with a high level of accuracy when the function is sufficiently smooth.

Once a function has been sampled, _finite differencing_ permits the calculation of derivatives with a high level of accuracy when the function is sufficiently smooth.

## 1. Spatial Discretization: A sampling of a function of a single variable

Consider a continuous function $h(x)$ which has been sampled at the points $(x_0, x_1, ..., x_i, ..., x_{n−1})$, as shown in the figure:

![fig_ex_1a](figures/fig_ex_1a.png)

In a discretized representation, the interval is divided into a finite number of grid points:

$$ x_i = x_0 + i\,\Delta x, \quad i = 0, 1, \dots, N $$

where $\Delta x$ is the grid spacing.

The pairs of points in the sample are: $(x_0, h_0), (x_1, h_1), ..., (x_i, h_i), ..., (x_{n−1}, h_{n−1})$, where the symbol $h_i$ is meant to indicate $h(x_i)$. We store the values $x_i$ in an array that we shall call, e.g., $xx$. Similarly, the values $h_i$ will be stored in an array of an arbitrary name, like $hh$.

## 2. Calculation of the derivative through finite differences approximation

Derivatives are approximated using finite differences.

The simplest ways to calculate a numerical approximation for the derivative of that function are approximated using finite differences quotients of _first differences_. These simple examples include:

### Forward Difference

\[
\left.\frac{\partial h}{\partial x}\right|_i
\approx
\frac{h_{i+1} - h_i}{\Delta x}
\]

### Backward Difference

\[
\left.\frac{\partial h}{\partial x}\right|_i
\approx
\frac{h_i - h_{i-1}}{\Delta x}
\]

### Central Difference

\[
\left.\frac{\partial h}{\partial x}\right|_i
\approx
\frac{h_{i+1} - h_{i-1}}{2\Delta x}
\]

These approximations differ in accuracy and stability properties, which are analyzed later in the course.

## 3. Order of Accuracy and Truncation Error

A finite difference approximation introduces a **truncation error** due to neglected higher-order terms in the Taylor expansion.

Lets focus on the _Forward Difference_, and call $(\Delta x_i) = x_{i+1}−x_i$ and $(\Delta h_i) = h_{i+1}−h_i.$ Through a Taylor expansion, it is easy to check that the derivative at $x_{i+1/2}$ equals the ratio (1) plus a rest term of order $(\Delta x_i)^2$. The rest tends to zero when the sampling becomes infinitely good:

$$\frac{\Delta h_i}{\Delta x_i} = h'(x_{i+1/2}) + O[(\Delta x_i)^2] \xrightarrow[(\Delta x_i) \rightarrow 0]{} h'(x_{1+1/2}) \tag{2}$$

Because of the quadratic dependence on x, we shall say that the ratio (1) is a _second-order_ approximation to the derivative of h at the intermediate points $x_{i+1/2}$. Programming the finite difference ratio (1) is very simple in computer languages like C, Fortran, IDL, Matlab, Python, or Matlab.

An approximation is said to be of order $p$ if the error scales as:

$$\mathcal{O}(\Delta x^p)$$

Higher-order schemes generally provide more accurate results for smooth solutions but may require additional grid points and careful treatment near boundaries.

Proceed to exercise, [ex_1](https://github.com/AST-Course/AST5110/blob/main/notebooks/ex_1.ipynb).

Note that the grid points now become cell centers located at $x_i$, and we cell interfaces or cell walls located at:

$$x_{i+1/2} = \frac{1}{2}(x_i+x_{i+1}) \tag{3}$$

where the subscript $+\frac{1}{2}$ is just a notational trick to denote “in-between $i$ and $i + 1$”. Note that if we have a grid of $N$ cell centers, we have $N − 1$ cell interfaces. But it is also important to note that the cells $i = 1$ (left boundary) and $i = N$ (right boundary) also have to have a cell wall at $i = 1/2$ and $i = N + 1/2$. Eq. (1) does not clearly define the location of these boundary cell walls. We will take them to be at:

$$x_{1/2} = x_1 − \frac{1}{2}(x_2 − x_1) \tag{4} $$

$$x_{N+1/2} = x_N + \frac{1}{2}(x_N − x_{N−1}) \tag{5} $$

This then makes a total of $N + 1$ cell interfaces. Let us define, as before, the cell spacing to be $\Delta x_{i+1/2} = x_{i+1} −x_i$ and $\Delta x_i = x_{i+1/2} −x_{i−1/2}$. Then, we can write $\Delta x$ for both quantities for constant spacing.

Note: Here we assume the distances between all pairs of grid points are constant, but in realistic applications, the grid points are usually distributed at different distances (non-uniform grid), in which case one may use coordinate transformation to "map" the non-uniform physical grid to a uniform computational grid.

## 4. A case with a higher order of approximation (analytical proof)

The finite-difference formula used so far is simple and friendly. Still, it is too poor in many cases: having a quadratic convergence rate (i.e., with the error decreasing as $(\Delta x)^2$) is often insufficient. Therefore, in many numerical codes, high-order spatial differentiation is used: derivation (and interpolation) formulas have been used that approach the exact value with a convergence rate proportional to $(\Delta x)^4$ or even $(\Delta x)^6$.

In [ex_1](https://github.com/AST-Course/AST5110/blob/main/notebooks/ex_1.ipynb), we would like to check one of those formulae. We would like to find one such higher-order formula using the same grid and function discretization used so far. Then, using Taylor expansion formulas like Equations (4) and (5) not only for $f(x_i)$, $f(x_{i+1})$, but also for $f(x_{i+2})$, $f(x_{i−1})$, and keeping terms up to $O[(\Delta x)^5]$, conclude, through the elimination of terms between them, that:

$$f'(x_{i}) = \frac{f(x_{i-2})-8f(x_{i-1})+8f(x_{i+1})-f(x_{i+2})}{12 \Delta x} + O[(\Delta x)^4]  \tag{6} $$

Proceed to exercise, [ex_1](https://github.com/AST-Course/AST5110/blob/main/notebooks/ex_1.ipynb).

**To determine the order of any function numerically, we refer to the exercise [ex_1b_ext](https://github.com/AST-Course/AST5110/blob/main/notebooks/ex_1_ext.ipynb).**

## 5. 6th order derivative (Bifrost)

Bifrost, Ebysus, and other well-known MHD numerical codes in solar physics use a 6th-order accurate method -- involving neighboring points on each side -- for determining partial derivatives. The result is returned at a point that is shifted a half gridpoint up or down relative to the input values (not necessarily the same for other high-order methods). This is indeed often the point where the result is needed, and this circumstance is the main advantage of the staggered grid method in the first place (see Section [Staggered mesh](Staggered-mesh)). The derivative operator is obtained through simple permutations of indices:
<!-- FZ: Advantages of staggered-mesh can be related to 1D MHD equations and the MHD Riemann solvers  -->

$$ \frac{\partial F_{i,j,k}}{\partial x} = f_{i+1/2,j,k}' = \frac{a}{\Delta x}(f_{i,j,k} - f_{i+1,j,k}) + \frac{b}{\Delta x}(f_{i-1,j,k} - f_{i+2,j,k})  + \frac{c}{\Delta x}(f_{i-2,j,k} - f_{i+3,j,k}) \tag{7}$$

where $a=1-3b+5c$,  $b=\frac{1}{24}-3c$, and $c=\frac{3}{640}$. Note if $c=0$ or $c=b=0$ produces a 4th or 2nd-order accurate derivative. Note that here we have subscripts $i$, $i$, and $k$ to denote the grid points in three space dimensions.

The choice of a 6th-order derivative algorithm (instead of methods with the lower order and less communication) was based on tests that showed an enhanced noise level at wavenumbers (used to define the highest spatial frequency shortest wavelength that can be accurately represented on a discrete grid) close to the Nyquist wavenumber with a lower-order operator. Suppressing this noise requires higher diffusion coefficients, resulting in an effectively lower resolution (see section [Hyper diffusive](Hyper-diffusive)). On balance, using the higher order expressions is more efficient regarding computer time, memory, and disc space.


## Key Takeaways

- Discretization converts continuous equations into computable form
- Finite difference schemes approximate derivatives with known accuracy
- The choice of discretization affects stability and convergence
- Boundary conditions are an essential part of any discretized problem

Discretization forms the foundation for all subsequent numerical methods covered in this course.
