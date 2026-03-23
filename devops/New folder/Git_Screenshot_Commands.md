# Git Branching, Merging & Repository Management Commands

---

## Repository Management

### Clone Repository
```bash
git clone https://github.com/Vidit72wanjari/Test-website.git
```
**Output:**
```
Cloning into 'Test-website'...
remote: Enumerating objects: 10, done.
remote: Counting objects: 100% (10/10), done.
remote: Compressing objects: 100% (6/6), done.
remote: Total 10 (delta 2), reused 6 (delta 1), pack-reused 0 (from 0)
Receiving objects: 100% (10/10), done.
Resolving deltas: 100% (2/2), done.
```

### Check Repository Status
```bash
git status
```
**Output:**
```
On branch master
Your branch is up to date with 'origin/master'.

nothing to commit, working tree clean
```

---

## Branching Operations

### Create New Branch
```bash
git checkout -b feature-update
```
**Output:**
```
Switched to a new branch 'feature-update'
```

### List All Branches
```bash
git branch
```
**Output:**
```
* feature-update
  master
```

### Switch Between Branches
```bash
git checkout master
```
**Output:**
```
Switched to branch 'master'
Your branch is up to date with 'origin/master'.
```

---

## File Management

### Check Status After Changes
```bash
git status
```
**Output:**
```
On branch feature-update
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   index.html

no changes added to commit (use "git add" and/or "git commit -a")
```

### Stage Changes
```bash
git add index.html
```
**Output:**
```
```

### Commit Changes
```bash
git commit -m "Add feature update paragraph to index.html"
```
**Output:**
```
[feature-update b84152f] Add feature update paragraph to index.html
 1 file changed, 1 insertion(+)
```

---

## Remote Operations

### Push Branch to GitHub
```bash
git push -u origin feature-update
```
**Output:**
```
Enumerating objects: 5, done.
Counting objects: 100% (5/5), done.
Delta compression using up to 12 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (3/3), 595 bytes | 297.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
remote: 
remote: Create a pull request for 'feature-update' on GitHub by visiting:
remote:      https://github.com/Vidit72wanjari/Test-website/pull/new/feature-update
remote: 
To https://github.com/Vidit72wanjari/Test-website.git
 * [new branch]      feature-update -> feature-update
branch 'feature-update' set up to track 'origin/feature-update'.
```

### Pull Latest Changes
```bash
git pull origin master
```
**Output:**
```
From https://github.com/Vidit72wanjari/Test-website
 * branch            master     -> FETCH_HEAD
Already up to date.
```

---

## Merging Operations

### Merge Feature Branch
```bash
git merge feature-update
```
**Output:**
```
Updating 78441a0..b84152f
Fast-forward
 index.html | 1 +
 1 file changed, 1 insertion(+)
```

### Push Merged Changes
```bash
git push origin master
```
**Output:**
```
Total 0 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
To https://github.com/Vidit72wanjari/Test-website.git
   78441a0..b84152f  master -> master
```

---

## Branch Cleanup

### Delete Feature Branch
```bash
git branch -d feature-update
```
**Output:**
```
Deleted branch feature-update (was b84152f).
```

### Verify Branch Deletion
```bash
git branch
```
**Output:**
```
* master
```

---

## Summary Workflow Commands

```bash
# 1. Clone repository
git clone https://github.com/Vidit72wanjari/Test-website.git

# 2. Create feature branch
git checkout -b feature-update

# 3. Make changes and commit
git add index.html
git commit -m "Add feature update"

# 4. Push feature branch
git push -u origin feature-update

# 5. Switch to main and merge
git checkout master
git pull origin master
git merge feature-update

# 6. Push merged changes
git push origin master

# 7. Clean up
git branch -d feature-update
```
