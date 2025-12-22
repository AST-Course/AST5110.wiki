# Notebooks and Concepts Covered in the Course


This page provides an overview of the **Jupyter Notebooks** included in this course and the corresponding numerical concepts and functions you are expected to implement in the library (`nm_lib`).  
The notebooks are located in the `notebooks/` directory of the course repository.  
The template functions that you must complete are in the [nm_lib/nm_lib/nm_ex](https://github.com/AST-Course/nm_lib/tree/master/nm_lib/nm_ex) directory and are referenced below. :contentReference[oaicite:0]{index=0}

---

## Overview Table

| **Notebook** | **Related Concept(s)** | **nm_lib File(s)** | **Functions to Implement** |
|--------------|------------------------|---------------------|----------------------------|
| `ex_1.ipynb` | Discretization | `nm_lib_ex_1.py` | `deriv_fwd`, `deriv_4tho` |
| `ex_1_ext.ipynb` | Numerical order and convergence | `nm_lib_ex_1.py` | `deriv_cent`, `order_conv` |
| `ex_2a_analytical.ipynb` | Characteristics of PDEs | _None_ | _None_ |
| `ex_2b.ipynb` | Discretization and simple advection | `nm_lib_ex_2.py` | `step_adv_burgers`, `evolv_adv_burgers`, `cfl_adv_burger` |
| `ex_3.ipynb` | Staggered mesh and stability | `nm_lib_ex_3.py` | `step_uadv_burgers`, `evolv_uadv_burgers`, `deriv_bck` |
| `ex_4.ipynb` | Stability analysis | `nm_lib_ex_4.py` | `evolv_Lax_uadv_burgers` |
| `ex_4b.ipynb` | Conservative schemes | _None specified_ | _None specified_ |
| `ex_5.ipynb` | Implicit methods | `nm_lib_ex_5.py` | `step_diff_burgers`, `cfl_diff_burger`, `Newton_Raphson`, `jacobian`, `taui_sts`, `evol_sts` |
| `ex_6.ipynb` | Operator splitting | `nm_lib_ex_6.py` | `ops_Lax_LL_Add`, `ops_Lax_LL_Lie`, `ops_Lax_LL_Strang`, `hyman_pred`, `hyman_corr` |
| `project.ipynb` | Project combining multiple topics: flux limiters, staggered mesh, hyper-diffusive methods, Riemann solvers | _Various_ | _See notebook instructions_ |


| Jupyter Notebook | Related Wiki Topics | nm_lib files | Functions|
|---|---|---|---|
| ex_1.ipynb | Discretization | nm_lib_ex_1.py | deriv_fwd, deriv_4tho |
| ex_1_ext.ipynb | Numerical order | nm_lib_ex_1.py | deriv_cent, order_conv |
| ex_2a_analytical.ipynb | Characteristics | None | None |
| ex_2b.ipynb | Discretization | nm_lib_ex_2.py | step_adv_burgers, evolv_adv_burgers, cfl_adv_burger |
| ex_3.ipynb | Staggered mesh, Stability | nm_lib_ex_3.py | step_uadv_burgers, evolv_uadv_burgers, deriv_bck |
| ex_4.ipynb | Stability | nm_lib_ex_4.py | evolv_Lax_uadv_burgers |
| ex_4b.ipynb | Conservative | None | None | 
| ex_5.ipynb | Implicit methods | nm_lib_ex_5.py | step_uadv_burgers, cfl_diff_burger,  step_diff_burgers, NR_f, jacobian, Newton_Raphson, NR_f_u, jacobian_u, Newton_Raphson_u, taui_sts, evol_sts|
| ex_6.ipynb | Operator splitting | nm_lib_ex_6.py | ops_Lax_LL_Add, ops_Lax_LL_Lie, ops_Lax_LL_Strang, osp_Lax_LH_Strang, Hyman, hyman_corr, hyman_pred |
| project.ipynb | Flux limiter, Staggered mesh, Hyper diffusive, Home, Riemann solvers, Stability, Discretization | All|
