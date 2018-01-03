Giving [credit 💳](http://embeddedideation.com/2016/04/24/airport-hacking-update/) where credit is due.

* download from the [NetBSD archives](ftp://ftp.netbsd.org/pub/NetBSD/NetBSD-archive/NetBSD-4.0/source/sets/).<br />
  * [gnusrc](ftp://ftp.netbsd.org/pub/NetBSD/NetBSD-archive/NetBSD-4.0/source/sets/gnusrc.tgz)<br />
  * [sharesrc](ftp://ftp.netbsd.org/pub/NetBSD/NetBSD-archive/NetBSD-4.0/source/sets/sharesrc.tgz)<br />
  * [src](ftp://ftp.netbsd.org/pub/NetBSD/NetBSD-archive/NetBSD-4.0/source/sets/src.tgz)<br />
  * [syssrc](ftp://ftp.netbsd.org/pub/NetBSD/NetBSD-archive/NetBSD-4.0/source/sets/syssrc.tgz)<br />

* extract them all
* ```shell
cd usr/src
```
The below example is for building a toolchain that will compile binaries for ARM little endian.
```shell
./build.sh 5 -U -u -a arm -m evbarm -D ../../evbarm/dest/ -O ../../evbarm/obj/ -R ../../evbarm/release/ -T ../../evbarm/tools/ tools
```
Once the tools have been built, the userspace can be built with the below command.
```shell
./build.sh 5 -U -u -a arm -m evbarm -D ../../evbarm/dest/ -O ../../evbarm/obj/ -R ../../evbarm/release/ -T ../../evbarm/tools/ tools
```
* Finally, copy all the archives and object files from<br />
>evbarm/dest/usr/lib/<br />
to
>evbarm/tools/arm--netbsdelf/lib/<br />.