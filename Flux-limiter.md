TVD schemes are immense, and here we will give only a very short sample to give an idea of this approach. TVD can be logically separated by flux-averaged (or flux-reconstructed) methods and solution-averaged methods (reconstruction-evolution methods). At the same time, the former can be divided into three groups: flux-limited, flux-corrected, and self-adjusting hybrid methods, but essentially all three are the same. 

For linear systems of equations, flux averaging is the same as solution averaging. In other words, if $f(u) = a\, u$ where $a$ is a constant, averaging to find $u$ and then finding $f(u)$ is the same as averaging to find $f(u)$ directly. However, this is usually not the same for non-linear equations with non-linear fluxes. 

*Flux-limited methods. 

Flux-limited methods combine two so-called first-generation methods. Therefore, for a scalar conservative law, flux-limited methods are defined as follows: 

$u^{n+1} = u_i^{n} - \lambda (\hat{f}^n_{i+1/2}+\hat{f}^n_{i-1/2})$

where 

\hat{f}^n_{i+1/2} = \hat{f}^{(1)}_{i+1/2} + \phi^n_{i+1/2}(\hat{f}^{(2)}_{i+1/2}-\hat{f}^{(1)}_{i+1/2})$




