# GitHub Collaboration Command Reference Sheet

## Quick Commands

### Repository Operations
```bash
# Clone repository
git clone https://github.com/Vidit72wanjari/Test-website.git

# Navigate to repository
cd Test-website

# Check status
git status
```

### Branch Operations
```bash
# Create and switch to new branch
git checkout -b feature-update

# List branches
git branch

# Switch to existing branch
git checkout main

# Delete branch (after merge)
git branch -d feature-update
```

### File Operations
```bash
# Stage changes
git add index.html

# Commit changes
git commit -m "Descriptive commit message"

# View changes
git diff

# Discard changes
git checkout -- index.html
```

### Remote Operations
```bash
# Push to remote
git push -u origin feature-update

# Pull from remote
git pull origin main

# Push merged changes
git push origin main
```

### Merge Operations
```bash
# Merge feature branch
git merge feature-update

# Check merge conflicts
git status

# Abort merge
git merge --abort
```

## Workflow Summary

1. **Clone** → `git clone <repository-url>`
2. **Create Branch** → `git checkout -b <branch-name>`
3. **Modify Files** → Edit files in editor
4. **Stage Changes** → `git add <files>`
5. **Commit** → `git commit -m "message"`
6. **Push** → `git push origin <branch-name>`
7. **Create PR** → Use GitHub interface
8. **Merge** → GitHub interface or `git merge`
9. **Push Main** → `git push origin main`
10. **Cleanup** → `git branch -d <branch-name>`
