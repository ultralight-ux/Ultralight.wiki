# Ultralight

# Getting the Latest SDK

You can get the latest SDK for each platform via the following links:

 * [Windows       | x64](https://bit.ly/3CQMqqX)
 * [Linux         | x64](https://ultralight-sdk.sfo2.cdn.digitaloceanspaces.com/ultralight-sdk-latest-linux-x64.7z)
 * [macOS         | x64](https://ultralight-sdk.sfo2.cdn.digitaloceanspaces.com/ultralight-sdk-latest-mac-x64.7z)


This package contains everything you need to start building cross-platform HTML apps.

## Useful Links

| Link              | URL                                 |
| ----------------- | ----------------------------------- |
| __Slack Channel__ | <https://chat.ultralig.ht>          |
| __Support Forum__ | <https://discuss.ultralig.ht>       |
| __Twitter__       | <https://twitter.com/ultralight_ux> |


# Table of Contents

 - [Getting Started](getting-started)
 	- [Build Requirements](getting-started#build-requirements)
 		- [Windows Build Requirements](getting-started#windows-build-requirements)
 		- [macOS Build Requirements](getting-started#macos-build-requirements)
 		- [Linux Build Requirements](getting-started#linux-build-requirements)
 - [Building Sample Projects](#building-sample-projects)
 	- [Building Samples with CMake (All Platforms)](#building-samples-with-cmake-all-platforms)
 	- [Building Samples (Windows)](#building-samples-windows)
 	- [Building Samples (macOS)](#building-samples-macos)
 - Using the C++ API
 	- [Compiler / Linker Flags](compiler-&-linker-flags)
 		- [Disabling RTTI](compiler-&-linker-flags#disabling-rtti)
 		- [Setting Your Include Directories](compiler-&-linker-flags#setting-your-include-directories)
 		- [Linking to the Library (Windows / MSVC)](compiler-&-linker-flags#linking-to-the-library-windows--msvc)
 		- [Linking to the Library (Linux)](compiler-&-linker-flags#linking-to-the-library-linux)
 		- [Linking to the Library (macOS)](compiler-&-linker-flags#linking-to-the-library-macos)
 	- [API Headers](api-headers)
 	- [Platform Handlers](platform-handlers)
 		- [Config](platform-handlers#config)
 		- [GPUDriver](platform-handlers#gpudriver)
 		- [FontLoader](platform-handlers#fontloader)
 		- [FileSystem](platform-handlers#filesystem)
  	- [Rendering](platform-handlers#rendering)
 		- [Creating the Renderer](platform-handlers#creating-the-renderer)
 		- [Updating the Renderer](platform-handlers#updating-the-renderer)
 		- [Drawing View Overlays](platform-handlers#drawing-view-overlays)
 	- [Managing Views](managing-views)
 		- [Creating Views](managing-views#creating-views)
 		- [Loading Content](managing-views#loading-content)
 		- [Passing Mouse / Keyboard Input](managing-views#passing-mouse--keyboard-input)
 		- [Handling View Events](managing-views#handling-view-events)
 			- [ViewListener Interface](managing-views#viewlistener-interface)
 			- [LoadListener Interface](managing-views#loadlistener-interface)
 	- [JavaScript Integration](javascript-integration)
		- [JavaScriptCore API](javascript-integration#javascriptcore-api)
		- [Set the JSContext](javascript-integration#set-the-jscontext)
		- [DOMReady Event](javascript-integration#domready-event)
		- [Evaluating Scripts](javascript-integration#evaluating-scripts)
		- [Calling JS Functions from C++](javascript-integration#calling-js-functions-from-c)
		- [Calling C++ Functions from JS](javascript-integration#calling-c-functions-from-js)
 - [Using the Framework Code](using-the-framework-code)