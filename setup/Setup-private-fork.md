# Setting Up a Private Fork of a Public GitHub Repository Using SSH

**Objective**: Create a private fork of the public GitHub repository `AST5110` and maintain synchronization with the original repository using SSH.

## Prerequisites: Set up SSH keys for GitHub.

1. **Generate a New SSH Key (if you don't already have one)**:
   - Open Terminal and run: 
     ```bash
     ssh-keygen -t ed25519 -C "your_email@example.com"
     ```
   - Press `Enter` to accept the default file location and name.
   - Enter a secure passphrase when prompted.

2. **Add Your SSH Key to the SSH Agent**:
   - Start the ssh-agent in the background: 
     ```bash
     eval "$(ssh-agent -s)"
     ```
   - Add your Ed25519 SSH private key to the ssh-agent: 
     ```bash
     ssh-add -K ~/.ssh/id_ed25519
     ```

3. **Add Your SSH Key to Your GitHub Account**:
   - Copy your Ed25519 SSH key to the clipboard: 
     ```bash
     pbcopy < ~/.ssh/id_ed25519.pub
     ```
   - Go to GitHub, navigate to "Settings" > "SSH and GPG keys".
   - Click "New SSH Key", paste your key into the field, and save.

For more information, see [Adding a new SSH key to your GitHub account](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account)

## Setting Up a Private Fork of a Public GitHub Repository Using SSH

1. **Clone the Public Repository via SSH**:  
   ```bash
   git clone git@github.com:AST-Course/AST5110.git
   ```

2. **Navigate to the Repository Directory**:  
   ```bash
   cd AST5110
   ```

3. **Remove the Existing Origin Remote**:  
   ```bash
   git remote remove origin
   ```

4. **Create a New Private Repository on GitHub (using GitHub CLI)**:  
   ```bash
   gh repo create <yourusername>/<yourrepositoryname> --private
   ```

if by any chance you don't have GitHub CLI, you can install it by: 
   ```bash
   brew install gh
   ```
See more instructions on https://cli.github.com/.

Then run 
   ```bash
   gh auth login
   ```
and follow the prompt. 

5. **Manually Add Your New Private Repository as the Origin Remote (via SSH)**:  
   ```bash
   git remote add origin git@github.com:<yourusername>/<yourrepositoryname>.git
   ```

6. **Push the Local Repository to Your New Private Repository**:  
   ```bash
   git push -u origin main
   ```

7. **Set Up the Upstream Remote (Optional)**:  
   ```bash
   git remote add upstream git@github.com:AST-Course/AST5110.git
   ```

8. **Update Your Private Fork (Optional)**:  
   - Fetch updates: 
     ```bash
     git fetch upstream
     ```
   - Merge updates: 
     ```bash
     git merge upstream/main main
     ```
   - Push updates: 
     ```bash
     git push origin main
     ```
**Note**: Replace `<yourusername>` and `<yourrepositoryname>` with your actual GitHub username and the chosen name for your private repository. The SSH protocol provides a more secure connection than HTTPS and is preferred for frequent interactions with GitHub.

## Setting up the Wiki Submodule via SSH
The wiki submodule is not downloaded by default when cloning the repository. To download the files for the wiki, run the following commands:
```bash
git submodule init
git submodule update --remote
```
For more information on submodules, see [Git Tools - Submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules).