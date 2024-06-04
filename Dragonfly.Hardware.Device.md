# Device Class (`Dragonfly.Hardware.Device` section)
Devices represent the objects that do work or provide means to do work and a hub for Dragonfly objects to get GPU resources from.

> [!NOTE]
> Unless otherwise specified, all identifiers mentioned here belong in the `Dfl::Hardware::Device` namespace

## Types 
### RenderOptions
```cpp
enum class RenderOptions : unsigned int {
  Raytracing = 1
}
```
An enumeration representing rendering options.
- `Raytracing`: Enable raytracing extensions for the device.

### Info
```cpp
struct Info {
  const Dfl::Hardware::Session& Session;
  const uint32_t                DeviceIndex{ 0 };

  const uint32_t                RenderersNumber{ 1 };
  const Dfl::Generics::BitFlag  RenderOptions{ 0 };
  const uint32_t                SimulationsNumber{ 0 }; 
}
```
Contains information a device will use during creation.
- `Session`: an lvalue reference to the [`Dfl::Hardware::Session`](https://github.com/xmamalou/dragonfly/wiki/Dragonfly.Hardware.Session) object that acts as a parent to the device.
- `DeviceIndex`: which device from the device array of `Session` will be used. See [`GetDeviceCount()`](https://github.com/xmamalou/dragonfly/wiki/Dragonfly.Hardware.Session#GetDeviceCount).
- `RenderersNumber`: The amount of renderers intended to be created with this device. Note that this is not a strict amount (Dragonfly can make less or more renderers than the suggested amount), but Dragonfly reserves graphics queues based on it.
- `RenderOptions`: The rendering options for the device. Enables certain device extensions. See [`RenderOptions`](#RenderOptions).
- `SimulationsNumber`: The amount of simulations intended to be created with this device. Note that this is not a strict amount (Dragonfly can make less or more simulations than the suggested amount), but Dragonfly reserves compute queues based on it.

### MemoryType
```cpp
enum class MemoryType : unsigned int {
  Local,
  Shared
}
```
An enumeration representing the types of storage in the device.
- `Local`: The memory heap reported that it is local to the device.
- `Shared`: The memory heap reported that it is shared between the host and the device.

### Characteristics
```cpp
struct Characteristics {
  template< Dfl::Hardware::Device::MemoryType type >
  struct Memory;

  const std::string                               Name{ "Placeholder GPU Name" };
  
  const std::vector< Memory<MemoryType::Local> >  LocalHeaps{ };
  const std::vector< Memory<MemoryType::Shared> > SharedHeaps{ };

  const std::array<uint32_t, 2>                   MaxViewport{ 0, 0 };
  const std::array<uint32_t, 2>                   MaxSampleCount{ 0, 0 };

  const std::array<uint32_t, 3>                   MaxGroups{ 0, 0, 0 };
  const uint64_t                                  MaxAllocations{ 0 };
  const uint64_t                                  MaxDrawIndirectCount{ 0 };

  const std::vector<VkExtensionProperties>        Extensions{ };
}
```
A structure representing characteristics of the device.
- `Memory`: A template structure representing characteristics of the memory of the device.
- `Name`: The name of the device.
- `LocalHeaps`: The properties of the local heaps of the device (size of vector is the amount of local heaps).
- `SharedHeaps`: The properties of the shared heaps of the device (size of vector is the amount of shared heaps).
- `MaxViewport`: The maximum viewport size supported by the device.
- `MaxSampleCount`: The maximum amount of samples supported by the device.
- `MaxGroups`: The maximum amount of groups the device can put to work.
- `MaxAllocations`: The maximum amount of *concurrent* allocations the device supports.
- `MaxDrawIndirectCount`: The maximum amount of indirect draw commands the device can accept during a command buffer execution.
- `Extensions`: The extensions the device supports.

### Characteristics::Memory
```cpp
template< MemoryType type >
struct Memory {
  struct Properties;

  VkDeviceSize            Size{ 0 };
  uint32_t                HeapIndex{ 0 };
  std::vector<Properties> MemProperties{ };
}
```
A structure representing information of a single heap of memory.
- `Properties`: A structure representing information of a single type of memory associated with a heap.
- `Size`: The size of the heap.
- `HeapIndex`: The index of the heap as reported by Vulkan.
- `MemProperties`: The properties of the types of the heap. Size of vector is the amount of different types Vulkan has reported for the heap.

### Characteristics::Memory::Properties
```cpp
struct Properties {
  uint32_t TypeIndex{ 0 };
  
  bool     IsHostVisible{ false };
  bool     IsHostCoherent{ false };
  bool     IsHostCached{ false };
}
```
A structure representing information of a single type of memory associated with a heap.
- `TypeIndex`: The index of the type as reported by Vulkan.
- `IsHostVisible`: Whether the host is able to map the memory to its address space.
- `IsHostCoherent`: Whether flushing is necessary when host writes to the memory.
- `IsHostCached`: Whether the host caches the memory.

### Queue
```cpp
struct Queue {
  enum class Type;

  struct Family;

  const VkQueue  hQueue{ nullptr };
  const uint32_t FamilyIndex{ 0 };
  const uint32_t Index{ 0 };
}
```
A structure representing a single queue from the device.
- `Type`: An enumeration that denotes the type of the queue family and, by extension, the queue itself.
- `Family`: A structure representing the family a queue belongs in.
- `hQueue`: The handle of the queue.
- `FamilyIndex`: The index of the family the queue belongs in.
- `Index`: The index of the queue within its family.

### Queue::Type
```cpp
enum class Type : unsigned int {
  Graphics = 1,
  Compute = 2,
  Transfer = 4
}
```
An enumeration that denotes the type of the queue family and, by extension, a queue within the family itself.
- `Graphics`: The queue family supports graphics operations and commands.
- `Compute`: The queue family supports compute operations and commands.
- `Transfer`: The queue family supports memory transfer operations and commands.

### Queue::Family
```cpp
struct Family {
  uint32_t               Index{ 0 };
  uint32_t               QueueCount{ 0 };
  Dfl::Generics::BitFlag QueueType{ 0 };
}
```
A structure representing the family a queue belongs in.
- `Index`: The index of the family.
- `QueueCount`: The amount of queues within a queue family.
- `QueueType`: A bitflag that details the capabilities of the family. See [Queue::Type](#Queue::Type) for possible queue family types.

### Handles
```cpp
struct Handles {
  const VkDevice                   hDevice{ nullptr };  
  const VkPhysicalDevice           hPhysicalDevice{ nullptr };
  const std::vector<Queue::Family> Families{ };
}
```
A structure representing the handles of the device.
- `hDevice`: The *logical* device handle.
- `hPhysicalDevice`: The *physical* device handle.
- `Families`: The queue families of the device.

> [!TIP]
> `Handles` is convertible to both `VkDevice` and `VkPhysicalDevice`. When casted to either type, it returns the logical or physical device handle it contains respectively.

## Functions
### *Constructor*
```cpp
Device(const Info& info);
```
Constructs a device object.
| PARAMETERS | |
| --- | --- |
| `info` | The info the device will use for creation. See [`Info`](#Info) |

### *Destructor*
```cpp
~Device()
```
Destructs a device, deallocates stage memory of the device, frees relevant resources.

### GetSession
```cpp
const Session& GetSession() const noexcept;
```
Get the parent session of the device
| RETURNS |
| --- |
| An lvalue reference to [`Dfl::Hardware::Session`](#https://github.com/xmamalou/dragonfly/wiki/Dragonfly.Hardware.Session) of the session the device is the child of. |

### GetCharacteristics
```cpp
const Characteristics& GetCharacteristics() const noexcept;
```
Get the characteristics of the device
| RETURNS |
| --- |
| An lvalue reference of [`Device::Characteristics`](#Characteristics). |

### GetDevice
```cpp
const VkDevice GetDevice() const noexcept;
```
Get the logical device created by Vulkan.
| RETURNS |
| --- |
| A `VkDevice` handle of the logical device associated with the object. |

> [!CAUTION]
> Do NOT attempt to destroy the device using the Vulkan API directly. The destructor takes care of that.

### GetPhysicalDevice
```cpp
const VkPhysicalDevice GetPhysicalDevice() const noexcept;
```
Get the physical device associated with the object.
| RETURNS |
| --- |
| A `VkPhysicalDevice` of the physical device associated with the object. |

### GetQueueFamilies
```cpp
const std::vector<Queue::Family> GetQueueFamilies() const noexcept;
```
Get the queue families of the device.
| RETURNS |
| --- |
| An `std::vector` of `Queue::Family` that contains all the families of the device that meet the specifications passed to the device during its creation. |