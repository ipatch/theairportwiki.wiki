## Administration
To restart networking in NetBSD 4.0
```fish
/etc/rc.d/network restart
```

## Useful commands for learning about a particular system
To determine the Hardware Type/platform
```fish
uname -m
```
To determine architecture of the processor
```fish
uname -p
```
To determine release level
```fish
uname -r
```
To determine the last time a $USER logged into a system
```fish
last <user_name>
```

## TODO
- [ ] see if the below commands are applicable to NetBSD
```fish
dmesg | grep CPU
dmesg | grep memory
last -1 reboot
last -1 shutdown
