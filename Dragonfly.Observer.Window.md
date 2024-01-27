# Windows (`Dragonfly.Observer.Window` module)
Windows are what Dragonfly renders to.

> [!NOTE]
> Unless otherwise specified, all identifiers mentioned here belong in the `Dfl::Observer` namespace

## Constant Expressions
### DefaultWidth
```cpp
constexpr uint32_t DefaultWidth{ 1920 };
```
Represents a common window width.

### DefaultWidth
```cpp
constexpr uint32_t DefaultHeight{ 1080 };
```
Represents a common window height.

### DefaultResolution
```cpp
constexpr std::array<uint32_t, 2> DefaultHeight{ DefaultWidth, DefaultHeight };
```
Represents a common window resolution.

## Enumerations
### WindowError
```cpp
enum class WindowError { 
    Success             = 0,
    GlfwAPIInitError    = -0x3101,
    GlfwWindowInitError = -0x3201
};
```
Represents possible errors a window might receive
- `Success`: The window has not encountered any issues.
- `GlfwAPIInitError`: The GLFW API could not be initialized. See [the GLFW documentation](https://www.glfw.org/docs/latest/intro_guide.html#intro_init_init) for possible hints on why this may have happened.
- `GlfwWindowInitError`: The window could not be created. See [the GLFW documentation](https://www.glfw.org/docs/latest/window_guide.html#window_creation) for possible hints on why this may have happened.

## Structures
### WindowInfo
```cpp
struct WindowInfo {
   std::array<uint32_t, 2>         Resolution{ DefaultResolution };
   std::array<uint32_t, 2>         View{ DefaultResolution };
   bool                            DoFullscreen{ false };
   bool                            DoVsync{ true };
   uint32_t                        Rate{ 60 };
   std::array<int, 2>              Position{ {0, 0} };
   std::basic_string_view<char8_t> WindowTitle{ u8"Dragonfly App" }; 
};
```
Contains information which a window will use when being created
- `Resolution`: The resolution of the window.
- `View`: Currently reserved and not used.
- `DoFullscreen`: Whether the window should enter fullscreen.
- `DoVsync`: Currently used only by renderer objects. Decides whether the renderer uses Vsync (specifically Mailbox mode).
- `Rate`: Framerate for the renderer. Ignored if `DoVsync == true` unless the device the renderer uses doesn't support Mailbox mode.
- `Position`: The position of the window in screen coordinates.
- `Window Title`: The title of the window. Supports UTF-8 characters.

## Class
### Window
```cpp
class Window;
```

#### Constructor
```cpp
Window::Window(const WindowInfo& info);
```
Constructs a window object with the properties specified in [`info`](#WindowInfo). Initializes GLFW if not already initialized. 

> [!NOTE]
> Dragonfly windows are not resizable. There's currently no way to resize a window.

> [!WARNING]
> A Window object **SHALL NOT** be accessed concurrently by multiple threads. Undefined behaviour **WILL** occur.

#### Destructor
```cpp
Window::~Window();
```
Destroys a window object and terminates GLFW *if and only if* every window created by Dragonfly has gone out of scope.

> [!WARNING]
> If you use GLFW alongside Dragonfly **DO NOT** attempt to terminate GLFW on your own. It is best to allow it to terminate by letting all Dragonfly window objects go out of scope.

#### GetErrorCode
```cpp
const WindowError Window::GetErrorCode() const noexcept;
```
Returns the error code of a window. Use it right after the construction of a window.

#### GetHandle
```cpp
const HWND Window::GetHandle() const noexcept;
```
Returns the Win32 API HWND for the current window.

> [!WARNING]
> **DO NOT** attempt to modify the window, unless you **CAN** guarantee that the renderer, which's associated with it, won't have its swapchain or surface invalidated.

#### GetCloseStatus
```cpp
const bool Window::GetCloseStatus() const noexcept;
```
Returns whether the window should close.