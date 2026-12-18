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

## Repositories

| Repository                                                           | Description                                                                            |
| -------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| [core](https://github.com/MutinyOS/core)                             | Linux kernel, BusyBox and dash builds from source.                                     |
| [base](https://github.com/MutinyOS/base)                             | Minimal root filesystem, system configuration and initialization scripts.              |
| [pkg](https://github.com/MutinyOS/pkg)                               | Package manager for fetching, installing and removing packages.                        |
| [repo](https://github.com/MutinyOS/repo)                             | Package recipes and source definitions for the package manager.                        |
| [live](https://github.com/MutinyOS/live)                             | Builds bootable initramfs images and ISOs, with QEMU testing and installation support. |
| [docker](https://github.com/MutinyOS/docker)                         | Run MutinyOS inside QEMU through Docker.                                               |
| [mutinyos.github.io](https://github.com/MutinyOS/mutinyos.github.io) | Official MutinyOS website and documentation.                                           |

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

## The rules

- Keep the codebase small.
- Follow POSIX. No Bash.
- One program, one job.
- Avoid unnecessary dependencies.
- Prefer simple solutions over clever ones.
- If something can be removed, remove it.

## Status

A work in progress. Built out of curiosity, stubbornness and an unreasonable
appreciation for simplicity.
