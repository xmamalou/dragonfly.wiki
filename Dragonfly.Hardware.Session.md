# Session Class (`Dragonfly.Hardware.Session` section)
Sessions are used as a hub for host information and hold Vulkan instances.

> [!NOTE]
> Unless otherwise specified, all identifiers mentioned here belong in the `Dfl::Hardware::Session` namespace

> [!NOTE]
> Dragonfly expects Vulkan to be version 1.3 or newer

## Types
### Info
```cpp
struct Info{
  const std::string_view AppName{ "Dragonfly App" };
  const uint32_t         AppVersion{ 0 };

  const bool             DoDebug{ false };
};
```
Contains information a session will use during creation.
- `AppName`: Name of the app.
- `AppVersion`: A number representing the version of the app.
- `DoDebug`: Whether Dragonfly should activate debugging functionality.

### Characteristics
```cpp
struct Characteristics{
  struct Processor;

  const Processor CPU{ };
  const uint64_t Memory{ 0 };
}
```
Contains information about the host's processor.
- `Processor`: A type representing CPU information.
- `CPU`: Information about the CPU.
- `Memory`: Size of memory, in MB.

### Characteristics::Processor
```cpp
struct Processor{
  const uint32_t Count{ 0 };
  const uint64_t Speed{ 0 };
}
```
Contains information about the host's processor.
- `Count`: The amount of logical cores in the processor.
- `Speed`: The speed of the processor, in MHz.

### Handles
```cpp
struct Handles {
  const VkInstance                    hInstance{ nullptr };
  const VkDebugUtilsMessengerEXT      hDbMessenger{ nullptr };
  const std::vector<VkPhysicalDevice> hDevices{};
};
```
Contains the handles useful to the session.
- `hInstance`: The Vulkan instance for the session.
- `hDbMessenger`: The debugging messenger handle used by the session (if debugging is enabled).
- `hDevices`: An array of physical Vulkan capable device handles found in the host machine.

## Functions
### *Constructor*
```cpp
Session(const Info& info);
```
Constructs a Session object with the properties specified in [`Info`](#Info). Creates a Vulkan Instance.

> [!WARNING]
> Upon an error, the constructor throws an error which inherits from type `Dfl::Error::Generic`

### *Destructor*
```cpp
~Session();
```
Destroys a Session object, including the Vulkan Instance it creates.

### GetInstance
```cpp
const VkInstance GetInstance() const noexcept;
```
Get the handle of the Vulkan instance created for the session.
| RETURNS |
| --- |
| A handle of type `VkInstance`. |

> [!CAUTION]
> Do not attempt to destroy the Vulkan instance on your own. The destructor takes care of that.

### GetDeviceCount
```cpp
const uint64_t GetDeviceCount() const noexcept;
```
Query the amount of physical Vulkan-capable devices on the system
| RETURNS |
| --- |
| A number representing the size of the physical device array (See [`Session::Handles`](#Handles)). |

### GetDeviceName
```cpp
const std::string GetDeviceName(const uint32_t& index) const noexcept;
```
Get a physical device's name.
| PARAMETERS | |
| --- | --- |
| `index` | An index representing the device in the device array (See [`Session::Handles`](#Handles)). |

| RETURNS |
| --- |
| The name of the device pointed to by `index`. "N/A" otherwise. |

### GetDeviceHandle
```cpp
const VkPhysicalDevice GetDeviceHandle(const uint32_t& index) const noexcept;
```
Get a physical device.
| PARAMETERS | |
| --- | --- |
| `index` | An index representing the device in the device array (See [`Session::Handles`](#Handles)). |

| RETURNS |
| --- |
| A handle of type `VkPhysicalDevice` if index is within bounds. `nullptr` otherwise. |

### GetCharacteristics
```cpp
const Characteristics& GetCharacteristics() const noexcept;
```
Query information about the host
| RETURNS |
| --- |
| A left reference to a struct of type [`Session::Characteristics`](#Characteristics). |

