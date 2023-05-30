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

### dflWindowCreate
```c
DflWindow dflWindowCreate(struct DflWindowInfo* pInfo);
```
Create an uninitialized window according to some specified values. The window created by this function cannot be used yet to present stuff to. Use [`dflSessionBindWindow`](https://github.com/xmamalou/dragonfly/wiki/Session-Management#dflsessionbindwindow) to fully initialize it.
* **RETURNS**: a handle to a `DflWindow` object. Upon failure, it will return `NULL`. Possible reasons:
  * GLFW failed to initialize
  * GLFW failed to create a window
* **PARAMETERS**
  * `pInfo`: pointer to information about the window; set to `NULL` for default values; omit fields for default values for these specific fields.
* **NOTES**
  * Undefined behaviour if `pInfo` pointer points to invalid object or is invalid in general.

### dflWindowBindToSession
```c
int dflWindowBindToSession(DflWindow* pWindow, DflSession* pSession);
```
Binds an **existing** window to a surface. If the window is already bound, the function will do nothing and exit successfully
* **RETURNS** an error code:
  * `DFL_SUCCESS` on success.
  * `DFL_GENERIC_OOM_ERROR` on out-of-memory error.
  * `DFL_GENERIC_NULL_POINTER_ERROR` if passed arguments are `NULL`
  * `DFL_GENERIC_OVERFLOW_ERROR` if you attempt to create more surfaces than the maximum (Currently 64).
  * `DFL_VULKAN_SURFACE_ERROR`, if Vulkan is unable to create the surface for the window
* **PARAMETERS**:
  * `pWindow`: the pointer to the window handle
  * `pSession`: the pointer to the session handle
* **NOTES**:
  * The function will have undefined behaviour if either `pWindow` or `pSession` are invalid pointers or don't point to valid `DflWindow` or `DflSession` objects respectively

### dflWindowInitForSession
```c
int dflWindowInitForSession(struct DflWindowInfo* pWindowInfo, DflWindow* pWindow, DflSession* pSession);
```
Creates a window and binds it to a surface. 
* **RETURNS** error code:
  * `DFL_SUCCESS` on success.
  * `DFL_GENERIC_NULL_POINTER_ERROR` on passing null `pWindow` pointer.
  * `DFL_GENERIC_ALREADY_INITIALIZED_ERROR` on passing an already initialized `DflWindow` object.
  * any error code from [dflSessionBindWindow](#dflSessionBindWindow)
* **PARAMETERS**
  * `pWindowInfo`: pointer to information about the window. See [`DflWindowInfo`](https://github.com/xmamalou/dragonfly/wiki/Window-Management#dflwindowinfo) for more information
  * `pWindow`: pointer to be used to initiate the window. It should **ALWAYS** point to a `NULL` value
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
* **NOTES**
  * Function does not do anything if `pWindow` pointer points to `NULL` or is `NULL` itself; undefined behaviour if pointer points to invalid object or is invalid in general.

### dflWindowReposition
```c
void dflWindowReposition(struct DflVec2D pos, DflWindow* pWindow);
```
Reposition the window
* **PARAMETERS**
  * `pos`: The size of the new window
  * `pWindow`: pointer to the window to reposition. 
* **NOTES**
  * Function does not do anything if `pWindow` pointer points to `NULL` or is `NULL` itself; undefined behaviour if pointer points to invalid object or is invalid in general.
  * According to the GLFW documentation, repositioning a visible window with no good reason is bad UX. Thus, avoid using it with no good reason.

### dflWindowChangeMode
```c
void dflWindowChangeMode(int mode, DflWindow* pWindow);
``` 
Change the mode of a window
  * **PARAMETERS**
    * `mode`: a flag for the mode of the window (see [Window Modes](#Window-Modes))
    * `pWindow`: pointer to the window to change the mode of; function does not execute if pointer points to `NULL` or is `NULL` itself; undefined behaviour if pointer points to invalid object or is invalid in general.
* **NOTES**
  * Function does not do anything if `pWindow` pointer points to `NULL` or is `NULL` itself; undefined behaviour if pointer points to invalid object or is invalid in general.

### dflWindowRename
```c
void dflWindowRename(const char* name, DflWindow* pWindow);
``` 
Change the title of a window
* **PARAMETERS**
  * `name`: the new title of the window.
  * `pWindow`: pointer to the window to rename.
* **NOTES**
  * Function does not do anything if `pWindow` pointer points to `NULL` or is `NULL` itself; undefined behaviour if pointer points to invalid object or is invalid in general.

### dflWindowChangeIcon
```c
void dflWindowChangeIcon(const char* icon, DflWindow* pWindow);
```
Change the icon of a window
* Doesn't return anything. Doesn't fail, unless:
  * Passed icon path is invalid. Then, last valid icon is kept.
  * Passed window handle is invalid.
* **PARAMETERS**
  * `icon`: the path to the new icon.
  * `pWindow`: pointer to the window to change the icon of.
* **NOTES**
  * Function does not do anything if `pWindow` pointer points to `NULL` or is `NULL` itself; undefined behaviour if pointer points to invalid object or is invalid in general.

## Get & Set
### dflWindowRectGet
```c
struct DflVec2D dflWindowRectGet(int type, DflWindow window)
```
**Get** the specified rectangle of a window.
* **RETURNS**: a `struct DflVec2D` object. If passed handle is NULL, then the struct will always have values `{ .x = 0, .y = 0}`
* **PARAMETERS**
  * `type`: what rectangle to get the dimensions of.
  * `window`: the window to get the rectangle of.
* **NOTES**
  * Function does not do anything if `window` handle points to `NULL`; undefined behaviour if handle points to invalid object.

### dflWindowPosGet
```c
struct DflVec2D dflWindowPosGet(DflWindow window);
```
**Get** the position of a window.
* **RETURNS**: a `struct DflVec2D` object. If passed handle is NULL, then the struct will always have values `{ .x = 0, .y = 0}`
* **PARAMETERS**
  * `window`: the window to get the position of.
* **NOTES**
  * Function does not do anything if `window` handle points to `NULL`; undefined behaviour if handle points to invalid object.

### dflMonitorNumGet (Not implemented yet)
```c
int dflMonitorNumGet();
```
**Get** the number of monitors a machine is connected to.
* **RETURNS**: an `int` that specifies the amount of monitors connected to a computer.

### dflPrimaryMonitorPosGet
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

## Destroy
### dflWindowDestroy
```c
void dflWindowDestroy(DflWindow* pWindow);
```
Destroy an **uninitialized** window and free its resources.
* Doesn't return anything
* **PARAMETERS**:
  * `pWindow`: pointer of window to destroy.
* **NOTES**
  * Function does not do anything if `pWindow` pointer points to `NULL` or is `NULL` itself; undefined behaviour if pointer points to invalid object or is invalid in general.

### dflWindowDestroyForSession
```c
void dflWindowDestroyForSession(DflWindow* pWindow, DflSession* pSession);
```
Destroy a window and its surface and free its resources.
* Doesn't return anything
* **PARAMETERS**:
  * `pWindow`: pointer of window to destroy.
  * `pSession`: pointer of session the window is bound to.
* **NOTES**
  * Function does not do anything if `pWindow` pointer points to `NULL` or is `NULL` itself; undefined behaviour if pointer points to invalid object or is invalid in general.

# Callbacks
Dragonfly supports the usage of callbacks to get notified or extend the functionality of some functions. There are two constructs associated with those:
```c
typedef void (*DflNameOfFunctionCLBK)(/* arguments */);
void dflNameOfFunctionCLBKSet(DflNameOfFunctionCLBK clbk, /* associated handle */);
```
The former defines the callback, the latter the function to assign the callback to the appropriate handle. Callbacks are named after the function they are supposed to execute in, and are guaranteed to take all their arguments plus, *maybe*, an `int` value referring to an error code, if such an argument makes sense.

The following `Render/Window.h` functions support callbacks associated with the [`DflWindow`](#DflWindow) handle:
- [`dflWindowReshape`](#dflWindowReshape)
- [`dflWindowReposition`](#dflWindowReposition)
- [`dflWindowChangeMode`](#dflWindowChangeMode)
- [`dflWindowRename`](#dflWindowRename)
- [`dflWindowChangeIcon`](#dflWindowChangeIcon)
- [`dflWindowDestroy`](#dflWindowDestroy)