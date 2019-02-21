## Administration

- [**NetBSD** > post install setup](https://www.netbsd.org/docs/guide/en/chap-boot.html)

To restart networking in NetBSD 4.0

```shell
/etc/rc.d/network restart
```

To find the PID of a process by its name

```shell
ps -ef | grep -i airport
```

To show the list of open files by a process

```shell
lsof -p <PID>
```

To create a user account with the following command

```shell
useradd -m -G wheel steve
```

## Useful commands for learning about a particular system

To display the architecture and endianess of the system

```shell
uname -mrps
```

To determine the hardware type / platform

```shell
uname -m
```

To determine architecture of the processor

```shell
uname -p
```

To determine release level

```shell
uname -r
```

To determine the last time a $USER logged into a system

```shell
last <user_name>
```

## QEMU

To get launch a NetBSD 4.0 VM with networking

```shell
qemu-system-x86_64 -m 512 VM/netbsd4.0 -net user -net nic,model=ne2k_pci &
```

## TODO

- [ ] see if the below commands are applicable to NetBSD

```shell
dmesg | grep CPU
dmesg | grep memory
last -1 reboot
last -1 shutdown
```
