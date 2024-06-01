# Session Class (`Dragonfly.Hardware.Session` section)
Sessions are used as a hub for host information and hold Vulkan instances.

> [!NOTE]
> Unless otherwise specified, all identifiers mentioned here belong in the `Dfl::Hardware` namespace

> [!NOTE]
> Dragonfly expects Vulkan to be version 1.3 or newer

## Types
### Info
```cpp
struct Session::Info{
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
struct Session::Characteristics{
  const Processor CPU{ };
  const uint64_t Memory{ 0 };
}
```
Contains information about the host's processor.
- `CPU`: Information about the CPU.
- `Memory`: Size of memory, in MB.

### Characteristics::Processor
```cpp
struct Session::Characteristics::Processor{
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
Session::Session(const Info& info);
```
Constructs a Session object with the properties specified in [`Info`](#Info). Creates a Vulkan Instance.

> [!WARNING]
> Upon an error, the constructor throws an error which inherits from type `Dfl::Error::Generic`

### *Destructor*
```cpp
Session::~Session();
```
Destroys a Session object, including the Vulkan Instance it creates.

### GetInstance
```cpp
const VkInstance Session::GetInstance() const noexcept;
```
Returns the Vulkan instance created for the session.

> [!CAUTION]
> Do not attempt to destroy the Vulkan instance on your own. The destructor takes care of that.

### GetDeviceCount
```cpp
const uint64_t Session::GetDeviceCount() const noexcept;
```
Returns the amount of Vulkan capable devices on the computer.

### GetDeviceName
```cpp
const std::string Session::GetDeviceName(const uint32_t& index) const noexcept;
```
Returns the name of the device pointed to by the index. Returns "N/A" if index is out of bounds.

### GetDeviceHandle
```cpp
const VkPhysicalDevice Session::GetDeviceHandle(const uint32_t& index) const noexcept;
```
Returns the handle of the physical device pointed to by the index. Returns `nullptr` if index is out of bounds.

### GetCharacteristics
```cpp
const Characteristics& Session::GetCharacteristics() const noexcept;
```
Returns a reference to a [`Session::Characteristics`](#Characteristics) struct, containing information about the host.

