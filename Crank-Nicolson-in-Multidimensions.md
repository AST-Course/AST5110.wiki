# 2 Crank-Nicolson in Multidimensions (ADI methods)

Here we introduce the **Crank–Nicolson method in multiple spatial dimensions**.
The Crank–Nicolson scheme is a second-order accurate implicit time integration method that is widely used for parabolic partial differential equations (PDEs), particularly diffusion-type problems.

In AST5110, the multidimensional Crank–Nicolson method is used to illustrate how implicit methods extend to higher dimensions and how operator splitting can be employed to reduce computational complexity.

---

## Review of the Crank–Nicolson Method
For a time-dependent equation of the form

$$\frac{\partial u}{\partial t} = \mathcal{L}(u),$$

the Crank–Nicolson discretization is given by

$$u^{n+1}=u^n+\frac{\Delta t}{2}\left[\mathcal{L}(u^n)+\mathcal{L}(u^{n+1})\right].$$

Properties:
- Second-order accurate in time
- Unconditionally stable for linear diffusion problems
- Time-centered and weakly dissipative

---

## Multidimensional Diffusion Equation

Let us consider the two-dimensional diffusion equation,

$$\frac{\partial u}{\partial t} = D \left(\frac{\partial^2 u }{\partial x^2}+ \frac{\partial^2 u}{\partial y^2} \right)  \tag{2.1}$$

An explicit method can be generalized from the one-dimensional case in an obvious way. However, we have seen that diffusive problems are usually best treated implicitly. Suppose we implement the Crank-Nicolson scheme in two dimensions. This would give us

```math
u^{n+1} = u^n_{j,l} + \frac{1}{2} \alpha \left(\delta_x^2 u^{n+1}_{j,l} + \delta_x^2 u^{n}_{j,l}+\delta_y^2 u^{n+1}_{j,l} + \delta_y^2 u^{n}_{j,l}\right) \tag{2.2}
```

Here

$\alpha \equiv \frac{D \Delta t}{\Delta^2}$  where $\Delta \equiv \Delta x = \Delta y$

$\delta^2_x u^n_{j,l} \equiv u^n_{j+1,l} - 2u^n_{j,l}+u^n_{j-1},l $

and similarly for $\delta^2_y u^n_{j,l}$. This is certainly a viable scheme; the problem arises in solving the coupled linear equations. Whereas in one space dimension, the system was tridiagonal, that is no longer true, though the matrix is still very sparse.

## ADI Crank–Nicolson Scheme

Another possibility is a slightly different way of generalizing the Crank-Nicolson algorithm. It is still second-order accurate in time and space and unconditionally stable, but the equations are easier to solve than (2.2). Called the _alternating-direction implicit method_ (ADI), this embodies the powerful concept of _[operator splitting](Operator-splitting)_ or _time splitting_, about which we will say more below. Here, the idea is to divide each timestep into two steps of size $\Delta t/2$. Then, in each substep, a different dimension is treated implicitly:

```math
u^{n+1/2}_{j,l} = u^n_{j,l} + \frac{1}{2}\alpha\left(\delta^2_x u^{n+1/2}_{j,l} + \delta_y^2 u^n_{j,l}\right)
```

```math
u^{n+1}_{j,l} = u^{n+1/2}_{j,l} + \frac{1}{2}\alpha\left(\delta^2_x u^{n+1/2}_{j,l} + \delta_y^2 u^{n+1}_{j,l}\right) \tag{2.3}
```

The advantage of this method is that each substep requires only the solution of a simple tridiagonal system.

A typical ADI Crank–Nicolson step consists of two substeps:

1. Implicit in \(x\), explicit in \(y\)
2. Implicit in \(y\), explicit in \(x\)

This reduces the multidimensional problem to a sequence of one-dimensional implicit solves, each involving banded matrices.

Properties:
- Second-order accurate in time
- Much lower computational cost
- Widely used in multidimensional diffusion problems

## Stability and Accuracy

The Crank–Nicolson method in multiple dimensions retains unconditional stability for linear diffusion problems.
However:

- Large time steps can still reduce accuracy
- Operator splitting introduces additional (but controlled) splitting error

Stability does not guarantee physical accuracy, and time step selection must still consider the desired temporal resolution.

---

## Boundary Conditions

Boundary conditions must be applied consistently in each implicit solve.
Common approaches include:

- Dirichlet boundary conditions
- Neumann boundary conditions
- Periodic boundaries

In ADI methods, boundary conditions are typically enforced separately for each substep.

---

## Relation to Course Exercises

Multidimensional Crank–Nicolson methods appear in the later parts of the course, particularly in exercises involving:

- Implicit diffusion
- Operator splitting techniques
- Comparison between fully implicit and split methods

See:
https://github.com/AST-Course/AST5110/wiki/Notebooks-and-concepts

---

## Key Points

- Crank–Nicolson is second-order accurate and implicit
- Direct multidimensional formulations lead to large coupled systems
- Operator splitting (ADI) greatly reduces computational cost
- Stability must be balanced against accuracy and splitting errors


