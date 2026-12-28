# uMacBoot

This repository is a submodule of [uClinux-mac-plus](https://github.com/PlutoTramble/uclinux-mac-plus).

It's a bootloader for uClinux for Macintosh.

It has been tested on the Macintosh Plus, SE, and Classic.

![Bootloader Image](img/bootloader.png)

## How to build

You will need a C toolchain, and may need a POSIX compatible shell.

Dependencies:
```
m68k-elf-binutils
m68k-elf-gcc
```

To build:
```bash
./build.sh
```

To clean:
```bash
make clean
```
