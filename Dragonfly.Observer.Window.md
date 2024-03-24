# Windows (`Dragonfly.Observer.Window` module)
Windows are what Dragonfly renders to.

> [!NOTE]
> Unless otherwise specified, all identifiers mentioned here belong in the `Dfl::Observer::Window` namespace, with **exception** to the `Window` class, which belongs in the `Dfl::Window` namespace

## Constant Expressions
### DefaultWidth
```cpp
static constexpr uint32_t DefaultWidth{ 1920 };
```
Represents a common window width.

### DefaultWidth
```cpp
static constexpr uint32_t DefaultHeight{ 1080 };
```
Represents a common window height.

### DefaultResolution
```cpp
static constexpr std::array<uint32_t, 2> DefaultHeight{ DefaultWidth, DefaultHeight };
```
Represents a common window resolution.

## Enumerations
### Error
```cpp
enum class Error { 
    Success              = 0,
    Win32WindowInitError = -0x2101
};
```
Represents possible errors a window might receive upon creation.
- `Success`: The window has not encountered any issues.
- `Win32WindowInitError`: The window could not be created. 

> [!TIP]
> Dragonfly marks error enumerations as `[[ nodiscard ]]`. It's good practice to always check the returning error code

## Structures
### Info
```cpp
struct Info {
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

## Class
### Window
```cpp
class Window;
```

#### Constructor
```cpp
Window::Window(const Info& info);
```
Constructs a window object with the properties specified in [`Info`](#Info). 

> [!NOTE]
> Dragonfly windows are not resizable. There's currently no way to resize a window.

> [!CAUTION]
> A Window object **SHALL NOT** be accessed concurrently by multiple threads. Undefined behaviour **WILL** occur.

#### Destructor
```cpp
Window::~Window();
```
Destroys a window object.

#### GetErrorCode
```cpp
const Error Window::GetErrorCode() const noexcept;
```
Returns an error code that the constructor may have thrown (see [`Error`](#Error)).

#### GetHandle
```cpp
const HWND Window::GetHandle() const noexcept;
```
Returns the Win32 API HWND for the current window.

> [!IMPORTANT]
> It is planned for Dragonfly to detect possible changes that could invalidate its current swapchain. Currently, however, this is not done. 

#### GetCloseStatus
```cpp
const bool Window::GetCloseStatus() const noexcept;
```
Returns whether the window should close.