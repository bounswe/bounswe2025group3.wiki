# Git Best Practices

## Introduction
Git is a powerful version control system, but using it effectively requires following some best practices. This guide provides recommendations to improve your workflow and keep your repositories clean and manageable.

## 1. Commit Messages
### 1.1 Use Descriptive Messages
- Every commit should have a meaningful message that explains **why** the change was made, not just **what** was changed.
- A good commit message follows this format:
  
  **Type: Short summary (50 characters max)**
  
  **Detailed explanation (if needed, wrap at 72 characters)**
  
- Example:
  
  **Fix: Resolve login issue by updating session handling**
  
### 1.2 Follow Conventional Commits
- Use commit prefixes like:
  - `Feat:` for new features
  - `Fix:` for bug fixes
  - `Refactor:` for code improvements
  - `Docs:` for documentation updates
  - `Test:` for adding or updating tests

## 2. Branching Strategy
### 2.1 Use a Branching Model
- Follow a branching model like **Git Flow** or **GitHub Flow**.
- Example:
  - `main` – Stable production-ready code.
  - `develop` – Active development branch.
  - `feature/{feature-name}` – For new features.
  - `bugfix/{issue-number}` – For fixing bugs.

### 2.2 Keep Feature Branches Short-lived
- Merge feature branches frequently to avoid conflicts.
- Regularly pull the latest changes from `develop` to stay updated.

## 3. Pull Requests & Code Reviews
### 3.1 Always Create a Pull Request
- Use pull requests (PRs) to merge changes into main branches.
- Ensure PRs have a **clear title and description**.

### 3.2 Require Code Reviews
- Before merging, at least one team member should review the code.
- Use comments for constructive feedback.

## 4. Avoid Common Pitfalls
### 4.1 Do Not Commit Secrets
- Never commit API keys, passwords, or environment variables.
- Use a `.gitignore` file to exclude sensitive files.

### 4.2 Keep Your Repository Clean
- Regularly delete merged feature branches.
- Run `git gc` periodically to clean up unnecessary files.

## 5. Useful Git Commands
Here are some essential Git commands to improve your workflow:

| Command | Description |
|---------|-------------|
| `git status` | Show the working tree status |
| `git log --oneline` | View commit history in a concise format |
| `git diff` | Show changes between commits |
| `git rebase` | Reapply commits on top of another base commit |
| `git stash` | Temporarily save changes without committing |


# Resolving Common Git Issues
Even if we are comfortable using git, it is always possible to encounter some of the following problems. The solutions are given for each popular problem

## 1. Permission Denied (Publickey)
Problem: When attempting to clone or push to a repository, you receive the following error:

```sh
Permission denied (publickey).
fatal: Could not read from remote repository.
```

### Cause:
Git is unable to authenticate you because it cannot find a valid SSH key.

### Solution:
1. Generate a new SSH key (if you don't have one)
   ```sh
   ssh-keygen -t rsa -b 4096 -C "[your email]"
   ```
   Press Enter to accept the default file location. When prompted, enter a secure passphrase.

2. Add the SSH key to the SSH agent:
   ```sh
   eval "$(ssh-agent -s)"
   ssh-add ~/.ssh/id_rsa
   ```

3. Add the SSH key to your Git hosting service:
   * Copy the SSH key to your clipboard:
     ```sh
     cat ~/.ssh/id_rsa.pub
     ```
   * Log in to your Git hosting service (e.g., GitHub, GitLab).
   * Navigate to your SSH keys settings.
   * Add a new SSH key and paste the copied key.

4. Verify the connection:
   ```sh
   ssh -T [your email]
   ```
   You should see a success message confirming authentication.

Reference: [Generating and using ssh key for git](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)

## 2. Incorrect Repository URL
Problem: When trying to push or pull, you encounter an error indicating that the repository does not exist.

### Cause:
The remote URL is incorrect or has changed.

### Solution:
1. Check the current remote URL:
   ```sh
   git remote -v
   ```
2. Update the remote URL:
   * For HTTPS:
   ```sh     
   git remote set-url origin https://github.com/username/repository.git
   ```
   * For SSH:
     ```sh
     git remote set-url origin [email protected]:username/repository.git
     ```

   Replace "username" and "repository" with your actual Git hosting username and repository name.

Reference: [Git error: "Please make sure you have the correct access rights and the repository exists"](https://stackoverflow.com/questions/25927914/git-error-please-make-sure-you-have-the-correct-access-rights-and-the-reposito)

## 3. Merge Conflicts
Problem: When merging branches, Git reports conflicts that need to be resolved manually.

### Cause:
Changes in the branches have modified the same lines in a file differently.

### Solution:
1. Identify conflicted files:
   ```sh
   git status
   ```

2. Open each conflicted file and look for conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`). Decide which changes to keep.

3. After resolving conflicts, stage the files:
   ```sh
   git add <filename>
   ```

4. Complete the merge:
   ```sh
   git commit
   ```

   Git will use a default merge commit message.

## 4. Detached HEAD State
Problem: You find yourself in a detached HEAD state, meaning you're no longer on a branch.

### Cause:
This happens when you check out a specific commit instead of a branch.

### Solution:
1. To return to the main branch:
   ```sh
      git checkout main
   ```
   

   Replace "main" with your default branch name if it's different.

2. If you want to save changes made in detached HEAD:
   * Create a new branch from the current state:
     ```sh
     git checkout -b new-branch-name
     ```
   Now you're on a new branch with your changes saved.

## 5. Undoing Local Changes
Problem: You want to discard local changes in your working directory.

### Solution:
1. To discard changes in a specific file:
   ```sh
   git checkout -- <filename>
   ```

2. To discard all local changes:
   ```sh
   git reset --hard
   ```
 
**<span style="color:red">Warning:</span>** This will irreversibly discard all uncommitted changes.


   

## 6. Untracked Files Preventing Pull
Problem: When pulling changes, Git warns about untracked local files that would be overwritten.

### Solution:
1. Identify untracked files:
   ```sh
   git status
   ```
   

2. Remove the untracked files or move them elsewhere:
   ```sh
   rm <file>
   ```  
     or  
   ```sh
   mv <file> /path/to/safe/location/
   ```

3. Proceed with the pull:
   ```sh
   git pull
   ```

## 7. Refusing to Merge Unrelated Histories
Problem: When merging branches or pulling changes, you might see an error like:
   ```sh
   fatal: refusing to merge unrelated histories
   ```

### Cause:
This occurs when the histories of the repositories have no common base, often seen when a repository is initialized with a README (or similar file) and then later merged with another repository that also has initial commits.

### Solution:
Force Git to merge unrelated histories by using the `--allow-unrelated-histories` flag:
```sh
   git pull origin branch-name --allow-unrelated-histories
```

Replace "branch-name" with the target branch (e.g., `main`).

Reference: [Git merge unrelated histories](https://stackoverflow.com/questions/38559714/git-pull-fails-with-fatal-refusing-to-merge-unrelated-histories)

## 8. Non-Fast-Forward Updates (Failed to Push Some Refs)
Problem: When pushing changes, you might encounter an error:
```sh
error: failed to push some refs
hint: Updates were rejected because the remote contains work that you do
hint: not have locally. This is usually caused by another repository pushing
hint: to the same ref. You may want to first integrate the remote changes
```

### Cause:
Your local branch is behind the remote branch, so Git prevents you from overwriting changes.

### Solution:
1. Fetch the latest changes from the remote:
   ```sh
   git fetch origin
   ```
   

2. Merge or rebase the remote changes:
   * For merge:
     ```sh
      git merge origin/main
     ```
   * For rebase:
     ```sh
     git rebase origin/main
   ```

   Replace "main" with your branch name if it is different.

3. Push your changes:
   ```sh
   git push origin main
   ```

Reference: [Git non-fast-forward error](https://stackoverflow.com/questions/8092103/error-failed-to-push-some-refs)

## Conclusion
Following these best practices will help maintain a clean and efficient Git workflow. Always keep your repository well-organized, write meaningful commit messages, and collaborate effectively using branches and pull requests.


