### XML Soft
[xmllint](http://xmlsoft.org/)
[xsltproc](http://xmlsoft.org/XSLT/xsltproc2.html)

### Graphviz
[An Introduction to GraphViz](http://www.linuxjournal.com/article/7275)

### Sed
```sh
sed -e 's"</Trade>"</Trade>\n"g' ~/in.xml > ~/out.xml
```

### PostgreSQL
```sh
psql -h host.name.net -p 1234 -U username -d db_name
```

### Sybase

```sh
export SYBASE=/soft/sybase/linux/sybase-15/
$SYBASE/OCS-15_0/bin/isql -w 200 -U username -S host.name.net:1050 -D db_name -P password # -w 5000 -s '|' < query.sql > output.ddl
# set showplan on
# go
# set noexec on
# go
# ...
# go

# Table description
# sp_help table_name
# go
# sp_helpconstraint table_name
# sp_helpindex table_name
#
```

```sql
--sp_columns ta_calcul_batch
--go
select i.*
from sysindexes i, sysobjects o
where o.name = 'ta_calcul_batch'
and o.id = i.id
go
```
```sh
export SYBASE=/soft/sybase/linux/sybase-15/
$SYBASE/OCS-15_0/bin/defncopy -U username -P password -S host.name.net:1050 out out.txt db_name tbl_name
```

### Iconv
    iconv -c -f CP1252 -t ASCII//TRANSLIT $1 | dos2unix > _$1 && mv _$1 $1
### Vnc
#### Restore lost session
```sh
(ssh remote_host)
vncconfig -display :<n> -connect <myip>
```
### Jad
```sh
jad.exe -o -r -sjava -d../src ./**/*.class
```
### Trang
[Manual](http://www.thaiopensource.com/relaxng/trang-manual.html#xml-input)
```sh
java -jar trang.jar my.xml my.rnc
```

### XLS to CSV
```sh
xls2csv -c\; -q0 my.xls
```
### Cntlm
```sh
cntlm -v -f -c cntlm.ini
cntlm -H -u <login> -d <domain>
```
#### Config
```ini
Username <login>
Domain   <domain>

Proxy    myproxy:myport
```

### Cmd
#### Filename completion
[Make filename completion work in the cmd shell](http://research.microsoft.com/~simonpj/win32-cheat.html#completion)
#### Copy/paste
[Make the cmd shell have decent copy/paste](http://research.microsoft.com/~simonpj/win32-cheat.html#cmd)
### MSW tools
[Open Command Window Here](http://windows.microsoft.com/en-US/windows/xp-downloads#2TC=powertoys)
[Ctrl2Cap](http://www.microsoft.com/technet/sysinternals/Miscellaneous/Ctrl2Cap.mspx)
