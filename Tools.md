## Vnc
### Restore lost session
```sh
(ssh remote_host)
 vncconfig -display :<n> -connect <myip>
```
## Jad
```sh
jad.exe -o -r -sjava -d../src ./**/*.class
```
## Trang
```sh
java -jar trang.jar my.xml my.rnc
```
## Cntlm
```sh
cntlm -v -f -c cntlm.ini
cntlm -H -u <login> -d <domain>
```
### Config
```ini
Username <login>
Domain   <domain>

Proxy    myproxy:myport
```
