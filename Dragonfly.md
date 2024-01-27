# Main module

> [!NOTE]
> Unless otherwise specified, every identifier here belongs in the `Dfl` namespace.

## Constant Expressions
### MakeVersion
```cpp
constexpr uint32_t MakeVersion(uint32_t major, uint32_t minor, uint32_t patch);
```
Compose a version number.

### EngineVersion
```cpp
constexpr uint32_t EngineVersion{ MakeVersion(0, 1, 0) };
```
The engine version. Currently: ***0.1.0***

### NoOptions
```cpp
constexpr uint32_t NoOptions{ 0 };
```
Useful for denoting a zeroed bit-flag.