### Filtering
```sh
find -type d -name '.svn' -prune -o ...
```

### Grepping search result
```sh
find -type f -print0 | xargs -0 zgrep ...
```

### Expression
```sh
find $TDIR -type f -printf "head -1 $TDIR/%f > $TDIR/DIFF_%f && diff $ODIR/%f $TDIR/%f >> $TDIR/DIFF_%f\n" | sh
find . -type f -name 'DIFF*' -printf "awk -F ';' -f diff.awk %p > %p_ && mv %p_ %p\n" | sh
```

### Timestamp
```sh
find -type f -mmin -600 -print0 | xargs -0 zgrep -i error
find -mtime +10 -mtime -12
```

### Depth
```sh
find -mindepth 1 -maxdepth 1 -type d -exec rm -rf {} \;
```