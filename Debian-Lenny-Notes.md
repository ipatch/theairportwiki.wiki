So apparently using git and trying to clone a github repo within a docker container is a little more convoluted than I had originally thought.

[💳](https://gist.github.com/dolmen/3226067)<br />
Edit `sources.list`
```fish
vim /etc/apt/sources.list
```
Add the below line to `/etc/apt/sources.list`
```
deb http://archive.debian.org/debian-backports  lenny-backports  main
```
```fish
apt-get update; apt-get install -t lenny-backports git-core --no-install-recommends;
```

Without going through the above mentioned steps you'll have a helluvah time trying to clone a git repo from within a docker container running Debian Lenny.

---

To print a list of remote branches for a checked out repository
```fish
git ls-remote
```
To checkout a remote branch in the list
```fish
git checkout <name-of-remote-branch>
```

---

To set the timezone for Debian Lenny
```fish
dpkg-reconfigure tzdata
```

---

To display the package version number of all packages currently installed on the system
```fish
dpkg-query -l
```
---
To find the package that provides a particular ".h" file
```fish
dpkg -S <name_of_h_file.h>
```
Example,
```fish
dpkg -S stdio.h
```
Output
> libc6-dev: /usr/include/stdio.h<br />
> libc6-dev: /usr/include/bits/stdio.h<br />
> perl: /usr/lib/perl/5.6.0/CORE/nostdio.h<br />
---
### Useful Links
  * [Debian Lenny Docker Image](https://hub.docker.com/r/pblaszczyk/debian-lenny/)
  * [Debian Archive Signing Keys](https://ftp-master.debian.org/keys.html)