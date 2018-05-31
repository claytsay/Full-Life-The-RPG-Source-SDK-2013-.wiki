Source is a difficult engine to use especially for people who don't know how to use C++ (like us developers). This page is designed to be a catalogue of helpful links and for developers.

# Compiling the Code
There are numerous errors that appear when compiling, many of which originate from the `QC_Eyes` project. This section is dedicated to trying to help resolve such issues. These instructions are specifically targeted towards compiling with Visual Studio 2013, but may be applied to other versions of VS.

## General Guide
The process is quite weird and may not work, but so far this is what we've got:
1. Download the repository from GitHub
2. Execute `createallprojects.bat`
3. Execute `creategameprojects.bat`
4. Open `everything.sln` with Visual Studio
    * Confirm that newly-added files are included in the project (e.g. `weapon_pistol2.cpp`)
5. Rebuild the solution
6. Follow the [following section](https://github.com/claytsay/Full-Life-The-RPG-Source-SDK-2013-/wiki/Source-Engine-Reference#specific-errors) to resolve other issues

## Specific Errors
### Error C1189
a.k.a. `Please use the /MD switch for _AFXDLL builds`

1. Right-click the project that is causing the error and select `Properties`
2. Navigate to `Configuration Properties` -> `C/C++` -> `Code Generation`
3. Set `Runtime Library` to `Multi-Threaded DLL (/MD)`

### Error C2220
The solution that our team compiler used was the following:
1. Right-click the project that is causing the error and select `Properties`
2. Navigate to `Configuration Properties` -> `C/C++` -> `General`
3. Set `Treat Warnings as Errors` to `No (/WX-)`

Obviously, ignoring errors like this is not a preferred solution. However, nothing seems to be broken at the moment. A better solution could be needed in later stages of development. 

### Multibyte MFC Library
Multibyte MFC Library for VS 2013 (available [here](https://www.microsoft.com/en-us/download/details.aspx?id=40770)) has to be installed.


# Mapping
## Tools
* [BSPSource](https://developer.valvesoftware.com/wiki/BSPSource) - Used to decompile `.BSP` files into `.VMF` files (the latter of which can be read by Hammer Editor)
  * Requires JRE to run


