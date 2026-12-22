# Source code map

This describes the current implementation, not a guarantee that its behavior matches the language design. Paths are relative to the repository root. Header/implementation pairs share one row where they implement the same responsibility. Generated catalogues and test fixtures are grouped rather than described as handwritten compiler logic.

## Reading routes

For parsing and editing, start at `Core/Text/Tokenizer.h`, then `Source.h/.cpp`,
`Graph/Containers.h` and `Text/SourceModel.h/.cpp`. The Parser*.cpp units own
layout/token access, attributes, fields, declarations and scope parsing. SourceModel edits declarations;
it is not the compiler's semantic model.

For compilation, follow `Graph/Lookup`, `TemplateExpander`, `Lowering` and
`NodeLowering`, `ExpressionLowering` and the Flow*.cpp units, then `ASM/Program`,
`Validator` and `Optimizer`. `FlowValidation.cpp` checks authored connections and producer availability
before emission. Declaration validation rejects non-pure macros without explicit
exec inputs/outputs; classification alone is not a validity check.

For execution, start with `Runtime/ModuleInstance`, `CallBindings` and
`Interpreter`. For native output, follow `Graph/CppGenerator` and the Cpp*.cpp emission units, then
`Host/NativeCompilation`. `Host/VEInterpreter` orchestrates these
backends; it is not the instruction interpreter.

## Representations and boundaries

| Representation | Main files | What it contains |
|---|---|---|
| Editable text/source tree | `Core/Text/Source*`, `Core/Graph/Containers.h` | Tokens, trivia, lines, declaration anchors and authored declarations. |
| Node placements and connections | `Core/Graph/NodeInstance*`, `Variable.h` | Instances of declarations, pin arguments, data/exec bindings and placement metadata. |
| Compile-time expanded source | `Core/Graph/TemplateExpander.h` and blueprint fragments | Concrete substitutions and expanded members used by compilation. |
| Lowered module | `Core/Graph/Lowering.h`, `Core/ASM/Program.h` | Containers, callable signatures, receivers, slots, instructions, origins and exec entries. |
| Runtime metadata/storage | `Core/Reflection/*`, `Core/Runtime/*` | Type descriptors, live values, graph controls, memory and callable bindings. |
| Flax/editor host | `Host/*`, `VoidScriptEditor/*` | Files, project configuration, background jobs, native DLLs, windows and editor controls. |

`Core/Graph` is not just a visual graph renderer. It currently combines language declarations, resolution, expansion, lowering and C++ generation. `Core/Text/SourceBuilder` builds source declarations; `NodeDeclaration::Build()` is a different rebuilding operation. `ASM/Validator` validates assembly instructions, not the entire high-level language.

## Core utilities and types

All paths in this table start at `Source/VoidScript/`.

| File | Responsibility |
|---|---|
| `Core/Export.h` | Export/import macros for the standalone core and plugin builds. |
| `Core/VEUtils.h` | Internal string, dynamic-array, shared-object and character helper implementations used throughout the language code. |
| `Core/TypeInfo.h` | Compiler-side type kinds, qualifiers, literal types, template uses and recursive array/group format descriptions. This is not the runtime reflection descriptor. |
| `Core/Wildcard.h` | Per-use Wildcard resolution state: unbound, compile-time specialized or runtime erased. |
| `Core/StandardLibrary.h/.cpp` | Compose standard declarations with application source and provide compiler-generated/default language declarations. |
| `Diagnostic.h/.cpp` | Shared diagnostic message collection. Precise file/line attribution is supplied by the parsing/compilation caller. |

## Editable source and parsing

Directory: `Source/VoidScript/Core/Text/`.

| File | Responsibility |
|---|---|
| `Tokenizer.h` | Split text into tokens while retaining whitespace, comments, positions and line endings. |
| `Source.h` | Source document, lines and stable declaration-anchor interfaces. |
| `Source.cpp` | Public parsing/anchor rebuild facade; Parser*.cpp contains the parsing implementation. |
| `TypeFormatParser.h` | Parse complete type spellings, including template arguments, arrays, dimensions and synthetic groups. |
| `SourceImports.h` | Resolve/load source includes through host-provided file callbacks and retain dependency/file identity. |
| `SourceModel.h/.cpp` | Shared source-tree edits: create/add declarations, modify members/initializers and format field-array initializers while preserving surrounding source. |
| `SourceReader.h` | Source-reflection handles such as `VE_field`, container/library handles and `VE_SourceReflect` for inspecting/editing a parsed document. These are source handles, not live game objects. |
| `SourceBuilder.h` | Construct new fields/containers/declarations as source. Raw body text is accepted; this is not a general node-body formatter. |
| `SourceDiagnostics.h` | Translate declaration-relative positions and diagnostic text into original source-file locations. |

Formatting distinction: `Source::Generate()` preserves parsed layout. It does not prettify raw handwritten bodies. The existing explicit formatting options primarily cover array initializers.

Parser state is private to `Text/Internal/SourceParser.h`. `ParserTokens.cpp`
owns source slices/token positions; `ParserAttributes.cpp` attributes;
`ParserFields.cpp` fields/properties/parameters; `ParserDeclarations.cpp` declaration
classification; `ParserContainers.cpp` members/headers; `ParserScopes.cpp` file/body
scope checks. Their public API remains Source and SourceModel.

## Declarations, resolution and compile-time expansion

Directory: `Source/VoidScript/Core/Graph/`.

| File | Responsibility |
|---|---|
| `Containers.h` | Container/declaration classes: graphs, structs, enums, interfaces, libraries, blueprints, nodes and tags. Also execution-kind and pin-count helpers. |
| `Variable.h` | Field/parameter declarations, direction/qualifiers, defaults and initializer values. |
| `NodeInstance.h/.cpp` | Node placements, pins, bindings and links. Also implementations of node declaration rebuilding/generation and instance checks. |
| `ContainerInstances.h` | Minimal `GraphInstance`/`StructInstance` pointer-holder declarations; not a complete runtime object system. |
| `Names.h` | Qualified declaration names, namespaces, imports and enclosing-scope name helpers. |
| `Lookup.h/.cpp` | Resolve types, members, overloads, receivers, argument compatibility, restrictions and captured array extents. |
| `DeclarationValidation.h` | High-level declaration/body checks independent of final instruction emission, including concrete names/types and invalid source constructs. Not the sole validator. |
| `AttributeValidation.h` | Resolve attribute uses against `#tag` declarations; check targets, argument counts and argument types. |
| `ExternalSignature.h` | Restrictions on external-call signatures and supported binding-boundary types. |
| `ProgramEntry.h` | Collect/check program-entry declarations, selected main signature and executable/library constraints. |
| `SourceMetadata.h` | Carry semantic/native metadata and provenance across reparsing/expansion without treating source indexes as declaration identity. |
| `TemplateExpander.h` | Main compile-time expansion coordinator: template instantiation, substitution, dependent types/extents, generated declarations and blueprint expansion. |
| `BlueprintBaseExpander.inc` | Expand blueprint inheritance/base members into the owning declaration. Included by `TemplateExpander.h`. |
| `NamedBlueprintExpander.inc` | Expand a named blueprint field/use into concrete owner fields/methods and rewrite accesses. Included by `TemplateExpander.h`. |
| `MacroBlueprintPrepass.inc` | Allocate distinct blueprint-bearing macro call-site members before macro execution expansion. Included by `TemplateExpander.h`. |
| `WildcardSpecializer.h` | Generate separate specialized callable declarations for compile-time Wildcard bindings while retaining runtime-erased uses. |

`.inc` files are implementation fragments included inside another implementation/class. They are not independent translation units or public APIs.

## High-level lowering and C++ emission

Directory: `Source/VoidScript/Core/Graph/`.

| File | Responsibility |
|---|---|
| `InitializerValidation.h` | Check declaration initializer types after resolution, recurse into aggregate members and reject incompatible literals or out-of-range values before backend generation. |
| `Lowering.h` | `NodeLowerer` entry points, lowered module/container records, error-position records and compilation scheduler interface. |
| `Lowering.cpp` | Public function-lowering entry points, validation/optimization and the per-function cache scope. |
| `FunctionCompilation.cpp` | Prepare callable signatures, compile individual debug/optimized bodies, build a reachable function unit and fingerprint source/dependencies for live native reuse. |
| `CppGenerator.h` | Backend options/results, selected roots, native binding resolver and optional host lifetime policy. |
| `CppGenerator.cpp` | Public C++ generation entry point; delegates to private backend state and emission units. |

The C++ backend uses `Internal/CppBackend.h` for private state and method contracts.
Its real implementation units are:

| Unit | Responsibility |
| --- | --- |
| CppModule.cpp | Module selection, validation and final output assembly |
| CppSupport.cpp, CppTypes.cpp | Shared names/scalar helpers and target type/signature emission |
| CppAnalysis.cpp | Register/value-state analysis |
| CppStorage.cpp | Conservative straight-line checked receiver payload reuse for generated C++ |
| CppOperands.cpp, CppInstructions.cpp | Operand expressions, calls and instruction bodies |
| CppMemory.cpp, CppControlFlow.cpp | Typed memory operations and proven structured branches/loops |
| CppRecords.cpp, CppGraphLifecycle.cpp | Records, defaults and graph lifetime code |
| CppTemplates.cpp | Concrete/specialized template spelling and output |
| CppReflection.cpp | Type, field, event and callable metadata |
| CppNativeModule.cpp | Loadable native-module ABI |

Function lowering uses `Internal/LoweringBuilder.h` for per-function state:

| Unit | Responsibility |
| --- | --- |
| NodeLowering.cpp | Build a function body and emit common instructions |
| ModuleLowering.cpp | Discover declarations, schedule functions and assemble the lowered module |
| SlotBinding.cpp, OperandBinding.cpp | Function storage and final typed operand references |
| AssemblyParsing.cpp | Read/check authored ASM bodies |
| ExpressionLowering.cpp, CallInlining.cpp | Source values/calls and bound call inlining |
| FlowSyntax.cpp, FlowValidation.cpp | Authored scopes and connection/access validation |
| FlowExpansion.cpp, FlowCalls.cpp, MacroLowering.cpp | Continuations, calls/callbacks and macro/ASM expansion |
| RegisterAllocation.cpp | Assign concrete registers to lowered slots |
| AssemblyWriter.cpp | Structured assembly/module display |
| LoweringSupport.cpp | Shared diagnostic provenance and naming helpers |

These replace the old FlowLowering/FlowAccessValidation and Cpp*.inc implementation
fragments. Remaining template-expansion .inc files still belong to TemplateExpander.

## Void Assembly

Directory: `Source/VoidScript/Core/ASM/`.

| File | Responsibility |
|---|---|
| `Instructions.h/.cpp` | Fixed instruction kind/name catalogue, operand text representation, instruction parsing/generation, labels and parameter-count rules. |
| `Variable.h` | Minimal `AssemblyVariable` holder for raw text and a declared type; its own variable parsing remains a placeholder. Distinct from high-level `Graph/Variable.h`. |
| `Program.h` | Typed assembly function representation: parameters, registers/slots, call targets, callbacks, labels, exec entries/outputs and source origins. |
| `Preprocessor.h` | Expand assembly preprocessing such as `#for`, `#coppy` and `#end` before final validation/optimization. |
| `Validator.h/.cpp` | Resolve/classify instruction operands and enforce the ISA's counts, types, writable operands, register/address/range constraints and callable/label restrictions. |
| `RegisterCopies.cpp` | VASM register alias propagation and dead-copy removal with explicit private-bank rules. |
| `Optimizer.h/.cpp` | Concrete assembly optimization: links, jumps, dead code, constants, register propagation and related simplifications. |
| `Register.h` | Shared register spelling/range parsing; semantic validators retain canonical-name diagnostics. |
| `AssemblyIndex.h` | Pass-local name-to-index lookup for labels/assembly names. |
| `ControlFlow.h` | Analyze lowered assembly blocks, transfers and reachability for optimization and structured C++ generation. It does not validate authored high-level graph connections. |
| `MemoryLayout.h` | Compute resolved sizes, alignments, member offsets and managed/trivial-storage characteristics. Shared by interpreter, validation and generation. |
| `MemoryRange.h` | Parse typed memory operands/ranges and their register/constant bounds. |

## Runtime reflection ABI

Directory: `Source/VoidScript/Core/Reflection/`.

| File | Responsibility |
|---|---|
| `VE_TypeInfo.h` | Runtime type descriptors: identity, kind, layout, fields, nodes, attributes, extensions and metadata lookup. Distinct from compiler `Core/TypeInfo.h`. |
| `VE_RuntimeObject.h` | Wrapper pairing a runtime type descriptor with its storage representation. |
| `VE_Struct.h` | Inline struct/value storage wrapper. |
| `VE_Graph.h` | Graph shared-pointer/header representation and event table placement. |
| `VE_Wildcard.h` | Erased/nullable Wildcard storage representation. |
| `VE_VTable.h` | Runtime event/interface dispatch descriptors and event-table storage. Ordinary nodes remain direct calls. |

## Interpreter and live values

Directory: `Source/VoidScript/Core/Runtime/`.

| File | Responsibility |
|---|---|
| `Interpreter.h/.cpp` | Public VM contract, invocation/lifecycle facade and diagnostics; instruction work is separated below. |
| `ModuleInstance.h/.cpp` | Own a lowered module's globals, graph instances, methods and state; bind/invoke functions; connect the interpreter to metadata, lifecycle and native calls. |
| `ModuleNativeObjects.inc` | Interpreter-side reflected native subclass construction, receiver adjustment, host deletion observation and callback/native-object handling. Included by `ModuleInstance.cpp`. |
| `CallBindings.h/.cpp` | Bind assembly/native callees, parameter passing, references/results and call execution contracts. |
| `NativeBindings.h/.cpp` | Register reflected native catalogues, resolve external signatures and project native layouts/metadata into VoidScript declarations. |
| `NativeModule.h` | Versioned ABI shared by the host and a generated native DLL. Not the DLL compiler/loader. |
| `MemoryHeap.h` | Tracked allocation, deallocation, address/range checks and access to memory operations. |
| `TypeRegistry.h` | Build stable runtime descriptors/layouts for a lowered module. Descriptor lifetime belongs to the registry/module. |
| `ReflectionServices.h/.cpp` | Runtime reflection/source/asset helper API exposed to scripts; also owns text handles used at host boundaries. |
| `CompositeValue.h` | Own/manage struct/group composite storage, initialization, copying and destruction; retains managed member lifetimes. Includes cached trivial-value handling. |
| `CompositeInitializer.h` | Apply structured/default aggregate initializer values into runtime storage. |
| `FormatArray.h` | Storage and operations for recursive format-array descriptors and their elements. |
| `StateArray.h` | Host-owned fixed scalar-array state passed using real contiguous addresses. |
| `SharedGraph.h` | Stable nullable graph control slot, reference count operations, lifetime state and payload/header ownership hooks. |
| `GraphLifetime.h` | Graph reference/value lifetime operations used by interpreter/composite values. |
| `GraphObjectStorage.h` | Own generated C++ graph controls and implement prepare/make/get/retain/destroy operations. |
| `GraphPayloadStorage.h` | Allocate/finalize graph payloads: ordinary inline shared storage or separately host-owned native subclass payloads with deletion observation. |
| `WildcardValue.h` | Runtime erased value ownership, type metadata, graph handling, copy and destruction. |
| `ValueEquality.h` | Shared value equality support, including graph identity and compound values. |
| `CompiledCallbacks.h` | Module-owned compiled delegate targets, receiver control pins and revocation before module unload. |
| `Generated/RuntimeReflection.*` | Generated native reflection catalogue and VoidScript declarations for runtime services. Modify the service/generator inputs rather than treating these as handwritten logic. |

Interpreter state is private to `Runtime/Internal/InterpreterState.h`.
`InterpreterBinding.cpp` resolves operands and links programs;
`InterpreterStorage.cpp` binds cells and initializes/releases locals;
`InterpreterMemory.cpp` handles typed addresses, reads/writes and spans;
`InterpreterCalls.cpp` bridges calls and arguments; `InterpreterExecution.cpp`
executes arithmetic/control flow. `InterpreterValues.cpp` owns scalar/literal
conversion, with declarations in Internal/InterpreterValues.h.

## Project configuration and Flax runtime host

Core project settings are under `Source/VoidScript/Core/Project/`; the rest are under `Source/VoidScript/Host/`.

| File | Responsibility |
|---|---|
| `Core/Project/Settings.h/.cpp` | Read/write the source-based `VoidProjectInfo` settings schema. Project settings are compile-time data, not executed script. |
| `Host/ProjectConfiguration.h/.cpp` | Resolve active project paths/settings, source discovery, compiler options and configuration snapshots/revisions using Flax. |
| `Host/CompilationScheduler.h` | Adapt independent compiler jobs to the host's scheduling/threading facilities. |
| `Host/VEInterpreter.h/.cpp` | Generic Flax script/runtime facade: compile/reload source, choose entries, execute, source watching, JIT jobs, native preference and guarded state transfer. This is orchestration; the instruction engine is `Core/Runtime/Interpreter`. |
| `Host/NativeCompilation.h/.cpp` | Invoke the native compiler, cache binaries/dependencies, load isolated DLL instances and call their native-module ABI. |
| `Host/NativeLifetime.h` | Flax-specific native allocation/deletion and observation policy, including window close/resource cleanup. |
| `Host/EngineBindings.h/.cpp` | Assemble native reflection catalogues and resolve/project bindings used by the host compiler/interpreter. |
| `Host/Generated/FlaxRender2D.*` | Generated Flax/native bindings, source declarations, class bases, includes, layouts and invocation wrappers. The name is historical; inspect the catalogue for its actual exposed types. |
| `Host/VESourceDocument.h/.cpp` | Flax-accessible owning parsed document and operations for source reflection/editing/formatting. |
| `SourceReflection.cs` | Managed `VE_SourceReflect`/container/field wrappers around `VESourceDocument`. |
| `Host/ScreenHost.h/.cpp` | Small reflected screen/keyboard/drawing boundary used by the script examples. |
| `Host/VoidScriptScreenScript.h/.cpp` | Screen-oriented sample host wiring script updates/draw calls into Flax. Generic entry/runtime work belongs to `VEInterpreter`. |
| `Host/ContentFiles/VEContentFileProxy.h/.cpp` | Native content-file registration, type tags, templates, create/open callbacks and file/snapshot checks. |
| `VoidScriptPlugin.h/.cpp` | Runtime plugin metadata and startup/shutdown entry points. |

## Editor integration

Directory: `Source/VoidScriptEditor/`, except where shown otherwise.

| File | Responsibility |
|---|---|
| `VoidScriptEditorPlugin.h/.cpp` | Native editor plugin metadata and initialization/deinitialization entry points. |
| `VoidScriptProject.cs` | Load/create the active `.VoidProject` document from the project folder and expose its source-backed settings library. |
| `VEInterpreterEditor.cs` | Custom inspector and commands for the interpreter script, including compile/source/native controls. |
| `AssetProxys/VoidScriptProxy.cs` | Content-browser integration for VoidScript source and managed content-plugin registration/lifetime. |
| `AssetProxys/NativeContentProxy.cs` | Generic C# content-proxy adapter for registrations supplied by the native content API. |
| `AssetProxys/VoidScript.h` | Older example JSON-asset data declaration with sample fields. Not the core source AST. |
| `Tests/*.cs` | Opt-in host smoke/benchmark harnesses for native execution, content proxies and templates. They should run only when explicitly selected. |

## Text editor and IntelliSense

Directory: `Source/VoidScriptEditor/VoidScriptTextEditor/`.

| File | Responsibility |
|---|---|
| `Intelisence/VECodeTools.h/.cpp` | Native compiler/parser facade returning symbol information and side-effect-free diagnostics for editor buffers. |
| `Intelisence/CodeDocument.cs` | Managed source/line model, incremental lexical/render runs, line positions and inline hints. Editing input is handled by the text control. |
| `Intelisence/CodeLanguage.cs` | Language tokens, keywords and completion/context rules used by the editor. |
| `Intelisence/CodeScopeHighlight.cs` | Scope-sensitive semantic coloring of declarations, fields, locals, parameters and labels. |
| `Intelisence/CodeParameterHints.cs` | Callable signature/parameter hint selection and presentation data. |
| `Intelisence/CodeDiagnostic.cs` | Managed diagnostic records and Visual Studio-format location/message handling. |
| `Intelisence/CodeCompiler.cs` | Compile an immutable source snapshot and cancel queued jobs on disposal; window state and result publication belong to VoidScriptCodeWindow. |
| `Intelisence/EditorBackgroundWork.cs` | Own background snapshot jobs. Tab close cancels queued work; plugin teardown drains native calls before unload. |
| `Intelisence/CompilerTargetInfo.cs` | Flax/compiler target context exposed to editor tooling. |
| `FlaxUIBs/CodeTextBox.cs` | Main editable control: keyboard/input, caret, selection, editing and completion coordination. |
| `FlaxUIBs/CodeTextBox.View.cs` | Text rendering, visible-region culling, layout and view/zoom behavior. |
| `FlaxUIBs/CodeTextBox.MultiEdit.cs` | Multiple carets/selections and editing operations. |
| `FlaxUIBs/CodeTextBox.Diagnostics.cs` | Error underlines, diagnostic hit testing and hover display. |
| `FlaxUIBs/CodeScrollBar.cs` | Editor scrollbar control and interactions. |
| `FlaxUIBs/CompletionView.cs` | Suggestion popup, selection and completion insertion UI. |
| `FlaxUIBs/DiagnosticPanel.cs` | Bottom diagnostic list and navigation from an error to its source position. |
| `FlaxUIBs/VoidScriptCodeWindow.cs` | Source editor window, controls and document/compiler wiring. |
| `FlaxUIBs/VoidScriptSourcePicker.cs` | Source-file selection/navigation UI. |
| `FlaxUIBs/TextEditorHost.cs` | Editor window/document lifecycle, integration and recovery around the text control. |
| `FlaxUIBs/Tests/*.cs` | Opt-in text editor and reload smoke tests. |

## LLMLink

Directory: `Source/VoidScriptEditor/LLMLink/`.

| File | Responsibility |
|---|---|
| `Link.h/.cpp` | Line-based stdin/stdout protocol, packet prefixes, JSON-RPC session dispatch and host interface. |
| `Json.h` | JSON reading/writing helpers used by the link host. |
| `GeneratorHost.h/.cpp` | RPC implementation: source documents, inspection/edits, declaration/node building, graph-instance edits and lowering/generation requests. This delegates to compiler/source APIs; it is not an independent validator. |
| `Main.cpp` | Standalone LLMLink process entry, enabled by the standalone build define. |
| `Build.cmd` | Build the standalone native tool. |
| `client.py`, `*_test.py` | Optional protocol client and fixtures. They are not runtime/compiler Python dependencies. |

`source.generate` is a layout-preserving parse/generate round trip. It is not a general formatter. Using LLMLink also does not bypass incorrect semantics in the shared lowerer.

## Native C++ reflection

| File | Responsibility |
|---|---|
| `Source/VE_Reflect/VE_Reflect.h/.cpp` | Native type/function/field metadata, catalogue/lookup interfaces and invocation support. |
| `Source/VE_Reflect/Callback.h` | Revocable callback control retained by native delegates. Shared by interpreted and compiled callback adapters. |
| `Tools/VEReflect/Main.cpp` | Native reflection generator CLI: options/project settings, libclang setup, scan/project/emit orchestration. |
| `Tools/VEReflect/ClangApi.h` | Load/access the libclang C API used by the native generator. |
| `Tools/VEReflect/Scanner.h` | Inspect libclang declarations and collect C++ type/field/function/base metadata. |
| `Tools/VEReflect/Projector.h` | Project scanned C++ declarations into supported VoidScript declarations/signatures. |
| `Tools/VEReflect/Emitter.h` | Emit native metadata tables, callable adapters and generated source files. |
| `Tools/VEReflect/DelegateBindings.h` | Recognize supported delegates and generate bind-method/callback projection. |
| `Tools/VEReflect/Specializations.h` | Handle requested concrete C++ template instantiations and specialization data. |
| `Tools/VEReflect/FolderScan.h` | Discover eligible native source files, filtering generated/excluded files. |
| `Tools/VEReflect/FlaxBuildContext.h` | Read captured Flax build context and adapt arguments/includes/defines for reflection. |
| `Tools/VEReflect/Support.h` | Generator-local text, JSON, filesystem and command support utilities. |
| `Tools/VEReflect/Tests/*` | Focused reflection generator fixtures and checks. |

## Build integration and generated files

| File/pattern | Responsibility |
|---|---|
| `Source/VoidScript/VoidScript.Build.cs` | Runtime module build configuration/dependencies and generation integration. |
| `Source/VoidScriptEditor/VoidScriptEditor.Build.cs` | Editor module build configuration and dependencies. |
| `Source/VE_Reflect/VE_Reflect.Build.cs` | Native reflection module build configuration. |
| `Source/VEReflectBuildContext.Build.cs` | Capture native build arguments/defines/includes from Flax.Build for project/reflection configuration. |
| `Source/VoidScriptTarget.Build.cs`, `VoidScriptEditorTarget.Build.cs` | Runtime/editor build targets. |
| `Source/*.Gen.h/.cpp/.cs`, `Cache/Intermediate/*` | Flax-generated scripting/binding output. Do not treat these as the handwritten implementation. |
| `Tools/BuildCore.cmd` | Discover standalone core sources, build/cache one static library and track source/header changes, additions and removals. Standalone clients link it instead of copying source lists. |
| `Tools/BuildVEReflect.cmd` | Build the native reflection tool. |
| `Tools/GenerateRuntimeReflection.cmd` | Generate runtime reflection service bindings. |
| `Tools/ProjectCompiler.h` | Shared project/compiler-context support used by native tooling. |

## Where the application code and checks live

| Location | Responsibility |
|---|---|
| `Content/Standard/Standard.VoidScript` | Authored standard types, nodes, flow declarations and Array implementation. Branch/Sequence definitions are here. |
| `Content/Serialization/ScriptableAsset.VoidScript` | Script-side asset/snapshot support using runtime reflection. |
| `Validation/Language.VoidScript` | Broad language examples and behavioral cases. Expected results are shared by interpreter/C++ runners; see Validation for the current legacy macro fixture limitation. |
| `Validation/Runner.cpp`, `Cases.h`, `NativeChecks.inl` | Run/check language behavior in the interpreter and generated C++. |
| `Validation/Invalid/`, `InvalidCases.h` | Invalid source fixtures and their expected rejection phase/message. |
| `Validation/CompiledCallbacks.cpp` | Generic compiled callback revocation and host-owned graph payload lifetime. |
| `Validation/Run*.cmd` | Reproducible validation entry points. |
| `Cache/` | Disposable compiler/build/test output and local helper scripts; not the source of truth. |
| `wiki/` | Language/design/implementation documentation. Treat disagreements with source/tests as review issues rather than assuming either side is automatically correct. |

`Host/NativeHeaderImports.cpp` resolves a native include through VE_Reflect, builds its cached bridge and retains its registry with the importing source. `Host/NativeCompilation.cpp` provides the shared compiler/cache and library loading implementation.
