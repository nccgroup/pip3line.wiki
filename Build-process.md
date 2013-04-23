# Build process

## Requirements

 * A working Qt4 >= 4.8  or QT5 dev environment (need to specify WITH_QT5=ON in cmake arguments for this last one)
 * A working cmake environment
 * OpenSSL development libraries and headers (optional)
 * Python 2.7 or 3 (or both) dev environment (optional) 


This project is based on the Qt library which is multi-platform, so the building process should roughly be the same once you have a working dev environment.

You also need cmake for an easier build.
See http://www.cmake.org/


## Optional plugins OpenSSL, Python27 Python3 and QT5
The plugins OpenSSL, python27 and python3 needs to be explicitly declared in _cmake_ arguments.

> shell$ cmake ../ -DWITH_OPENSSL=ON -DWITH_PYTHON27=ON -DWITH_PYTHON3=ON

The same applies for if you are using QT5

> shell$ cmake ../ -DWITH_OPENSSL=ON -DWITH_PYTHON27=ON -DWITH_PYTHON3=ON -DWITH_QT5=ON

**Warning**
On Windows platform the pythons plugins cannot be compiled at the same time due to a bug in cmake (the same seems to applied to Linux as well, but the compilation process somehow works fine on this platform)

And if you want to compile the python 3 plugin on a windows platform, there currently *must* be only a python 3.x x86 installation present (and no python 2.7.x x86)

## Linux build & Install

The Linux build and installation process is pretty much painless

> shell$ mkdir build

> shell$ cd build

> shell$ cmake ../ (Or whatever is the path for the sources)

> shell$ make

If you want to speed up the compilation process on an eight cores machine you can replace the last step with:

> shell$ make -j8

Then installation as follow:

> shell$ sudo make install

Be careful that the the base install path is "/usr/local" by default.
If your library path is not configured to check /usr/local/lib this may cause the issue:
```
pip3line: error while loading shared libraries: libtransform.so: cannot open shared object file: No such file or directory
```

If you want/need a different path, for example "/usr" you may run cmake with the following option

> shell$ cmake -DCMAKE_INSTALL_PREFIX:PATH=/usr ../ 

There is also an uninstall _make_ command available

> shell$ sudo make uninstall

## Windows specific
First brace yourself, as the build process on a Windows platform can be quite tricky, as the libraries compilation obey very specific rules.

First On windows you need to precise a generator for CMake.

If you are using the MinGW version of the QT5 binaries

> shell$ cmake -G  "MinGW Makefiles" [path_to_sources_root + options]

> shell$ mingw32-make -j8

If you are using the Visual Studio 10 version, you need use nmake instead, and you have to run the script vsvars.bat located in the Visual Studio directory first.

> C:\path> "c:\Program Files\Microsoft Visual Studio 10.0\VC\vcvarsall.bat" x86

> C:\path> cmake -G  "NMake Makefiles" ..\ [ + options]

for example:
> C:\path> cmake -G  "NMake Makefiles" ..\  -DWITH_OPENSSL=ON -DWITH_PYTHON3=ON -DWITH_QT5=ON

Then the compilation phase
> C:\path> nmake

A list of supported generators is given with:

> shell$ cmake -h

On windows you need to copy the relevant dll into the program/system folder, otherwise you end up with some missing libraries errors.

### External libraries (i.e. OpenSSL and Python 2.7 & 3.x)
CMake should be able to detect where are installed the OpenSSL and Python 2.7 & 3.x development files.
However it still seems to have some difficulty at linking time, so I had to hard-code the path for the Windows libraries in the OpenSSL and Python 2.7 & 3 plugins' CMakeLists.txt files.

You may want to change that if you are not using the default installation paths for these components.
