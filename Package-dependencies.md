This wiki page collects OpenBoard package dependencies for various Linux distributions. Any additions, suggestions and corrections are welcome!

## openSUSE

For Qt5:

```sh
zypper install \
  libQt5Concurrent-devel \
  libQt5Core-devel \
  libQt5DBus-devel \
  libQt5Gui-devel \
  libQt5Network-devel \
  libQt5PrintSupport-devel \
  libQt5Widgets-devel \
  libQt5Xml-devel \
  libqt5-qtmultimedia-devel \
  libqt5-qtsvg-devel \
  libqt5-qtwebchannel-devel \
  libqt5-qtwebengine-devel
```

Alternatively for Qt6:

```sh
zypper install \
  qt6-concurrent-devel \
  qt6-core-devel \
  qt6-dbus-devel \
  qt6-gui-devel \
  qt6-multimedia-devel \
  qt6-multimediawidgets-devel \
  qt6-network-devel \
  qt6-printsupport-devel \
  qt6-qt5compat-devel \
  qt6-svg-devel \
  qt6-webchannel-devel \
  qt6-webenginecore-devel \
  qt6-webenginewidgets-devel \
  qt6-widgets-devel \
  qt6-xml-devel
```                           

Additionally

```sh
zypper install ffmpeg-4-libavdevice-devel # or ffmpeg-6-libavdevice-devel
zypper install libopenssl-1_1-devel # or libopenssl-3-devel
zypper install libpoppler-devel
zypper install quazip-devel # or quazip-qt6-devel (depending of Qt version)
```