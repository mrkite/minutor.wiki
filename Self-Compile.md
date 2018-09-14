# COMPILING

All Platforms:
Use QtCreator (Qt5 version) and open minutor.pro


## Building on Windows

### optional OpenSSL support

For automatic definition file update from HTTPS URLs, it is necessary to download OpenSSL 1.0.* sources and build Qt with support for OpenSSL. A working Perl installation is necessary during configuration of OpenSSL.
```
cd C:\Qt
git clone -b OpenSSL_1_0_2-stable --single-branch https://github.com/openssl/openssl.git

# use a Visual Studio 64bit development console for these commands
cd C:\Qt\openssl
perl Configure VC-WIN64A
.\ms\do_win64a.bat
# build libraries
nmake -f .\ms\nt.mak
# build DLLs
nmake -f .\ms\ntdll.mak
```
This will create two .DLLs in folder out32dll: libeay32.dll and ssleay32.dll (32 even for 64bit libraries)
Copy these files into the same folder than Minutor.exe (e.g. the Debug or Release folder).


### static compile of Qt library

Download the Qt 5.x sourcecode.

Unzip it wherever you wish, it's a large file and contains a lot of nested subdirectories, so you'll probably want to put it in <samp>C:\Qt\src</samp> or something similar since you could end up running into Windows' path-length limitations otherwise. It can speed up recompiling if you keep the adapted <samp>src</samp> folder untouched but copy it to something like <samp>qt-5.6.2_msvc2017_x64_static</samp> and compile it there.

Now edit <samp>qtbase\mkspecs\common\msvc-desktop.conf</samp>

Find the CONFIG line and remove `embed_manifest_dll` and `embed_manifest_exe` from that line.

Next find `QMAKE_CFLAGS_*` and change `-MD` to `-MT` and `-MDd` to `-MTd`.

Open your developer command prompt (64-bit), cd into the qtbase folder and run:

```
configure -debug-and-release -static
    -opensource -confirm-license
    -platform win32-msvc2015
    -nomake tests -nomake examples -no-angle
    -opengl desktop
    -openssl -I C:\Qt\openssl\inc32

nmake
```

If nmake complains about python or perl, install ActivePerl and ActivePython and try again. This compile will take a long time.

This should make a static Qt5 with both debug and release libraries. Now in QtCreator, go to Tools ? Options... and select Qt Versions from Build & Run. Add a new Qt Version and locate the `qmake.exe` that is inside
<samp>qtbase\bin</samp> of the Qt5 you just compiled. There will be a warning flag because we didn't compile qmlscene or qmlviewer or any helpers.  You can ignore that warning.

Then switch over to Kits and make a new kit that uses the Qt version you just created.  Again, there will be a warning flag for the same reasons as before, ignore it.

### and finally compile Minutor

Now compile Minutor using the static Kit. You should end up with a statically linked minutor.exe which doesn't require any Qt DLLs to run. Place OpenSSL DLLs libeay32.dll and ssleay32.dll (yes 32, even for 64bit) in the same folder as minutor.exe.


## Building for Linux

Use qmake to generate a makefile then run make.  Or use QtCreator.

If you want to make a .deb package,

```console
$ debuild
```

To make a package for another distribution:

```console
$ pbuilder-dist vivid create   # called only once to generate environment
$ debuild -S -us -uc
$ cd ..
$ pbuilder-dist vivid build *.dsc
```


## Building on OSX

Make a static compile of Qt 5.5:


```console
$ git clone https://code.qt.io/qt/qt5.git
$ cd qt5
$ perl init-repository --module-subset=default,-qtwebkit,-qtwebkit-examples,-qtwebengine
(wait forever)
$ git checkout 5.5
$ ./configure -prefix $PWD -opensource -confirm-license -nomake tests -nomake
examples -release -static
$ make
(wait forever)
```

Then compile Minutor:

```console
$ cd minutor
$ ~/qt5/qtbase/bin/qmake
$ make
```

You'll end up with a minutor.app in the current directory.
