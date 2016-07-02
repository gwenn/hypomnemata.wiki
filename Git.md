### CNTLM Proxy
    export HTTPS_PROXY=localhost:3128

### fresh branch
```sh
git co -b <newbranch> xxx/master
```
### publish local branch (new remote branch)
```sh
git push origin <newbranch>
git push -u origin <branch>
```

### stash
```sh
git stash save <name>
```

### interactive
```sh
# stage to index
git add -p
# index to stage
git reset -p
# discard hunk
git checkout -p
```