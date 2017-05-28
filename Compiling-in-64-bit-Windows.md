This fork _should_ include updated csproj files that pick up the correct version of libcecsharp.dll for the architecture:
src\dotnet\src\CecSharpTester\CecSharpTester.csproj
src\dotnet\src\CecSharpTester\LibCecTray\LibCECTray.csproj

Download the SWIG zip file and unzip somewhere sensible (C:\Program Files (x86)).
Add the SWIG director to the Windows Path environment variable.
Start -> path -> Edit the Environment Variables -> Environment Variables -> Edit the path system variable

Install both the 32-bit and 64-bit versions of Python 3.6.x

Within libcec folder
    CD windows
    .\create-installer.cmd