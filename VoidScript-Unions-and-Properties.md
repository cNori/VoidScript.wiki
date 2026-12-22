# Union storage and typed properties

Structs may contain fields, ordinary node/ASM functions, function-pointer events
and properties. They have value storage and no virtual method table. A union is
an anonymous field-storage block inside a struct, not a standalone global type
and not a place to declare functions or properties.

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
Struct methods use an explicit first `in Type& this` parameter (or
`in const Type& this` for readonly access). Instance calls supply that reference.
Struct property accessors that use `this` receive the reference automatically;
getter receivers are readonly and setter receivers are mutable. A body with no
receiver access can expose a static value. No shared graph is allocated.

The working example is `Validation/Swizzle.VoidScript`:
`ValidationMath.Vector2Properties` is a compile-time blueprint containing a plain `ValidationMath.Vector2` value plus XY, YX and XX properties. It injects data and accessors into the owner; it never creates a shared vector graph.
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

Implemented properties contain node bodies, similar to a named blueprint
expansion. `get;` and `set;` are interface signatures only. Outside an interface,
a getter must have a body containing code; empty or comment-only getters are
rejected, including getters annotated `[External(...)]`. An External annotation
on an implemented accessor records the native mapping and does not bypass its
body. Generated bindings declare a visible native read node and call it from the
getter, followed by an Assign or Copy node that produces `value`.
