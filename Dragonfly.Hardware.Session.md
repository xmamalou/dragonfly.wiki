# Sessions (`Dragonfly.Hardware.Session` module)
Sessions are used as a hub for host information and hold Vulkan instances.

> [!NOTE]
> Unless otherwise specified, all identifiers mentioned here belong in the `Dfl::Hardware::Session` namespace, with **exception** to the `Session` class, which belongs in the `Dfl::Hardware` namespace

> [!NOTE]
> Dragonfly requires Vulkan 1.3 and newer to work.

## Enumerations
### SessionError
```cpp
export enum class [[nodiscard]] SessionError{
  Success                 = 0,
  // errors
  VkInstanceCreationError = -0x4101,
  VkBadDriverError        = -0x4102,
  VkNoDevicesError        = -0x4201,
  VkNoLayersError         = -0x4301,
  VkNoExpectedLayersError = -0x4302,
  VkDebuggerCreationError = -0x4402,
};
```
Represents possible errors a session might receive upon creation.
- `Success`: The session has not encountered any issue.
- `VkInstanceCreationError`: A generic error was encountered whilst creating the Vulkan Instance.
- `VkBadDriverError`: The Vulkan driver is outdated or has shown some other issue.
- `VkNoDevicesError`: No Vulkan capable devices were found on the computer.
- `VkNoLayersError`: (Applicable if Debugging is enabled) No Vulkan layers were found on the device.
- `VkNoExpectedLayersError`: (Applicable if Debugging is enabled) The desired Vulkan layers were not found.
- `VkDebuggerCreationError`: (Applicable if Debugging is enabled) A generic error was encountered whilst creating the debugger.

> [!TIP]
> Dragonfly marks error enumerations as [[ nodiscard ]]. It's good practice to always check the returning error code.

## Structures
### SessionInfo
```cpp
struct SessionInfo{
  const std::string_view AppName{ "Dragonfly App" };
  const uint32_t         AppVersion{ 0 };

  const bool             DoDebug{ false };
};
```
Contains information a session will use during creation.
- `AppName`: Name of the app.
- `AppVersion`: A number representing the version of the app.
- `DoDebug`: Whether Dragonfly should activate debugging functionality.

### Processor
```cpp
struct Processor{
  const Count{ 0 };
  const Speed{ 0 };
}
```
Contains information about the host's processor.
- `Count`: Amount of logical cores.
- `Speed`: Speed of the processor, in MHz.

## Class
### Session
```cpp
class Session;
```

#### Constructor
```cpp
Session::Session(const SessionInfo& info);
```
Constructs a Session object with the properties specified in [`info`](#SessionInfo).

#### Destructor
```cpp
Session::~Session();
```
Destroys a Session object.

#### GetErrorCode
```cpp
const SessionError Session::GetErrorCode() const noexcept;
```
Returns an error code that the constructor may have thrown.

#### GetCPU
```cpp
const Processor Session::GetCPU() const noexcept;
```
Returns a struct of type `Processor` that contains information about the host's processor.

#### GetMemory
```cpp
const uint64_t Session::GetMemory() const noexcept;
```
Returns the amount of memory in the host.

> [!IMPORTANT]
> Currently, Dragonfly gathers no data on the memory of the host.

#### GetDeviceCount
```cpp
const uint64_t Session::GetDeviceCount() const noexcept;
```
Returns the amount of Vulkan capable devices on the computer.