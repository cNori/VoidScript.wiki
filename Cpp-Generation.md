# C++ generation, programs and exports

Source files use `.VoidScript`. Lowered textual assembly uses `.VoidAssembly`
or `.VoidScriptAssembly`. The current implementations are the standalone
interpreter and C++ generator. Native assembly, WebAssembly and GPU emission
are target designs, not completed backends.

A program has exactly one marked global library:

```cpp
[ProgramEnttry]
library Entry : global
{
    node main(out int errorcode)
    {
        int.Assign(errorcode, 0);
    }
}
```

`ProgramEnttry` is the attribute's current spelling. Only `node main(out int
errorcode)` or its `asm` equivalent is accepted. It has one mutable, nonreference
int output, no other parameters, no overloads and no pure/const/async/cpu/gpu
modifier. The output's name does not affect its signature. An event or macro
cannot be the entry. No marker means a library; a graph method called `main` is
an ordinary method and is not started implicitly.

`[Export]` on a callable, library or graph retains its callable API in fully
optimized output; container export applies to its members. Native output marks
exports for visibility, but does not imply `extern "C"` or a stable C ABI.
Ordinary optimization keeps all concrete functions. Full optimization retains
program entry, exports, explicit roots and dependencies; a library with no
exports or roots retains its concrete callable API.

The C++ generator normally emits an OS `int main()` for a marked program.
Embedders can set `CppGenerator::Options::EmitProgramMain=false` and call its
exported entry themselves. This changes the wrapper, not entry validation or
function reachability. Library fields become independent globals named
`<library>_<field>`; no synthetic library object is allocated.

## Generated objects

A graph has a native-facing struct with its payload and methods, backed by `VE_RuntimeObject<VE_Graph<Data>>`. Struct values use inline data; Wildcards and graphs use the same runtime classes as the interpreter. Type metadata belongs to the module registry. See [runtime layout](Runtime-Layout), which takes precedence over historical generated listings.

Ordinary node/ASM members use direct calls. Events are callable pointer values; interface dispatch uses event-table entries. A native reflected graph base produces a real C++ subclass payload, with explicit base construction/copy/finalization through generated native declarations.

Library fields become globals; there is no synthetic library singleton object. Graph method calls require a real receiver. A library calling GraphType.Tick(...) cannot obtain an implicit game instance.

## External calls

An external event must bind to actual reflected native metadata. An explicit C++ signature disambiguates a target but does not permit guessed conversions. Arrays, unresolved template extents, exec and Wildcard are not general external-call ABI contracts; use concrete supported records or MemoryAddress/count inputs.

Native template declarations require reflection-supported concrete instantiation. They do not become unconstrained external VoidScript templates. See [native reflection](Native-Reflection).

## Preview versus execution

Compile C++ / Compile C++ Fully generate source previews. Actual native compilation/loading is controlled by project settings and the runtime host. A source preview is not proof that a native DLL compiled or loaded.

The host prepares an interpreter fallback, prefers matching cached code when requested, and builds cold modules in the background. Matching ABI and safe state transfer are required before promotion. See [project settings](Projects) and [Flax integration](Flax-Integration).

Native delegate bindings retain their VoidScript callback targets during full
optimization. Compiled modules own revocable callback contexts; graph callbacks
borrow the receiver control rather than invoking user Copy. Destroyed receivers
and unloaded modules leave inert delegates.

The UI asset host calls `VEInterpreter.PrepareNative()` before its first explicit
entry. With `PreferedCppCompile`, it compiles or loads matching C++ before creating
the window, retaining the interpreter on failure. Existing managed window state
is not migrated between backends after construction. Generic live compilation
still uses the guarded background-promotion path.

Hosts can supply `CppGenerator::Options::NativeLifetimePolicy` and
`NativeLifetimeHeader` for generated native subclasses. Such payloads use the
host's allocation, destruction and deletion observation independently of the
stable graph header. Flax uses `VoidScriptHost::NativeLifetime`, including window
close/resource release before object deletion.