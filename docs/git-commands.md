# Git Commands Used in This Project

## Initialize Repository

```bash
git init
```

Creates a new local Git repository.

---

## Check Repository Status

```bash
git status
```

Displays the current status of the working directory and staging area.

---

## Add Files to Staging Area

```bash
git add .
```

Stages all modified and new files.

---

## Commit Changes

```bash
git commit -m "Commit Message"
```

Saves the staged changes to the repository.

---

## View Commit History

```bash
git log --oneline
```

Displays the commit history in a compact format.

---

## Create a New Branch

```bash
git checkout -b feature-homepage
```

Creates and switches to a new feature branch.

---

## Switch Branches

```bash
git checkout main
```

Moves to the specified branch.

---

## Merge Branch

```bash
git merge feature-homepage
```

Merges changes from a feature branch into the current branch.

---

## Resolve Merge Conflict

Edit the conflicted file manually, then:

```bash
git add .
git commit -m "Resolved merge conflict"
```

---

## Git Stash

```bash
git stash
git stash list
git stash pop
```

Temporarily stores and restores uncommitted changes.

---

## Create Tag

```bash
git tag -a v1.0 -m "Version 1.0 Release"
```

Creates an annotated release tag.

---

## Connect GitHub Repository

```bash
git remote add origin <repository-url>
```

Connects the local repository to GitHub.

---

## Push Code

```bash
git push -u origin main
```

Uploads the local branch to GitHub.