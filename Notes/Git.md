# Git


### Push local branch to remote
```powershell
# Check your current branch
git branch --show-current

# Push it and set the remote tracking branch
git push -u origin <branch-name>
```

### Delete local branch
```powershell
# Delete a merged local branch
git branch -d <branch-name>

# Force-delete an unmerged local branch
git branch -D <branch-name>
```

### Create a local branch from a remote branch

```bash
git fetch origin
git switch -c local-branch origin/remote-branch
```

Older Git syntax:

```bash
git checkout -b local-branch origin/remote-branch
```

### Create a new local branch

From your current branch:

```bash
git switch -c feature/my-branch
```

### Push the local branch to the remote

```bash
git push -u origin feature/my-branch
```