```sh
gvimdiff {dir1,dir2}/my.csv

ll /?[so][!sm]*/local

echo b{ed,olt,ar}s

ll *.{c,h,o}

for i in *.dat; do mv $i `basename $i .dat`_2011.dat; done

# repeat/fix previous command
^typo^type^
```

### Current directory
```sh
# $_ works even when script is sourced
SCRIPT_DIR=$(cd "$(dirname "$_")" && pwd)
echo '$(cd "$(dirname "$_")" && pwd)' $SCRIPT_DIR

SCRIPTDIR=$(dirname "$0")
echo '$(dirname "$0")' $SCRIPTDIR
```