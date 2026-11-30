# uMacBoot

This repository is a submodule of [uCLinux-mac-plus](https://github.com/PlutoTramble/uclinux-mac-plus).

It's a bootloader for uCLinux for Macintosh.

It has been tested on the Macintosh Plus, SE, and Classic.

## How to build

You will need a C toolchain, Docker, and a POSIX compatible shell. The Docker image needed is built from the Dockerfile in the [uCLinux-mac-plus](https://github.com/PlutoTramble/uclinux-mac-plus) repository.

To build:
```bash
./build.sh
```

To clean:
```bash
make clean
```
