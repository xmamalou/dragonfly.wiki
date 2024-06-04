# Window Class (`Dragonfly.UI.Window` section)
Windows are what Dragonfly renders to.

> [!NOTE]
> Unless otherwise specified, all identifiers mentioned here belong in the `Dfl::UI::Window` namespace

## Static members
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
static constexpr std::array<uint32_t, 2> DefaultResolution{ DefaultWidth, DefaultHeight };
```
Represents a common window resolution.

## Types
### Info
```cpp
struct Info {
   std::array<uint32_t, 2>         Resolution{ DefaultResolution };
   std::array<uint32_t, 2>         View{ DefaultResolution };
   bool                            DoFullscreen{ false };
   std::array<int, 2>              Position{ {0, 0} };
   std::basic_string_view<wchar_t> WindowTitle{ L"Dragonfly App" }; 
};
```
Contains information a window will use during creation.
- `Resolution`: The resolution of the window.
- `View`: Currently reserved and not used.
- `DoFullscreen`: Whether the window should enter fullscreen.
- `Position`: The position of the window in screen coordinates.
- `Window Title`: The title of the window. Supports UTF-8 characters.

### Handles
```cpp
struct Handles {
  const HWND hWin32Window{ nullptr };
};
```
A struct containing the handles used by the window class.
- `hWin32Window`: The Win32 API window handle.

> [!TIP]
> `Dfl::Session::Handles` is statically convertible to `HWND`. Conversion returns the value contained in `Dfl::Session::Handles::hWin32Window`.

### Rectangle
```cpp
enum class Rectangle {
  Resolution,
  Position
};
```
An enumeration representing possible interpretations of a "rectangle" associated with a window.
- `Resolution`: The resolution of the window.
- `Position`: The position of (the top corner of) the window.

## Functions
### *Constructor*
```cpp
Window(const Info& info);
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
~Window();
```
Destroys a window object and destroys the resources claimed by its handle(s).

### GetHandle
```cpp
const HWND GetHandle() const noexcept;
```
Get a window handle
| RETURNS |
| --- | 
| A HWND handle to the window created by the Win32 API. |

> [!CAUTION]
> Do NOT attempt to destroy a window using its handle and the relevant Win32 API function. The destructor takes care of that.

### GetCloseStatus
```cpp
const bool GetCloseStatus() const noexcept;
```
Query whether a window should close
| RETURNS |
| --- | 
| `true` if the window is to close. `false` otherwise. |

### GetRectangle
```cpp
template< Rectangle R >
const std::array< uint32_t, 2 > GetRectangle() const noexcept;
```
Query the position or size of a window.
| TEMPLATE PARAMETERS | |
| --- | --- |
| `R`| Which rectangle (position or size) to get. |

| RETURNS |
| --- | 
| The requested rectangle. |

### SetTitle
```cpp
const Window& SetTitle(const wchar_t* newTitle) const noexcept;
```
Set a new title for the window.
| PARAMETERS | |
| --- | --- |
| `newTitle`| the new title for the window. |

| RETURNS |
| --- | 
| An lvalue reference to `Window` of self. |

### SetRectangle
```cpp
template< Rectangle R >
const Window& SetRectangle(std::array<uint32_t, 2>&& newRect) const noexcept;
```
Set the position or size of a window.
| TEMPLATE PARAMETERS | |
| --- | --- |
| `R`| Which rectangle (position or size) to set. |

| PARAMETERS | |
| --- | --- |
| `newRect`| An rvalue reference to a 2D STL array representing the new rectangle. |

| RETURNS |
| --- | 
| An lvalue reference to `Window` of self. |