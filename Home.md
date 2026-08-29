Git commands    quick reference

Here’s a practical **day‑to‑day Git command cheat sheet** with usage context. These are the ones you’ll reach for constantly when working with branches, remotes, and merges:

---

## 🌱 Branch Management
- **Create a new branch and switch to it**
  ```bash
  git checkout -b feature_branch
  ```
  *(Shortcut: `git switch -c feature_branch`)*

- **Rename a branch**
  ```bash
  git branch -m old_branch_name new_branch_name
  ```

- **List all branches**
  ```bash
  git branch
  ```

---

## 📤 Pushing Code
- **Push a new branch to remote and set upstream**
  ```bash
  git push -u origin feature_branch
  ```
  *(After this, just `git push` is enough.)*

- **Push changes to current branch**
  ```bash
  git push
  ```

---

## 🔄 Merging & Rebasing
- **Merge `main` into your feature branch**
  ```bash
  git checkout feature_branch
  git merge main
  ```

- **Rebase feature branch onto `main` (linear history)**
  ```bash
  git checkout feature_branch
  git rebase main
  ```

---

## 🌐 Remote Management
- **Show remote repositories**
  ```bash
  git remote -v
  ```

- **Add a remote**
  ```bash
  git remote add origin <repo-url>
  ```

- **Remove a remote**
  ```bash
  git remote remove origin
  ```

- **Show detailed info about a remote**
  ```bash
  git remote show origin
  ```

---

## 📜 Commit & Log
- **Stage and commit changes**
  ```bash
  git add .
  git commit -m "Meaningful commit message"
  ```

- **View commit history**
  ```bash
  git log --oneline --graph --decorate
  ```

---

## 🧹 Syncing with Remote
- **Fetch latest changes without merging**
  ```bash
  git fetch origin
  ```

- **Pull changes (fetch + merge)**
  ```bash
  git pull
  ```

---

## 🚀 Everyday Workflow Example
1. Create branch: `git checkout -b feature_branch`  
2. Work & commit: `git add. && git commit -m "Add new feature"`  
3. Merge main: `git merge main`  
4. Push branch: `git push -u origin feature_branch`  
5. Verify remote: `git remote -v`  

---

 merging, pushing, reviewing*? That way you’ll have a structured reference instead of just a list.