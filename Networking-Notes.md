## Networking Commands to remember
To continuously listen to network connections
```fish
lsof -i -r 2 | grep -E "(LISTEN|ESTABLISHED)"
```

```fish
netstat
```
