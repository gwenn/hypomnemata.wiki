```sh
gvimdiff {dir1,dir2}/my.csv

ll /?[so][!sm]*/local

echo b{ed,olt,ar}s

ll *.{c,h,o}

for i in *.dat; do mv $i `basename $i .dat`_2011.dat; done

# repeat/fix previous command
^typo^type^
```

### Redirection
```sh
# attention, l'ordre est important
~/idea.sh > ~/idea.log 2>&1 &
```

### Current directory
```sh
# $_ works even when script is sourced
# But must be the first line in the script
SCRIPT_DIR=$(cd "$(dirname "$_")" && pwd)
echo '$(cd "$(dirname "$_")" && pwd)' $SCRIPT_DIR

SCRIPTDIR=$(dirname "$0")
echo '$(dirname "$0")' $SCRIPTDIR
```

```sh
echo $_ # OK
echo SCRIPTDIR
echo $_ # KO
```


### Args
```sh
batchId=
LogPath=reportLog_$$.log
quis=
for opt in "$@"; do
    case $opt in
    HEBDO )
        batchId=303004
        LogPath=reportLogHebdo_$$.log ;;
    HEBDO,NY,STRESSED )
        batchId=303026
        LogPath=reportLogHebdoStressedNY_$$.log ;;
    QUIS )
        quis=$opt
    * )
        print "erreur: $opt n'est pas reconnu."
    esac
done
```

```sh
shift 4
while [ -n "$1" ]; do
  case $1 in
  Reduced )
    RISK_FACTORS_SET=$1 ;;
  Full )
    RISK_FACTORS_SET=$1 ;;
  -QIS )
    QIS=$1 ;;
  * )
    TYPE_VAR=$1
    DATE_ECARTTYPE=$2
    shift
  esac
  shift
done
```

`"$@"` == `$@`
but
`"$*"` != `$*`

### Expression
```sh
# if $1 is specified, D_DATE="-d_date $1"
# otherwise, D_DATE is empty
typeset D_DATE=${1:+"-d_date ${1}"}
```

### Loop

```sh
for var in "$@"; do
	echo "'$var'"
done
```
```sh
for i in {1..100}
do
  echo $i
done
```

### Space
```sh
TEST='{"B.3 CMBS":CMBS;"B.1 ABS":ABS;"A.2 OFFE":OFFE;"A.1 HYPO":HYPO;"B.4 RMBS":RMBS;"FINANCIA":Financial}'
echo "$TEST"
```

### Test
```sh
echo '$1' $1
if [ -z $1 ]; then
  echo 'no $1'
else
  echo '$1' $1
fi
if [ -n "$1" ]; then
  echo '$1' $1
else
  echo 'no $1'
fi
if [ "$1" == "" ]; then
  echo 'no $1'
else
  echo '$1' $1
fi
```

### Signal
```sh
function term
{
	echo "SIGTERM detected for $$!"
	pkill -P $$
}

trap term SIGTERM

./signalsub.sh # sleep 15
RC=$?
echo "SYSTEM: Fin"
exit $RC
```

### Date

```sh
weekday=`date +%u`
if [ $weekday -eq 7 ]; then
  echo "Sunday: $weekday"
else
  echo "Not sunday: $weekday"
fi
```