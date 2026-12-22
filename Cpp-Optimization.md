# C++ optimization

The C++ backend consumes resolved VASM. Its storage access pass changes C++ expressions, not VASM instructions, register semantics, execution order or editor source anchors.

## VASM register copies

After register allocation, `ASM/RegisterCopies.cpp` forwards register aliases into their actual uses. A chain such as `add r2,r0,r1; move r3,r2; move r0,r3; store r0,this.x;` becomes a store from `r2`. Unread moves are then removed for high-level nodes, whose callable outputs are their pins. Handwritten ASM retains its observable final register bank. Forward aliases stop at control/effect boundaries; dead-copy removal uses fixed-point register liveness across label and branch successors. Unknown memory effects and reference-exposed call registers stay conservative. Scalar by-value call arguments do not expose a caller register. Source origins stay paired with the surviving instructions.

## Receiver access regions

`Core/Graph/CppStorage.cpp` identifies straight-line regions containing repeated direct scalar fields of the current graph receiver. Generated C++ resolves the checked payload at the first access and reuses a typed `Graph::Data*` for the region. It does not cache field values: writes remain visible to later loads.

Calls, labels, jumps, traps/debug hooks, memory operations, indirect/address-taking operands and stores into parameters or other storage end a region. Composite/nested graph accesses are not combined. A region never crosses a loop edge or hoists a check out of a conditional path. Functions without repeated eligible access keep their ordinary expressions.

This exposes the intended receiver identity to the native optimizer without adding `restrict`, assuming arbitrary calls are pure, or assuming a graph cannot be destroyed. `CppGenerator::Options::OptimizeStorageAccess` can disable the pass for comparison.

## JIT globals

Function units use typed global pointers bound by `VE_BindFunctionState_v1`. Attachment resolves all names and validates layouts before publishing any pointers. A failed rebind leaves the previous complete binding intact. Invocation and state enumeration reject access before successful binding. The host must bind/rebind between invocations and keep borrowed storage alive for the attached unit's lifetime.

The ordinary module and final linked paths own their globals directly and emit none of this JIT binding code.

## Final compiled output

`CppGenerator::Options::FinalCompile` explicitly requests ahead-of-time linked C++ output. It enables full dependency selection and storage optimization and rejects deferred bodies, borrowed JIT state and the dynamically loaded native-module ABI. The input must come from the full lowering pipeline, including its instruction optimization stage. `VEInterpreter::CompileCpp(true)` requests this mode; it is a generation command and does not change the active interpreter.

Generated output is compiled and linked by the target's normal C++ build. It has no runtime code compiler, function-JIT state resolver, dynamic-module entry ABI or hot-swap machinery. Runtime support for graph ownership, reflection, Wildcard and checked memory remains necessary. Automatically collecting, building and staging these units during Flax cooking is not implemented by this backend flag.

## Verification

- `Validation/RunCppStorage.cmd`: instruction-interpreter copy-chain/reference checks and before/after/final C++ execution; scalar writes, native destruction/recreation across a call, loop edges and a skipped invalid receiver. Rejects incompatible final-generation options and deferred input.
- `Validation/RunFunctionJit.cmd`: zero resolver calls during native execution, failed partial binding, successful state migration/rebind and shared graph/struct/Wildcard storage.
- `Validation/RunTetrisGame.cmd`: unoptimized/optimized interpreter and generated C++ gameplay checks.

Instruction-count differences are code-generation evidence, not measured frame-time improvements. Allocator/range checking remains unchanged in this pass.

The active-receiver lifetime regression is now checked in raw/optimized interpretation and all generated C++ variants. See [runtime lifetime boundaries](Runtime-Layout.md#destruction-during-an-active-call).

## Observed native output

With MSVC x64 `/O2`, the same generated two-field write (`X=10; Y=20`) has 17 successful-path instructions with the access pass disabled and 11 with it enabled. The repeated graph resolution is gone; validity branches drop from four to two. The comparison uses exported noinline wrappers around identical generated methods. This is a static code-size/instruction comparison, not a frame-time benchmark.

Local disassembly: `Cache/Core/Storage.Before.x64.asm` and `Cache/Core/Storage.After.x64.asm`, function `CompareChange`. Tetris's optimized Move now writes its computed `r2` directly to both coordinates without the intermediate copy chains.

Cooked builds use the editor [cooking hook](Cooking) and a static registry; player [chip programs](Chip-Programs) retain a separate parameter-only instruction VM.
