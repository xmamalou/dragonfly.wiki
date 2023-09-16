This page is dedicated to explaining the naming schemes and other conventions that Dragonfly uses. Much of it is inspired from libraries like Vulkan and GLFW. 

Every Dragonfly object is prefixed with `dfl` in some form dependent on what it is:
* **MACROS** get prefixed with `DFL_`
* **STRUCTS** and **HANDLES** get prefixed with `Dfl`
* **FUNCTIONS** get prefixed with `dfl`
* **INTERNAL FUNCTIONS** get prefixed with `_dfl`

## Functions
Every function that requires a specific handle will have it **right** after the `dfl` suffix. Thus
* `dflWindow*` functions require a window handle
* `dflSession*` functions require a session handle etc.

The rest of a name will be a small phrase describing the function. Exception are Getters and Setters, which will describe the nature of the object they Get or Set, and then are suffixed with `Get` or `Set`.

If an object is a callback (pointer to a function that will be called in another function), its name is the name of the function that will call it, plus the suffix `CLBK`.

Some functions may also require multiple handles. The "primary" handle, will be the one whose name will be mentioned after `dfl` and the "secondary" handle will be suffixed as a phrase in the end of the name (ex. `ToSession`, `WithDevice`)

## Structure
Dragonfly separates its functions into four main categories:
- Initialize
- Change
- Get & Set
- Destroy 

**Initialize** concerns functions that return newly created handles.
**Change** concerns functions that change handles and mark them with error codes. They are all of type `void`.
**Get & Set** concerns functions that get information from handles or set said information. For the latter, the difference with the functions of the **Change** category is that the **Set** functions are guaranteed to not fail.
**Destroy** concerns functions that terminate objects related to handles and free their resources.

## Arguments and Struct Fields
The following are true only for those functions and structs exposed in `Dragonfly.h`
- When an argument/field is a handle, its name is prefixed with `h-`.
- When an argument/field is a pointer to *anything* its prefixed with `p-`. If it's a pointer to a handle, it will be prefixed with `h-` right after the `p-` prefix (so `ph-`).
- When an argument/field is a type that is neither a handle nor a type, it won't be prefixed with anything.

## Error Codes
Error codes are all defined as macros, hence they are prefixed with `DFL_`. Everything is in capitals. Every word in an error code is separated with an underscore (`_`). Error codes follow the following pattern:

```c
#define DFL_SCOPE_SUBSCOPE_DESCRIPTION_ERROR /* negative number in hexadecimal */
```

There is also a success code defined as such:
```c
#define DFL_SUCCESS 0 
```

* **SCOPE** tells what specific area the error may concern. Examples: `GENERIC`, for general errors, `VULKAN`, for Vulkan related errors. It's always one word.
* **SUBSCOPE** is like **SCOPE** but even more specific.
* **DESCRIPTION** describes in a few words the nature of the error. Examples: `OOM` refers to out of memory errors while `SURFACE` for a `DFL_VULKAN_*` error refers to an issue concerning Vulkan surfaces. It's not necessary that it will be one word. It's also not necessary that it will be present.

Error codes are always negative. They are represented by a 2-byte number in hexadecimal:
`-0xABCD`
 - C and D refer to a single **DESCRIPTION**. A single **SUBSCOPE** can have up to 255 different errors related to it
 - B refers to a single **SUBSCOPE**. There can be 16 different subscopes per **SCOPE**
 - A refers to a single **SCOPE**. It's unlikely that Dragonfly will need more than 16.