# Examples of hyperbolic numerical schemes

This document provides an overview of **numerical schemes for hyperbolic partial differential equations (PDEs)**.
Hyperbolic PDEs describe transport and wave phenomena and are central to many applications in astrophysics, including fluid dynamics and magnetohydrodynamics.

The focus is on illustrating commonly used numerical schemes, their properties, and their typical behavior when applied to advection-type equations.

---

## Hyperbolic Partial Differential Equations

A hyperbolic PDE is characterized by real characteristic curves and finite signal propagation speed.
A prototypical example is the linear advection equation:

$$\frac{\partial u}{\partial t} + c \frac{\partial u}{\partial x} = 0$$

where $$c$$ is the advection speed.

Hyperbolic equations can develop steep gradients and discontinuities even when starting from smooth initial conditions.

---

## Requirements for Numerical Schemes

Numerical schemes for hyperbolic PDEs must address several challenges:

- Accurate transport of information along characteristics
- Control of numerical diffusion and dispersion
- Stability under explicit time integration
- Proper handling of discontinuities and shocks

No single scheme is optimal in all situations; different schemes balance accuracy and robustness differently.

---

### finite-difference explicit schemes

The following are some well-known examples of finite-difference __explicit__ schemes for the scalar advection equation. C=center, F=forward, B=Backward, T=Time, S=Space, e.g., FTBS= _Forward-time backward-space_.'


| Name           | Difference equations| order (T/S) | Stability | Other Prop |
| ---            | ---                 | ---         | ---       |  ---       |
| explicit Euler (FTCS) | $$u^{n+1}_j = u^{n}_j - \frac{\Delta t}{2 \Delta x}\lambda(u^{n}_{j+1}-u^{n}_{j-1})$$ | (1st/2nd)  | No | |
| Upwind (FTFS) | $u^{n+1}_j = u^{n}_j - \frac{\Delta t}{\Delta x}\lambda(u^{n}_{j+1}-u^{n}_{j})$ |  (1st/1st)  | only for upwind prop | |
| Downwind (FTBS) | $u^{n+1}_j = u^{n}_j - \frac{\Delta t}{\Delta x}\lambda(u^{n}_{j}-u^{n}_{j-1})$ |  (1st/1st)  |  only for downwind prop | |
| Lax-Friedrichs | $u^{n+1}_j = \frac{1}{2}(u^{n}_{j-1}+u^{n}_{j+1}) - \frac{\Delta t}{2\Delta x}\lambda(u^{n}_{j+1}-u^{n}_{j-1})$ |  (1st/2nd)  | Yes | extremely diffusive |
| Lax-Wendroff | $u^{n+1}_j = u^{n} - \frac{\Delta t}{2\Delta x}\lambda(u^{n}_{j+1}-u^{n}_{j-1}) + \frac{(\Delta t)^2}{2(\Delta x)^2} \lambda^2 (u^{n}_{j+1}-2 u^{n}_{j}+u^{n}_{j-1})$ | (1st/2nd)  |   yes | diffusive at $k\Delta x$ |
| Beam-Warming | $u^{n+1}_j = u^{n} - \frac{\Delta t}{2\Delta x}\lambda(3 u^{n}_{j}-4u^{n}_{j-1}+u^n_{j-2}) + \frac{(\Delta t)^2}{2(\Delta x)^2} \lambda^2 (u^{n}_{j}-2 u^{n}_{j-1}+u^{n}_{j-2})$ | (1st/2nd)  | yes | conservative, and upwind |

Note: Some schemes may be stable for one type of problem but unstable for another type of problem. For example, FTCS is not stable for the scalar advection equation but is stable for the diffusion equation. Using the von Neumann analysis, such a difference can be observed quantitatively.


---

#### Predictor-Corrector explict scheme: 

#####  MacCormack Scheme

The **MacCormack scheme** is a predictor–corrector method.

Steps:
1. Predictor step using a forward difference
2. Corrector step using a backward difference

Properties:
- Second-order accurate
- Simple to implement
- Oscillatory near shocks without limiting

MacCormack’s method is often used in smooth-flow regimes.

---

#### Numerical Diffusion and Dispersion

Two common numerical artifacts in hyperbolic schemes are:

- **Numerical diffusion:** artificial smoothing of the solution
- **Numerical dispersion:** oscillatory behavior near sharp features

First-order schemes are typically diffusive, while higher-order schemes tend to be dispersive.

---

### finite-difference implicit schemes

The following are some well-known examples of finite-difference __implicit__ schemes for the scalar advection equation.

| Name           | Difference equations|  order | Stability | Other Prop |
| ---            | ---                 | ---    | ---       |  ---       |
| implicit Euler (BTCS) | $u^{n+1}_j = u^{n}_j - \frac{\Delta t}{2 \Delta x}\lambda(u^{n+1}_{j+1}-u^{n+1}_{j-1})$ | (1st/2nd)  |  yes  | has amplitude error but does not blow up |
| Upwind (BTFS) | $u^{n+1}_j = u^{n}_j - \frac{\Delta t}{\Delta x}\lambda(u^{n+1}_{j+1}-u^{n+1}_{j})$ |  (1st/1st) | highly unstable | despite that its implicit  |
| Downwind (BTBS) | $u^{n+1}_j = u^{n}_j - \frac{\Delta t}{\Delta x}\lambda(u^{n+1}_{j}-u^{n+1}_{j-1})$ |  (1st/1st)  | yes because its implicit |  extremely diffusive |


---

### finite-difference central schemes

The following are some well-known examples of finite-difference __central__ schemes for the scalar advection equation. Note that these are explicit methods and need initial conditions and $u^0$ and $u^1$.

| Name           | Difference equations| order | Stability | Other Prop |
| ---            | ---                 | ---   | ---       |  ---       |
| Leapfrog (CTCS) | $u^{n+1}_j = u^{n-1}_{j} - \frac{\Delta t}{2\Delta x}\lambda(u^{n}_{j+1}-u^{n}_{j-1})$ | (2nd/2nd)  |  Stable | has amplitude error but does not blow up, even larger than BTCS. |
| Upwind (CTFS) | $u^{n+1}_j = u^{n-1}_j - \frac{\Delta t}{\Delta x}\lambda(u^{n}_{j+1}-u^{n}_{j})$ |  (2nd/1st) |   Unstable | |
| Downwind (CTBS) | $u^{n+1}_j = u^{n-1}_j - \frac{\Delta t}{\Delta x}\lambda(u^{n}_{j}-u^{n}_{j-1})$ |   (2nd/1st) |  Unstable | |

## Content

  - [Hyper Diffusive methods](Hyper-diffusive)
  - [Riemann Solvers](Riemann-solvers)
  - [Staggered Mesh techniques](Staggered-mesh)