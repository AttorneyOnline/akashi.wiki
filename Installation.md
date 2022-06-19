There are two main ways to get Akashi running. Downloading the binaries, or building from source. For instructions on building from source, see the [readme](https://github.com/AttorneyOnline/akashi/blob/master/README.md).

### Windows instructions
Navigate to the [releases](https://github.com/AttorneyOnline/akashi/releases) page and download akashi-windows.zip. Extract this to the folder you want to run the server from, rename config_sample to config and run akashi.exe.

### Linux instructions
First, ensure you have both Qt5 and Qt5-websockets. You can do this from your distribution's package manager.
<br>For Ubuntu/Debian: `apt-get install qt5-default libqt5websockets5`

<br>Next, navigate to the [releases](https://github.com/AttorneyOnline/akashi/releases) page and download akashi-linux.zip. Extract this to the folder you want to run the server from, rename config_sample to config and run the akashi executable.


***

Note that due to Linux package differences you may need to build Akashi yourself on Distros using different Qt-Versions.
<br>Akashi requires Qt >= 5.10, and Qt websockets

**Ubuntu 20.04/22.04** - Ubuntu 18.04 or older are not supported.
```
   sudo apt install build-essential qt5-default libqt5websockets5-dev
   git clone https://github.com/AttorneyOnline/akashi
   cd akashi
   qmake && make
```