# Standard library

Content/Standard/Standard.VoidScript is the canonical standard source. C++ supplies type metadata and the fixed instruction runtime; scalar and flow node bodies are written in VoidScript. Hosts load it once as a dependency, rather than pasting it into each source file.

Imported declarations are readonly in compilation/editor views. That policy still allows source/assembly inspection. Core maintenance edits the actual standard file; compatible saved edits participate in the host update pipeline.

## Scalar APIs

VoidAssembly defines the built-in storage types. `struct int`, `struct half`
and the other standard scalar declarations provide methods for those types.
They have the scalar's exact size and no extra `self` field.

```voidscript
struct half
{
    asm Make()
    {
        move r0, 0.0h;
        store r0, this;
        ret;
    }
}
```

A method body using `this` receives the caller's storage by reference. `Make`
is an execution node, not a pure output factory. Static `half.Make(value)` and
instance `value.Make()` calls initialize the same destination. Lowering may
retain a scalar in a register where safe, or write its memory location, including
a graph field. A whole-`this` register store is allowed only inside the matching
built-in type implementation; ordinary structs write their fields or use typed
copy. Pure instance methods receive readonly `this`.

```voidscript
local { int counter; }
int.Make(counter);
int.Assign(counter, int.Add(counter, 1));
```
The target must be writable storage of the resolved type. No hidden Type.Value.* namespace participates in lookup. Type members, including generated lifecycle operations, must be real declarations.

## Flow

FlowControl : global exposes Branch, Sequence, Trap, DebugBreak, While, ForLoop and ForLoopWithBreak without a required library prefix.

- Branch selects one declared exec output.
- Sequence captures the exec-array count and links its outputs in order.
- While reads an addressable condition before each iteration. A computed snapshot does not automatically reevaluate its source expression.
- ForLoop and ForLoopWithBreak use inclusive first/last indices, publish Index before the body, and guard the final increment. The breakable form resets its instance break flag on entry.

Callback scopes, macro expansion and preprocessing bind before instruction optimization. A loop whose condition never becomes false can run indefinitely; there is no hidden synchronous iteration budget.

## Array

The standard declaration is:

```voidscript
graph Array<T Element> : const Element[count]
```

`Array<int>` binds both T and Element to int. The graph explicitly owns private Data, Size and Capacity fields. A literal extension is the typed initializer input; base is not a guessed alias for those fields.

```voidscript
Array<int> numbers = [1,2,3];
Array<int> defaults = int[2,2];
Array<Wildcard> mixed;
```

Rectangular defaults flatten to the dimension product. `Array<>` uses the runtime Wildcard fallback; each element is a Wildcard wrapper.

| API | Purpose |
| --- | --- |
| Make, Copy, Destroy | Default/literal construction, element-aware copy and release |
| GetCount / Length, GetCapacity | Storage counts |
| LastIndex, IsValidIndex | Index queries |
| Get | Read an element value |
| Reserve | Ensure capacity |
| AddItem, InsertItem | Insert elements |
| Clear, RemoveIndex, RemoveItem | Remove live elements |
| Resize | Change live count |
| SetArrayElem | Write, optionally growing to fit |
| FindItem, ContainsItem | Search using resolved Element.Equles |

Copy keeps the destination as this: destination.Copy(source). Element lifecycle and equality calls resolve against actual concrete type members. Graph default equality compares shared identity unless overridden; struct defaults depend on their fields. Filter Array is intentionally omitted.

See [typed memory](Void-Assembly-Memory) for raw ranges and [runtime layout](Runtime-Layout) for ownership. Raw memcpy is not a language-level graph/value copy.
