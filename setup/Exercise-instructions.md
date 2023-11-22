# Instructions for Course Exercises

Welcome to AST5110. This guide will help you to engage with the course exercises using GitHub in the context of a private fork. The instructions are divided into six steps, each of which corresponds to a stage in the exercise process. The steps are as follows:

## Step 1: Setting Up a Private Fork
- **Create a Private Fork of the Course Repository:**
  1. Clone the [AST5110 Repository](https://github.com/AST-Course/AST5110/): 
  ```bash
  git clone https://github.com/AST-Course/AST5110.git
  ```
  2. Change into the repository directory:
  ```bash
  cd AST5110
  ```
  3. Remove the existing origin remote: 
  ```bash 
  git remote remove origin
  ```
  4. Create a new private repository on GitHub using the `gh` tool: 
  ```bash
  gh repo create yourusername/AST5110-private --private
  ```
  5. Manually add your new private repository as the origin remote: 
  ```bash 
  git remote add origin https://github.com/yourusername/AST5110-private.git
  ```
  6. Push your local repository to the new private repository: 
  ```bash git push -u origin main
  ```
  7. (Optional) Set up the upstream remote to stay synchronized with the public repository: 
  ```bash
  git remote add upstream https://github.com/AST-Course/AST5110.git
  ```

## Step 2: Adding Collaborators
- **Grant Access to Instructors:**
  1. Navigate to your private forked repository.
  2. Select "Settings" and then "Manage access."
  3. Click "Invite a collaborator" and enter your instructors' GitHub usernames.

## Step 3: Protecting the Main Branch
- **Implement Branch Protection:**
  1. In "Settings," select "Branches."
  2. Add a new rule under "Branch protection rules."
  3. Enter `main` in "Branch name pattern."
  4. Set the required options for pull request reviews.
  5. Specify instructors as authorized for merges and push.
  6. Confirm with "Create."

## Step 4: Conducting Exercises
- **Engage with Exercises in a Structured Manner:**
  1. **Issue Creation for Each Exercise:**
     - Create a new issue for every exercise, providing its title and brief description.
  2. **Branch Creation Linked to Issues:**
     - Create a separate branch for each exercise, naming it appropriately (e.g., `exercise-1`).
  3. **Working on the Exercises:**
     - Exercises are located in the `notebooks` directory.
     - Utilize the `nm_lib.py` file in the `nm_lib` directory. This file contains template functions which you are required to complete and then use within your Jupyter Notebooks.
     - Ensure to test your implementations rigorously.

## Step 5: Preparing for Submission
- **Clean Up and Pull Request:**
  1. **Jupyter Notebook Output Clearance:**
     - Prior to committing, clear all output from the Jupyter Notebooks via "Kernel" > "Restart & Clear Output."
  2. **Pull Request Initiation:**
     - Push your completed branch and initiate a pull request to merge into `main`.
     - Link this request to the corresponding issue.
     - Request a review from the instructors.

## Step 6: Finalizing Exercises
- **Exercise Completion upon Review:**
  - Address any feedback provided by the instructors.
  - Merge your branch into `main` post-approval.
  - This marks the completion of the exercise.

**Reminder:** Keep your `main` branch and any other branches like `gh-pages` up-to-date with the latest content from the public repository before commencing a new exercise. Use `git fetch upstream`, `git merge upstream/main main`, and `git push origin main` for updates.

