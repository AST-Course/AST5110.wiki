# Setting Up a Private Fork of a Public GitHub Repository

**Objective**: To create a private fork of the public GitHub repository `AST5110` and maintain synchronization with the original repository.

**Steps**:

1. **Clone the Public Repository**:  
   `git clone https://github.com/AST-Course/AST5110.git`

2. **Navigate to the Repository Directory**:  
   `cd AST5110`

3. **Remove the Existing Origin Remote**:  
   `git remote remove origin`

4. **Create a New Private Repository on GitHub**:  
   `gh repo create <yourusername>/<yourrepositoryname> --private`

5. **Manually Add Your New Private Repository as the Origin Remote**:  
   `git remote add origin https://github.com/<yourusername>/<yourrepositoryname>.git`

6. **Push the Local Repository to Your New Private Repository**:  
   `git push -u origin main`

7. **Set Up the Upstream Remote (Optional)**:  
   `git remote add upstream https://github.com/AST-Course/AST5110.git`

8. **Update Your Private Fork (Optional)**:  
   Fetch (`git fetch upstream`), merge (`git merge upstream/main main`), and push (`git push origin main`) updates regularly to keep the fork synchronized.

**Note**: Replace `<yourusername>` and `<yourrepositoryname>` with your actual GitHub username and the chosen name for your private repository.

## Setting up the wiki submodule
The AST5110 wiki is added here as a git submodule. To clone the wiki, run:
```
git submodule init
git submodule update
```