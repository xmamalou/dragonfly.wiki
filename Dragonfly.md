> [!NOTE]
> Unless otherwise specified, every identifier here belongs in the `Dfl` namespace.

## Functions
### MakeVersion
```cpp
consteval uint32_t MakeVersion(uint32_t major, uint32_t minor, uint32_t patch);
```
Compose a version number.

### MakeBinaryPower
```cpp
consteval uint64_t MakeBinaryPower(uint64_t power);
```
Raise 2 to `power`.

## Constant Expressions
### EngineVersion
```cpp
constexpr uint32_t EngineVersion{ MakeVersion(0, 1, 0) };
```
The engine version. Currently: ***0.1.0***

### "S.I." Unit Multipliers
- `constexpr uint64_t Dfl::Kilo`, 2^10
- `constexpr uint64_t Dfl::Mega`, 2^20
- `constexpr uint64_t Dfl::Giga`, 2^30

### NoOptions
```cpp
constexpr uint32_t NoOptions{ 0 };
```
Useful for denoting a zeroed bit-flag.