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


The table lists each Jupyter Notebook, the main numerical concepts it illustrates, the corresponding Python files in the course library, and the functions students are expected to implement and use. :contentReference[oaicite:1]{index=1}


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
