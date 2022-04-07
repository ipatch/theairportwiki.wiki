👋 Welcome to the [theairportwiki.com](http://theairportwiki.com)! **official GitHub wiki**

***Note*** I'm in the process of moving bits and pieces from the old / legacy mediawiki site that presently resides at [theairportwiki.com](http://theairportwiki.com) to GitHub.

![stay frosty](https://media.giphy.com/media/SAyTeokg65jPy/giphy.gif)

> stay frosty

## Working with airpyrt-tools

```shell
https://github.com/x56/airpyrt-tools
```

- ❗️ **airpyrt-tools** requires the **Base Station Password** and **NOT** a wifi WEP/WPA password to communicate with the device. The **Base Station Password** is also required for logging into the device if SSH is enabled.

The **Base Station Password** can be modified using **AirPort Utility** on macOS or possibly even iOS if a device is present.

## General Apple AirPort Notes

### Working with AirPort Utility.app settings

The below image display where the different disk settings can be changed within **AirPort Utility.app**.  With the _AU.app_ **v6.3.8** on macOS 10.13.6 there are three options to secure the contents of the disk via access the disk across a network.

![AirPort Utility secure disk settings](https://raw.githubusercontent.com/wiki/ipatch/theairportwiki/lib/airport-utiliti-disks-secure-shared-disks-settings.png)

#### Gotchas

From my personal use case, I was using a Time Capsule disk which appeared to be formatted with a FAT32 partition judging by how the file permissions were set, ie. _777_.  That said when using _Finder.app_ to mount the disk macOS is using some sort afp over TCP/IP protocol to mount the disk.  ❗️ When I changes the **Secure Sharded Disks** setting from one of the three options, all the files on the disk were no longer browsable from either _Finder.app_ or a CLI.  This happens when I set the disk to use a **With a disk password**, and the problem I am running into is I can not connect to the disk with a _SMB_ protocol unless I change the setting to **With accounts**.  ❗️ When I change to that setting however, the browsable files that were accessible are no longer accessible via a GUI or CLI.  In order to browse the file contents of the disk I have to change back from **With accounts** to **With a disk password**

- [ ] **TODO** is it possible to change the above setting and still browse the existing files on the disk?

<a id="useful-links"></a>

## Useful Links

**march 30, 2022**

- [bpjtag, use a bus pirate as a jtag interface device][ul1]
- [**github** HairyDairyMaid WRT54G Debrick Utility][ul2]

- [appleinsider.com / exploring time capsule: theoretical speed vs practical throughput][lnk1]
- [apple / reset airport device](https://support.apple.com/en-us/HT201945)
- [apple / 7.8.1 security update](https://support.apple.com/en-us/HT210091)
- [sparkfun / RF Connector Buying Guide](https://www.sparkfun.com/pages/RF_Conn_Guide)

[lnk1]: <https://appleinsider.com/articles/08/03/28/exploring_time_capsule_theoretical_speed_vs_practical_throughput>
[ul1]: <https://github.com/notch/bpjtag>
[ul2]: <https://github.com/trinitronx/HairyDairyMaid_WRT54G_Debrick_Utility>


## TODOs

- [ ] present a nag / modal box when a returning vistor visits legacy site letting them know the new address for the old site.
- [ ] add a star gazer button to new wiki homepage
- [ ] figure out CSS GitHub graphic in the upper right corner of the screen, ie. waggling tail thingy when hovering over the github mascot
- [ ] do some research on how the Nintendo Switch guys got the Linux kernel running on the Nintendo Switch
