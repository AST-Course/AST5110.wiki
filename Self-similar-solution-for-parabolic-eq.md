# Self-Similar Solution for a Parabolic Equation

In here we introduce the concept of **self-similar solutions** for parabolic partial differential equations (PDEs), with the diffusion equation as the primary example.

Self-similar solutions are important both as analytical tools and as reference solutions for validating numerical methods, particularly in exercises involving diffusion and semi-explicit and implicit schemes in AST5110.

---

## Parabolic Equations and Diffusion

A prototypical parabolic PDE is the diffusion equation:

$$\frac{\partial u}{\partial t} = \eta \frac{\partial^2 u}{\partial x^2}  \tag{1}$$


where:
- $$u(x,t)$$ is the unknown field
- $$\eta$$ is the diffusion coefficient (assumed constant)

Diffusion equations exhibit smoothing behavior and spread information with a characteristic length scale that grows in time.

---

## What Is a Self-Similar Solution?

A **self-similar solution** is a solution whose shape is preserved under a suitable rescaling of variables.
Rather than depending on $$x$$ and $$t$$ independently, the solution depends on a combined similarity variable.

The central idea is to seek a solution of the form:

$$
u(x,t) = t^{-\alpha} \, f(\nu), \qquad \nu = \frac{x}{t^{\beta}},
$$

where $$\alpha$$ and $$\beta$$ are scaling exponents and $$f$$ is a dimensionless profile function.

---

Let us consider the following parabolic Eq.

$$\frac{\partial u}{\partial t} = \eta \frac{\partial^2 u}{\partial x^2}  \tag{1}$$

This equation can be written in a more general form

$$\frac{\partial u}{\partial t}=\frac{1}{r^{s-1}}\frac{\partial}{\partial r}\left(r^{s-1}D(u)\frac{\partial u}{\partial r}\right), \quad D(u)=Ku^{n} \tag{2}$$

where $K$ is a constant, $n>0$ is the (positive) nonlinearity exponent, and $s\in\{1,2,3\}$ is the number of space dimensions. For a one-dimensional equation like Eq.(1), we have $s=1$, and thus $r=x$. For the limiting case of $n\rightarrow0$, the general form reduces to Eq.(1), with $K=\eta$.

Pattle's self-similar solution [1, 2, 3] is of the form

$$u(r,t)=u_0(1+\chi t)^{-\frac{s}{sn+2}} \left(1-\frac{r^2}{R^2(t)} \right)^{\frac{1}{n}}$$

for $r < R(t)$, and 0 otherwise, where

$$R(t)= R_0(1+\chi t)^{\frac{1}{sn+2}}, \quad \chi=\frac{sn+2}{n}\cdot\frac{2D(T_0)}{R_0} $$

For the one-dimensional linear equation, the solution becomes 

$$u(x,t)=u_0(1+\chi t)^{-\frac{1}{2}} \exp\left(-\frac{x^2}{2R_{\sigma}^2(t)} \right)$$

where $R_{\sigma}(t)=R_{\sigma 0}(1+\chi t)^{\frac{1}{2}}$, $\chi=\frac{2 \eta}{R_{\sigma 0}^2}$. Here 
where $R_{\sigma}(t)$ is the standard deviation of the Gaussian distribution. The total quantity is $\phi_0=(2\pi)^{\frac{1}{2}}u_0R_{\sigma 0}$. 

Key properties:
- The solution remains Gaussian in shape
- The width grows like \(\sqrt{t}\)
- The amplitude decreases like \(t^{-1/2}\)
- The total integral \(\int u\,dx\) is conserved

---

## General Interpretation

Self-similar solutions provide insight into:

- How solutions spread in time
- Conservation properties
- Scaling behavior of parabolic systems

They also offer exact benchmark solutions that can be used to test:

- Convergence rates
- Implementation of diffusion operators
- Boundary condition handling
- Time integration accuracy

---

## Relation to Course Exercises

The 1D solution can be used to test the implementation in [ex_5](https://github.com/AST-Course/AST5110/blob/main/notebooks/ex_5.ipynb). Note: here, $u_0 = \max[u(t = 0)]$ is the initial representative peak value.

Self-similar diffusion solutions are relevant in exercises involving:

- Diffusion and implicit schemes
- Crank–Nicolson methods
- Super time stepping
- Error and convergence verification against analytical solutions

See:
https://github.com/AST-Course/AST5110/wiki/Notebooks-and-concepts

---

## Key Points

- Parabolic (diffusion) equations have a natural scaling length $$\propto \sqrt{t}$$
- Self-similar solutions depend on a combined variable $$x/\sqrt{t}$$
- The fundamental diffusion solution is Gaussian
- Self-similar solutions are useful for validation and error analysis

---

## References

[1] [Pattle, R. E. 1959, Q. J. Mech. Appl. Math., 12, 407](https://academic.oup.com/qjmam/article/12/4/407/1851084)

[2] [Furuseth, S. V., Cherry, G., & Martínez-Sykora, J. 2024, A&A, 659, A186](https://doi.org/10.1051/0004-6361/202451707)

[3] [Moreno-Insertis, F., Nóbrega-Siverio, D., Priest, E. R., & Hood, A. W. 2022, A&A, 662, A42](https://www.aanda.org/articles/aa/pdf/2022/06/aa41449-21.pdf)

[4] [Furuseth, S. V., Cherry, G., Martinez-Sykora, J.](https://ui.adsabs.harvard.edu/abs/2024A%26A...691A..79F/abstract)