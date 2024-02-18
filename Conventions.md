# Conventions
I have set down a couple of conventions for myself to use when making Dragonfly. This page describes these conventions.

## Organization

Dragonfly is split into modules. Module file names are named using the following convention:

```
Dragonfly[.SubNamespace[(.ClassName|-PartialModuleName)]].ixx
```
where square brackets denote the enclosed part to be optional and `(.ClassName|-PartialModuleName)` denoting either a dot (`.`) followed by a class name or a dash (`-`) followed by a name that represents the partial module (***NOTE:*** both cannot appear at once). `SubNamespace` and `ClassName` represent the possible namespace that is defined in the module and the possible name of the class that is defined in the same module respectively.

Module names themselves use the same name, without the file extension and replacing dashes with colons (`:`), for partial modules.

Modules that end in `.ClassName` export, at least, the following:
- a class with name `ClassName`, which represents the core object the module is about.
- a struct with name `ClassNameInfo`, which represents a struct of parameters to be passed to the afore-mentioned class's constructor.
- an enum class with name `ClassNameError`, which represents possible error codes that will be stored in a `ClassName` object.

> [!NOTE]
> The general aim for Dragonfly is for the end programmer to only need to use those three exports from such modules.

## Naming conventions
### Root namespace
Every Dragonfly name is contained within the `Dfl` namespace. 

> [!NOTE]
> Sub-namespaces don't have a specific convention, other than the casing described below. Usually, they are a loose description of all the names that they contain. Generally, Dragonfly avoids more than two namespaces (including root namespace) deep names.

### Casing
Dragonfly generally uses ***PascalCase***. In other words, every name consists of at least one word and the first letter of each word in the name is capitalized (*including* the first word).

> Example: `Dfl::Observer::Window::GetErrorCode()`

### Names 
#### Classes, Enum classes, Enum class fields, Structs, Constant expressions
Class, Enum class, Enum class field, Struct and Constant expression names consist of nouns or noun-like words or phrases.

> Example: `Dfl::Hardware::Device`

> [!NOTE]
> As described in [Organization](#Organization), the info struct that is used for a module's core class's constructor shares the name of the class with `Info` appended. The enum class containing the error codes concerning object initialization shares the name of the class with `Error` appended.

> [!IMPORTANT]
> Enum class fields representing errors have an additional convention used. The success code is always `Success`. Non success codes always have `Error` or `Warning` appended. If applicable, non success codes are prefixed with an abbreviation representing the API which the error code is related to. Example, upon Vulkan command pool creation error, Dragonfly will throw a `VkCmdPoolInitError` which is a field of the `Dfl::Graphics::RendererError` enum class.

#### Functions
Function names begin with a verb and end with a noun or noun-like phrase. 

> Example: `Dfl::MakeVersion`

#### Parameters and Struct/Class members
Struct and Class members follow the naming conventions described [here](#classes-enum-classes-structs-constant-expressions). They follow ***PascalCase***. However, if any such member is either a pointer OR a handle, where it gets prefixed with `p` or `h` respectively.

> [!NOTE]
> By *handle*, it is meant here any type that really is just an underlying pointer. In other words, if a type is, in reality, a pointer type but its type name doesn't use an asterisk `*`, then an identifier of that type gets a name prefixed with `h`. Also, the amount of `p`s prefixed to an identifier name is equal to the amount of asterisks in its type name. So, an identifier of type `const char**` would be named something like `ppName`.

> Example: `pAssocWindow`, which is a member of `Dfl::Graphics::RendererInfo` and of type `Dfl::Observer::Window * const`

Iff an identifier represents an array or array-like type, then it must be named using a noun or noun-like phrase in *plural*. Iff the identifier is an array or array-like type containing pointer or handle types, the prefix rule still applies.

Function parameters **always** follow ***camelCase***. The rule of prefixing pointer or handle types with `p` and `h` still applies.

## Error Codes
Error codes are represented by a signed 16-bit integer.

Errors are **always** negative. Warnings are **always** positive. Success with no warnings is **always** 0.

The first 4 bits of the error code represent the API that the error is associated with. For now, these are the following numbers used:
- `0x1XXX` for generic error codes, std library error codes or STL error codes.
- `0x2XXX` for Win32 or Windows API error codes.
- `0x4XXX` for Vulkan error codes.

The next 4 bits represent a general category that the error code is about. Example: for Vulkan error codes, an error code with the 8 highest bits being `0x42XX` represents device related errors.

The last 8 bits represent the error code itself. Example, `0x4201` represents a Vulkan error (`4`) that concerns devices (`2`) and specifically initialization failure (`01`).