* [Debian Reference](http://www.debian.org/doc/manuals/debian-reference/)

### Packages list
```sh
aptitude search '~i!~M' -F '%p'
aptitude search '~M' -F '%p'
```

### Sudo
```sh
$ visudo
gwenn	ALL=NOPASSWD: /sbin/halt, /sbin/reboot
```

### Flash & sound
```sh
LD_PRELOAD=/usr/lib/x86_64-linux-gnu/libc/memcpy-preload.so /usr/bin/chromium
```

### Misc
```sh
$ cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor
$ sensors
$ acpi -V
$ cpufreq-info
```

### CD-ROM & interrupt
```bash
mplayer -cdrom-device /dev/sr0 cdda:// -cache 5000
```