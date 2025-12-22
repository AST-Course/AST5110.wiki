# Notebooks and Concepts Covered in the Course


This page provides an overview of the **Jupyter Notebooks** included in this course and the corresponding numerical concepts and functions you are expected to implement in the library (`nm_lib`).  
The notebooks are located in the `notebooks/` directory of the course repository.  
The template functions that you must complete are in the [nm_lib/nm_lib/nm_ex](https://github.com/AST-Course/nm_lib/tree/master/nm_lib/nm_ex) directory and are referenced below.

---

## Overview Table

| **Notebook** | **Link** | **Related Concept(s)** | **nm_lib Module & Link** | **Functions to Implement** |
|--------------|----------|------------------------|---------------------------|----------------------------|
| Exercise 1 | [ex_1.ipynb](https://github.com/AST-Course/AST5110/blob/main/notebooks/ex_1.ipynb) | Discretization | [`nm_lib_ex_1.py`](https://github.com/AST-Course/AST5110/blob/main/nm_lib/nm_lib_ex_1.py) | `deriv_fwd`, `deriv_4tho` |
| Exercise 1 Extended | [ex_1_ext.ipynb](https://github.com/AST-Course/AST5110/blob/main/notebooks/ex_1_ext.ipynb) | Convergence & Order | [`nm_lib_ex_1.py`](https://github.com/AST-Course/AST5110/blob/main/nm_lib/nm_lib_ex_1.py) | `deriv_cent`, `order_conv` |
| Analytics for PDEs | [ex_2a_analytical.ipynb](https://github.com/AST-Course/AST5110/blob/main/notebooks/ex_2a_analytical.ipynb) | PDE Characteristics | _None_ | _None_ |
| Burgers’ Advection | [ex_2b.ipynb](https://github.com/AST-Course/AST5110/blob/main/notebooks/ex_2b.ipynb) | Advection Scheme | [`nm_lib_ex_2.py`](https://github.com/AST-Course/AST5110/blob/main/nm_lib/nm_lib_ex_2.py) | `step_adv_burgers`, `evolv_adv_burgers`, `cfl_adv_burger` |
| First Numerical Simulation | [ex_3.ipynb](https://github.com/AST-Course/AST5110/blob/main/notebooks/ex_3.ipynb) | Mesh & Stability | [`nm_lib_ex_3.py`](https://github.com/AST-Course/AST5110/blob/main/nm_lib/nm_lib_ex_3.py) | `step_uadv_burgers`, `evolv_uadv_burgers`, `deriv_bck`, `deriv_cent`, `deriv_upw` |
| Stability & Lax Scheme | [ex_4.ipynb](https://github.com/AST-Course/AST5110/blob/main/notebooks/ex_4.ipynb) | Stability Analysis | [`nm_lib_ex_4.py`](https://github.com/AST-Course/AST5110/blob/main/nm_lib/nm_lib_ex_4.py) | `evolv_Lax_uadv_burgers` |
| Conservative Methods (optional) | [ex_4b.ipynb](https://github.com/AST-Course/AST5110/blob/main/notebooks/ex_4b.ipynb) | Conservation Schemes | _None specified_ | _See notebook_ |
| Implicit Methods | [ex_5.ipynb](https://github.com/AST-Course/AST5110/blob/main/notebooks/ex_5.ipynb) | Implicit Time Integration | [`nm_lib_ex_5.py`](https://github.com/AST-Course/AST5110/blob/main/nm_lib/nm_lib_ex_5.py) | `step_diff_burgers`, `cfl_diff_burger`, `Newton_Raphson`, `jacobian`, `taui_sts`, `evol_sts` |
| Operator Splitting | [ex_6.ipynb](https://github.com/AST-Course/AST5110/blob/main/notebooks/ex_6.ipynb) | Operator Splitting | [`nm_lib_ex_6.py`](https://github.com/AST-Course/AST5110/blob/main/nm_lib/nm_lib_ex_6.py) | `ops_Lax_LL_Add`, `ops_Lax_LL_Lie`, `ops_Lax_LL_Strang`, `hyman_pred`, `hyman_corr` |
| Final Project | [project.ipynb](https://github.com/AST-Course/AST5110/blob/main/notebooks/project.ipynb) | Combined Methods | _Various modules_ | See project instructions |



The table lists each Jupyter Notebook, the main numerical concepts it illustrates, the corresponding Python files in the course library, and the functions students are expected to implement and use.


---

## Notes on Notebooks and Concepts

### General Structure

Each notebook is structured to guide you through a specific set of numerical modeling topics. They typically contain:

1. **Problem description and mathematical formulation**
2. **Code cells with explanations**
3. **Exercises that require implementing or completing functions in `nm_lib`**
4. **Plots or tests to demonstrate correctness**

The purpose of these notebooks is both **educational** and **practical**:  
they explain the concept in a computational context and require implementation of numerical methods that are essential for solving PDEs numerically.

---

## Relation to Course Concepts

The notebooks are organized to reflect the progression of the course syllabus:

- **Discretization and Finite Differences:**  
  Exploration of spatial derivatives and construction of basic derivative operators (`ex_1.ipynb`, `ex_1_ext.ipynb`). :contentReference[oaicite:2]{index=2}

- **Advection and Characteristics:**  
  Understanding advection equations, characteristics, and how to discretize them (`ex_2a_analytical.ipynb`, `ex_2b.ipynb`). :contentReference[oaicite:3]{index=3}

- **Stability and Mesh Techniques:**  
  Experiments with numerical stability, staggered meshes, and different derivative schemes (`ex_3.ipynb`, `ex_4.ipynb`). :contentReference[oaicite:4]{index=4}

- **Implicit Methods:**  
  Introduction of implicit schemes that allow larger time steps and improved stability (`ex_5.ipynb`). :contentReference[oaicite:5]{index=5}

- **Operator Splitting:**  
  Methods for combining numerical operators to treat complex PDEs (`ex_6.ipynb`). :contentReference[oaicite:6]{index=6}

- **Project Notebook:**  
  A capstone notebook that brings together several concepts (e.g., flux limiters, Riemann solvers) into a comprehensive numerical experiment (`project.ipynb`). :contentReference[oaicite:7]{index=7}

---

## Implementation Guidance

- Functions listed in the table should be **completed in the `nm_lib` library** before using them in the corresponding notebooks.
- It is recommended to **verify correctness on simple test problems** before applying methods to full exercises.
- Many notebooks require the use of **array operations, boundary conditions, and CFL conditions** as part of the exercise.

---
