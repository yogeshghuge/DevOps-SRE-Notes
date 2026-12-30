# Git and GitHub Basics

## 1. What are Git and GitHub?

- **Git** is a distributed version control system. It tracks changes to files and supports collaboration.
- **GitHub** is a hosting platform for Git repositories. It adds collaboration features such as pull requests, issues and code review.

A repository (repo) contains project files and their version history.

## 2. Basic workflow

```bash
git init
git status
git add README.md
git commit -m "Add project README"
git log --oneline
```

- `git init` creates a local Git repository.
- `git status` shows changed and staged files.
- `git add` stages changes for the next commit.
- `git commit` saves a snapshot in local history.
- `git log` displays commit history.

## 3. Connect a local repository to GitHub

```bash
git remote add origin https://github.com/USERNAME/REPOSITORY.git
git remote -v
git branch -M main
git push -u origin main
```

Replace the URL with your repository URL. The `-u` option sets the upstream branch for future pushes and pulls.

## 4. Clone and sync

```bash
git clone https://github.com/USERNAME/REPOSITORY.git
cd REPOSITORY
git pull
git push
```

- `clone` downloads a repository and its history.
- `pull` fetches and integrates remote changes.
- `push` sends local commits to the remote repository.

Before pushing, check `git status` and review what you are committing.

## 5. Branches

Branches allow work to happen separately from the main line.

```bash
git branch
git switch -c feature/notes
git switch main
git merge feature/notes
git branch -d feature/notes
```

A pull request on GitHub proposes changes from one branch into another and allows review before merging.

## 6. .gitignore

A `.gitignore` file lists files Git should normally ignore, such as local environment files, build output and temporary files.

Example:

```gitignore
.env
*.log
node_modules/
target/
.DS_Store
```

Do not commit passwords, access tokens, private keys or other secrets. If a secret was committed, removing it in a later commit does not make the exposed secret safe; rotate it.

## 7. Inspect and undo changes

```bash
git diff
git diff --staged
git restore file.txt
git restore --staged file.txt
git show
```

- `git diff` shows unstaged changes.
- `git diff --staged` shows staged changes.
- `git restore file.txt` discards unstaged changes in that file.
- `git restore --staged file.txt` unstages it but keeps the working changes.
- `git show` displays a commit and its changes.

Be careful: restore can discard work. Review the file before running it.

## 8. Common problems

**Push rejected because remote has new commits:** Run `git pull --rebase`, resolve any conflicts, then push again.

**Merge conflict:** Open the conflicted file, decide which content to keep, remove conflict markers, then:

```bash
git add <resolved-file>
git commit
```

**Wrong remote URL:** Check with `git remote -v` and correct it using `git remote set-url origin NEW_URL`.

## Interview revision

**Q: Difference between Git and GitHub?**  
A: Git is the version control tool; GitHub hosts Git repositories and provides collaboration features.

**Q: Difference between `git add` and `git commit`?**  
A: `git add` stages changes; `git commit` records the staged snapshot.

**Q: What is a branch?**  
A: A separate line of development that lets us work without directly changing another branch.

**Q: What is a pull request?**  
A: A request to review and merge changes from one branch into another.

---
