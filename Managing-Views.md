# Table of Contents

- [Creating Views](#creating-views)
- [Loading Content](#loading-content)
- [Passing Mouse / Keyboard Input](#passing-mouse--keyboard-input)
- [Handling View Events](#handling-view-events)
  - [ViewListener Interface](#viewlistener-interface)
  - [LoadListener Interface](#loadlistener-interface)

## Managing Views

__Views__ are used to display and interact with web content in Ultralight.

### Creating Views

To create a View, simply call `Renderer::CreateView()` with your desired width and height:

```
Ref<View> view = renderer_->CreateView(800, 600, false);
```

### Loading Content

You can load content into a View via either `View::LoadHTML()` or `View::LoadURL()`:

```cpp
view->LoadHTML("<h1>Hello World</h1>"); // HTML string

view->LoadURL("http://www.google.com"); // Remote URL

view->LoadURL("file:///asset.html");    // File URL
```
> *__Note__: To load local File URLs, make sure your FileSystem resolves file paths relative to your application's asset directory.*

### Passing Mouse / Keyboard Input

You can pass input events to a __View__ via the following methods:

```cpp
view->FireMouseEvent(mouse_event);

view->FireKeyEvent(key_event);

view->FireScrollEvent(scroll_event);
```

Look at `MouseEvent.h`, `KeyEvent.h`, and `ScrollEvent.h` for more information.

### Handling View Events

You can set callbacks for various __View__-related events by implementing the __ViewListener__ interface and/or the __LoadListener__ interface.

#### ViewListener Interface

To listen for View-specific events, you should inherit from the virtual __ViewListener__ interface and bind your instance to a __View__ via `View::set_view_listener()`.

```cpp
class MyViewListener : public ViewListener
{
public:
  MyViewListener() {}
  virtual ~MyViewListener() {}

  virtual void OnChangeTitle(View* caller,
                             const String& title) {}
  virtual void OnChangeURL(View* caller,
                           const String& url) {}
  virtual void OnChangeTooltip(View* caller,
                               const String& tooltip) {}
  virtual void OnChangeCursor(View* caller,
                              Cursor cursor) {}
  virtual void OnAddConsoleMessage(View* caller,
                                   MessageSource source,
                                   MessageLevel level,
                                   const String& message,
                                   uint32_t line_number,
                                   uint32_t column_number,
                                   const String& source_id) {}
};

// ... <snip>

// Later, bind an instance of MyViewListener to your View
view->set_view_listener(new MyViewListener());
```

#### LoadListener Interface

To listen for page load events, you should inherit from the virtual __LoadListener__ interface and bind your instance to a __View__ via `View::set_load_listener()`.

```cpp
class MyLoadListener : public LoadListener
{
public:
  MyLoadListener() {}
  virtual ~MyLoadListener() {}

  virtual void OnBeginLoading(View* caller) {}
  virtual void OnFinishLoading(View* caller) {}
  virtual void OnUpdateHistory(View* caller) {}
  virtual void OnDOMReady(View* caller) {}
};

// ... <snip>

// Later, bind an instance of MyLoadListener to your View
view->set_load_listener(new MyLoadListener());
```

