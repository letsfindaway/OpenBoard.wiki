## Build systems for OpenBoard

**Note:** The `cmake` build system is a community contribution and not officially maintained. Please direct any questions, suggestions and bug reports to [letsfindaway](https://github.com/letsfindaway/OpenBoard/issues/new/choose).

OpenBoard comes with two build systems that fulfill different requirements.

- The `qmake` based build system is the standard build used to create the release packages for OpenBoard.
- The `cmake` based build system supports community builds with an FHS-compliant layout.

Both approaches have their specific purpose.

### qmake

The `qmake` based build system is tailored to create installable packages for Windows, MacOS and Linux, specifically Ubuntu. The Linux packages install to `/opt/openboard`. If necessary they may contain a bundled version of Qt. This provides some independence of the packages provided by the distribution. The build files may however need to be adapted for other distributions than Ubuntu.

### cmake

The `cmake` based build system focuses on Linux only. The package layout is FHS compliant, i.e. the binary installs to `/usr/bin`, the data files to `/usr/share/openboard` etc. The build files aim to be universal for many different distributions and use the `cmake` and `pkgconfig` mechanisms to locate include files and libraries.

### What to choose

if you want to build OpenBoard for Windows or MacOS, then `qmake` is the way to go. For Linux builds it depends.

- When you are on Ubuntu and want to create the same package layout as the released packages, then also use `qmake`.
- When you are on any other distribution or want to create a FHS-compliant package, then use `cmake`.

## Building OpenBoard with cmake

### Dependencies

Building OpenBoard requires the following dependencies to be installed:

- Qt 5.15 or Qt 6 (at least up to 6.6) with the following modules
  - Core
  - Concurrent
  - DBus
  - Multimedia
  - MultimediaWidgets
  - Network
  - PrintSupport
  - Svg
  - SvgWidgets (Qt 6 only)
  - UiTools
  - WebEngineWidgets
  - Xml
  - LinguistTools (only binaries, development files not required)
- ffmpeg-4, ffmpeg-5 or fmpeg-6
- openssl 1.1 or openssl 3.0
- poppler (at least up to 23.12)
- quazip 1.x

The following build tools are required:

- gcc >= 10
- cmake >= 3.16
- pkg-config
- make or ninja

Each distribution may have different names for the packages providing these dependencies, so we cannot give a complete list of packages to be installed for every case. For some distributions we provide a list of package names on a [separate wiki page](https://github.com/letsfindaway/OpenBoard/wiki/Package-dependencies).

### Configure

In the configuration stage the dependencies are checked and the build directory is populated. It is recommended to use a separate build directory. In the following we use a directory called `build` in the project directory, but any other directory name and location can be used.

If you have multiple Qt versions installed in parallel, you have to specify which version to use (5 or 6). You also have to specify the prefix for the installation, which should normally be `/usr`:

```sh
# start in the project directory
mkdir build
cmake -S . -B build [-G Ninja] -DCMAKE_INSTALL_PREFIX:PATH=/usr [-DQT_VERSION=5|6] [-DCMAKE_BUILD_TYPE=Debug|Release|RelWithDebInfo]
```

This command sets up all necessary build files in the `build` directory. The parameter `-G Ninja` selects `ninja` as the build tool, which typically provides faster parallel builds than the default `make`. The build type is used to select a debug or release build with or without debug info. It defaults to a Debug build. If you later want to run OpenBoard without installing it to your system, select a Debug build (see below).

When the Qt version is not specified, the available Qt version is auto-detected. If Qt 5 and Qt 6 are installed simultaneously, Qt 5 is preferred.

If any dependency is missing, `cmake` will detect it at this stage.

### Build

Now build OpenBoard. Change to the build directory and invoke `cmake`:

```sh
cd build
cmake --build .
```

### (Optionally) Install

At this point you may install OpenBoard to your system. However directly installing a self-compiled application without first packaging it is not recommended. Instead we recommend to build a package (see below) and install this using your package manager. This has the advantages that

- the package manager knows about this package,
- you can later uninstall the package using the package manager,
- when updating, your modifications to the configuration files in `/etc/openboard` are kept.

To run and test the just compiled OpenBoard you may however install it to a directory within you home directory and run it from there. This however requires that you have selected a `Debug` build before.

As an example, we install OpenBoard to `~/Programs/openboard` and run it as follows:

```sh
# install OpenBoard to a local directory specified by DESTDIR
mkdir -p ~/Programs/openboard
DESTDIR=~/Programs/openboard cmake --install

# run OpenBoard from there and specify the local install directory by OPENBOARD_BASE
cd ~/Programs/openboard
OPENBOARD_BASE=. usr/bin/openboard
```

Note that this requires a Debug build, because the OPENBOARD_BASE environment variable is not evaluated for Release builds.

### Package

For an installable package, you should typically select a Release or RelWithDebInfo build type. You may then invoke

```sh
cpack -G DEB
  or
cpack -G RPM
```

This will create a `.deb` or `.rpm` package, which can then be installed on your machine.

## Using QtCreator with cmake builds

You can easily use QtCreator to build and test OpenBoard with a few configuration steps. The following short instructions assume that you already have configured the basic things of OpenBoard and defined a suitable kit. You also have cloned the OpenBoard repository and checked out the desired branch. Then proceed as follows:

- Select "Open Project" and select the `CMakeLists.txt` file of OpenBoard.
- Configure the kits and build types you want. It is recommended to select a Debug build type.
- Select "Project" mode on the left sidebar.
- In the CMake configuration, change `CMAKE_INSTALL_PREFIX` from `/usr/local` to `/usr`.
- Open the details of the build step and additionally select the `install` target.
- If necessary, set the `QT_VERSION`.
- Scroll down to Build Environment, open details and add a variable `DESTDIR` with value `install`.
- Then switch to the Run configuration
- Scroll down to Run Environment, open details and add a variable `OPENBOARD_BASE` with value `install`.

Then just click on the "Build", "Debug" or "Run" buttons.

This setup not only compiles and runs OpenBoard, but also sets up translations and web applications by creating a local installation in the `install` folder and running OpenBoard pointing to this folder.
