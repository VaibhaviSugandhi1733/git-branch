# ⚙️ DevOps Environment Setup

This file describes the environment setup for the DevOps Git project.

## Steps:
1. Install Git
   ```bash
   sudo apt install git -y
   ```
2. Configure Git username and email:
   ```bash
   git config --global user.name "Your Name"
   git config --global user.email "you@example.com"
   ```
3. Initialize repo and link to GitHub:
   ```bash
   git init
   git remote add origin https://github.com/<your-username>/devops-git-project.git
   ```

## Notes:
- All commits should have clear, descriptive messages.
- Follow the feature → dev → main branching model.
