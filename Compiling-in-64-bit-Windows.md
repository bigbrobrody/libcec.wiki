This fork _should_ include updated csproj files that pick up the correct version of libcecsharp.dll for the architecture:
src\dotnet\src\CecSharpTester\CecSharpTester.csproj
src\dotnet\src\CecSharpTester\LibCecTray\LibCECTray.csproj

Download the SWIG zip file and unzip somewhere sensible (C:\Program Files (x86)).
Add the SWIG directory to the Windows Path environment variable.
Start -> path -> Edit the Environment Variables -> Environment Variables -> Edit the path system variable

Install both the 32-bit and 64-bit versions of Python 3.6.x

Within libcec folder 
`CD windows`
`.\create-installer.cmd`

Managed to manually set the path to 32-bit Python install (src\libcec\cmake\CheckPlatformSupport.cmake).

Stuck with c:\users\ben\source\repos\libcec\build\amd64\include\p8-platform\threads\../util/timeutils.h(72): error C2059: syntax error: '('

Changing src\platform\src\util\timeutils.h from `tz->tz_minuteswest = current.timezone` to `tz->tz_minuteswest = 0` allows the project to compile. I have no idea why current.timezone is throwing a syntax error. Could potentially be down to whatever version of the compiler is being used to build src/libcec/CMakeFiles/_cec.dir/libcecPYTHON_wrap.cxx.obj

The following log entries (with the failed item) probably provides a clue:

Visual Studio version = 14
--------------------------------------
Generating for win64 using Visual Studio 14 2015
Generating project files for "NMake Makefiles" from C:\Users\ben\Source\Repos\libcec\windows\..\ in C:\Users\ben\Source\Repos\libcec\windows\..\build\cmake\amd64, installing to C:\Users\ben\Source\Repos\libcec\windows\..\build\amd64
-- The C compiler identification is MSVC 19.0.24215.1
-- The CXX compiler identification is MSVC 19.0.24215.1
-- Check for working C compiler: C:/Program Files (x86)/Microsoft Visual Studio 14.0/VC/bin/amd64/cl.exe
-- Check for working C compiler: C:/Program Files (x86)/Microsoft Visual Studio 14.0/VC/bin/amd64/cl.exe -- works
-- Detecting C compiler ABI info
-- Detecting C compiler ABI info - done
-- Check for working CXX compiler: C:/Program Files (x86)/Microsoft Visual Studio 14.0/VC/bin/amd64/cl.exe
-- Check for working CXX compiler: C:/Program Files (x86)/Microsoft Visual Studio 14.0/VC/bin/amd64/cl.exe -- works
-- Detecting CXX compiler ABI info
-- Detecting CXX compiler ABI info - done
-- Detecting CXX compile features
-- Detecting CXX compile features - done
-- Performing Test SUPPORTS_CXX11
-- Performing Test SUPPORTS_CXX11 - Failed
-- Looking for pthread.h
-- Looking for pthread.h - not found
-- Found Threads: TRUE
-- Looking for initscr in curses
-- Looking for initscr in curses - not found
-- Found PythonLibs: C:/Users/ben/AppData/Local/Programs/Python/Python36/libs/python36.lib (found version "3.6.1")
-- Could NOT find PkgConfig (missing:  PKG_CONFIG_EXECUTABLE)
-- Looking for clock_gettime in rt
-- Looking for clock_gettime in rt - not found
-- Looking for dlopen in dl
-- Looking for dlopen in dl - not found
-- Found SWIG: C:/Program Files (x86)/swigwin-3.0.12/swig.exe (found version "3.0.12")
CMake Deprecation Warning at C:/Program Files/CMake/share/cmake-3.8/Modules/UseSWIG.cmake:226 (message):
  SWIG_ADD_MODULE is deprecated.  Use SWIG_ADD_LIBRARY instead.
Call Stack (most recent call first):
  src/libcec/cmake/CheckPlatformSupport.cmake:197 (swig_add_module)
  src/libcec/CMakeLists.txt:133 (include)
