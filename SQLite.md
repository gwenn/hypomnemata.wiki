## Shell
```sh
gcc -DHAVE_READLINE=1 -DSQLITE_THREADSAFE=0 -DSQLITE_ENABLE_STAT3 \
-DSQLITE_ENABLE_FTS4 -DSQLITE_ENABLE_COLUMN_METADATA -DSQLITE_DEFAULT_FOREIGN_KEYS=1 \
shell.c sqlite3.c -ldl -lreadline
```

## Virtual Table
### Compilation 1
```sh
gcc -Wall -shared -fPIC -Isqlite3 -o libsqlite-ext-csv.so csv.c
```
### Compilation 2
```sh
cflags=`pkg-config --cflags sqlite3 libpcre`
libs=`pkg-config --libs sqlite3 libpcre`
gcc -shared -o libsqlite-ext-pcre.so -Wall -g -fPIC $cflags pcre.c $libs
# gcc -shared -I. -o libsqlite3-ext-pcre.dll pcre.c -lpcre
```
### Usage
```
.load ../libsqlite-ext-csv.so
CREATE VIRTUAL TABLE vt USING csv('my.csv', ';', USE_HEADER_ROW);
PRAGMA table_info(vt);
```
## Compilation on MinGW
```sh
cd /c/sqlite-autoconf-3070701
./configure --prefix=/mingw
make
make install
```

### Command line
```sh
sqlite3 path-to.db "DDL"
```
```sh
echo ".import '$TMP_FILE' table_name" | sqlite3
```

```sh
sqlite3 -header -separator '  ' db.db3 "SELECT * FROM foo" > foo.tsv
```