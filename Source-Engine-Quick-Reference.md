Source is a difficult engine to use especially for people who don't know how to use C++ (like us developers). This page is designed to be a catalogue of helpful links for developers.

# Compiling the Code
There are numerous errors that appear when compiling, many of which originate from the `QC_Eyes` project. This section is dedicated to trying to help resolve such issues. These instructions are specifically targeted towards compiling with Visual Studio 2013, but may be applied to other versions of VS.

## Error C2220
The solution that our team compiler used was the following:
1. Right-click the project that is causing the error and select `Properties`
2. Navigate to `Configuration Properties` -> `C/C++` -> `General`
3. Set `Treat Warnings as Errors` to `No (/WX-)`

Obviously, ignoring errors like this is not a preferred solution. However, nothing seems to be broken at the moment. A better solution could be needed in later stages of development. 

## Error C1189
a.k.a. `Please use the /MD switch for _AFXDLL builds`

1. Right-click the project that is causing the error and select `Properties`
2. Navigate to `Configuration Properties` -> `C/C++` -> `Code Generation`
3. Set `Runtime Library` to `Multi-Threaded DLL (/MD)`

## Multibyte MFC Library
Multibyte MFC Library for VS 2013 (available [here](https://www.microsoft.com/en-us/download/details.aspx?id=40770)) has to be installed.



# Mapping
## Tools
* [BSPSource](https://developer.valvesoftware.com/wiki/BSPSource) - Used to decompile `.BSP` files into `.VMF` files (the latter of which can be read by Hammer Editor)
  * Requires JRE to run
* oaoeuaeu
