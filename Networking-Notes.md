## Networking Commands to remember
To continuously listen to network connections
```fish
lsof -i -r 2 | grep -E "(LISTEN|ESTABLISHED)"
```
To list processes that are listening for open port
```fish
lsof -P | grep IPv | grep -v localhost
```
```fish
netstat
```
## Working with nmap
To discover hosts on a local network
```fish
nmap -sP 192.168.2.1/24
```
