## Build systems for OpenBoard

OpenBoard comes with two build systems that fulfill different requirements.

- The `qmake` based build system is the standard build used to create the release packages for OpenBoard.
- The `cmake` based build system supports community builds with an FHS-compliant layout.

Both approaches have their specific purpose.

### qmake

The `qmake` based build system is tailored to create installable packages for Windows, MacOS and Linux, specifically Ubuntu. The Linux packages install to `/opt/openboard`. If necessary they may contain a bundled version of Qt. This provides some independence of the packages provided by the distribution. The build files may need to be adapted for other distributions than Ubuntu.

### cmake

The `cmake` based build system focuses on Linux only. The package layout is FHS compliant, i.e. the binary installs to `/usr/bin`, the data files to `/usr/share/openboard` etc. The build files aim to be universal for many different distributions and use the `cmake` and `pkgconfig` mechanisms to locate include files and libraries.

### What to choose

if you want to build OpenBoard for Windows or MacOS, then `qmake` is the way to go. For Linux builds it depends.

- When you are on Ubuntu and want to create the same package layout as the released packages, then also use `qmake`.
- When you are on any other distribution or want to create a FHS-compliant package, then use `cmake`.

## Building OpenBoard with cmake

### Install dependencies

The package names of the OpenBoard dependencies vary between distributions. We can therefore just give some examples.

### Configure

In the configuration stage...

### Build

### (Optionally) Install

### Package
