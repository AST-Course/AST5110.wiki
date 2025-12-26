# Conservation vs. non-conservation forms of the hydrodynamic equations

The hydrodynamic (HD) equations are important partial differential equations (PDEs) for various physical problems. In astrophysics, the HD equatinos can be used to describe the dynamics of: stellar atmospheres, accretion disks, inerstellar medium, etc. 


While being well-known, solving the HD equations is not a trivial task. In [Examples-of-hyperbolic-numerical-schemes-book](https://github.com/AST-Course/AST5110/wiki/Examples-of-hyperbolic-numerical-schemes-book), we mention that a numerical method may be stable for one type of PDEs, but may be unstable for anther type of equations. Therefore, it is important to know what type of equations they are. Sometimes a system of equations may also include more than one type of equations (or terms). For example, we have mentioned the advective and diffusive Burger's equations:


$$
\frac{\partial u}{\partial t} = u\frac{\partial u}{\partial x} \quad \text{and} \quad \frac{\partial u}{\partial t} = \nu \frac{\partial^2 u}{\partial x^2}
$$

They may be combined, becoming 

$$
\frac{\partial u}{\partial t} = u\frac{\partial u}{\partial x}+ \nu \frac{\partial^2 u}{\partial x^2}
$$

which is not simply a hyperbolic equation or a parabolic equation. 

Following [Introduction-to-PDEs-and-classifications](https://github.com/AST-Course/AST5110/wiki/Introduction-to-PDEs-and-classifications), and [Conservative](https://github.com/AST-Course/AST5110/wiki/Conservative), we introduce the conservative form of the HD equations.

The HD equations below describe the evolution of density, velocity, and internal energy, using the continuum __fluid__ assumption, in which case particle behaviours are omitted.

#### 1. **The mass continuity equation:**
$$
\frac{\partial \rho}{\partial t} + \nabla \cdot (\rho \mathbf{u}) = 0
$$
- $\rho$: fluid density 
- $\mathbf{u}=(u, v, w)^T$: velocity

Note: for incompressible fluid, e.g., water in room temperature, density is constant and thus the equation becomes $\nabla \cdot \mathbf{u} = 0$. While the other equations below can be simplified correspondingly, this zero divergence constraint on the velocity field in fact brings challenges to designing numerical methods. In this exercise, the density is not assumed to be constant, meaning that the fluid is __compressible__.

#### 2. **The equation of motion:**
$$
\rho\frac{\partial \mathbf{u}}{\partial t} + \rho\mathbf{u}(\nabla\mathbf{u} )  = - \nabla p +  \nabla\cdot\sigma+ \mathbf{f}
$$
 
- $p$: pressure
- $\mu$: dynamic viscosity, which is a constant here (the NS equations become the Euler equations when $\mu=0$, not further discussed)
- $\mathbf{f}$: body force per unit volume, e.g., gravity
- $\mathbf{\sigma}$: viscous stress tensor, where $\sigma_{ij}=\mu\left(\frac{\partial u_i}{\partial x_j}+\frac{\partial u_j}{\partial x_i}-\frac{2}{3}\frac{\partial u_k}{\partial x_k}\delta_{ij}\right)$

#### 3. **The energy Equation:**
$$
\rho \frac{\partial e}{\partial t} + \rho\mathbf{u}\nabla \cdot e = -p(\nabla \mathbf{u}) + \sigma(\nabla\mathbf{u}) + \nabla \cdot (k \nabla T)
$$ 

- $e$: specific internal energy (energy per unit mass)
- $T$: temperature
- $k$: thermal conductivity

It is necessary to have the equation of state (EoS) to close the equtions. For ideal gas, the EoS can be written as $\rho e=\frac{p}{\gamma-1}$, where $\gamma$ is the ratio of specifc heat, or adiabatic index.  $\gamma$  is not necessarily a constant but frequently can be constant, and here we assume it is a constant for simplicity. When density and pressure are both known, temperature can be given according to $p=\rho RT$, where $R$ is the specific gas constant.


The equations given above are not conservative. In the conservative form of an equation, the variable being described can be and should be conserved, regardless of the numerical methods used. This property brings both physical and numerical advantages. Many numerical methods are designed based on the conservative forms of PDEs. For example, we have rewritten  the Burger's equation from its non-conservative form to the conservative form

$$
\frac{\partial u}{\partial t} = u\frac{\partial u}{\partial x} \quad \text{and} \quad \frac{\partial u}{\partial t} = \frac{\partial (u^2/2)}{\partial x}
$$

and a Riemann solvers has been used to solve the second form of the equation.

Following the steps below, the non-conservative HD equations can be transformed to the conservative form. To do so, we use the following vector calculus identity:

$$
\nabla\cdot\left(\mathbf{A}\otimes\mathbf{B}\right)=\mathbf{A}(\nabla\cdot\mathbf{B})+(\nabla\cdot\mathbf{A})\mathbf{B}
$$


__Step__ 1: the mass continuity equation is already conservative.

__Step__ 2: we may _left_ multiply the mass continuity equation by $\mathbf{u}$ and then add it to the  equation of motion. We thus obtain:

$$
\mathbf{u}\frac{\partial \rho}{\partial t} + \mathbf{u}\nabla \cdot (\rho \mathbf{u})+\rho\frac{\partial \mathbf{u}}{\partial t} + \rho\mathbf{u}(\nabla\mathbf{u} )= - \nabla p +  \nabla\cdot\sigma+ \mathbf{f}
$$

Then the left hand side can be written as 

$$
\frac{\partial (\rho\mathbf{u})}{\partial t} +\nabla\cdot\left(\rho \mathbf{u}\otimes\mathbf{u}\right)
$$

while the right hand side is already conservative (except that the source term cannot be conservative whatsoever).

__Step__ 3: To obtain the energy conservation equation, we should note that in this system, there are both internal energy and kinetic energy, and these two types of energy may transfer. Therefore, total energy $E=\rho e +\frac{1}{2}\rho\mathbf{u}^2$ should be conserved. 

We multiply the mass continuity equation by $\frac{1}{2}\mathbf{u}^2$ and the equation of motion by $\mathbf{u}$, and then we obtain

$$
\frac{1}{2}\mathbf{u}^2\frac{\partial \rho}{\partial t} + \frac{1}{2}\mathbf{u}^2\nabla \cdot (\rho \mathbf{u}) = 0
$$

and 

$$
\rho\mathbf{u}\cdot\frac{\partial \mathbf{u}}{\partial t} + \rho\mathbf{u}^2(\nabla\mathbf{u}) = - \mathbf{u}\cdot\nabla p +  \mathbf{u}\cdot(\nabla\cdot\sigma)+ \mathbf{u}\cdot\mathbf{f}
$$

respectively.

Adding these two equations together, we obtain the equation of kinetic energy 

$$
\frac{\partial (\frac{1}{2}\rho\mathbf{u}^2)}{\partial t}+ \nabla\cdot\left[(\frac{1}{2}\rho\mathbf{u}^2)\mathbf{u}\right]=- \mathbf{u}\cdot\nabla p +  \mathbf{u}\cdot(\nabla\cdot\sigma)+ \mathbf{u}\cdot\mathbf{f}
$$

__Step__ 4: Then we again multiply the  mass continuity equation by $e$, and add it to the energy equation, resulting in 

$$
e\frac{\partial \rho}{\partial t} + e\nabla \cdot (\rho \mathbf{u}) + \rho \frac{\partial e}{\partial t} + \rho\mathbf{u}\nabla \cdot e =\frac{\partial \rho e}{\partial t}+\nabla\cdot(\rho e \mathbf{u})= -p(\nabla \mathbf{u}) + \sigma(\nabla\mathbf{u}) + \nabla \cdot (k \nabla T)
$$ 

__Step__ 5: Finally, we add the equations of internal energy and kinetic energy, and then obtain

$$
\frac{\partial (\rho e+\frac{1}{2}\rho\mathbf{u}^2)}{\partial t}+\nabla\cdot\left[\rho e \mathbf{u}+(\frac{1}{2}\rho\mathbf{u}^2)\mathbf{u}+p\mathbf{u}\right]= \nabla\cdot(\sigma\cdot\mathbf{u}) + \nabla \cdot (k \nabla T)+ \mathbf{u}\cdot\mathbf{f}
$$

### Further questions:

__Question__ 1: Try to explain what type(s) of equations the NS equatinos may be.

__Question__ 2: In case you manage to figure out which terms in the NS equations are hyperbolic/parabolic/elliptic terms (if there are such terms in the equations), try to explain we numerical methods we have introduced could be used for solving these terms. Try to explain the advantages and disadvantages.

__Question__ 3: If $\nabla \cdot \mathbf{u} = 0$, what type of equation the mass continuity equation will become?


 