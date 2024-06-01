# Window Class (`Dragonfly.UI.Window` section)
Windows are what Dragonfly renders to.

> [!NOTE]
> Unless otherwise specified, all identifiers mentioned here belong in the `Dfl::UI` namespace

## Static members
### DefaultWidth
```cpp
static constexpr uint32_t Window::DefaultWidth{ 1920 };
```
Represents a common window width.

### DefaultWidth
```cpp
static constexpr uint32_t Window::DefaultHeight{ 1080 };
```
Represents a common window height.

### DefaultResolution
```cpp
static constexpr std::array<uint32_t, 2> Window::DefaultResolution{ DefaultWidth, DefaultHeight };
```
Represents a common window resolution.

### DefaultRate
```cpp
static constexpr uint32_t Window::DefaultRate{ 60 };
```
Represents a common framerate.

## Types
### Info
```cpp
struct Window::Info {
   std::array<uint32_t, 2>         Resolution{ DefaultResolution };
   std::array<uint32_t, 2>         View{ DefaultResolution };
   bool                            DoFullscreen{ false };
   bool                            DoVsync{ true };
   uint32_t                        Rate{ 60 };
   std::array<int, 2>              Position{ {0, 0} };
   std::basic_string_view<wchar_t> WindowTitle{ L"Dragonfly App" }; 
};
```
Contains information a window will use during creation.
- `Resolution`: The resolution of the window.
- `View`: Currently reserved and not used.
- `DoFullscreen`: Whether the window should enter fullscreen.
- `DoVsync`: Currently used only by renderer objects. Decides whether the renderer uses Vsync (specifically Mailbox mode).
- `Rate`: Framerate for the renderer. Ignored if `DoVsync == true` unless the device the renderer uses doesn't support Mailbox mode.
- `Position`: The position of the window in screen coordinates.
- `Window Title`: The title of the window. Supports UTF-8 characters.

### Handles
```cpp
struct Window::Handles {
  const HWND hWin32Window{ nullptr };
};
```
A struct containing the handles used by the window class.
- `hWin32Window`: The Win32 API window handle.

> [!TIP]
> `Dfl::Session::Handles` is statically convertible to `HWND`. Conversion returns the value contained in `Dfl::Session::Handles::hWin32Window`.

## Functions
### *Constructor*
```cpp
Window::Window(const Info& info);
```
Constructs a window object with the properties specified in [`Info`](#Info). 

> [!NOTE]
> Dragonfly windows are not resizable. There's currently no way to resize a window.

> [!CAUTION]
> A Window object **SHALL NOT** be accessed concurrently by multiple threads. Undefined behaviour **WILL** occur.

> [!WARNING]
> Upon failure, the constructor throws an error that inherits from the `Dfl::Error::Generic` class.

### *Destructor*
```cpp
Window::~Window();
```
Destroys a window object and destroys the resources claimed by its handle(s).

### GetHandle
```cpp
const HWND Window::GetHandle() const noexcept;
```
Get a window handle
#### Returns 
A HWND handle to the window created by the Win32 API.

> [!CAUTION]
> Do NOT attempt to destroy a window using its handle and the relevant Win32 API function. The destructor takes care of that.

### GetCloseStatus
```cpp
const bool Window::GetCloseStatus() const noexcept;
```
Query whether a window should close
#### Returns 
`true` if the window is to close. `false` otherwise.


### SetTitle
```cpp
const Window& Window::SetTitle(const wchar_t* newTitle) const noexcept;
```
Sets a new title for the window.
#### Parameters
- `newTitle`: the new title for the window.
#### Returns 
A left reference to self.