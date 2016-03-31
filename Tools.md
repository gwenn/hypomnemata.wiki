### XML Soft
[xmllint](http://xmlsoft.org/)
[xsltproc](http://xmlsoft.org/XSLT/xsltproc2.html)

### Graphviz
[An Introduction to GraphViz](http://www.linuxjournal.com/article/7275)

### Sed
```sh
sed -e 's"</Trade>"</Trade>\n"g' ~/in.xml > ~/out.xml_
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
