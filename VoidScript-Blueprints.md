# Blueprints

A `blueprint` generates members in its receiving declaration. It is not a
runtime type, object, shared class or implicit struct/library wrapper. Existing
graph templates retain their current shared class storage and lifecycle rules.

```voidscript
blueprint Storage<T Element>
{
    pointer Data;
    ulong Size;
    node Make() { }
}

struct Init { int Value; }

graph Test
{
public:
    Storage<Init> Buffer;
}
```

The named declaration `Storage<Init> Buffer;` is a compile-time expansion site.
Its members are inserted into the receiving graph, equivalent to:

```voidscript
graph Test
{
public:
    pointer Storage_Init_Data_Buffer;
    ulong Storage_Init_Size_Buffer;
    node Storage_Init_Make_Buffer() { }
}
```

`Buffer.Make()` resolves to `Storage_Init_Make_Buffer()`. `Buffer.Data` resolves to
`Storage_Init_Data_Buffer`. The expansion label `Buffer` occupies no runtime
storage and cannot itself be read, returned, passed as a parameter or referenced
with `&`. A declaration with an initializer is invalid:

```voidscript
Storage<Init> Buffer = defaultValue; // error: blueprint expansions have no initializer
```

## Transparent aliases

An empty, non-templated blueprint with exactly one base is a transparent type
alias, for example `blueprint Vector2 : Float2 {}` or `blueprint Real : float {}`.
It can be used in fields and parameter types and forwards member lookup to the
underlying type. It introduces no wrapper, storage, lifecycle or distinct runtime
type identity. Cyclic aliases do not resolve. Blueprints containing members retain
the injection behavior described above.

## Blueprint bases and native C++ subclasses

A blueprint may appear in a graph's base list. Its declarations are inserted into
that graph, while the blueprint's own bases replace the generator in the runtime
base list. `base.Member(...)` statically selects the inserted base implementation
and implicitly uses the current graph receiver. A derived declaration hides base
declarations of the same name; base implementations remain separately callable.
The saved source is unchanged.

```voidscript
graph Window : FlaxEngine.Window
{
    node Make(in const FlaxEngine.CreateWindowSettings& settings)
    {
        base.Make(settings);
    }
    node Copy(in const Window& other)
    {
        base.Copy(other);
    }
    node Destroy()
    {
        base.Destroy();
    }
}
```

The native projector can emit class blueprints with an explicit native graph base.
In C++, the graph payload `Window::Data` actually derives from the native class;
its inherited native fields are not duplicated as script fields. Generated
`NativeCppConstructor(signature)` and `NativeCppCopyConstructor(signature-or-type)`
nodes construct that native base using the declared inputs. A derived Make must
call its base Make before accessing instance data. Base destruction is finalized
once with the complete graph payload, rather than calling a native destructor
twice. Native lifecycle nodes must survive script-body inlining even when their
source body is empty. `BaseImplementation` marks private compilation-view entries;
`NativeCppDestructor` identifies the native finalization declaration.

Constructor metadata distinguishes default, copy, move, converting, defaulted and
deleted declarations, while separate compiler traits report default/copy/move
constructibility and destructibility, including implicit members. Constructibility
is expression availability; move-constructible does not prove a distinct move
constructor exists. Compiler-proven implicit default/copy constructors and
accessible destructors receive explicitly labelled generated lifecycle bridges.
No parameterless overload is invented for a constructor with required parameters.

The interpreter follows the source call chain: Make runs script code, and only an
executed base.Make invokes the reflected native constructor. Without that call,
the native base remains unconstructed; native member access reports an error and
native destruction is skipped. Required constructor arguments must be explicit.
Native allocation and deletion use matching compiler-generated callbacks. Native
copy construction preserves the native class's copy semantics. Script fields
remain VM-managed rather than becoming a JIT-compiled C++ subclass.

A native lifetime policy may override allocation/deletion and observe external
native destruction. The Flax host uses its allocator, DeleteObjectNow cleanup and
ScriptingObject.Deleted notifications. Native self-deletion invalidates all graph
aliases; graph cleanup waits until active VM calls return. C++ source generation
still needs its own host ownership policy for native payload self-deletion.

## Parameters and expansion

- Template parameters use restriction/alias pairs such as `<T Element>` or `<UI.ISlot SlotType>`. Unresolved unqualified restrictions introduce synthetic types; known restrictions constrain nominally. Blueprint `<T>` remains shorthand for `<Wildcard T>`. See [templates](VoidScript-Templates).
- Fixed type parameters can use the existing categories such as `graph`,
  `struct`, `enum` and `interface`. Value parameters use the existing
  `const uint Count` form and must receive an in-range integer literal.

- A trailing type pack is written `Params...` or `Wildcard... Params`.
  Zero, one or multiple type arguments can bind to it. `Params...` forwards
  the pack to another generator/native specialization; `Params.Count` is a
  compile-time `ulong` count. Packs are blueprint-only in this revision.

- Blueprints can contain named blueprint declarations. These are expanded into
  the same receiving scope after substitution. Each named expansion has its own
  generated members. Generated field names must not collide with existing fields.

- Generated identifiers follow `Blueprint_Arguments_Member_Instance`, using
  underscores for qualified-name/type punctuation. Empty packs contribute no
  argument component. Nested expansion names incorporate their outer expansion.

- Function parameters and locals retain their names when shadowing a generated
  member; `this.Member` still names the generated member of the receiving graph.
  Ordinary comments and string literals are not treated as member references.

- Unqualified members inherit the insertion site's access. Explicit access sections
  inside the generator remain effective. Explicitly generated structs, graphs,
  interfaces and libraries retain their ordinary rules.

The prepass order is blueprints, then macros, then preprocessors, before
ordinary lowering and optimization. The blueprint prepass must traverse the
complete declaration tree, including macro definitions, before macros are
evaluated or inlined. Blueprints may generate macro nodes and macro definitions
may contain blueprint declarations. No runtime blueprint values are created.

A macro placement receives its own generated fields in the caller's graph (or
library storage for a library caller). Calling the same macro at two source sites
creates two sets of fields; invoking one site again reuses that site's fields.
The prepass prepares private, site-specific macro declarations and resolves their
blueprint members before ordinary macro expansion. It also visits nested macro
calls and blueprint definitions inside macro bodies. Subsequent VoidAssembly
storage optimization may reuse fields where lifetime and usage permit it.

Expansion runs on a separate compilation view; saved source, comments and layout remain unchanged.
An expansion adds neither a reference counter nor an extra runtime receiver.
Generated graph fields belong to each receiving graph instance. A generated
`Make`, `Copy` or `Destroy` is an ordinary generated function: declaring the
blueprint does not call it automatically. Normal node/ASM/macro flow and
inlining rules apply after declaration generation.

Invalid arity, argument category, value range, unforwarded packs, runtime-style
blueprint use, initializers, generated field collisions and recursive expansion
beyond 64 levels produce diagnostics. This revision provides declaration/token
substitution and named insertion; it does not add a general compile-time
execution VM. Existing ASM preprocessors still run in their normal phase.

## Native C++ reflection

C++ class-template families can be projected into read-only blueprints. The
Delegate generator explicitly emits a native data-mirror struct and an associated
library inside its blueprint body. These are output declarations, not implicit
runtime behavior of the blueprint:

```voidscript
namespace FlaxEngine;
blueprint Delegate<Params...>
{
    [NativeCppType("Delegate<Params...>"), NativeCppHeader("Engine/Core/Delegate.h")]
    struct Data
    {
    protected:
        long _data; // C++: volatile intptr; exact layout from native reflection
    }
    library Data
    {
        [External("C++", "Delegate<Params...>::Capacity")]
        event Capacity(in const Data& this, out int value);
    }
}

graph UIHost
{
    FlaxEngine.Delegate<float> Changed;
}
```

`UIHost.Changed.Data` names the generated native data type. Native names and
selectors are specialized using C++ type spellings. Compiler-derived layout and
ABI validation run again after generation. Each native specialization still
requires its compiler reflection entry; an unreflected native specialization
fails explicitly. Generated C++ references the original C++ specialization, and
the interpreter calls the corresponding native bridge. Nontrivial native objects
must be provided through valid native lifetime management; a blueprint does not
make raw byte initialization/copying valid for them.
