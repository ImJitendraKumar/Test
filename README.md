# Git & GitHub — A Beginner's Guide

This README gives a short, practical introduction to Git and GitHub for beginners. It covers basic concepts and the most commonly used commands so you can get started tracking changes and collaborating.

## What is Git?

Git is a distributed version control system that helps you track changes to files, collaborate with others, and maintain a history of your project.

Key ideas:
- Repository (repo): a directory tracked by Git that contains code and history.
- Commit: a recorded snapshot of changes.
- Branch: an independent line of development.
- Remote: a hosted copy of a repo (e.g., on GitHub).

## What is GitHub?

GitHub is a hosting service for Git repositories with additional collaboration features like pull requests, issues, code review, and more.

## Quick setup (one-time)

Install Git:
- macOS: `brew install git` (if you use Homebrew)
- Windows: Git for Windows (https://gitforwindows.org)
- Linux: use your distro package manager, e.g., `sudo apt install git`

Configure your identity:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

Optional useful settings:

```bash
# Set your preferred editor
git config --global core.editor "code --wait"
# Show colored output
git config --global color.ui true
```

## Common workflow (local -> remote)

1. Clone an existing repo:

```bash
git clone https://github.com/username/repo.git
cd repo
```

2. Check status and changes:

```bash
git status
git diff            # show unstaged changes
```

3. Stage and commit changes:

```bash
git add file.txt            # stage a file
git add .                   # stage all changed files
git commit -m "Describe changes"
```

4. Push commits to a remote (origin):

```bash
git push origin main        # push 'main' branch
```

5. Pull latest changes:

```bash
git.pull origin main
```

## Branching & Collaboration

Create and switch to a new branch:

```bash
git checkout -b feature/my-feature
```

Push the branch to GitHub:

```bash
git push -u origin feature/my-feature
```

Open a Pull Request on GitHub:
- Go to your repository on GitHub, choose your branch and click "Compare & pull request".
- Add a clear title and description explaining what your change does.
- Request reviews and wait for feedback.

Merge the PR after review using GitHub's web UI or command line.

## Resolving merge conflicts (simple flow)

If `git pull` or a merge shows conflicts:

1. Open conflicted files and look for conflict markers `<<<<<<<`, `=======`, `>>>>>>>`.
2. Edit to resolve the conflicts.
3. Stage the resolved files: `git add <file>`.
4. Continue the merge with `git commit` (if needed) or `git merge --continue`.

## Useful commands cheat sheet

- `git log --oneline --graph --all` — compact visual history
- `git restore <file>` — discard unstaged changes (Git 2.23+)
- `git reset --hard HEAD` — reset all changes (dangerous)
- `git stash` — temporarily save local changes
- `git fetch` — fetch remote changes without merging
- `git remote -v` — show remote repositories

## Files for every repo

- README.md — project overview (this file)
- .gitignore — files to ignore (build artifacts, secrets)
- LICENSE — project license (if you want to specify one)

## Tips and best practices

- Commit often with meaningful messages.
- Use branches for features and bug fixes.
- Don’t commit secrets (passwords, API keys).
- Keep pull requests small and focused.
- Add a clear README with how to run and test the project.

## Learn more

- Official Git docs: https://git-scm.com/doc
- GitHub Guides: https://guides.github.com/
- Try Git interactive tutorial: https://try.github.io/

---

If you want, I can:
- Expand any section with examples tailored to your OS or editor.
- Add a sample .gitignore suitable for this project.
- Add license and contribution guidelines.

