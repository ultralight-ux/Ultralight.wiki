# Table of Contents

- [JavaScriptCore API](#javascriptcore-api)
- [Set the JSContext](#set-the-jscontext)
- [DOMReady Event](#domready-event)
- [Evaluating Scripts](#evaluating-scripts)
- [Calling JS Functions from C++](#calling-js-functions-from-c)
- [Calling C++ Functions from JS](#calling-c-functions-from-js)

## JavaScript Integration

### JavaScriptCore API

Ultralight exposes the entire __JavaScriptCore C API__ for maximum performance and flexibility. This allows you to make direct calls to and from the native JavaScriptCore VM.

To include this API in your code, simply include `<JavaScriptCore/JavaScript.h>`

```cpp
#include <JavaScriptCore/JavaScript.h>
```

To simplify things, a C++ wrapper for JavaScriptCore is provided in the Framework code __(we'll be using this in subsequent code examples)__. Simply include `<Framework/JSHelpers.h>` to use it:

```cpp
#include <Framework/JSHelpers.h>
```

### Set the JSContext

Before you can make any calls to JavaScript code (including creating any JSValues, JSObjects, etc.), you should __pass your View's JSContext to `SetJSContext()`__:

```cpp
#include <Framework/JSHelpers.h>
using namespace framework;

//...

// Get JSContext from a View
JSContextRef myContext = view->js_context();

// Set the JSContext for all subsequent JSHelper calls
SetJSContext(myContext);

// Now we can create JSValues/JSObjects and call JavaScript code
JSValue val = 42;

JSObject obj;
obj["myProperty"] = val;

JSValue result = JSEval("1 + 1");
```

> __Note: you can create JSStrings and JSFunctions without a context.__
> 
> ```cpp
> // Don't need a context to create JSStrings:
> JSString str = "Hello!";
> 
> // Don't need a context to default construct JSFunctions:
> JSFunction emptyFunc;
> emptyFunc.IsValid(); // Evaluates to FALSE
> ```

### DOMReady Event

You should perform all API calls that reference DOM elements or scripts on a page in the __DOMReady Event__. See the __[LoadListener Interface](#loadlistener-interface)__ above for details on how to register your own listener for this event.

```cpp
struct MyListener : public LoadListener
{
  virtual void OnDOMReady(View* caller) override
  {
    SetJSContext(caller->js_context());

    // Perform page-specific JavaScript here.
  }
};
```

### Evaluating Scripts

You can evaluate JavaScript in the current context by calling `JSEval()`.

```cpp
JSValue result = JSEval("1 + 1");

result.IsNumber(); // TRUE

result.ToInteger(); // 2
```

### Calling JS Functions from C++

Let's say you had the following JavaScript function defined on your page:

```js
function addNumbers(a, b) { return a + b; }
```

To get the function in C++, you would simply call:

```cpp
// Get the global object
JSObject global = JSGlobalObject();

// Get the "addNumbers" property as a JSFunction. (debug assert if invalid)
JSFunction addNumbers = global["addNumbers"];
```

Call the JSFunction object (takes an initializer list of zero or more JSValues):

```cpp
// Check if function is valid first.
if (addNumbers.IsValid())
{
  // Call the JSFunction
  JSValue result = addNumbers({ 1, 1 }); // will equal 2
  
  /**
   * NOTE: You can also pass a JSObject as the first parameter of a
   * JSFunction invocation to specify the 'this' object in JavaScript.
   *
   * If you don't specify one like above, the Global Object is used.
   */
   addNumbers(myObject, { 1, 1 });
}
```

### Calling C++ Functions from JS

First define your C++ callback function with the following signature:

```cpp
void MyClass::MyCallback(const JSObject& thisObject, const JSArgs& args)
{
  // Handle callback here.
}

/**
 * NOTE: You can also bind callbacks with return values: simply use JSValue
 * in your function's return value. The rest of the code remains the same.
 */
JSValue MyClass::MyCallback(const JSObject& thisObject, const JSArgs& args)
{
  // Handle callback here.
  
  return JSValue();
}
```

Then simply bind it to a named property using the `BindJSCallback` macro:

```cpp
// Get the global object
JSObject global = JSGlobalObject();

// Bind it to the "MyCallback" property, will be exposed to JS as a Function
global["MyCallback"] = BindJSCallback(&MyClass::MyCallback);
```

Now you can call it from JavaScript on the page:

```js
MyCallback(1, 2, 3, "hello");
```