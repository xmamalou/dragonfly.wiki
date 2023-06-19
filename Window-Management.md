Dragonfly has plenty of functions for Window initialization and management.

# Macros
### Window modes
```c
#define DFL_WINDOWED 0 // Flag for a windowed mode window
#define DFL_FULLSCREEN 1 // Flag for a fullscreen window
#define DFL_BORDERLESS 2 // Flag for a borderless window
```
### Rectangles
These macros refer to various interpretations for a 2D rectangle-like object, within the context of window management
```c
#define DFL_DIMENSIONS 0 // Interpret rectangle as window dimensions
#define DFL_VIEWPORT 1 // Interpret rectangle as swapchain extent [currently not implemented]
#define DFL_RESOLUTION 2 // Interpret rectangle as image resolution [currently not implemented]
```

### Win32 Attributes
These macros define some attributes for modifying windows on Windows 
```c
#define DFL_WINDOW_WIN32_FULL_WINDOW_AVAILABLE 0 // Extend client area to cover title bar [bool as value]
#define DFL_WINDOW_WIN32_DARK_MODE 1 // Enable dark mode title bar (Windows 11 only) [bool as value]
#define DFL_WINDOW_WIN32_BORDER_COLOUR 2 // Change the colour of the window's border [hex colour code as value]
#define DFL_WINDOW_WIN32_TITLE_BAR_COLOUR 3 // Change the colour of the title bar [hex colour code as value]
#define DFL_WINDOW_WIN32_TITLE_TEXT_COLOUR 4 // Change the colour of the title text [hex colour code as value]
#define DFL_WINDOW_WIN32_ROUND_CORNERS 5 // Modify rounded corners of window (Windows 11 only) [see below for values]
```
For the rounded window attribute, the values are the following:
```c
#define DFL_WINDOW_CORNER_NORMAL 0 // Normal behaviour of rounded corners in Windows 11
#define DFL_WINDOW_CORNER_SHARP 1 // More subtly rounded corners
#define DFL_WINDOW_CORNER_SMALL_ROUND 3 // Completely sharp corners 
```

# Types
### DflWindowInfo
```c
struct DflWindowInfo { 
  struct DflVec2D dim;
  struct DflVec2D view;
  struct DflVec2D res;

  char name[DFL_MAX_CHAR_COUNT];
  char icon[DFL_MAX_CHAR_COUNT];

  int mode;
  int rate;
  struct DflVec2D pos;
};
```
Window related information
* `dim`: window dimensions
* `view`: extent of the window to be used
* `res`: resolution of images presented to window
* `name`: name of the window 
* `icon`: **path** to the window icon
* `mode`: mode for the window (see section [Window Modes](#Window-Modes))
* `rate`: framerate
* `pos`: position of the window relative to the screen

### DflWindow
```c
DFL_MAKE_HANDLE(DflWindow)
```
An opaque handle for a window object. 

# Functions
## Initialize
### dflWindowInit
```c
DflWindow dflWindowInit(struct DflWindowInfo* pWindowInfo, DflSession* pSession);
```
Creates a window and binds it to a [session](https://github.com/xmamalou/dragonfly/wiki/Session-Management#dflsession). 
* **RETURNS** a `DflWindow` object marked with one of the following error codes:
  * `DFL_SUCCESS` on success.
  * `DFL_VULKAN_SURFACE_ERROR`, if Vulkan is unable to create the surface for the window
* **PARAMETERS**
  * `pWindowInfo`: pointer to information about the window. See [`DflWindowInfo`](#dflwindowinfo) for more information
  * `pSession`: pointer to the session the window will be bound to.

## Change

### dflWindowReshape
```c 
void dflWindowReshape(int type, struct DflVec2D rect, DflWindow* pWindow);
``` 
Reshape the dimensions of the window, its extent or its resolution
* **PARAMETERS**
  * `rect`: size of new rectangle
  * `type`: how to interpret the rectangle (see [Rectangles](#Rectangles))
  * `pWindow`: pointer to the window to reshape.

### dflWindowReposition
```c
void dflWindowReposition(struct DflVec2D pos, DflWindow* pWindow);
```
Reposition the window
* **PARAMETERS**
  * `pos`: The size of the new window
  * `pWindow`: pointer to the window to reposition. 
* **NOTES**
  * According to the GLFW documentation, repositioning a visible window with no good reason is bad UX. Thus, avoid using it with no good reason.

### dflWindowChangeMode
```c
void dflWindowChangeMode(int mode, DflWindow* pWindow);
``` 
Change the mode of a window
  * **PARAMETERS**
    * `mode`: a flag for the mode of the window (see [Window Modes](#Window-Modes))
    * `pWindow`: pointer to the window to change the mode of.

### dflWindowRename
```c
void dflWindowRename(const char* name, DflWindow* pWindow);
``` 
Change the title of a window
* **PARAMETERS**
  * `name`: the new title of the window.
  * `pWindow`: pointer to the window to rename.

### dflWindowChangeIcon
```c
void dflWindowChangeIcon(const char* icon, DflWindow* pWindow);
```
Change the icon of a window
* **PARAMETERS**
  * `icon`: the path to the new icon.
  * `pWindow`: pointer to the window to change the icon of.
* **NOTES**
  * if `icon` is an invalid path or `NULL`, then old icon is kept.

## Get
### dflWindowRectGet
```c
struct DflVec2D dflWindowRectGet(int type, DflWindow window)
```
**Get** the specified rectangle of a window.
* **RETURNS**: a `struct DflVec2D` object.
* **PARAMETERS**
  * `type`: what rectangle to get the dimensions of.
  * `window`: the window to get the rectangle of.

### dflWindowPosGet
```c
struct DflVec2D dflWindowPosGet(DflWindow window);
```
**Get** the position of a window.
* **RETURNS**: a `struct DflVec2D` object.
* **PARAMETERS**
  * `window`: the window to get the position of.

### dflMonitorNumGet (Not implemented yet - may be moved out of this section)
```c
int dflMonitorNumGet();
```
**Get** the number of monitors a machine is connected to.
* **RETURNS**: an `int` that specifies the amount of monitors connected to a computer.

### dflPrimaryMonitorPosGet (may be moved out of this section)
```c
struct DflVec2D dflPrimaryMonitorPosGet();
```
**Get** the position of the primary monitor in terms of the virtual screen space.
* **RETURNS**: a `struct DflVec2D` object that contains the coordinates of the primary monitor.

### dflWindowShouldCloseGet
```c
bool dflWindowShouldCloseGet(DflWindow window);
```
**Get** whether the user has set off an event to close the window
* **RETURNS**: a `bool` that is `true` if the window is set to close. `false` otherwise.
* **PARAMETERS**
  * `window`: the window to query.

### dflWindowErrorGet
```c
int dflWindowErrorGet(DflWindow window);
```
Get the status of a window object.
* **RETURNS** an error code. To see what error code may be returned, check any Dragonfly function that returns a `DflWindow` object or otherwise modifies the status of such an object.
* **PARAMETERS**:
  * `window`: the window to check the status of. 

## Set 
### dflWindowWin32AttributeSet
```c
void dflWindowWin32AttributeSet(int attrib, int value, DflWindow* pWindow);
```
Set an attribute of a Win32 window.
* Doesn't return anything, even on failure. However, it does store the `HRESULT` error code that `DwmSetWindowAttribute` or `DwmExtendFrameIntoClientArea` may report in the window's error status field.
* **PARAMETERS**:
  * `attrib`: the attribute to set (see [Win32 Attributes](#Win32-Attributes))
  * `value`: value for the attribute.
  * `pWindow`: pointer to the window to modify the attribute of.
* **NOTES**: If you want to create your own titlebar, but keep the window decorations of DWM, use this function, instead of setting the [`DFL_BORDERLESS`](#Window-modes) property when using [`dflWindowInit`](#dflWindowInit) or [`dflWindowChangeMode`](#dflWindowChangeMode).

## Destroy
### dflWindowTerminate
```c
void dflWindowTerminate(DflWindow* pWindow, DflSession* pSession);
```
Destroy a window, unbound it from a [session](https://github.com/xmamalou/dragonfly/wiki/Session-Management#dflsession) and free its resources.
* **PARAMETERS**:
  * `pWindow`: pointer of window to destroy.
  * `pSession`: pointer of session the window is bound to.

# Callbacks
Dragonfly supports the usage of callbacks to get notified or extend the functionality of some functions. There are two constructs associated with those:
```c
typedef void (*DflNameOfFunctionCLBK)(/* arguments */);
void dflNameOfFunctionCLBKSet(DflNameOfFunctionCLBK clbk, /* associated handle */);
```
The former defines the callback, the latter the function to assign the callback to the appropriate handle. Callbacks are named after the function they are supposed to execute in, and are guaranteed to take all their arguments plus, *maybe*, an `int` value referring to an error code, if such an argument makes sense.

The following [window management](#Functions) functions support callbacks associated with the [`DflWindow`](#DflWindow) handle:
- [`dflWindowReshape`](#dflWindowReshape)
- [`dflWindowReposition`](#dflWindowReposition)
- [`dflWindowChangeMode`](#dflWindowChangeMode)
- [`dflWindowRename`](#dflWindowRename)
- [`dflWindowChangeIcon`](#dflWindowChangeIcon)
- [`dflWindowTerminate`](#dflWindowTerminate)