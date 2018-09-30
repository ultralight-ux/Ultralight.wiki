# Table of Contents

- [Building Samples with CMake (All Platforms)](#building-samples-with-cmake-all-platforms)
- [Building Samples (Windows)](#building-samples-windows)
- [Building Samples (macOS)](#building-samples-macos)

# Building Sample Projects

## Building Samples with CMake (All Platforms)

To generate projects for your platform, run the following from this directory:

```
mkdir build
cd build
cmake ..
```

On __macOS__ and __Linux__ you can then simply build the generated Makefile:

```
make -j4
```

On __Windows__, a Visual Studio solution will be generated in the `build` directory which you can then open and build.

```
Ultralight.sln
```

### Running the Samples

On __macOS__ and __Linux__ the projects will be built to:

```
/build/samples/Browser/
```

On __Windows__ the projects will be built to:

```
/build/samples/Browser/$(Configuration)
```

## Building Samples (Windows Only)

A D3D11-based Browser sample is included on Windows, open the following solution in Visual Studio to build and run it:

```
/samples/Browser/projects/win/Browser.sln
```

## Building Samples (macOS Only)

A Metal-based Browser sample is included on macOS, open the following project in XCode to build and run it:

```
/samples/Browser/projects/mac/Browser.xcodeproj
```

# Using the C++ API

