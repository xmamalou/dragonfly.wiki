# Conventions
I have set down a couple of conventions for myself to use when making Dragonfly. This page describes these conventions.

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

> [!IMPORTANT]
> Enum class fields representing errors have an additional convention used. The success code is always `Success`. Non success codes always have `Error` or `Warning` appended. If applicable, non success codes are prefixed with an abbreviation representing the API which the error code is related to. Example, upon Vulkan command pool creation error, Dragonfly will throw a `VkCmdPoolInitError` which is a field of the `Dfl::Graphics::Renderer::Error` enum class.

#### Functions
Function names begin with a verb and end with a noun or noun-like phrase. 

> Example: `Dfl::MakeVersion`

#### Parameters and Struct/Class members
Struct and Class members follow the naming conventions described [here](#classes-enum-classes-structs-constant-expressions). They follow ***PascalCase***. However, if any such member is either a pointer (including smart pointers) OR a handle, where it gets prefixed with `p` or `h` respectively. References *don't* get prefixed.

> [!NOTE]
> By *handle*, it is meant here any type that really is just an underlying pointer. In other words, if a type is, in reality, a pointer type that has been `typedef`'d. Also, the amount of `p`s prefixed to an identifier name is equal to the amount of asterisks in its type name. So, an identifier of type `const char**` would be named something like `ppName`.

Iff an identifier represents an array or array-like type, it must be named using a noun or noun-like phrase in *plural*. Iff the identifier is an array or array-like type containing pointer or handle types, the prefix rule still applies.

Function parameters **always** follow ***camelCase***. The rule of prefixing pointer or handle types with `p` and `h` still applies, at least for non-internal functions.