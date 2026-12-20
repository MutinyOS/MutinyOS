# MutinyOS

> "An idiot admires complexity, a genius admires simplicity"
>
> \~ Terry A. Davis

MutinyOS is an independent Linux distribution. Not a derivative, not a spin, not
a remaster of someone else's work. Built from the ground up.

Three things matter here:

- **UNIX:** Do one thing and do it well.
- **Suckless:** Software should be small, simple and understandable. Complexity
  is the mother of bloat.
- **KISS:** Keep It Stupid Simple.

The idea is simple. A Linux system should not need thousands of packages, layers
of abstraction and a pile of configuration to do its job.

## Quick start

```
git clone --recurse-submodules git@github.com:MutinyOS/MutinyOS.git
cd MutinyOS
./mutiny
```

That gives you a menu:

```
  mutinyos

  1  fetch the sources
  2  build everything
  3  run in qemu
  4  run in docker
  5  install to a disk
  6  boot the installed disk
  7  status
  8  clean
  9  quit
```

If you cloned without `--recurse-submodules`, run `./mutiny` and pick `1` to
fetch the six repos. Every menu entry also works as a command, so
`./mutiny build` and `./mutiny run` are the same as picking `2` and `3`.

## The master repository

This repository is the entry point. The six repos it needs are git submodules,
so one clone brings down the whole project and every repo stays a separate
repository with its own history.

| repo                                             | what it does                                                   | what it produces                                                     |
| ------------------------------------------------ | -------------------------------------------------------------- | -------------------------------------------------------------------- |
| [core](https://github.com/MutinyOS/core)         | builds the three binaries the image is made of, on the host    | `core/out/vmlinuz`, `core/out/busybox`, `core/out/dash`              |
| [base](https://github.com/MutinyOS/base)         | the file tree that makes this MutinyOS, not busybox on a kernel | no artifacts; `base/make` copies `etc/` and `bin/` to `$MUTINY_ROOT` |
| [pkg](https://github.com/MutinyOS/pkg)           | the package manager: fetch from the network, install, remove   | `bin/pkg` and `lib/pkg/*`, which land in the image as `/usr/bin/pkg` |
| [repo](https://github.com/MutinyOS/repo)         | the recipes `pkg` reads, data and no logic                     | `core/<name>/{version,sources,depends}`, copied in at `/var/repo`    |
| [live](https://github.com/MutinyOS/live)         | turns the pieces into something bootable                       | `live/out/initramfs.cpio.gz` and `live/out/disk.img`                |
| [docker](https://github.com/MutinyOS/docker)     | an alpine image with qemu in it, to boot MutinyOS without qemu | a docker image named `mutiny`; it builds nothing of the distribution |

No repo sources another repo's scripts. They meet on disk through three
environment variables: `MUTINY_ROOT` is the rootfs being assembled,
`MUTINY_REPO` is a `repo` checkout, `MUTINY_BUILD` is scratch space for
downloads.

The write up lives in [docs](https://github.com/MutinyOS/docs), and the website
is at [mutinyos.github.io](https://github.com/MutinyOS/mutinyos.github.io).

## Under the hood

- Linux kernel
- musl libc
- BusyBox
- dash
- POSIX shell
- Custom package manager
- Source-based packages
- QEMU

Everything is built on the host. The live image ships with the bare minimum.
Need something? Install it.

No second shell. No dynamic loader. No unnecessary dependencies. No systemd.

## Requirements

A Linux host with `gcc`, `make`, `bc`, `flex`, `bison`, `perl`, `xz`, `wget`,
`curl`, `musl-gcc` and `qemu-system-x86_64`. Three more that the scripts call:
`cpio` and `gzip` for packing, `bzip2` for the busybox tarball, and `qemu-img`
for the installer disk.

Roughly 2 GB of free disk. `.build/` holds the three source tarballs, the
unpacked trees and the rootfs staging directory, and measured 2.1 GB on the
build host. `live/out/disk.img` adds 256M on top of that.

One warning that costs time if it is missed: musl dynamic binaries do not run on
the build host. A `musl-gcc` build without `-static` dies at load with
`/usr/lib/libc.so: invalid ELF header`, because the host loader looks in the
wrong place. Every build here is `-static`, and a dynamic binary in `core/out/`
is a bug.

## Build it

```
./mutiny build
```

which is the same as:

```
cd core && ./build all
cd ../live && ./make
```

`core/build` is a dispatcher over `mk/kernel`, `mk/busybox` and `mk/dash`, and
`all` runs the three in that order, saying which one it is on. Sources are
fetched into `.build/` and the artifacts land in `core/out/`. Each script skips
when its artifact is already there, so a second run prints `nothing to do` and
rebuilds nothing.

The downloads show a progress bar with a speed and a time estimate, since the
kernel tarball is 162708736 bytes and takes a minute or two. Each download goes
to a `.part` file and is checked against the size upstream says it should be
before it is moved into place, so a download that stops short is thrown away
rather than left behind looking like a finished tarball.

What step 1 produces, measured:

| artifact           | size    | what it is                                          |
| ------------------ | ------- | --------------------------------------------------- |
| `core/out/vmlinuz` | 1790976 | bzImage, linux 7.3.9, 64-bit, no modules            |
| `core/out/busybox` | 1075080 | static, 354 applets, and no shell applet among them |
| `core/out/dash`    | 194520  | static musl, and this is `/bin/sh`                  |

The kernel is built with the host `gcc`, not `musl-gcc`, since it has its own
libc. It is configured from `make tinyconfig` plus the options a boot needs,
with `CONFIG_MODULES` off. This is the long pole of the project: a tinyconfig
kernel is still a real build.

busybox 1.38.0 and dash 0.5.13.6 are built with `CC=musl-gcc`. busybox has ash,
hush and every other shell compiled out, so no applet in the image answers to
`sh`; dash owns that name.

`live/make` wipes and rebuilds `.build/rootfs`, calls `base/make` itself, copies
in the two binaries, makes `/bin/sh` a symlink to dash and `/sbin/init` a
symlink to busybox, links one symlink per applet that `busybox --list` reports,
copies `pkg` and the recipes, writes `/root/.profile`, the udhcpc lease script
and `/init`, and then packs with `find . | cpio -o -H newc | gzip -9` from
inside the rootfs.

| artifact                     | size   | what it is                |
| ---------------------------- | ------ | ------------------------- |
| `live/out/initramfs.cpio.gz` | 773922 | gzipped cpio, 415 entries |

A full build from a fresh clone takes about four and a half minutes on twelve
cores.

## Run it

`./mutiny run` boots qemu with `-kernel core/out/vmlinuz`, `-initrd
live/out/initramfs.cpio.gz`, `-append "console=ttyS0 quiet"`, `-m 512M` and
`-nographic`. It adds `-enable-kvm` when `/dev/kvm` is readable.

The boot is quiet, so what you get is the banner from `/etc/issue` and a dash
prompt on the serial console. The banner is tux drawn in white and red with a
yellow beak, then the system information:

```
Run /init as init process

                              ██▄▄
                              ██████▄▄
                              ██▀▀▀▀
                              ██
          ████████████████████████████         .--.
          ████████████████████████████        |o_o |
          ██████    ████████    ██████        |:_/ |
          ██████    ████████    ██████       //   \ @
          ██████    ████████    ██████      (|     | )
          ██████    ████████    ██████     /'\_   _/`\
============================================\___)=(___/====
~                                                         ~
~                   Welcome to MutinyOS                   ~
~                                                         ~
============================================================

  TTY: console
  Time: Sun Dec 20 06:07:51 UTC 2026
  Kernel version: 7.3.9

mutinyos 0.1
# ls /
bin   dev   etc   init  proc  root  run   sbin  sys   tmp   usr   var
```

The colours are dropped when `NO_COLOR` is set in the environment. The banner
is `/etc/mutiny-banner`, and `/etc/issue` calls it and then prints the version
line.

There is no switch_root and no pivot on a live boot. The initramfs is the
rootfs, unpacked into a tmpfs, and `/init` mounts proc, sysfs and devtmpfs and
then execs `/sbin/init`.

Quit qemu with `ctrl-a x`.

`./mutiny docker` is the other path. It builds an alpine image with qemu in it
if it is missing and mounts the two artifacts in read only. There is no kvm
inside a container, so that is tcg emulation, and the console is the same serial
console.

## Operate it

### bring up the network

Nothing configures the network at boot, so `eth0` comes up `DOWN` and has to be
brought up by hand:

```
ip link set eth0 up
udhcpc -i eth0 -n -q
```

What that printed on the build host:

```
udhcpc: lease of 10.0.2.15 obtained from 10.0.2.2
# ip route
default via 10.0.2.2 dev eth0
```

The default route and `/etc/resolv.conf` are written by
`/usr/share/udhcpc/default.script`, which `live/make` puts in the image. Without
that script busybox udhcpc takes an address and applies no route, and every
fetch then fails with `Network unreachable`.

### use pkg

`pkg` reads `/var/repo`, which is the `repo` tree copied into the image. The
variables it needs come from two places. `/etc/rc.init` exports `PATH`,
`MUTINY_REPO`, `MUTINY_ROOT` and `MUTINY_BUILD` and init passes them on to the
shell it respawns. `/root/.profile` sets the same four plus `PS1`, and dash
reads it because inittab starts a login shell with `::respawn:-/bin/sh -l` and
`/init` exports `HOME=/root` before it execs init.

```
pkg install <name>
pkg remove <name>
pkg list
pkg search <word>
pkg fetch <name>
```

What that printed inside the booted image:

```
# pkg install dash
dash installed, 2864k
# pkg list
dash
# pkg remove dash
dash removed
```

A plain http fetch with the busybox `wget` inside the image was also checked
against the host copy of the same tarball: 261553 bytes, identical byte for
byte.

`MUTINY_BUILD` defaults to `/tmp/mutiny-build`, and `/tmp` is a tmpfs on both
the live and the installed system, so on the installed system point
`MUTINY_BUILD` at a directory that is really on the disk.

### install to disk

`./mutiny install` boots qemu with a blank 256M raw disk attached with
`if=virtio`, so the guest sees `/dev/vda`. It creates `live/out/disk.img` if it
is not there yet. From the live shell:

```
mutiny-install /dev/vda
```

It prints `this wipes /dev/vda`, asks `sure? [y/n]`, makes one ext2 filesystem
on the device, mounts it, copies the tree across, syncs and unmounts. It ends
with `done, boot it with root=/dev/vda rw and no initrd`. Then power off and
use `./mutiny boot`.

## Persistence

Live boot is ram only. The initramfs is unpacked into a tmpfs, the root is never
written back, and the boot medium is read only, so nothing survives a reboot.

Persistence is done by installing, not by a union mount. There is no overlayfs
and no extra kernel config for one. `mutiny-install` takes a whole device, makes
one ext2 filesystem on it, mounts it at `/tmp/mutiny-install` and copies `bin`,
`sbin`, `etc`, `root`, `usr`, `var`, `home` and `tmp` onto it, plus any file
sitting at the top of the live root, then makes empty `proc`, `sys` and `dev`
directories. The copy list is explicit on purpose, because a blind `cp -a /`
would walk into `/proc` and `/dev`.

`./mutiny boot` runs qemu with `-kernel` and `-append "root=/dev/vda rw
console=ttyS0 quiet"` and no initrd, so the kernel mounts the real root and runs
`/sbin/init` off the disk. It is the same code path as the live boot, which is
the point.

One thing to be clear about, because it is easy to get wrong. The installer
copies the live rootfs onto the disk, so anything you made in the live system
*before* installing is carried onto the disk. Anything you make in the live
system *after* installing is not, because the live rootfs is a tmpfs and the
installer already copied it. Once you boot the installed disk, that root is a
real ext2 filesystem and writes to it persist.

To verify it, boot the installed system, write a file, power off, boot it again
and read the file back:

```
# mount | head -1
/dev/root on / type ext2 (rw,relatime,errors=continue)
# cat /persist.txt
PERSIST-TEST
# cat /second.txt
NEW-FILE-AFTER-REBOOT
```

That was run across three boots of the same disk image. A file written before
installing survived, and a file written on the installed system survived the
next two reboots.

## The rules

- Keep the codebase small.
- Follow POSIX. No Bash.
- One program, one job.
- Avoid unnecessary dependencies.
- Prefer simple solutions over clever ones.
- If something can be removed, remove it.

## What does not work yet

- **No bootloader.** Neither syslinux nor grub is on the host, so `live/mkiso`
  is written but has never been run. There is no burnable iso and no bare disk
  that boots on real hardware. The demo boots the kernel directly with
  `qemu -kernel`, and the installed disk the same way.
- **http only.** A static busybox `wget` has no tls and there is no openssl in
  the image, so `pkg` reaches only mirrors that still serve plain http.
  cdn.kernel.org and busybox.net both answer 301 to https, so the recipes use
  `distcache.freebsd.org` for busybox and `mirrors.edge.kernel.org` for the
  kernel. The host build is unaffected, since host `wget` follows the redirect.
- **No locales, no NSS.** musl has neither, and the image has no use for them.
- **No compiler in the image.** Nothing is compiled on the booted system.

Three smaller gaps, stated so they are not a surprise later. Only the dash
recipe has been installed from inside a booted image; the busybox and linux
recipe urls were checked from the host with `wget` and `curl`, not from the
guest. The recipes carry no checksums yet, although `pkg` already has the sha256
helpers to read one. The kernel has `CONFIG_MODULES` off, so there is no module
tree and no `modprobe`.

## Status

A work in progress. Built out of curiosity, stubbornness and an unreasonable
appreciation for simplicity.
