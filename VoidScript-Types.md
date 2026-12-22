# Types and values

## Core representations

| Runtime name | Representation |
| --- | --- |
| `bool` | Boolean |
| `bit`, `bit[N]` | Unsigned packed value for 1–64 bits or packed byte storage above 64 |
| `byte`, `ubyte` | Signed / unsigned 8-bit integer |
| `short`, `ushort` | Signed / unsigned 16-bit integer |
| `int`, `uint` | Signed / unsigned 32-bit integer |
| `long`, `ulong` | Signed / unsigned 64-bit integer |
| `half`, `float`, `double` | 16 / 32 / 64-bit floating-point representation; backend support varies |
| `char` / `char8`, `char16` | UTF-8 / UTF-16 code unit |
| `pointer` | Pointer-sized nullable, nonowning address; native void* |
| `Wildcard` | Runtime type information and owned value storage, or a retained graph handle |
| `Event` | Callable/function-pointer representation |
| `exec` | Execution connection, not a stored scalar |
| `graph`, `interface`, `struct`, `enum` | Generic category restrictions preserving the concrete argument type |

A code unit is not necessarily a whole Unicode character. UTF-8 characters and UTF-16 surrogate pairs can occupy several units. Strings are character arrays, not a separate core string type.

VoidAssembly owns the built-in scalar types and their fixed representation.
A high-level declaration such as `struct half` adds the implementation API;
it does not add a payload field, wrapper allocation or another storage type.
Literals use `const x` (`const half`, `const int`, `const bool`, and so on).
The old `const_x` identifiers are not built-in types.

```voidscript
const int[2,2] table = [[1,2],[3,4]];
```
Text literals use `u8"text"` for UTF-8 and `u"text"` for UTF-16. Parsed character-array initializers include the encoded code units and a zero terminator. Numeric literal suffixes and operand validation are implemented in Source/VoidScript/Core/ASM/Validator.cpp; [the assembly instruction contract](Void-Assembly-Instructions) controls their valid uses.

## Bit fields

`bit` holds one unsigned bit and accepts `true`, `false`, `0` or `1`
as an initializer. `bit[N]` supplies a positive decimal width and accepts
a list of those literals. The first element is bit zero, and missing
elements are zero-filled.

```voidscript
bit Enabled = true;
bit[5] Flags = [true, false, 0, 1];
```
Widths up to 64 fit in one register and stores keep the low N bits. A wider
value occupies N bits in a byte buffer rounded up to the nearest byte.
For example, `bit[65]` occupies nine bytes. All `bit[N]` values support
zero-based indexed reads and writes in VoidAssembly. A store changes only
the indexed bit, which takes the low bit of the source register.

```asm
load r0, flags[0];
store r0, flags[4];
```

A reflected C++ bitfield keeps its compiler-measured bit offset and width.
`uint16_t enabled : 1` projects as `bit enabled;`, and a nine-bit field
projects as `bit[9]`. Native bitfields cannot be addressed as ordinary fields.

## pointer

`pointer` is a built-in nullable, nonowning address type. It maps to `void*` in
C++ and uses the target's pointer size in the interpreter and reflection metadata.
Its null literal is `null`. Integer and string literals are not implicit pointer
values. Copying a pointer does not copy or own the allocation it addresses; use
the memory instructions for allocation, access, copy and release.

```voidscript
pointer Data = null;
```

The compiler, standard library, generated native bindings and editor use this
same spelling. `Validation/RunPointerType.cmd` verifies VM/C++ memory operations,
reflection size and a native `void*` round trip in both optimization modes.
## Literal spellings

| Literal | Meaning |
| --- | --- |
| true, false | Boolean |
| 1sb, 1b | Signed byte / unsigned byte |
| 1s, 1us | Signed / unsigned short |
| 1i, 1u | Signed / unsigned int |
| 1l, 1ul | Signed / unsigned long |
| 1.0h, 1.0f, 1.0d | Half / float / double |
| 0x10, 0b10 | Hexadecimal / binary integer |
| u8"text", u"text" | UTF-8 / UTF-16 text |
| null | Null pointer |

An unsuffixed decimal integer resolves to int or long by range; hexadecimal can resolve to the unsigned forms when needed. An unsuffixed real uses double. Explicit suffixes do not waive range/type validation. Note the historical suffix b denotes ubyte, while sb denotes byte.

## Const, flow and references

Const restricts writes through a declaration; `&` selects reference passing. In and out describe flow. They are separate properties. A readonly copy has its own storage; a readonly reference can observe changes made through another valid mutable alias.

A mutable reference cannot bind to a literal or readonly storage. An address or reference does not extend its referent's lifetime. [Node parameters](VoidScript-Nodes#parameter-flow-and-storage) describe each combination and the remaining enforcement limits.

## Structs and enums

Struct values occupy aligned inline storage. Generated Make, Copy and Destroy follow the lifecycle requirements of their members. Copying a nested array or record is not equivalent to memcpy when it owns storage or contains graphs/Wildcards.

Normal struct extension flattens base fields while retaining declaring owners and source anchors. Cycles, invalid bases and conflicting field names are errors. Standard scalar structs reuse the VoidAssembly primitive representation without a base extension or synthetic self field.

## Graphs

A graph variable is normally an owning handle to a shared instance. The stable nullable shared slot, reference count and payload are described by [runtime layout](Runtime-Layout).

- A newly created instance starts with an owning reference.
- Retaining an existing handle increments ownership; releasing the last owner destroys the payload and clears the slot.
- A language-level value copy invokes the graph's user-defined destination Copy(source). It may create independent data or deliberately share the instance.
- Passing Graph& borrows caller storage. Passing a graph by value follows its Copy policy.
- `softref GraphName field;` is a nonowning graph field. It does not increment the graph reference count. Parameter references use `&`; softref is not a parameter modifier.

Standard graph validity checks inspect tracked lifetime information, rather than dereferencing a released payload. Event/interface entries are callable pointers; ordinary nodes and ASM members use direct calls.

## Wildcard

A template's Wildcard restriction accepts any type. A substituted concrete type is not a runtime box. Explicit Wildcard storage is a runtime value carrying type information.

Struct/enum/value contents are owned values; graph contents retain the shared graph slot. An unset Wildcard is null. A destroyed graph can invalidate its contained handle. Copy, overwrite and destruction must follow the actual stored type; raw memory operations do not supply this lifecycle.

`Array<Wildcard>` stores one Wildcard wrapper per element. The default runtime Array fallback uses this representation too; it is not one untyped buffer with a single shared element type.

## Arrays and records

`T[x,y]` is flat rectangular storage; `T[x][y]` is an array of arrays. `{Type Name,...}` is a synthetic record with named members. Their combinations, defaults, dimension capture and access rules are defined in [templates, arrays and groups](VoidScript-Templates).

Anonymous overlapping field blocks and graph property accessors are documented in
[Union storage and typed properties](VoidScript-Unions-and-Properties).
