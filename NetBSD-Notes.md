## Administration
  * [NetBSD - post install setup - Official](https://www.netbsd.org/docs/guide/en/chap-boot.html)

To restart networking in NetBSD 4.0
```fish
/etc/rc.d/network restart
```
To find the PID of a process by its name
```fish
ps -ef | grep -i airport
```
To show the list of open files by a process
```fish
lsof -p <PID>
```
To create a user account with the following command
```fish
useradd -m -G wheel steve
```


## Useful commands for learning about a particular system

To display the architecture and endianess of the system
```fish
uname -mrps
```

To determine the hardware type / platform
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

## QEMU
To get launch a NetBSD 4.0 VM with networking
```fish
qemu-system-x86_64 -m 512 VM/netbsd4.0 -net user -net nic,model=ne2k_pci &
```

## TODO
- [ ] see if the below commands are applicable to NetBSD
```fish
dmesg | grep CPU
dmesg | grep memory
last -1 reboot
last -1 shutdown
