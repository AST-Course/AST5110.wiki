Rieman problem is of great interest for several reasons. Its analytical solution provides a good test for any numerical codes. More generally, its self-similar or self-preserving solution allows having a unique variable ($x/t$) instead of $x$ and $t$ separately. It provides a great example of waves and shocks. Therefore, Riemann's methods improve both waves (characteristics) and non-smooth waves (shocks and contacts). The literature is very extended; here, I pretend to provide a small sample and an idea of those methods. 

The exact solutions of Riemann solvers are too expensive for many applications. Therefore, the non-linear flux functions are replaced by locally linearized approximate flux functions. There are many options, and here we provide a single example. 

## Three-wave approximate method (secant and tangent lines): 

The two most popular linear approximations for a non-linear scalar function $f(u)$ are tangent and secant line approximations. The tangent line about $u_L$ is: 

$f(u) \approx a(u_L) (u-u_L) + f(u_L),$

where $a(u) = f'(u)$. This solution is best near $u_L$ and gets progressively worse away from $u_L$. Similarly, the tangent line about $u_R$ is: 

$f(u) \approx a(u_R) (u-u_R) + f(u_R),$

It is desired to find a linear approximation that clings to the function in the entire interval $u_L$ and $u_R$. In particular, 

$f(u) \approx a(u_{RL}) (u-u_R) + f(u_R),$

where 

$a(u_{RL}) = \frac{f(u_R)-f(u_L)}{u_R-u_L}$

Roe's method finds a linear solution of the above in the Euler eq.

## One-wave approximate method: 

Roe's may still be too expensive. Consider the following linear flux function: 

$\bf{ f(u)} = r_{RL} \bf{u} + \bf{b_{RL}}$

where $r_{RL}$ is any constant scalar and $b_{RL}$ is a any constant vector. Then an approximate linear Rieman problem is: 

$\frac{\partial \bf{u}}{\partial t} + \frac{\partial}{\partial x}(r_{RL} \bf{u} + \bf{b_{RL}}) = \frac{\partial \bf{u}}{\partial t} + r_{RL} \frac{\partial \bf{u}}{\partial x} = 0$

Rankine-Hugoniot relations says: 

$\bf{f}(\bf{u_R}) - \bf{f}(\bf{u_L}) = S(\bf{u}_L-\bf{u}_R)$

so, 

$r_{RL} = S$

Unfortunately, for a single right running shock, a single left running shock, and a single contact, S will follow: 

$S = u_{RL} + a_{RL},$ 
$S = u_{RL} - a_{RL},$ 

and 

$S = u_{R} = u_L = u_{RL}$ 

And there is no simple way to choose between the three speeds. So we usually define $r_{RL}$ as the largest characteristic value of  $|A_{RL}|$. 

You may test your own Riemann solver in [ex_4b](https://github.com/AST-Course/AST5110/blob/main/notebooks/ex_4b.ipynb), and also compare the Riemann solver with the conservative finite-difference discretization in [Conservative](https://github.com/AST-Course/AST5110/wiki/Conservative). 

### Optional exercise

In [ex_4c](https://github.com/AST-Course/AST5110/blob/main/notebooks/ex_4b.ipynb), you may try to derive the conservative formulation of the MHD equations in [ex_2c_MHD](https://github.com/AST-Course/AST5110/blob/main/notebooks/ex_2c_MHD.ipynb) from their "original" formulation.




