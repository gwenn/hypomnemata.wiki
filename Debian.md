### Packages list
```bash
aptitude search "?installed(?not(?automatic))" 
dpkg --get-selections
```

### Sudo
```bash
$ visudo
gwenn	ALL=NOPASSWD: /sbin/halt, /sbin/reboot
```

### Flash & sound
```bash
LD_PRELOAD=/usr/lib/x86_64-linux-gnu/libc/memcpy-preload.so /usr/bin/chromium
```

### CD-ROM & interrupt
```bash
mplayer -cdrom-device /dev/sr0 cdda:// -cache 5000
```