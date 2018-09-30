# Table of Contents

- [Disabling RTTI](#disabling-rtti)
- [Setting Your Include Directories](#setting-your-include-directories)
- [Linking to the Library (Windows / MSVC)](#linking-to-the-library-windows--msvc)
- [Linking to the Library (Linux)](#linking-to-the-library-linux)
- [Linking to the Library (macOS)](#linking-to-the-library-macos)

## Compiler / Linker Flags

### Disabling RTTI

Ultralight is built __without Run-Time Type Information (RTTI)__, you will need to disable RTTI in your C++ flags to link successfully to the library.

Check your compiler's documentation on how to disable RTTI, on __MSVC__ the command-line flag is `/GR-`, and on __GCC/Clang__ it is `-fno-rtti`. Here's a CMake script that sets these automatically per-platform:

```
if (MSVC)
    set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} /GR-")
elseif (UNIX)
    set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -fno-rtti")
endif()
```

### Setting your Include Directories

To use Ultralight in your C++ code, simply add the following directory to your project's include directories (replace `$(ULTRLIGHT_SDK_ROOT)` with the actual path you've placed the SDK):

```
$(ULTRALIGHT_SDK_ROOT)/include/
```

If you will be using any of the framework code (additional code that helps set up platform-specific windows, GPU contexts/drivers, file systems, JavaScript, etc.), you should also include the following: 

```
$(ULTRALIGHT_SDK_ROOT)/deps/
```

### Linking to the Library (Windows / MSVC)

In Visual Studio, go to __Linker &rarr; General &rarr; Additional Library Directories__ in your project's properties and set one of the following:

> For __Win32 / x86__ Platforms:
> 
> ```
> $(ULTRALIGHT_SDK_ROOT)/lib/win/x86/
> ```

__OR__

> For __x64__ Platforms:
>
> ```
> $(ULTRALIGHT_SDK_ROOT)/lib/win/x64/
> ```

Then, go to __Linker &rarr; Input &rarr; Additional Dependencies__ and add the following:

```
Ultralight.lib
UltralightCore.lib
WebCore.lib
```

### Linking to the Library (Linux)

First, copy the shared libraries in `$(ULTRALIGHT_SDK_ROOT)/bin/linux` to your OS's standard library directory.

Then, add the following to your Makefile's `LDFLAGS`:

```
-lUltralight -lUltralightCore -lWebCore
```

### Linking to the Library (macOS)

Within XCode, select your target and go to __General &rarr; Linked Frameworks and Libraries__ and add the following:

```
Ultralight.framework
WebCore.framework
UltralightCore.dylib
```