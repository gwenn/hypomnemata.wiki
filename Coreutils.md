### Pretty-print CSV file headers
```sh
head -n 1 | tr ';' '\n' | nl
```

### Zhead
```sh
zcat $1 | head -1
```
### Log & print
```sh
... |& tee my.log | less
```

### Intersection
```sh
# Works with sorted files
comm -1 -2 one_file other_file
```
### Find duplicates
```sh
... | sort | uniq -d
```
### Disk usage
```sh
du -h --max-depth=1
du -s * | sort -n
```

### Numbering
```sh
nl -v0 # first line is 0
nl -ba # blank lines are numbered too
```
