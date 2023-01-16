Rieman problem is of great interest for several reasons. Its analytical solution provides a good test for any numerical codes. More generally, its self-similar or self-preserving solution allows having a unique variable ($x/t$) instead of $x$ and $t$ separately. It provides a great example of waves and shocks. Therefore, Riemann's methods improve both waves (characteristics) and non-smooth waves (shocks and contacts). The literature is very extended; here, I pretend to provide a small sample and an idea of those methods. 

The exact solutions of Riemann solvers are too expensive for many applications. Therefore, the non-linear flux functions are replaced by locally linearized approximate flux functions. There are many options, and here we provide a single example. 

# Approximate method: 

The two most popular linear approximations for a non-linear scalar function $f(u)$ are tangent and secant line approximations. The tangent line about $u_L$ is: 

$f(u) \approx a(u_L) (u-u_L) + f(u_L),$

where $a(u) = f'(u)$. This solution is best near $u_L$ and gets progressively worse away from $u_L$. Similarly, the tangent line about $u_R$ is: 

$f(u) \approx a(u_R) (u-u_R) + f(u_R),$

It is desired to find a linear approximation that clings to the function in the entire interval $u_L$ and $u_R$. In particular, 

$f(u) \approx a(u_RL) (u-u_R) + f(u_R),$

where 

$a(u_RL) = \frac{f(u_R)-f(u_L)}{u_R-u_L}$

Roe's method finds a linear solution of the above in the Euler eq.






