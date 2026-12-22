# Compiler pipeline

Editable source and executable code are separate views. Graph/source editors must feed the same parsed declarations into the compiler; neither editor should regenerate the whole document for a small edit.

## Stages

1. Tokenize and parse source while retaining trivia, lines, anchors and file identity.
2. Load dependencies and build the declaration catalogue with per-file namespaces/imports.
3. Resolve types, overloads, template restrictions, literal shapes and captured extents.
4. Expand blueprints into owning declarations. Bind node placements, macros and callbacks; expand compile-time preprocessing into concrete bodies.
5. Lower to structured typed Void Assembly with explicit owner/receiver/parameter information.
6. Resolve and validate instruction operands against the fixed ISA.
7. Optimize concrete functions and connections without changing execution/lifetime semantics.
8. Install interpreter methods or emit/build generated C++.

Blueprint fields inside macro uses belong to distinct call sites; expansion cannot accidentally merge their state. The compilation view may introduce synthetic type/lifecycle declarations while saved source remains unchanged.

## Optimization

Pure nodes may inline or reorder when dependency and observable-read rules permit. Impure exec connections preserve authored order. Jump-chain reduction, unreachable-code removal and constant/register propagation must respect labels, link continuations, external calls and aliasing.

A label used only once is not automatically a safe inline target if doing so changes exec continuation semantics. Jump, link and call have different contracts; see [assembly execution](Void-Assembly-Execution).

Ordinary optimized output retains concrete callable functions. Fully optimized output retains selected roots, exports and their dependencies; a library without roots/exports retains its callable API. See [C++ generation](Cpp-Generation).

## Jobs and diagnostics

Independent function work can run concurrently after shared type/declaration context is resolved. Source/dependency/settings revisions identify each result; obsolete background results must not replace newer code or diagnostics.

Diagnostics preserve the original file/line/column through expansion and lowering, using Visual Studio format. A generated or locationless instruction must not borrow a guessed source location. The [editor](Source-Editor) underlines only reliable current-file ranges.

## Implementation map

| Area | Source |
| --- | --- |
| Token/source tree | Source/VoidScript/Core/Text |
| Declaration/type lookup | Source/VoidScript/Core/Graph/Lookup.cpp, Core/TypeInfo.h |
| Templates/blueprints | TemplateExpander.h, NamedBlueprintExpander.inc, BlueprintBaseExpander.inc |
| High-level and exec lowering | Lowering.cpp, NodeLowering.cpp, ModuleLowering.cpp, Flow*.cpp |
| ISA validation/optimization | Source/VoidScript/Core/ASM |
| C++ emission | CppGenerator.cpp and the Cpp*.cpp emission units |
| Interpreter/runtime storage | Source/VoidScript/Core/Runtime |
| Flax scheduling/native compilation | Source/VoidScript/Host |

Paths are repository-relative; unqualified Graph filenames are under Source/VoidScript/Core/Graph.


For individual file responsibilities and current exec-flow review points, see the [source file map](Source-Map).
