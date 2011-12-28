```sh
gvimdiff {dir1,dir2}/my.csv

for i in *.dat; do mv $i `basename $i .dat`_2011.dat; done
```
