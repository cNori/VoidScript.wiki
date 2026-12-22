# Function JIT

The runtime prepares parsed/resolved declarations and storage before compiling function bodies. The editor and node tools retain the same source -> declaration/node model -> lowering pipeline; the JIT changes when a function enters lowering, not the source model.

## Stages

1. Preparation builds container layouts and callable signatures. A deferred signature is not executable VASM and cannot be exported as an empty function.
2. First entry lowers and validates that function without optional optimization. Its instruction body and bindings are cached; later calls reuse them.
3. A worker compiles the function with optimization. The runtime installs its result between invocations, preserving globals and graph payloads. Suspended or active execution cannot be replaced.
4. With `PreferedCppCompile`, eligible functions produce fully optimized native units containing the selected function and its reachable dependencies. Native compilation runs in the background. Dispatch prefers a matching loaded unit; unavailable/failed builds keep interpreted execution and reflected C++ calls available.

Each function is an independent compilation unit. Calling a function does not compile unrelated bodies. Macro/pure expansion needed to construct that function still happens during its own lowering.

## Edits and freshness

A submitted/saved edit creates a new source generation. The current revision continues running while a worker prepares the replacement. Previously entered functions and their retained callees compile without optional optimization before publication; unrelated unused functions remain lazy. This editor pass favors readiness over optimal code. Final/native builds retain their optimization passes. A native unit records semantic tokens for its root and inlined/called dependencies, plus declaration signatures, fields, namespaces/usings and layout-related schema. Body changes invalidate dependent callers; unrelated body changes can preserve an existing native unit. Schema changes invalidate conservatively.

Only results matching the latest submitted source generation and project settings may be installed. The active call finishes on its existing revision; the ready replacement is published after that call returns, before a later entry. Active or suspended continuations cannot be replaced. Failed parsing/lowering leaves the last good revision running and keeps the compilation diagnostic visible. Compatible state is taken from the running instance at the swap, not from an earlier worker snapshot. State/layout changes that cannot be migrated require Reload.

## Shared runtime storage

Native function units borrow the interpreter's actual globals and graph payloads. The optional `VE_BindFunctionState_v1` export resolves and validates global storage size/alignment when attaching or rebinding a unit. The optimized backend publishes typed addresses only after every lookup succeeds; normal execution does not resolve globals by name. Rebinding occurs between invocations, including after state migration. An unsuccessful bind leaves the previously published addresses intact. The module invocation/state API rejects use before the first successful bind. The memory allocator is shared. No graph, struct or Wildcard is copied merely to switch execution backends, and unloading a function unit does not destroy VM-owned state.

The ordinary loadable-module ABI remains separate. Explicit ahead-of-time C++ output still owns its normal globals and graph lifetimes.

## Current limits

The host's native invocation ABI supports parameterless entries, one input float/pointer, and status main with an output int. Other function signatures execute in the interpreter, whose reflected C++ bridge continues to support its existing typed signatures. Native function closures containing graph lifecycle calls or callbacks stay interpreted. Native subclasses whose physical C++ base changes receiver layout use the reflected receiver bridge; they cannot be reinterpreted as a plain VM graph payload.

Show Compiled Source exports the functions that have actually entered compilation. Explicit C++ generation can still lower the whole requested module. Automatic C++ previews show the latest selected function unit.

## Validation

Run `Validation/RunFunctionJit.cmd`. It checks lazy entry, unused invalid bodies, unoptimized replacement preparation, failed-edit fallback, exit-only publication, dependency invalidation, optimization replacement, state migration, native-first dispatch, shared scalar/struct/Wildcard/graph storage, and rebinding the same native units to a replacement instance.

## Observing actual backend selection

`runtime.status` in LLMLink exposes per-function dispatch counters for the current source revision. An increasing `nativeCalls` count proves native invocation; `nativeReady` alone only proves availability. `interpreterEntries` stops increasing after promotion, and `preservedNative` identifies an unchanged compiled unit rebound to the new state. Inlined callees run inside their parent unit and have no separate dispatch entry. Unsupported ABIs/lifecycle closures still use the documented interpreter path. Editing an inlined dependency invalidates its dependent native callers too.

Live HL Tetris validation edited only Entry.Draw: the old revision continued native execution during source preparation, unchanged Entry.Tick retained its native unit with zero interpreter entries after the swap, and Entry.Draw used 108 interpreter entries while compiling. After promotion its native calls increased from 14 to 890 while its interpreter count remained 108. Restoring the original body promoted it again without restarting play. The install log reports hybrid mode when per-function native units survive a swap.

## Native access optimization and final builds

See [C++ optimization](Cpp-Optimization.md) for receiver access proofs and the ahead-of-time output contract. `CompileCpp(true)` uses final generation: every body must already be lowered, state is owned by the generated program, and no function-JIT binder or loadable-module ABI is emitted. This generates source to link into the target; automatic Flax cooking/staging is a separate integration step.
