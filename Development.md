# Development

Start with the [source map](Source-Map) for file responsibilities and the
[compiler pipeline](Compiler) for stage boundaries. Language rules live in the
VoidScript and Void Assembly sections; this page covers repository maintenance.

## Repository ownership

| Location | Responsibility |
| --- | --- |
| Source/VoidScript/Core | Standalone parser, declarations, resolution, lowering, ISA and runtime |
| Source/VoidScript/Host | Flax project configuration, native compilation and execution adapters |
| Source/VE_Reflect | Native reflection metadata and invocation ABI |
| Source/VoidScriptEditor | Editor integration, source editor and LLMLink |
| Tools/VEReflect | Standalone libclang reflection generator |
| Content/Standard | Core standard library |
| Content/Serialization | Optional reflection-based serialization and its custom tag schemas |
| Content/Examples | Authored examples |
| Validation | Distributed behavior fixtures and runners |
| wiki | Maintained documentation source |
| Cache, Binaries, Logs | Local generated output |

The root README is a navigation page. Keep each language/runtime contract in one
wiki page. Historical generated listings, benchmark logs and directory READMEs
must not become competing specifications.

## Build

Use the installed engine selected for the project. From the plugin root, with
FLAX_ENGINE pointing at that engine directory:

```powershell
& "$env:FLAX_ENGINE/Binaries/Tools/Flax.Build.exe" -build `
    "-project=$PWD/VoidScript.flaxproj" -buildtargets=VoidScriptEditorTarget `
    -platform=Windows -arch=x64 -configuration=Development -maxConcurrency=1
```

This builds without starting an editor. Do not start extra editors to verify a
source cleanup. A locked DLL requires checking its owning process before taking
any action on that process.

Generated binding folders are local outputs and are not tracked by Git. On a
clean checkout, build the reflection tool with `Tools/BuildVEReflect.cmd`, then
run `Tools/GenerateRuntimeReflection.cmd`. The tool can bootstrap without its
own generated catalogue. Generate the selected engine's host catalogue before
building the plugin: the current host expects module `FlaxRender2D` under
`Source/VoidScript/Host/Generated`. See [native reflection](Native-Reflection)
for generator inputs and compiler context. Regenerate after reflected APIs change.
These are native C++ tools; Python is not a generator dependency.

## C++ maintenance

The root `.clang-format` defines the handwritten C++ style: four spaces, Allman
braces, expanded control flow, a 120-column limit and preserved include order.
Macro definitions retain their explicit layout; libclang API tables keep one entry
per line.
Format the file being edited, for example:

```text
clang-format -i Source/VoidScript/Core/Graph/Lookup.cpp
```

A formatting pass must preserve tokens, string literals, preprocessing and include
order. Public API spellings are not renamed as a formatting operation. Generated
bindings and embedded output source are edited through their generators, not by
hand. The remaining template-expansion `.inc` files are implementation fragments owned by
TemplateExpander; lowering, C++ emission and interpreter behavior use real .cpp
units with private state headers. See the source map for ownership.

Keep source editing, semantic checks, expansion, lowering, ISA validation,
optimization and host execution distinct. Backend helpers must not become hidden
source nodes. Native calls resolve actual declarations.

## Standalone core build

`Tools/BuildCore.cmd Cache/Core/Debug Debug` builds the host-independent core once as
`VoidScriptCore.lib`. Standalone tools and validation runners link that library. Release tools use
`Cache/Core/Release` with the Release argument, retaining their previous /O2
setting; debug validation retains /Od.
The helper discovers source units by directory, keeps exact object inputs, and
invalidates the cache for changed headers/sources or a changed file list. Flax
continues to discover the same .cpp units through its own module build.

## Verification

Use existing checks appropriate to a change. A readability-only pass needs the
build and representative existing behavior coverage; it does not need new test
frameworks or fixtures mirroring formatting.

| Area | Distributed entry point |
| --- | --- |
| Language round-trip and interpreter/C++ parity | Validation/Run.cmd |
| Exec connections and data availability | Validation/RunExecFlow.cmd |
| Literal shapes and initializer types | Validation/RunInitializerFormat.cmd, Validation/RunInitializerTypes.cmd |
| Pointer ABI and memory operations | Validation/RunPointerType.cmd |
| Native enum projection | Validation/RunNativeEnums.cmd |
| Captured compiler context and project formatting | Tools/VEReflect/Tests/RunContext.cmd |
| Source editor syntax, completion and worker lifetime | dotnet run --project Tools/EditorSyntaxTests/EditorSyntaxTests.csproj -c Release |
| Standalone source/RPC host | Source/VoidScriptEditor/LLMLink/Build.cmd |

The [validation page](Validation) owns fixture expectations and failure behavior.
The former UI-specific fixtures and designer were removed with the UI framework.
Generic callback lifetime checks remain in Validation/CompiledCallbacks.cpp.

`Tests/` is ignored local reference material. References to it describe earlier
investigations, not checks guaranteed to exist after cloning. Optional live
editor scripts are also local unless explicitly tracked. Do not advertise a local
fixture as required build infrastructure.

Generated C++ must be compiled and executed when a change affects its behavior.
Emission alone is not native execution coverage. Preserve exact diagnostic
provenance and compare interpreter/native results for shared features.
