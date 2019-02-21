
To set the timezone for Debian Lenny

```shell
dpkg-reconfigure tzdata
```

To display the package version number of all packages currently installed on the system

```shell
dpkg-query -l
```

---

To find the package that provides a particular ".h" file

```shell
dpkg -S <name_of_h_file.h>
```

Example,

```shell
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
