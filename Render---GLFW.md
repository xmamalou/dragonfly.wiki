# Window management

The Render/GLFW.h header contains various important types and functions useful for window management.

## Macros
### Window modes
- `DFL_WINDOWED 0`: Flag for a windowed mode window
- `DFL_FULLSCREEN 1`: Flag for a fullscreen window
- `DFL_BORDERLESS 2`: Flag for a borderless window

### Rectangles
These macros refer to various interpretations for a 2D rectangle-like object, within the context of window management
- `DFL_DIMENSIONS 0`: Interpret rectangle as window dimensions
- `DFL_VIEWPORT 1`: Interpret rectangle as swapchain extent [currently not implemented]
- `DFL_RESOLUTION 2`: Interpret rectangle as image resolution [currently not implemented]

## Types
- `struct DflWindowInfo`: Basic information about a window
  * `struct DflVec2D dim`: window dimensions
  * `struct DflVec2D view`: extent of swapchain (effectively how much of the actual window is used)
  * `struct DflVec2D res`: resolution of images presented to window
  * `const char* name`: name of the window 
  * `const char* icon`: **path** to the window icon
  * `int mode`: mode for the window (see section Macros/Window Modes)
  * `int rate`: freshrate
  * `struct DflVec2D pos`: position of the window relative to the screen
- `DflWindow`: Opaque handle for a window object 

## Function
### Creation
- `dflWindowCreate`: Create a window according to some specified values 
  * **RETURNS**: a handle to a `DflWindow` object. If failure, will return `NULL`. Possible reasons:
    * The referenced Vulkan instance is either NULL or doesn't support presentation.
    * GLFW failed to initialize
    * GLFW failed to create a window
  * **PARAMETERS**
    * `struct DflWindowInfo* pInfo`: pointer to information about the window; set to `NULL` for default values; omit fields for default values for these specific fields
    * `DflSession* pSession`: pointer to the session that owns the window.

### Transformation
- `dflWindowReshape`: Reshape the dimensions of the window, its extent or its resolution
  * Doesn't return anything. Shouldn't fail.
  * **PARAMETERS**
    * `struct DflVec2D rect`: size of new rectangle
    * `int type`: how to interpret the rectangle (see Macros/Rectangles)
    * `DflWindow* pWindow`: pointer to the window to reshape.
- `dflWindowReposition`: Reposition the window
  * Doesn't return anything. Shouldn't fail.
  * **PARAMETERS**
    * `DflVec2d pos`: The size of the new window
    * `DflWindow* pWindow`: pointer to the window to reposition.
  * **NOTES**
    * According to the GLFW documentation, repositioning a visible window with no good reason is bad UX. Thus, avoid using it with no good reason.
- `dflWindowChangeMode`: Change the mode of a window
  * Doesn't return anything. Shouldn't fail.
  * **PARAMETERS**
    * `int mode`: a flag for the mode of the window (see Macros/Window Modes)
    * `DflWindow* pWindow`: pointer to the window to change the mode of.
