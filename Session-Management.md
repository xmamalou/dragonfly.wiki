`Render/Session.h` defines types and functions useful for the management of a Dragonfly session. (Handles are defined in `Data.h`)

# Macros
```c
#define DFL_VERSION(major, minor, patch) VK_MAKE_API_VERSION(0, major, minor, patch)
```
A wrapper of the `VK_MAKE_API_VERSION` macro. Use it for versioning numbers.

### Session Criteria
Session criteria are flags used when creating a Dragonfly Session
```c
#define DFL_SESSION_CRITERIA_NONE 0 // Do normal behaviour
#define DFL_SESSION_CRITERIA_ONLY_OFFSCREEN 1 // Don't try to initialize onscreen rendering structures (like surfaces or swapchains)
#define DFL_SESSION_CRITERIA_DO_DEBUG 2 // Enable validation layers (if they exist on the machine)
```

### GPU Criteria
GPU criteria are flags used when creating a device for Dragonfly to use
```c
#define DFL_GPU_CRITERIA_NONE 0 // Do normal behaviour
#define DFL_GPU_CRITERIA_ONLY_OFFSCREEN 1 // Don't try to initialize onscreen rendering structures (like presentation queues)
#define DFL_GPU_CRITERIA_LOW_PERFORMANCE 2 // Instead of choosing the best GPU, Dragonfly will choose the worst GPU, should the user not choose manually a GPU
#define DFL_GPU_CRITERIA_ABUSE_MEMORY 4 // Instead of leaving wiggle room when allocating memory, Dragonfly will choose as much as it can
#define DFL_GPU_CRITERIA_ALL_QUEUES 8 // Instead of reserving one queue per category, reserve them all.
```

# Types
### DflSessionInfo
```c
struct DflSessionInfo 
{
   const char* appName;
   uint32_t appVersion;
   uint32_t sessionCriteria;
};
```
Information about the session.
* `appName`: Name of the app.
* `appVersion`: Version number. Use [`DFL_VERSION`](#Macros).
* `sessionCriteria`: Session Criteria. Use [`DFL_SESSION_CRITERIA_*`](#Session-Criteria) flags.

### DflSession
```c
DFL_MAKE_HANDLE(DflSession)
```
An opaque handle that represents the Dragonfly session.

### DflPhysicalDeviceList
```c
DFL_MAKE_HANDLE(DflPhysicalDeviceList)
```
An opaque handle that represents all GPUs available in the system.

### DflDevice
```c
DFL_MAKE_HANDLE(DflDevice)
```
An opaque handle that represents a logical abstraction over a GPU.

# Functions
## Initialize

### dflSessionCreate
```c
DflSession dflSessionCreate(struct DflSessionInfo* pInfo);
```
Creates a session for the renderer to use to store process-specific information.
* **RETURNS** a `DflSession` handle, `NULL` if failure. Possible reasons:
  * Generic out of memory error 
  * Vulkan couldn't find any layers on your machine (only applicable if `DFL_SESSION_CRITERIA_DO_DEBUG` is enabled)
  * Vulkan couldn't find the layers it wants on your machine (only applicable if `DFL_SESSION_CRITERIA_DO_DEBUG` is enabled)
  * Vulkan couldn't initiate the debugging functions (only applicable if `DFL_SESSION_CRITERIA_DO_DEBUG` is enabled)
  * Vulkan couldn't find the extensions it wants on your machine
* **PARAMETERS**:
  * `pInfo`: a pointer to the session info (use `NULL` for default values, or omit fields)

### dflSessionBindWindow
```c
int dflSessionBindWindow(DflWindow* pWindow, DflSession* pSession);
```
Binds an **existing** window to a surface. If the window is already bound, the function will do nothing and exit successfully
* **RETURNS** an error code:
  * `DFL_SUCCESS` on success.
  * `DFL_GENERIC_OOM_ERROR` on out-of-memory error.
  * `DFL_GENERIC_NULL_POINTER_ERROR` if passed arguments are `NULL`
  * `DFL_VULKAN_SURFACE_ERROR`, if Vulkan is unable to create the surface for the window
* **PARAMETERS**:
  * `pWindow`: the pointer to the window handle
  * `pSession`: the pointer to the session handle
* **NOTES**:
  * The function will have undefined behaviour if either `pWindow` or `pSession` are invalid pointers or don't point to valid `DflWindow` or `DflSession` objects respectively

### dflSessionInitWindow
```c
void dflSessionInitWindow(struct DflWindowInfo* pWindowInfo, DflWindow* pWindow, DflSession* pSession);
```
Creates a window and binds it to a surface. 
* Doesn't return anything. `pWindow` should point to a valid `DflWindow` object on success. On failure, it will be `NULL`. Check [`dflSessionBindWindow`](#dflSessionBindWindow) and [`dflWindowCreate`](https://github.com/xmamalou/dragonfly/wiki/Window-Management#dflWindowCreate) for possible reasons for failure.
* **PARAMETERS**
  * `pWindowInfo`: pointer to information about the window. See [`DflWindowInfo`](https://github.com/xmamalou/dragonfly/wiki/Window-Management#dflwindowinfo) for more information
  * `pWindow`: pointer to be used to initiate the window. It should **ALWAYS** point to a `NULL` value
  * `pSession`: pointer to the session the window will be bound to.
* **NOTES**:
  * Dragonfly will **not** attempt to overwrite an existing window (or whatever pointer is passed to this function that isn't `NULL`).