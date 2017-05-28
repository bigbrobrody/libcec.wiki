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