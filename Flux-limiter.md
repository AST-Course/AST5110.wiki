TVD schemes are immense, and here we will give only a very short sample to give an idea of this approach. TVD can be logically separated by flux-averaged (or flux-reconstructed) methods and solution-averaged methods (reconstruction-evolution methods). At the same time, the former can be divided into three groups: flux-limited, flux-corrected, and self-adjusting hybrid methods, but essentially all three are the same. 

For linear systems of equations, flux averaging is the same as solution averaging. In other words, if $f(u) = a\, u$ where $a$ is a constant, averaging to find $u$ and then finding $f(u)$ is the same as averaging to find $f(u)$ directly. However, this is usually not the same for non-linear equations with non-linear fluxes. 

*Flux limited methods. 


