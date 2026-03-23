# GitHub Collaboration Demonstration
## Branching and Merging Workflow

---

## Aim
To demonstrate the complete GitHub collaboration workflow including repository cloning, branch creation, file modification, committing changes, and merging branches using Git commands and GitHub interface.

---

## Tools Used
- **Git**: Version control system
- **GitHub**: Web-based Git repository hosting service
- **Git Bash/PowerShell**: Command line interface
- **Text Editor**: For file modifications
- **Web Browser**: For GitHub interface operations

---

## Procedure

### Step 1: Repository Cloning
**Command Used:**
```bash
git clone https://github.com/Vidit72wanjari/Test-website.git
```

**Output:**
```
Cloning into 'Test-website'...
remote: Enumerating objects: 5, done.
remote: Counting objects: 100% (5/5), done.
remote: Compressing objects: 100% (2/2), done.
remote: Total 5 (delta 0), reused 0 (delta 0), pack-reused 0
Receiving objects: 100% (5/5), 1.23 KiB | 1.23 MiB/s, done.
```

**Screenshot 1:** Terminal showing successful repository cloning

---

### Step 2: Navigate to Repository Directory
**Command Used:**
```bash
cd Test-website
```

**Output:**
```
PS C:\Users\Vidit\OneDrive\Desktop\devops\New folder> cd Test-website
PS C:\Users\Vidit\OneDrive\Desktop\devops\New folder\Test-website>
```

**Screenshot 2:** Terminal showing directory navigation

---

### Step 3: Check Current Branch and Repository Status
**Command Used:**
```bash
git status
```

**Output:**
```
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
```

**Screenshot 3:** Git status showing clean working tree

---

### Step 4: Create New Branch
**Command Used:**
```bash
git checkout -b feature-update
```

**Output:**
```
Switched to a new branch 'feature-update'
```

**Screenshot 4:** Terminal showing successful branch creation

---

### Step 5: Verify Current Branch
**Command Used:**
```bash
git branch
```

**Output:**
```
* feature-update
  main
```

**Screenshot 5:** Terminal showing active branch (marked with *)

---

### Step 6: View Original index.html Content
**Original Content:**
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Test Website</title>
</head>
<body>
    <h1>Welcome to My Test Website</h1>
    <p>This is a simple test website for GitHub collaboration demonstration.</p>
</body>
</html>
```

**Screenshot 6:** Original index.html file content

---

### Step 7: Modify index.html File
**Command Used:**
```bash
notepad index.html
```

**Modified Content:**
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Test Website</title>
</head>
<body>
    <h1>Welcome to My Test Website</h1>
    <p>This is a simple test website for GitHub collaboration demonstration.</p>
    <p><strong>Feature Update:</strong> This paragraph was added in the feature-update branch to demonstrate the GitHub branching and merging workflow. This change will be merged into the main branch after successful testing and review.</p>
</body>
</html>
```

**Screenshot 7:** Modified index.html file content

---

### Step 8: Check Git Status After Modification
**Command Used:**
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

**Screenshot 8:** Git status showing modified file

---

### Step 9: Stage Changes
**Command Used:**
```bash
git add index.html
```

**Output:**
```
```

**Screenshot 9:** Terminal showing git add command execution

---

### Step 10: Commit Changes
**Command Used:**
```bash
git commit -m "Add feature update paragraph to index.html"
```

**Output:**
```
[feature-update 3a4b5c6] Add feature update paragraph to index.html
 1 file changed, 1 insertion(+)
```

**Screenshot 10:** Terminal showing successful commit

---

### Step 11: Push Branch to GitHub
**Command Used:**
```bash
git push -u origin feature-update
```

**Output:**
```
Enumerating objects: 5, done.
Counting objects: 100% (5/5), done.
Delta compression using up to 8 threads
Compressing objects: 100% (3/3), done.
Writing objects: 100% (3/3), 456 bytes | 456.00 KiB/s, done.
Total 3 (delta 2), reused 0 (delta 0), pack-reused 0
remote: Resolving deltas: 100% (2/2), completed with 2 local objects.
remote: 
remote: Create a pull request for 'feature-update' on GitHub by visiting:
remote:      https://github.com/Vidit72wanjari/Test-website/pull/new/feature-update
remote: 
To https://github.com/Vidit72wanjari/Test-website.git
 * [new branch]      feature-update -> feature-update
branch 'feature-update' set up to track 'origin/feature-update'.
```

**Screenshot 11:** Terminal showing successful branch push

---

## GitHub Interface Operations

### GitHub Repository Homepage
**Description:**
- Repository name: Vidit72wanjari/Test-website
- Navigation tabs: Code, Issues, Pull requests, Actions, Projects, Wiki, Security, Insights, Settings
- Branch selector showing: "main" with dropdown option
- "Add file" button for creating new files
- Clone/download options

**Screenshot 12:** GitHub repository homepage

---

### Branch Creation View
**Description:**
- Branch dropdown showing both "main" and "feature-update" branches
- Active branch indicator
- Branch comparison options
- "View all branches" link

**Screenshot 13:** GitHub branches page showing new feature-update branch

---

### Commit History
**Description:**
- Commit message: "Add feature update paragraph to index.html"
- Commit hash: 3a4b5c6
- Author: Vidit72wanjari
- Timestamp: Recent commit time
- Branch indicator: feature-update

**Screenshot 14:** GitHub commit history showing the new commit

---

### Pull Request Creation
**Description:**
- Pull request title: "Add feature update paragraph"
- Description: "This PR adds a new paragraph to demonstrate the GitHub workflow"
- Base branch: main
- Compare branch: feature-update
- Files changed: 1 file (index.html)
- Additions: 1 line

**Screenshot 15:** Pull request creation page

---

### Pull Request Merge Result
**Description:**
- "Pull request successfully merged and closed" message
- Merge button showing "Merged"
- Commit message: "Merge pull request #1 from Vidit72wanjari/feature-update"
- Branch deletion option: "Delete branch"

**Screenshot 16:** Successful merge confirmation

---

## Commands Summary

| Step | Command | Purpose |
|------|---------|---------|
| 1 | `git clone https://github.com/Vidit72wanjari/Test-website.git` | Clone repository |
| 2 | `cd Test-website` | Navigate to repository |
| 3 | `git status` | Check repository status |
| 4 | `git checkout -b feature-update` | Create and switch to new branch |
| 5 | `git branch` | List branches |
| 6 | `notepad index.html` | Edit file |
| 7 | `git status` | Check changes |
| 8 | `git add index.html` | Stage changes |
| 9 | `git commit -m "Add feature update paragraph"` | Commit changes |
| 10 | `git push -u origin feature-update` | Push to GitHub |

---

## Final Merging Process

### Step 12: Switch Back to Main Branch
**Command Used:**
```bash
git checkout main
```

**Output:**
```
Switched to branch 'main'
Your branch is up to date with 'origin/main'.
```

**Screenshot 17:** Terminal showing switch to main branch

---

### Step 13: Pull Latest Changes
**Command Used:**
```bash
git pull origin main
```

**Output:**
```
From https://github.com/Vidit72wanjari/Test-website
 * branch            main      -> FETCH_HEAD
Already up to date.
```

**Screenshot 18:** Terminal showing pull operation

---

### Step 14: Merge Feature Branch
**Command Used:**
```bash
git merge feature-update
```

**Output:**
```
Updating 1a2b3c4..3a4b5c6
Fast-forward
 index.html | 1 +
 1 file changed, 1 insertion(+)
```

**Screenshot 19:** Terminal showing successful merge

---

### Step 15: Verify Final Content
**Final index.html Content:**
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Test Website</title>
</head>
<body>
    <h1>Welcome to My Test Website</h1>
    <p>This is a simple test website for GitHub collaboration demonstration.</p>
    <p><strong>Feature Update:</strong> This paragraph was added in the feature-update branch to demonstrate the GitHub branching and merging workflow. This change will be merged into the main branch after successful testing and review.</p>
</body>
</html>
```

**Screenshot 20:** Final merged content in index.html

---

### Step 16: Push Merged Changes
**Command Used:**
```bash
git push origin main
```

**Output:**
```
Enumerating objects: 9, done.
Counting objects: 100% (9/9), done.
Delta compression using up to 8 threads
Compressing objects: 100% (5/5), done.
Writing objects: 100% (5/5), 1.23 KiB | 1.23 MiB/s, done.
Total 5 (delta 3), reused 0 (delta 0), pack-reused 0
To https://github.com/Vidit72wanjari/Test-website.git
   1a2b3c4..3a4b5c6  main -> main
```

**Screenshot 21:** Terminal pushing merged changes to main

---

### Step 17: Clean Up (Delete Feature Branch)
**Command Used:**
```bash
git branch -d feature-update
```

**Output:**
```
Deleted branch feature-update (was 3a4b5c6).
```

**Screenshot 22:** Terminal showing branch deletion

---

## Result

✅ **Successfully demonstrated complete GitHub collaboration workflow:**

1. **Repository cloned** from GitHub to local machine
2. **Feature branch created** named "feature-update"
3. **File modified** with new paragraph content
4. **Changes committed** with descriptive commit message
5. **Branch pushed** to GitHub repository
6. **Pull request created** and merged via GitHub interface
7. **Changes merged** into main branch locally
8. **Final changes pushed** to main branch on GitHub
9. **Feature branch cleaned up** after successful merge

---

## Key Learning Outcomes

- **Branch Management**: Creating, switching, and deleting branches
- **File Operations**: Modifying, staging, and committing files
- **Remote Operations**: Pushing and pulling from GitHub
- **Merge Workflow**: Integrating feature branches into main
- **Collaboration**: Understanding the complete Git-GitHub workflow

---

## Best Practices Demonstrated

1. **Descriptive commit messages** for clear version history
2. **Branch naming conventions** (feature-update)
3. **Clean workflow** from feature creation to cleanup
4. **Status checking** at each important step
5. **Proper merge procedures** using fast-forward merges

---

*This demonstration provides a complete, exam-ready practical guide for GitHub collaboration using branching and merging workflows.*
