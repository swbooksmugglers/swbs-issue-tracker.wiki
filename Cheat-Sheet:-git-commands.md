# git CLI commands


## empty commit
```
git commit --allow-empty -m "chore: trigger build"
```

## remove all local branches that have had their remote branch deleted

```
git fetch --prune
git branch -vv | grep ': gone]' | awk '{print $1}' | xargs -r git branch -d
```