# Exercise Instructions — AST5110

This document describes the recommended workflow for completing exercises in **AST5110** using a private GitHub fork of the course repository. The goal of this workflow is to ensure that your work is reproducible, clearly structured, and easy to review.


The course notebooks are located in the `notebooks/` directory, and the numerical method templates that you are required to complete are located in the `nm_lib/` directory.  
Each notebook explicitly states which functions must be implemented.

For an overview of how notebooks, concepts, and functions are related, see:

https://github.com/AST-Course/AST5110/wiki/Notebooks-and-concepts

The instructions are divided into six steps, each of which corresponds to a stage in the exercise process. The steps are as follows:

---

## 1. Create and Configure a Private Fork

**Create a Private Fork of the Course Repository:**

Before starting any exercises, create a **private fork** of the course repository.

1. Go to the course repository:  
    [AST5110 Repository](https://github.com/AST-Course/AST5110/)
2. Click **Fork** and create a private fork under your GitHub account.
3. Clone your fork locally:
   ```
   git clone git@github.com:<YOUR_USERNAME>/AST5110.git
   ```
4. Add the upstream repository:
   ```
   git remote add upstream git@github.com:AST-Course/AST5110.git
   ```

You should keep your fork synchronized with the upstream repository throughout the course.


By setting up your private fork following the instructions given in [creating a private fork](https://github.com/AST-Course/AST5110/wiki/Setup-private-fork).

---

## 2. Add Instructor Collaborators

To allow instructors to review your work, add them as collaborators to your private fork.

1. Go to your fork on GitHub.
2. Open **Settings → Manage access**.
3. Invite the following users:
   - `jumasy`
   - `a04051127` (or `fanzhan` when you use your uio github account)

---

## 3. Protect the Main Branch

To avoid accidental direct modifications to the `main` branch, it is recommended to enable branch protection.

  1. Go to **Settings → Branches** in your fork.
  2. Add a new rule under "Branch protection rules."
  3. Enable:
     - Require a pull request before merging
     - Require at least one review
  4. Optionally restrict direct pushes to instructors only.

---

## 4. Exercise Workflow

### 4.1 Create an Issue

For each exercise, create a GitHub issue in your fork.

Recommended title format:
```
Exercise <N>: <Short description>
```

Example:
```
Exercise 2b: Burgers advection scheme
```

---

### 4.2 Create a Branch

Before starting an exercise, synchronize your `main` branch:

```
git checkout main
git fetch upstream
git merge upstream/main
git push origin main
```

Then create a new branch for the exercise:

```
git checkout -b exercise-<N>
```

---

### 4.3 Implement and Test

1. Open the relevant notebook in the `notebooks/` directory.
2. Identify which functions must be implemented in `nm_lib/`.
3. Implement the required functions in the appropriate `nm_lib_ex_*.py` file.
4. Run the notebook and verify that:
   - The notebook executes without errors
   - The numerical results are reasonable

---

## 5. Prepare for Submission

### 5.1 Clear Notebook Outputs

Before committing changes, clear all notebook outputs.

In Jupyter:
- Kernel → Restart & Clear Outputs

---

### 5.2 Commit and Push

```
git add nm_lib/ notebooks/
git commit -m "Implement exercise"
git push origin exercise-<N>
```

---

### 5.3 Open a Pull Request

1. Open a Pull Request from your exercise branch into your fork’s `main` branch.
2. Reference the corresponding issue in the PR description.
3. Request review from the instructors.

---


## 6. Finalizing an Exercise

1. Address any requested changes.
2. Merge the pull request once approved.
3. Close the associated issue.

---


## 7. Keeping Your Fork Up to Date

```
git fetch upstream
git checkout main
git merge upstream/main
git push origin main
```

---

## Related Resources

- Home: https://github.com/AST-Course/AST5110/wiki/Home
- Notebooks and Concepts: https://github.com/AST-Course/AST5110/wiki/Notebooks-and-concepts
- Repository: https://github.com/AST-Course/AST5110

