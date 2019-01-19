<a id="contents"></a>

## Contents

- [Building a cross compile toolchain for MIPS BE](#build-cc-toolchain-for-mips-be)
- [Useful packages to install on the host system `Debian Lenny` before trying to build the NetBSD tools](#debian-lenny-build-netbsd-tools)
- [Random Notes](#random-notes)
- [Useful Links](#useful-links)
- [TODOs](#todos)

<a id="build-cc-toolchain-for-mips-be"></a>

## Building a cross compile toolchain for MIPS Big Endian

```sh
./build.sh -a mipseb -m evbmips -j8 tools
./build.sh -a mipseb -m evbmips -j8 distribution
```

<strong>Update January 8 2018</strong>

<details close>
<summary>Making progress 📸</summary>
<img src="https://raw.githubusercontent.com/wiki/ipatch/theairportwiki/lib/netbsd4-built-tools-for-amd64.png" alt="amd64 tools for netbsd4">
</details>

<a id="debian-lenny-build-netbsd-tools"></a>

## Useful packages to install on the host system `Debian Lenny` before trying to build the NetBSD tools

```sh
apt-get install build-essential flex libncurses-dev ncurses-base zlib1g-dev zlib1g git-core
```

Giving [credit 💳](http://embeddedideation.com/2016/04/24/airport-hacking-update/) where credit is due.

- download from the [NetBSD archives](ftp://ftp.netbsd.org/pub/NetBSD/NetBSD-archive/NetBSD-4.0/source/sets/).
- [gnusrc](ftp://ftp.netbsd.org/pub/NetBSD/NetBSD-archive/NetBSD-4.0/source/sets/gnusrc.tgz)
- [sharesrc](ftp://ftp.netbsd.org/pub/NetBSD/NetBSD-archive/NetBSD-4.0/source/sets/sharesrc.tgz)
- [src](ftp://ftp.netbsd.org/pub/NetBSD/NetBSD-archive/NetBSD-4.0/source/sets/src.tgz)
- [syssrc](ftp://ftp.netbsd.org/pub/NetBSD/NetBSD-archive/NetBSD-4.0/source/sets/syssrc.tgz)

- extract them all

<details>
<summary>A little bash magic 🎩</summary>
<pre>
for file in *.tgz
  do
    tar xfz $file
done
</pre>
</details>

- `cd usr/src`

The below example is for building a toolchain that will compile binaries for ARM little endian.

```sh
./build.sh -U -u -a arm -m evbarm -D ../../evbarm/dest/ -O ../../evbarm/obj/ -R ../../evbarm/release/ -T ../../evbarm/tools/ tools
```

Some useful tidbits about the above command,

- -U Set MKUNPRIVED=yes.
- -u Set MKUPDATE=yes.
- -a arch   Set the value of MACHINE_ARCH to arch.
> ie, -a arm
- -m Set the value of MACHINE to mach.  All cross builds require -m
- -D dest Set the value of DESTDIR to dest.
- -O Create an appropriate transform macro for MAKEOBJDIR that will place the built object files under obj.
- -R Set the value of RELEASEDIR to rel.
- -T tools  Set the value of TOOLDIR to tools.

Once the tools have been built, the userspace can be built with the below command.

```sh
./build.sh -U -u -a arm -m evbarm -D ../../evbarm/dest/ -O ../../evbarm/obj/ -R ../../evbarm/release/ -T ../../evbarm/tools/ release
```

- Finally, copy all the archives and object files from<br />

>evbarm/dest/usr/lib/<br />

to

> evbarm/tools/arm--netbsdelf/lib/

To build the NetBSD userland libraries / components for Big Endian ARM

```sh
./build.sh -U -u -m evbarm -a armeb release
```

<a id="random-notes"></a>

## Random Notes > In no particular order

To install debootstrap on a Debian system.

```shell
apt-get install debootstrap
```

To search for a particular package on the apt-get registry

```shell
apt-cache search <package_name>
```

<strong>Ex</strong>

```shell
apt-cache search debootstrap
```

To debootstrap a lenny system

```diff
- debootstrap --arch amd64 lenny /opt/chroot-lenny http://snapshot.debian.org/archive/debian/20070730T000000Z/
- debootstrap --variant=buildd --arch amd64 lenny /opt/chroot/lenny http://archive.debian.org/debian/
- debootstrap --no-check-gpg lenny /opt/chroot/lenny http://archive.debian.org/debian
```

Presently, the above command is [yeilding](https://ghostbin.com/paste/hg8hy)

```diff
+ debootstrap --variant=buildd --no-check-gpg lenny /opt/chroot/lenny http://archive.debian.org/debian
```

> Make sure to add `--variant=buildd` or else tools such as `apt-get` won't be installed.

<a id="useful-links"></a>

## Useful Links 🔗

- [Running ARM in Big Endian Mode](https://www.netbsd.org/gallery/presentations/martin/asiabsdcon2015/slides/index.html#/)<br />
- To properly build a NetBSD binary using the NetBSD infrastructure on Linux host, see [🙈](https://stackoverflow.com/a/34914288/708807)
- The FreeBSD manual page for crunchgen, see [🙈](https://www.freebsd.org/cgi/man.cgi?query=crunchgen&sektion=1)
- [Building a Cross Compile toolchain in GNU/Linux for FreeBSD](http://marcelog.github.io/articles/cross_freebsd_compiler_in_linux.html)
- [Crosscompiling NetBSD with `build.sh` - Official](https://www.netbsd.org/docs/guide/en/chap-build.html)

<a id="todos"></a>

## TODOs

- [x] ~~Add table of contents this markdown document~~
