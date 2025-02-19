# Frequently Asked Questions on Git

Git is a powerful version control system used by developers worldwide to track changes in code and collaborate efficiently. Below are some of the most commonly asked questions about Git.

---

## 📌 What is Git?
Git is a **distributed version control system** that allows multiple people to work on a project without interfering with each other’s progress. It tracks changes, enables collaboration, and helps maintain different versions of code.

🔗 [Learn more: What is Git?](What-is-Git) *(Internal link to your page)*  
🔗 [Official Git Documentation](https://git-scm.com/doc) *(External link to Git docs)*  

---

## 📌 What is the difference between Git and GitHub?
Git is the **version control system**, while GitHub is a **hosting service** for Git repositories. GitHub provides a web-based interface to manage repositories, collaborate, and track issues.

🔗 [Git vs. GitHub Explained](https://www.git-tower.com/learn/git/ebook/en/command-line/remote-repositories/github) *(External guide)*  

---

## 📌 How do I install Git?
You can install Git on different operating systems using the following guides:  
- **Windows**: [Git for Windows](https://gitforwindows.org/)  
- **macOS**: Install via Homebrew:  
  ```sh
  brew install git
  ```
- **Linux**: Install via package manager:  
  ```sh
  sudo apt install git  # Debian/Ubuntu
  sudo dnf install git  # Fedora
  ```

---

## 📌 What are the most common Git commands?
Here are some of the essential Git commands:

| Command | Description |
|---------|------------|
| `git init` | Initializes a new Git repository |
| `git clone <repo>` | Clones a repository from GitHub |
| `git status` | Shows the status of changes |
| `git add <file>` | Stages a file for commit |
| `git commit -m "message"` | Commits staged changes |
| `git push` | Pushes commits to a remote repository |
| `git pull` | Fetches and merges changes from remote |
| `git branch` | Lists all branches |
| `git checkout <branch>` | Switches to another branch |
| `git merge <branch>` | Merges changes from another branch |

🔗 [See full list: Git Commands](Git-Commands) *(Internal link to your page)*  

---

## 📌 How do I undo a commit?
- **Undo the last commit (but keep changes unstaged):**
  ```sh
  git reset HEAD~
  ```
- **Undo the last commit (and delete changes permanently):**
  ```sh
  git reset --hard HEAD~
  ```
- **Undo a pushed commit (forcefully):**
  ```sh
  git push origin --force
  ```

🚫 Be careful with `--force`, as it can rewrite history!

---

## 📌 What is a Git branch?
A branch in Git is a **separate line of development**. The `main` branch is the default, but you can create and switch between branches to work on features independently.

🔗 [Understanding Git Branching](https://learngitbranching.js.org/) *(External interactive tutorial)*  
🔗 [Git Workflow](Git-Workflow) *(Internal link to your page)*  

---

## 📌 How do I resolve merge conflicts?
Merge conflicts occur when two people edit the same part of a file. To resolve them:

1. Open the conflicting file.
2. Look for conflict markers `<<<<<<<`, `=======`, `>>>>>>>`.
3. Edit the file to keep the correct version.
4. Stage the file and commit the changes:
   ```sh
   git add <file>
   git commit -m "Resolved merge conflict"
   ```

🔗 [Git Merge Conflicts Explained](https://www.atlassian.com/git/tutorials/using-branches/merge-conflicts) *(External guide)*  

---

## 📌 How do I contribute to an open-source project on GitHub?
1. **Fork the repository** to your account.
2. **Clone your forked repo** to your local machine.
3. **Create a new branch** for your feature:
   ```sh
   git checkout -b feature-branch
   ```
4. **Make changes & commit**:
   ```sh
   git add .
   git commit -m "Added new feature"
   ```
5. **Push to GitHub & create a Pull Request**.

🔗 [GitHub Contribution Guide](https://opensource.guide/how-to-contribute/) *(External guide)*  

---

## 📌 How can I learn more about Git?
- **📚 Official Git Book**: [Pro Git](https://git-scm.com/book/en/v2) *(Free online book)*
- **🎥 Video Tutorials**: [GitHub Learning Lab](https://lab.github.com/)
- **🔍 Hands-on Practice**: [Git Exercises](https://gitexercises.fracz.com/)

---

🤔 **Still have questions?** Feel free to explore our [Git Documentation](https://git-scm.com/doc) or check out our internal Git-related pages:

🔗 [What is Git?](What-is-Git)  
🔗 [Git Commands](Git-Commands)  
🔗 [Git Workflow](Git-Workflow)  

