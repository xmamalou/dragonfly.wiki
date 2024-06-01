> [!NOTE]
> Unless otherwise specified, every identifier here belongs in the `Dfl` namespace.

## Functions
### MakeVersion
```cpp
consteval uint32_t MakeVersion(uint32_t major, uint32_t minor, uint32_t patch);
```
Compose a version number.
#### Parameters
- `major`: A number representing the major version.
- `minor`: A number representing the minor version.
- `patch`: A number representing a patch.
#### Returns
A number unique to the version number.

### MakeBinaryPower
```cpp
consteval uint64_t MakeBinaryPower(uint64_t power);
```
Create a power of two (2).
#### Parameters
- `power`: The power to raise 2 to.
#### Returns 
A number equal to 2^`power`.

## Constant Expressions
### EngineVersion
```cpp
constexpr uint32_t EngineVersion{ MakeVersion(0, 1, 0) };
```
The engine version. Currently: ***0.1.0***

### "S.I." Unit Multipliers
```cpp
constexpr uint32_t Kilo{ MakeBinaryPower(10) };
```
```cpp
constexpr uint32_t Mega{ MakeBinaryPower(20) };
```
```cpp
constexpr uint32_t Giga{ MakeBinaryPower(30) };
```
Multipliers for units. Useful for denoting big sizes

### NoOptions
```cpp
constexpr uint32_t NoOptions{ 0 };
```
Useful for denoting a zeroed bit-flag.