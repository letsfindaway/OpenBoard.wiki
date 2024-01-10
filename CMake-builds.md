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

#### openSUSE

For openSUSE you need to install the following dependencies:

For Qt5:

```
libQt5Concurrent-devel libQt5Core-devel libQt5DBus-devel libQt5Gui-devel
libQt5Network-devel libQt5PrintSupport-devel libQt5Widgets-devel libQt5Xml-devel
libqt5-qtmultimedia-devel libqt5-qtsvg-devel libqt5-qtwebchannel-devel libqt5-qtwebengine-devel
```

Alternatively for Qt6:

```
qt6-concurrent-devel qt6-core-devel qt6-dbus-devel qt6-gui-devel                            
qt6-multimedia-devel qt6-multimediawidgets-devel qt6-network-devel qt6-printsupport-devel                   
qt6-qt5compat-devel qt6-svg-devel qt6-webchannel-devel qt6-webenginecore-devel
qt6-webenginewidgets-devel qt6-widgets-devel qt6-xml-devel 
```                           

Additionally

```
ffmpeg-4-libavdevice-devel or ffmpeg-6-libavdevice-devel
libopenssl-1_1-devel or libopenssl-3-devel
libpoppler-devel
quazip-devel or quazip-qt6-devel (depending of Qt version)
```

### Configure

In the configuration stage the dependencies are checked and the build directory is populated. It is recommended to use a separate build directory. In the following we use a directory called `build` in the project directory, but any other directory name and location can be used.

If you have multiple Qt versions installed in parallel, you have to specify which version to use (5 or 6). You also have to specify the prefix for the installation, which should normally be `/usr`:

```sh
# start in the project directory
mkdir build
cmake -S . -B build -DCMAKE_INSTALL_PREFIX:PATH=/usr -DQT_VERSION=5|6
```

This command sets up all necessary build files in the `build` directory.

### Build

Now build OpenBoard. Change to the build directory and invoke `cmake`. You may specify the number of parallel build processes to use wit the `-j` parameter:

```sh
cd build
cmake --build . [-j<n>]
```

### (Optionally) Install

### Package

To create a DEB or RPM package you may then invoke

```sh
cpack -G DEB

  or

cpack -G RPM
```
