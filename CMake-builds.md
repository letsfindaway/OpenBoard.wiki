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
- qt6-multimedia-devel                     
- qt6-multimediawidgets-devel              
- qt6-network-devel                        
- qt6-printsupport-devel                   
- qt6-qt5compat-devel                      
- qt6-svg-devel                            
- qt6-webchannel-devel                     
- qt6-webenginecore-devel                  
- qt6-webenginewidgets-devel               
- qt6-widgets-devel                        
- qt6-xml-devel 
```                           

For ffmpeg-4

- ffmpeg-4-libavcodec-devel    
- ffmpeg-4-libavdevice-devel   
- ffmpeg-4-libavfilter-devel   
- ffmpeg-4-libavformat-devel   
- ffmpeg-4-libswscale-devel    

Alternatively for ffmpeg-6:

- ffmpeg-6-libavcodec-devel    
- ffmpeg-6-libavdevice-devel   
- ffmpeg-6-libavfilter-devel   
- ffmpeg-6-libavformat-devel   
- ffmpeg-6-libswscale-devel    

Additionally

- libopenssl-1_1-devel
- libpoppler-devel
- quazip-devel or quazip-qt6-devel



BuildRequires:  cmake(Qt5Concurrent)
BuildRequires:  cmake(Qt5Core)
BuildRequires:  cmake(Qt5DBus)
BuildRequires:  cmake(Qt5Multimedia)
BuildRequires:  cmake(Qt5MultimediaWidgets)
BuildRequires:  cmake(Qt5Network)
BuildRequires:  cmake(Qt5PrintSupport)
BuildRequires:  cmake(Qt5Svg)
BuildRequires:  cmake(Qt5UiTools)
BuildRequires:  cmake(Qt5WebEngineWidgets)
BuildRequires:  cmake(Qt5Xml)
BuildRequires:  pkgconfig(libavdevice)
BuildRequires:  pkgconfig(openssl)
BuildRequires:  pkgconfig(poppler)
BuildRequires:  pkgconfig(quazip1-qt5)


i+ | libpoppler-qt5-devel                     | Development files for the Poppler Qt5 wrapper library                        | Paket
i+ | libqt5-linguist-devel                    | Development files for the Qt 5 Linguist tools                                | Paket
i+ | libqt5-qtbase-common-devel               | Qt 5 Core Development Binärdateien                                           | Paket
i+ | libqt5-qtdeclarative-devel               | Qt Entwicklungspaket                                                         | Paket
i+ | libqt5-qtlocation-devel                  | Development files for the Qt5 Location Library                               | Paket
i+ | libqt5-qtmultimedia-devel                | Development files for the Qt5 Multimedia library                             | Paket
i+ | libqt5-qtsvg-devel                       | Development files for the Qt5 SVG library                                    | Paket
i+ | libqt5-qttools-devel                     | Development files for the Qt5 Tools library                                  | Paket
i+ | libqt5-qtwebchannel-devel                | Development files for the Qt5 WebChannel library                             | Paket
i+ | libqt5-qtwebengine-devel                 | Development files for the Qt5 WebEngine library                              | Paket
i+ | libqt5-qtwebsockets-devel                | Development files for the Qt5 WebSockets library                             | Paket
i+ | libqt5-qtx11extras-devel                 | Development files for the Qt5 X11 Extras library                             | Paket
i+ | libQt5Concurrent-devel                   | Development files for the Qt5 Concurrent library                             | Paket
i+ | libQt5Core-devel                         | Development files for the Qt5 core library                                   | Paket
i+ | libQt5DBus-devel                         | Development files for the Qt5 D-Bus library                                  | Paket
i+ | libQt5Gui-devel                          | Development files for the Qt5 GUI library                                    | Paket
i+ | libQt5Network-devel                      | Development files for the Qt5 network library                                | Paket
i+ | libQt5OpenGL-devel                       | Development files for the Qt5 OpenGL library                                 | Paket
i+ | libQt5PlatformHeaders-devel              | Qt 5 PlatformHeader                                                          | Paket
i+ | libQt5PrintSupport-devel                 | Development files for the Qt5 print support library                          | Paket
i+ | libQt5Sql-devel                          | Development files for the Qt5 SQL library                                    | Paket
i+ | libQt5Test-devel                         | Development files for the Qt5 testing library                                | Paket
i+ | libQt5Widgets-devel                      | Development files for the Qt5 widgets library                                | Paket
i+ | libQt5Xml-devel                          | Development files for the Qt5 XML library                                    | Paket


### Configure

In the configuration stage...

### Build

### (Optionally) Install

### Package
