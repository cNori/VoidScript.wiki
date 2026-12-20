# Union storage and typed properties

Structs remain data-only. A union is an anonymous field-storage block inside a
struct, not a standalone global type and not a place to declare properties.

```voidscript
struct Word
{
    union
    {
        uint Bits;
        float Number;
    }
}
```

Fields in one union block share an offset. The group takes the largest member's
size and alignment, rounded to its alignment. Ordinary fields before/after it
retain sequential layout. Multiple independent union blocks are supported.
Member names are promoted into the containing struct: `word.Bits`, not a hidden
compiler field path. Reflection reports the overlapping offsets and the Union
storage flag. The interpreter and generated C++ use the same layout.

There is no tag or active-member tracking. The programmer controls which view of
the bytes is valid. Copy preserves the storage representation. Default construction
initializes the first field of each group; other ordinary fields keep their defaults.

Initial scope: struct-owned, non-nested anonymous blocks containing fixed value
storage. References, readonly union members, member defaults, array/structural-format
members, graph/Wildcard ownership and native objects requiring lifetime callbacks
are rejected. A struct containing union storage must remain non-owning and cannot
use structural extensions yet. Initialize a union-containing value through default
construction and explicit field writes; aggregate initializer selection is not
implemented. Raw representation equality does not supply an active-member type
comparison and must not be used to infer which member is valid.

## Swizzles as properties

Swizzles can be ordinary typed properties implemented on a graph (or composed
through blueprints), rather than compiler-generated combinations of field names.
Structs do not acquire functions or implemented properties.

The working example is `Content/VE_UILayer/Blueprints/Vector2Properties.VoidScript`:
`UI.Vector2Properties` is a compile-time blueprint containing a reflected `FlaxEngine.Float2` plus XY, YX and XX properties. It injects data and accessors into the owner; it never creates a shared vector graph.
XY/YX have getters and setters; XX has only a getter. Accessors expose the existing
implicit `value` pin: output on get, input on set.

```voidscript
node pair = owner.Position.XY.get();
owner.Position.YX.set(pair.value);
```

This captures the pair before writing, so swapping components does not overwrite
a value before it is read. A getter-only property has no setter to resolve.
Property behavior is explicit user code; no swizzle names or extra storage are
inferred from arbitrary X/Y fields. These are ordinary direct accessor calls,
not events or vtable entries. Each accessor retains its property-qualified identity
through lowering, so XY.get and YX.get cannot collide.

Calls currently use explicit `.get()`/`.set(...)` nodes. This work does not introduce
C#/C++ assignment expressions or implicit setter substitution through a mutable
reference parameter. Named source-layout anchors and unrelated source are preserved.

Validation: `Validation/Union.VoidScript`, `Validation/Swizzle.VoidScript` and
focused invalid fixtures run through `Validation/Run.cmd` in the interpreter and
both generated C++ optimization modes. Editor tests cover union member scope and
getter/setter value colors.
