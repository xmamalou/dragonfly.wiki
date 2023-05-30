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

### dflDeviceInitForSession
```c
int dflDeviceInitForSession(int GPUCriteria, int choice, DflDevice* pDevices, DflSession* pSession);
```
Initialized a device to be used by Dragonfly.
* **RETURNS** an error code:
  * `DFL_SUCCESS` on success.
  * `DFL_GENERIC_NULL_POINTER_ERROR` on `pDevices` being a `NULL` pointer.
  * `DFL_GENERIC_OUT_OF_BOUNDS_ERROR` on `choice` being out of bounds (equal or greater than the number of available devices on the system).
  * `DFL_GENERIC_ALREADY_INITIALIZED_ERROR` on device pointed to by `choice` in `pDevices` being already initialized.
  * `DFL_VULKAN_DEVICE_ERROR` on failure to create device. If this error is given, then that means that the desired device lacks the extensions required.
* **PARAMETERS**:
  * `GPUCriteria`: criteria for how the GPU is to be used
  * `choice`: device to be chosen from the array. Remember that numbering starts from `0`. If given any negative number, Dragonfly will rank the devices and choose the best one (or worst one, if the `DFL_GPU_CRITERIA_LOW_PERFORMANCE` flag is set) [currently not implemented].
  * `pDevices`: the array of devices to use.
  * `pSession`: pointer to the array to use.

## Get & Set
### dflSessionDevicesGet
```c
DflDevice* dflSessionDevicesGet(int* pCount, DflSession* pSession);
```
Gets all available devices in the system. Passes count of devices in system into `pCount`
* **RETURNS**: an array of `DflDevice` handles. `NULL` if failure. Possible reasons:
  * Generic out of memory error.
  * No devices (that support Vulkan) were found in the system.
  * No devices have queues in them that Vulkan can use.
* **PARAMETERS**
  * `pCount`: pointer to amount of devices in the system. Is overwritten every time it's passed to the function.
  * `pSession`: pointer to the session to use. If Session has no associated surfaces with it, Dragonfly assumes that the user will not use onscreen rendering.
* **NOTES**:
  * Currently, this function doesn't do any checks on whether the devices have the necessary queue types (graphics, present, compute, tranfer), only that the device has queues. This will change in the future

## Destroy
### dflSessionDestroy
```c
void dflSessionDestroy(DflSession* pSession);
```
Destroy the session and free its resources.
* Doesn't return anything.
* **PARAMETERS**:
  * `pSession`: pointer to the session to destroy.

### dflDeviceDestroy
```c
void dflDeviceDestroy(int choice, DflDevice* pDevices, DflSession* pSession);
```
Destroy a device and free its resoures.
* Doesn't return anything. 
* **PARAMETERS**:
  * `choice`: device to destroy.
  * `pDevices`: array to devices.
  * `pSession`: pointer to session device is bound to.
* **NOTES**:
  * `dflDeviceDestroy` will silently "fail" if `choice` is either negative or out of bounds. Make sure that none of those two things happen.
