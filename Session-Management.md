Dragonfly has plenty of functions useful for Session initialization and management.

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
Create a session for the renderer to use to store process-specific information.
* **RETURNS** a `DflSession` handle that may be marked with one of the following error codes:
  * `DFL_SUCCESS` on success.
  * `DFL_GENERIC_OOM_ERROR` on a generic out of memory error 
  * `DFL_VULKAN_LAYER_ERROR` if:
    * Vulkan couldn't find any layers on your machine (only applicable if `DFL_SESSION_CRITERIA_DO_DEBUG` is enabled)
    * Vulkan couldn't find the layers it wants on your machine (only applicable if `DFL_SESSION_CRITERIA_DO_DEBUG` is enabled)
  * `DFL_VULKAN_DEBUG_ERROR` if Vulkan couldn't initiate the debugging functions (only applicable if `DFL_SESSION_CRITERIA_DO_DEBUG` is enabled)
  * `DFL_VULKAN_EXTENSION_ERROR` if Vulkan couldn't find the extensions it wants on your machine
* **PARAMETERS**:
  * `pInfo`: a pointer to the session info (use `NULL` for default values, or omit fields)

### dflDeviceInit
```c
DflDevice dflDeviceInit(int GPUCriteria, int choice, DflDevice* pDevices, DflSession* pSession);
```
Initialize a device to be used by Dragonfly.
* **RETURNS** a `DflDevice` object that may be marked with the following error codes:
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
Get all available devices in the system. Passes count of devices in system into `pCount`
* **RETURNS**: an array of `DflDevice` handles. `NULL` if failure. Possible reasons:
  * Generic out of memory error.
  * Any device that the system may have is incompatible with Vulkan or may miss all the required queues for Dragonfly to function properly.
* **PARAMETERS**
  * `pCount`: pointer to amount of devices in the system. Is overwritten every time it's passed to the function.
  * `pSession`: pointer to the session to use. If Session has no associated surfaces with it, Dragonfly assumes that the user will not use onscreen rendering.

### dflSessionErrorGet
```c
int dflSessionErrorGet(DflSession session);
```
Get the status of a session object.
* **RETURNS** an error code. To see what error code may be returned, check any Dragonfly function that returns a `DflSession` object or otherwise modifies the status of such an object.
* **PARAMETERS**:
  * `session`: the session to check the status of. 

### dflDeviceErrorGet
```c
int dflDeviceErrorGet(DflDevice device);
```
Get the status of a device object.
* **RETURNS** an error code. To see what error code may be returned, check any Dragonfly function that returns a `DflDevice` object or otherwise modifies the status of such an object.
* **PARAMETERS**:
  * `device`: the session to check the status of. 

## Destroy
### dflSessionDestroy
```c
void dflSessionDestroy(DflSession* pSession);
```
Destroy the session and free its resources.
* Doesn't return anything.
* **PARAMETERS**:
  * `pSession`: pointer to the session to destroy.

### dflDeviceTerminate
```c
void dflDeviceTerminate(DflDevice* pDevice, DflSession* pSession);
```
Destroy a device and free its resoures.
* Doesn't return anything. 
* **PARAMETERS**:
  * `pDevice`: pointer to the device to destroy.
  * `pSession`: pointer to session device is bound to.
