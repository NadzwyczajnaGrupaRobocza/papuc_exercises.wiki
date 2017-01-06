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
- rebase your branch on top of master
``` bash
git checkout <save-branch-name>
git rebase master
```
- fast-forward merge your save branch to master
``` bash
git checkout master
git merge --ff-only <save-branch-name>
```
- override history on your github fork
``` bash
git push -f origin master
```

# Git info
## rebase vs merge
https://www.atlassian.com/git/tutorials/merging-vs-rebasing/the-golden-rule-of-rebasing