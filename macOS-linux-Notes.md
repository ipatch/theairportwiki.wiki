## Definitions

The difference between **daemons** and **agents** is that daemons run as root and are intended to run in the background.<br />
Agents are run with the privileges of a user and may run the foreground.

**stack** a place in physical memory where a running program _process_ stores local variables

**netstat** is used to display network connections, routing tables and a whole bunch of network and interface stats.

> When a function is called, it’s arguments are pushed onto the stack.

## Usage commands

To monitor which files an application is accessing

```shell
fs_usage
```

## Networking

**netstat** a program creates a socket, binds a port, then listens for a connection.

To display a list of active TCP or UDP connections

```shell
netstat -n -A inet -t
netstat -n -A inet -u
```

To find out all the ports being used by a single application or process using the _PID_

```shell
netstat -A inet -n -p | grep PID
```
