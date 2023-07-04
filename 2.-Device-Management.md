Dragonfly has plenty of functions useful for Device initialization and management.

# Macros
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
### DflDevice
```c
DFL_MAKE_HANDLE(DflDevice)
```
An opaque handle that represents a logical abstraction over a GPU.

# Functions
## Initialize

### dflDeviceInit
```c
DflDevice dflDeviceInit(int GPUCriteria, int choice, DflDevice* pDevices, DflSession hSession);
```
Initialize a device to be used by Dragonfly.
* **RETURNS** a `DflDevice` object that may be marked with the following error codes:
  * `DFL_SUCCESS` on success.
  * `DFL_GENERIC_OUT_OF_BOUNDS_ERROR` on `choice` being out of bounds (equal or greater than the number of available devices on the system).
  * `DFL_VULKAN_DEVICE_ERROR` on failure to create device. If this error is given, then that means that the desired device lacks the extensions required.
* **PARAMETERS**:
  * `GPUCriteria`: criteria for how the GPU is to be used
  * `choice`: device to be chosen from the array. Remember that numbering starts from `0`. If given any negative number, Dragonfly will rank the devices and choose the best one (or worst one, if the `DFL_GPU_CRITERIA_LOW_PERFORMANCE` flag is set) [currently not implemented].
  * `pDevices`: the array of devices to use.
  * `hSession`: handle of the Session to use.

## Get & Set
### dflDeviceErrorGet
```c
int dflDeviceErrorGet(DflDevice device);
```
Get the status of a device object.
* **RETURNS** an error code. To see what error code may be returned, check any Dragonfly function that returns a `DflDevice` object or otherwise modifies the status of such an object.
* **PARAMETERS**:
  * `device`: the session to check the status of.

## Destroy
### dflDeviceTerminate
```c
void dflDeviceTerminate(DflDevice* pDevice, DflSession* pSession);
```
Destroy a device and free its resoures.
* Doesn't return anything. 
* **PARAMETERS**:
  * `pDevice`: pointer to the device to destroy.
  * `pSession`: pointer to session device is bound to.