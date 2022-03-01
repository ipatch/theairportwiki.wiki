> [newlib](https://sourceware.org/newlib/) - an alternative runtime library to the GNU libc tailored for embedded systems.

## Hardware

> UART - operates at the following settings **115200 8N1**

## Software

The AirPort Firmware is downloaded to the system in the below location

```sh
/Users/$USER/Library/Application Support/Apple/AirPort/Firmware/
```

> ⚠️ The firmware file may no longer be stored at the above location using a recent version of _AirPort Utility_

### AirPort Utility

> Airport Utility chooses a random port upon establishing a connection to an AirPort device.

### AirPort Base Station Agent

The above mentioned app can be found in below location.
> /System/Library/CoreServices/AirPort Base Station Agent.app

## AirPort Hardware - Time Capsule

- CPU - Marvell Kirkwood 88F6281 _88F6-B1A2_
  - Specs
    - 256KB L2 cache which operates at 400MHz
    - speed - 1.2GHz

## AirPort Hardware - AirPort Express

> To persist a file on the Airport Express after reboots store in `/mnt/Flash`<br />
> the difference between `mips` and `mipsel` is that `mipsel` is for little endian processors

## AirPort Extreme _3G / 3rd Generation_

- CPU - 88F5 - BF02

> It is based on the Marvell Feroceon CPU core, which is compliant with the ARMv5TE

## Useful Links

- [**ask different**, question about disabling SMB signing mechanism][ul.lnk2]
  - [blog post further detailing SMB signing][ul.lnk3]
- [~~mounting a Time Capsule & backing up with rsync~~][ul.lnk1] 🤕🔗


[ul.lnk1]: <http://derekdevries.com/2008/04/05/syncing-to-time-capsule-from-terminal/>
[ul.lnk2]: <https://apple.stackexchange.com/questions/401926/a-way-to-disable-the-smb-signing-mechanism-at-the-apple-time-capsule>
[ul.lnk3]: <https://dpron.com/os-x-10-11-5-slow-smb/>
