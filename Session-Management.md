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

## Get & Set
### dflSessionDevicesGet
```c
DflDevice* dflSessionDevicesGet(int* pCount, DflSession hSession);
```
Get all available devices in the system. Passes count of devices in system into `pCount`
* **RETURNS**: an array of `DflDevice` handles. `NULL` if failure. Possible reasons:
  * Generic out of memory error.
  * Any device that the system may have is incompatible with Vulkan or may miss all the required queues for Dragonfly to function properly.
* **PARAMETERS**
  * `pCount`: pointer to amount of devices in the system. Is overwritten every time it's passed to the function.
  * `hSession`: handle of the Session to use. If Session has no associated surfaces with it (i.e. [`dflWindowInitialize`](#dflWindowInitialize) was **not** used *at least* once), Dragonfly assumes that the user will not use onscreen rendering.

### dflSessionErrorGet
```c
int dflSessionErrorGet(DflSession session);
```
Get the status of a session object.
* **RETURNS** an error code. To see what error code may be returned, check any Dragonfly function that returns a `DflSession` object or otherwise modifies the status of such an object.
* **PARAMETERS**:
  * `session`: the session to check the status of. 

## Destroy
### dflSessionDestroy
```c
void dflSessionDestroy(DflSession hSession);
```
Destroy the session and free its resources.
* Doesn't return anything.
* **PARAMETERS**:
  * `hSession`: handle of the Session to destroy.


