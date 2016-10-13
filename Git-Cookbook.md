# Git Recipies

## Fix repository after it diverged with master
When this occurs github writes "your branch is n commits ahead and m commits behind target branch"

- use git status to make sure you're on master
- save your local commits as a new branch
``` bash
git checkout -b <save-branch-name>
```
- fetch changes from upstream
``` bash
git fetch upstream
```
- reset your local master to upstrem master state
``` bash
git reset --hard upstream/master
```
- checkout your save branch
``` bash 
git checkout <save-branch-name>
```
