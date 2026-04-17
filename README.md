# new-project

## Description

This repository was created to demonstrate the setup of a Git project 'new-project', including repository initialization, branch creation, committing changes, and merging branches.

---

## Task Execution Steps

### 1. Create project directory

```bash
mkdir new-project
cd new-project
```

### 2. Initialize Git repository

```bash
git init
```

### 3. Create README file

```bash
echo "# new-project" >> README.md
```

### 4. Stage and commit initial file locally and to remote repository

```bash
git add README.md
git commit -m "init"
git branch -M main
git remote add origin https://github.com/<your-username>/new-project.git
git push origin main
```

### 5. Create a new branch 'development' and switch to  it

```bash
git checkout -b development
```

### 6. Update the README.md file with development instructions 

```bash
vi README.md
``` 

### 7. Commit changes following Smart Commit format [View Atlassian Documentation](https://support.atlassian.com/jira-software-cloud/docs/process-issues-with-smart-commits/#Smart-Commit-commands) and push to remote repository

```bash
git add README.md
git commit -m "PROM-42164: #comment Added instructions in README.md #done"
git push origin development
```

### 8. Merge development into main

```bash
git checkout main
git merge development
```

### 9. Verify repository status

```bash
git status
```

### 10. Push changes to remote repository main branch
```bash
git push origin main

```

---

## Result

- A new Git repository was initialized.
- A `README.md` file was created and committed to `main`.
- A `development` branch was created and used for development.
- Changes were committed using Smart Commit format.
- The `development` branch was successfully merged into `main`.
- Changes were pushed to the remote GitHub repository, reflecting the local state.
- The repository is up to date and ready for use.

---

