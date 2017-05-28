This fork _should_ include updated csproj files that pick up the correct version of libcecsharp.dll for the architecture:
src\dotnet\src\CecSharpTester\CecSharpTester.csproj
src\dotnet\src\CecSharpTester\LibCecTray\LibCECTray.csproj

create-installer.cmd fails because it can't find "compiled" version of the EventGhost plugin. Seems that SWIG is required, though don't know which part of the compile scripts are supposed to run SWIG.