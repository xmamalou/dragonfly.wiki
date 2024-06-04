# Generics (`Dragonfly.Generics` section)

> [!TIP]
> Unless otherwise specified, everything in this section belongs in the `Dfl::Generics` namespace

## Metafunctions
### SameType
```cpp
template< typename T, typename U >
constexpr bool SameType = false;

template< typename T >
constexpr bool SameType< T, T > = true;
```
Query whether two types are the same. Useful for creating concepts.
| TEMPLATE PARAMETERS | |
| --- | --- |
| `T`, `U` | The types to be checked |

| RETURNS | |
| --- | --- |
| `bool` | `true` if the types are the same, `false` otherwise | 

## Concepts
### Equal
```cpp
template< typename T, typename U >
concept Equal = SameType< T, U >;
```
Useful in contexts where the equivalent metafunction cannot be used (for example, when constraining the return type of an expression in a `requires` statement).
| TEMPLATE PARAMETERS | |
| --- | --- |
| `T`, `U` | The types to be checked. |

| SATISFACTION REQUIREMENT | 
| --- |
| `T` is the same type as `U` | 

### Bitable
```cpp
template< typename I >
concept Bitable = std::is_enum_v< I > || std::is_integral_v< I > || SameType< BitFlag, I >;
```
Represents types where bitwise operations make sense.
| TEMPLATE PARAMETERS | |
| --- | --- |
| `I` | The type to be checked. |

| SATISFACTION REQUIREMENT | 
| --- |
| `I` is either an integral type (`int`, `long` etc), an enumeration or [`Dfl::Generics::BitFlag`](#BitFlag) | 

### Complete
```cpp
template< typename T >
concept Complete = !std::is_void_v< T >;
```
Represents non-void types.
| TEMPLATE PARAMETERS | |
| --- | --- |
| `T` | The type to be checked. |

| SATISFACTION REQUIREMENT | 
| --- |
| `T` is not `void` |

## Classes
### BitFlag
```cpp
class BitFlag;
```
An object that represents bit flags and that bitwise operations can happen on

> [!TIP]
> `BitFlag` is convertible to `unsigned int`

#### *Constructors*
```cpp
Bitflag();
```
Constructs a `Dfl::Generics::BitFlag` object.

```cpp
template< Bitable N >
BitFlag(N num);
```
Constructs a `Dfl::Generics::Bitflag` object with an initial value.
| PARAMETERS | |
| --- | --- |
| `num` | A value of type that satisfies [`Dfl::Generics::Bitable`](#Bitable). Is the initial value of the `BitFlag` object. |

#### *Destructor*
```cpp
~Bitflag();
```
Destroys the `BitFlag` object.

#### *Operator* |
```cpp
template< Bitable N >
BitFlag operator | (const N num) const;
```
Do a bitwise OR operation on a `BitFlag` object.
| PARAMETERS | |
| --- | --- |
| `num` | A value of type that satisfies [`Dfl::Generics::Bitable`](#Bitable) |

| RETURNS | 
| --- |
| A `BitFlag` object with value `b \| num`, where `b` is the value of the original `BitFlag` operand. |

#### *Operator* &
```cpp
template< Bitable N >
BitFlag operator & (const N num) const;
```
Do a bitwise AND operation on a `BitFlag` object.
| PARAMETERS | |
| --- | --- |
| `num` | A value of type that satisfies [`Dfl::Generics::Bitable`](#Bitable) |

| RETURNS | 
| --- |
| A `BitFlag` object with value `b & num`, where `b` is the value of the original `BitFlag` operand. |

#### *Operator* =
```cpp
template< Bitable N >
BitFlag& operator = (const N num);
```
Set the value of the `BitFlag` to be equal to the value of the right operand. 
| PARAMETERS | |
| --- | --- |
| `num` | A value of type that satisfies [`Dfl::Generics::Bitable`](#Bitable). |

| RETURNS | 
| --- | 
| An lvalue reference to `BitFlag` of self. |

#### *Operator* |=
```cpp
template< Bitable N >
BitFlag& operator = (const N num);
```
Set the value of the `BitFlag` to be equal to its value being bitwise OR'd by the right operand (`b |= n` $\Leftrightarrow$ `b = b | n`)
| PARAMETERS | |
| --- | --- |
| `num` | A value of type that satisfies [`Dfl::Generics::Bitable`](#Bitable). |

| RETURNS | 
| --- | 
| An lvalue reference to `BitFlag` of self. |

#### *Operator* &=
```cpp
template< Bitable N >
BitFlag& operator = (const N num);
```
Set the value of the `BitFlag` to be equal to its value being bitwise AND'd by the right operand (`b &= n` $\Leftrightarrow$ `b = b & n`)
| PARAMETERS | |
| --- | --- |
| `num` | A value of type that satisfies [`Dfl::Generics::Bitable`](#Bitable). |

| RETURNS | 
| --- | 
| An lvalue reference to `BitFlag` of self. |

#### GetValue
```cpp
const unsigned int GetValue() const;
```
Get the value of the `BitFlag` object, as an unsigned integer.
| RETURNS | 
| --- |
| An `unsigned integer` equal to the value of the `BitFlag` object. |

### Tree
```cpp
template< typename T, uint32_t NodeNumber >
class Tree;
```
An object representing a tree with nodes, able to hold a value of type `T` and to branch to `NodeNumber` nodes.
```mermaid
graph TD;
    A-->B;
    A-->C;
    A-->D;
    B-->E;
    B-->F;
    B-->G;
    C-->H;
    D-->I;
    D-->J;
```
*An example of a `Tree` object. Every `Tree` begins with a singular node. Every node can create up to `NodeNumber` branches. A branch "points" to another `Tree` object. `A` is the initial node.*

| TEMPLATE PARAMETERS | |
| --- | --- |
| `T` | Any type. |
| `NodeNumber` | The number of nodes a node can branch to. |

#### *Constructor*
```cpp
Tree(T value);
```
Constructs a `Tree` object with a single node with an initial value.

#### *Destructor*
```cpp
~Tree();
```
Destroys the `Tree` object and frees its resources.

#### *Operator* []
```cpp
Tree& operator [] (const uint32_t node) const;
```
Get a node from the tree.
| PARAMETERS | |
| --- | --- |
| `node` | The index of the branch to get the node from |

| RETURNS | 
| --- | 
| An lvalue reference to `Tree` of the node in the branch pointed to by `node` |

> [!WARNING]
> Dragonfly throws a `Dfl::Error::OutOfBounds` error (inherited from `Dfl::Error::Generic`) if `node` is equal to or bigger than the amount of branches on a node.

#### *Operator* =
```cpp
T& operator = (const T& value) const;
```
Set the value of the node.
| PARAMETERS | |
| --- | --- |
| `value` | The value to set for the node |

| RETURNS | 
| --- | 
| An lvalue reference to `T` of the value of the node |

> [!WARNING]
> Dragonfly throws a `Dfl::Error::OutOfBounds` error (inherited from `Dfl::Error::Generic`) if `node` is equal to or bigger than the amount of branches on a node.

#### GetDepth
```cpp
uint32_t GetDepth() const noexcept; 
```
Get the depth of a tree.
| RETURNS | 
| --- | 
| An unsigned integer representing the depth of the tree. |

> [!TIP]
> If depth = 0, that means that the initial node of the tree is not a branch of another `Tree` object. If depth > 0, it shows the level of the original `Tree` object the node is in. When creating a `Tree` object using the constructor, the depth is *always* 0.

#### GetNodeValue
```cpp
T GetNodeValue() const noexcept;
```
Get the value of the initial node of the `Tree` object.
| RETURNS | 
| --- | 
| A value of type `T`, equal to the value of the initial node of the `Tree` object. |

#### HasBranch
```cpp
bool HasBranch(uint32_t position) const noexcept;
```
Query whether the `Tree` object has made a branch in the specified position.
| RETURNS | 
| --- | 
| `true` if there is a branch (this means `operator []` won't throw when given that position), `false` otherwise (`operator []` will throw) |

#### MakeBranch
```cpp
Tree& MakeBranch(const T& value);
```
Make a new branch on the `Tree` object.
| PARAMETERS | |
| --- | --- |
| `value` | The value to set for the node of the new branch |

| RETURNS | 
| --- | 
| An lvalue reference to `T` of self |

### Job
```cpp
template< Complete T >
class Job;
```
An object that represents a coroutine which returns a value of type `T`
| TEMPLATE PARAMETERS | |
| --- | --- |
| `T` | Any type satisfying the [`Dfl::Generics::Complete`](#Complete) concept. |

> [!NOTE]
> It is not meant to construct `Job` objects directly. They are returned by coroutines.

> [!TIP]
> A `Job` object is convertible to the type it promises to return. When it is converted, it resumes until a value can be returned. 

#### *Destructor*
```cpp
~Job();
```
Stops the coroutine and frees its resources.

#### Resume
```cpp
Job& Resume();
```
Resumes a coroutine.
| RETURNS | 
| --- | 
| An lvalue reference to `Job` of self |

#### Stop
```cpp
Job& Stop();
```
Equivalent to [`~Job`](#Destructor) but does not invalidate the object and returns.
| RETURNS | 
| --- | 
| An lvalue reference to `Job` of self |

## Type Aliases
### String
```cpp
using String = std::basic_string<char8_t>;
```
An alias to a UTF-8 STL string.

### WindowsString
```cpp
using WindowsString = std::basic_string<wchar_t>;
```
An alias to a wide character STL string. Useful for strings passed to the Win32 API.

### LinkedList
```cpp
template< typename T >
using LinkedList = Treee< T, 1 >;
```
A linked list. Equivalent to a [`Dfl::Generics::Tree`](#Tree) object, with only one branch per node.
```mermaid
graph LR;
    A-->B;
    B-->C;
    C-->D;
    D-->E;
    E-->F;
```
*An example of a linked ist*

### Binary Tree
```cpp
template< typename T >
using LinkedList = Treee< T, 2 >;
```
A binary tree. Equivalent to a [`Dfl::Generics::Tree`](#Tree) object, with only two branches per node.