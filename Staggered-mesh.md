# Staggered mesh


This document introduces **staggered meshes**, a numerical grid arrangement commonly used in the discretization of partial differential equations (PDEs), particularly in fluid dynamics and astrophysical simulations.

Staggered meshes are designed to improve numerical stability and accuracy by storing different physical quantities at different spatial locations within a grid cell.

---

## Motivation for Staggered Meshes

In many numerical schemes, especially for hyperbolic and mixed hyperbolic–parabolic PDEs, storing all variables at the same grid points can lead to:

- Spurious numerical oscillations
- Odd–even decoupling of solutions
- Reduced accuracy in derivative approximations

Staggered meshes mitigate these issues by offsetting the locations at which different variables are defined.

---

## Basic Concept

Lets introduce the standard hydrodynamic (HD) equations.

$$\frac{\partial \rho}{\partial t} = - \nabla \cdot {\bf p}$$

$$\frac{\partial {\bf p}}{\partial t} = - \nabla \cdot (\rho{\bf uu}) - \nabla P$$

$$\frac{\partial e}{\partial t} = - \nabla \cdot e{\bf u} - P\nabla \cdot u ...$$

or magneto-HD (MHD) equations. 

Let us focus only on the 1D continuity equation. In a discretized numerical model, we can write the following.

$$\frac{\rho_i^{n+1}-\rho_i^{n}}{\Delta t} = - \frac{p_{x_{i+1}}^n-p_{x_{i}}^n}{\Delta x}$$

To have flux conservation in the above, the various variables are defined in different mesh locations. 

In a one-dimensional staggered mesh:

- Scalar quantities (e.g. density, pressure) are defined at **cell centers**
- Fluxes or velocities are defined at **cell interfaces**

For a grid with spacing $$\Delta x$$:

- Cell centers are located at $$x_i = i\,\Delta x$$
- Cell interfaces are located at $$x_{i+1/2} = (i + 1/2)\,\Delta x$$

This arrangement naturally aligns fluxes with the locations where they are evaluated.

So if the density is defined at the center of the staggered mesh, the momentum is defined at the faces of the mesh, as represented in the figure below

![staggered-mesh](figures/staggered-mesh.png)

Note how the density and energy are centered, velocities, magnetic field and momentum at the faces, and current or electric field at the edges. Consequently, the result of a derivative is returned at a point that is shifted half grid point up or down relative to the input values. This is indeed often the point where the result is needed, and this circumstance is the main advantage of the staggered grid method. However, sometimes coefficients, variables, and derivatives are required at other positions within the staggered mesh. For this, one needs to realize interpolations to shift half the grid in the required direction.

---

## Staggered Meshes and Stability

Staggered meshes are closely connected to stability considerations.

By colocating fluxes and derivatives, staggered schemes often:
- Reduce numerical dispersion
- Improve stability properties
- Allow for larger stable time steps compared to collocated grids

Many classic stable schemes for hyperbolic PDEs rely on staggered discretizations.

---

## Examples in Numerical Schemes

Staggered meshes appear in several well-known numerical methods, including:

- Leapfrog schemes
- Certain Lax-type schemes
- Finite-volume methods with staggered variables
- Projection methods for incompressible flow

They are also widely used in magnetohydrodynamics (MHD) to preserve divergence constraints.

---

## Boundary Conditions

Implementing boundary conditions on staggered meshes requires special care, as variables are not all defined at the same locations.

Common approaches include:
- Ghost cells
- One-sided difference operators near boundaries
- Interpolation between staggered locations

Correct boundary treatment is essential for maintaining stability and accuracy.

---

## Advantages of Staggered Meshes

Staggered meshes offer several advantages:

- Improved representation of derivatives
- Better coupling between variables
- Reduced numerical artifacts
- Enhanced stability for certain schemes

They are particularly effective for advection and wave problems.

---

## Staggered mesh in Bifrost

As shown in the last subsection of [Discretization](Discretization), the derivative operations return the value half grid shifted. Sometimes, the variables need to be shifted half grid. Bifrost uses a 5th-order accurate interpolation method involving the same six neighboring points as the 6th-order spatial derivatives. The 5th-order interpolation operator is obtained through simple permutations of indices:

$$T_x (f_{i,j,k}) = f_{i+1/2,j,k} = a(f_{i,j,k} + f_{i+1,j,k}) + b(f_{i-1,j,k} + f_{i+2,j,k})  + c(f_{i-2,j,k} + f_{i+3,j,k}) $$

where $a=1-3b+5c$,  $b=\frac{1}{24}-3c$, and $c=\frac{3}{640}$. Note if $c=0$ or $c=b=0$ produces a 3rd or 1st-order accurate interpolation.

The choice of the 5th-order interpolation was based on tests that showed an enhanced noise level at a wavenumber close to the Nyquist wavenumber with lower-order operators.


## Relation to Course Exercises

Staggered meshes are introduced and used in the early numerical exercises, particularly in:

- Burgers’ equation with staggered variables
- Stability analysis of advection schemes
- Comparison between collocated and staggered discretizations

See:
https://github.com/AST-Course/AST5110/wiki/Notebooks-and-concepts

---

## Key Points

- Staggered meshes store different variables at different spatial locations
- They improve stability and accuracy for many PDEs
- Particularly useful for advection and wave problems
- Require careful treatment of boundaries


