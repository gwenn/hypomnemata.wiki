## Virtual Table
### Compilation 1
    gcc -Wall -shared -fPIC -Isqlite3 -o libsqlite-ext-csv.so csv.c
### Compilation 2
    cflags=`pkg-config --cflags sqlite3 libpcre`
    libs=`pkg-config --libs sqlite3 libpcre`
    gcc -shared -o libsqlite-ext-pcre.so -Wall -g -fPIC $cflags pcre.c $libs
    # gcc -shared -I. -o libsqlite3-ext-pcre.dll pcre.c -lpcre
### Usage
    .load ../libsqlite-ext-csv.so
    CREATE VIRTUAL TABLE vt USING csv('my.csv', ';', USE_HEADER_ROW);
    pragma table_info(vt);

## Compilation on MinGW
    cd /c/sqlite-autoconf-3070701
    ./configure --prefix=/mingw
    make
    make install