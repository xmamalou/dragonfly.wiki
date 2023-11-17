Window related components are defined in the `Dragonfly.Observer-Window.ixx` module.

>[!IMPORTANT]
> Root namespace is `Dfl::Observer`. Henceforth, it is implied that any name is preceded by `Dfl::Observer::`, if it's not already explicitly written out. For example, for a name `Foo` of a component in this document, it is implied that the actual name is `Dfl::Observer::Foo`.

# Constants

## `Dfl::Observer::DefaultWidth`

*Width of a common resolution*

```c++
constexpr uint32_t DefaultWidth{ 1920 };
```

## `Dfl::Observer::DefaultHeight`

*Height of a common resolution*

```c++
constexpr uint32_t DefaultHeight{ 1080 };
```

## `Dfl::Observer::DefaultResolution`

*A common resolution*

```c++
constexpr uint32_t DefaultResolution{ std::make_tuple<uint32_t, uint32_t>(DefaultWidth, DefaultHeight) };
```

# Enum Classes

## `Dfl::Observer::WindowError`

*An enum class containing error codes returned by Window related functions*
```c++
enum class WindowError 
{
  Success = 0,
  // errors
  APIInitError = -0x3101,
  WindowInitError = -0x3201,
  // warnings
  ThreadNotReadyWarning = 0x1001
};
```
Definitions:
- `Success`: Operation was successful.
- `APIInitError`: The API couldn't be initialized
- `WindowInitError`: The Window couldn't be launched.
- `ThreadNotReadyWarning`: The thread owning the Window isn't done yet.

> [!NOTE]
> `ThreadNotReadyWarning` isn't a warning you should normally receive and is purely used for synchronization purposes.

> [!WARNING]
> `WindowError` is marked as `[[nodiscard]]`. This means that the compiler should issue a warning if any function returning a value of `WindowError` has not had its value handled. 
>
> Always check the error returned by any such function. Not doing so can and *will* lead to undefined behaviour.

# Structs

> [!NOTE]
> Dragonfly uses structs as classes with only fields and no functions defined. They are used for passing information around.

> [!IMPORTANT]
> Dragonfly always gives struct fields default values. For clarity's sake, these are not written out on the struct declarations here, but rather mentioned in the struct explanations.

## `Dfl::Observer::WindowInfo`

*A struct used for creating a window*
```c++
struct WindowInfo
{
   std::tuple<uint32_t, uint32_t> Resolution;
   std::tuple<uint32_t, uint32_t> View;
   bool                           DoFullscreen;

   bool     DoVsync;
   uint32_t Rate; // Refresh rate, in Hz

   std::tuple<int, int> Position;
   std::string_view     WindowTitle;

   std::vector<WindowProcess*> pProcesses;

   HWND hWindow;
};
```
Fields:
- `Resolution`: The size of the window. Also equivalent to its resolution in fullscreen mode (default: `std::make_tuple(1920, 1080)`)
- `View`: Currently identical to `Resolution` (default: `std::make_tuple(1920, 1080)`)
- `DoFullscreen`: Whether the window should be fullscreen (default: `false`)
- `DoVsync`: Whether the window should have the framerate of the monitor it is displayed on (default: `true`)
- `Rate`: The framerate of the window. Ignored if `DoVsync == true` (default: `60`)
- `Position`: The position of the window relative to the screenspace (default: `std::make_tuple(0, 0)`)
- `WindowTitle`: The title of the window (default: `"Dragonfly App"`)
- `pProcesses`: The processes to be run by a thread window, every `1/Rate` seconds (default: none). Pointers of members of abstract class [`Dfl::Observer::WindowProcess](#dflobserverwindowprocess)
- `hWindow`: If `nullptr` Dragonfly creates a window. Otherwise, Dragonfly uses the window pointed to as a rendering surface (default: `nullptr`)

## `Dfl::Observer::WindowProcessArgs`

*A struct containing information that is submitted to running processes in a window.*
```c++
struct WindowProcessArgs
{
};
```
> [!NOTE]
> Currently, nothing is defined. Will be enriched later.

# Classes

> [!NOTE]
> Reference will only mention the public fields of a class, excluding the constructor and destructor.

## `Dfl::Observer::Window`

*Windows are the surfaces upon which Dragonfly renders. May be either onscreen or offscreen (rendering surfaces)*
>[!IMPORTANT]
> Windows are non-copyable structures, as they contain mutexes for thread synchronization. That means you cannot do stuff like declaring `std::vector<Dfl::Observer::Window>` or similar structures that require copying a `Dfl::Observer::Window`. You can reference a window, though, using pointers

```c++
class Window
{  
  WindowError OpenWindow();

  HWND WindowHandle() const;
  bool IsOnscreen() const;
  bool CloseStatus() const;
};

Window window(const WindowInfo& createInfo);
```

### `Dfl::Observer::Window::Window`

*Creates an object of type `Dfl::Observer::Window`*

**PARAMETERS**
- `createInfo`: a struct of type `WindowInfo`, containing information for the creation of a window.

### `Dfl::Observer::Window::OpenWindow`

*Launches a thread which spawns the window (should `createInfo.hWindow == nullptr`) and handles rendering operations to the window.*

**RETURNS**
- `WindowError::Success` on success.
- `WindowError::APIInitError` should GLFW fail to initialize. Not applicable if `createInfo.hWindow != nullptr`.
- `WindowError::WindowInitError` should the window fail to open. Not applicable if `createInfo.hWindow != nullptr`.

### `Dfl::Observer::Window::WindowHandle`

**RETURNS**
the HWND of the window referenced by the `Dfl::Observer::Window` object

> [!WARNING]
> The returned handle should **not** be used lightly. Trying to change the attributes of a window without using Dragonfly can lead to unintended side effects and unintended behaviour. Use it only in a way that does *not* modify the graphical properties of the window pointed to by the handle.

### `Dfl::Observer::Window::IsOnscreen`

***True**, if the window is visible on screen. **False**, if the window is not visible, either because it was hidden or because it refers to an offscreen rendering surface.*

**RETURNS**
a bool value.

### `Dfl::Observer::Window::ShouldClose`

***True**, if the Window has been ordered to close by the window manager. **False**, if not, or if the window object refers to a HWND not handled by dragonfly, or if the window object refers to an offscreen window*

**RETURNS** 
a bool value.

## `Dfl::Observer::WindowProcess`

*`WindowProcess` is a pure abstract class representing functions (or, to be precise, functors) meant to be run by a window thread. They are executed every `1/Rate` seconds, where `Rate` refers to the framerate specified by `createInfo.DoVsync` and `createInfo.Rate` in [`Dfl::Observer::Window::Window`](#dflobserverwindowwindow)*

> [!IMPORTANT]
> Don't forget that `WindowProcess` cannot be used by itself. It is meant to be derived from by user-defined classes.

```c++
class WindowProcess
{
  virtual void operator () (WindowProcessArgs& args) = 0;
  virtual void Destroy() = 0;
};
```

### `Dfl::Observer::WindowProcess::operator()`

*Overloaded (). Is run every frame the window is set to run on. That is, the monitor's refresh rate, should `DoVsync == true` or `1/Rate` seconds, where Rate is the field defined in [`Dfl::Observer::WindowInfo`](#dflobserverwindowinfo)*

**PARAMETERS**
- `args`: a [`Dfl::Observer::WindowProcessArgs`](#dflobserverwindowprocessargs) object containing information about a window.

### `Dfl::Observer::WindowProcess::Destroy`

*Is run once the window is closed.*

# Functions

## `Dfl::Observer::PushProcess`

*Push a [`Dfl::Observer::WindowProcess`](#dflobserverwindowprocess) process to an initiated window's process stack.*

```c++
void PushProcess(WindowProcess& process, Window& window);
```

**PARAMETERS**
- `process`: the process to push.
- `window`: the window whose stack to push the process to.

> [!NOTE]
> Processes are executed based on the order they are placed on the stack. They are executed as soon as they are placed.
>
> The calling thread is blocked until it can place processes on the stack. This means that the more processes (or the slower the processes are) the window has to execute, the longer time the calling thread needs to wait. Do not use `PushProcess` unless necessary. Do not offload logic unrelated to the window itself in a substantial way to its process stack.

> [!WARNING]
> Processes are referenced using their pointer. This means that they should not go out of scope before a window object is destroyed. Else, undefined behaviour will occur