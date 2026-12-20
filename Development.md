# Development and validation

## Repository map

| Directory | Responsibility |
| --- | --- |
| Source/VoidScript/Core | Standalone language, source model, type resolution, lowering and runtime |
| Source/VoidScript/Host | Flax/native execution, project settings, screen and file adapters |
| Source/VE_Reflect | Standalone native reflection metadata/runtime |
| Tools/VEReflect | Native libclang generator |
| Source/VoidScriptEditor | Managed/native editor integration and LLMLink |
| Content/Standard | Canonical standard source library |
| Content/VE_UILayer | UI bootstrap source and prototypes |
| Content/Examples | Authored maintained examples |
| Validation | Distributed valid/invalid language fixtures and parity runner |
| wiki | Maintained documentation source |
| Cache, Binaries, Logs | Generated/local artifacts |

Keep one owning wiki page per contract. The root README is only an entry point. Do not copy evolving language rules into directory READMEs. Generated examples and one-machine benchmark logs are not specifications.

## Build

On Windows, use installed Flax.Build with the actual project/target/platform/architecture/configuration. The module captures compiler context into the source project descriptor. Use Tools/BuildVEReflect.cmd to build the standalone native reflection tool. Reflection does not require Python.

The host requires generated native binding translation units and their embedded source exports to be linked. Regenerate through VE_Reflect when reflected inputs change; do not manually stub missing exported entry points.

## Validation entry points

Run commands from the plugin root, with the appropriate installed C++/.NET/Flax toolchain.

| Area | Command / location |
| --- | --- |
| Maintained language behavior suite | Validation/Run.cmd; see [validation](Validation) |
| Compiler context and project capture | Tools/VEReflect/Tests/RunContext.cmd |
| Editor lexical/completion rules | dotnet run --project Tools/EditorSyntaxTests/EditorSyntaxTests.csproj -c Release |
| Literal shapes, templates, blueprint bases | Tests/LiteralShapes/Run.cmd |
| Array lifecycle and native parity | Tests/ArrayTemplates/Run.cmd |
| Runtime ABI/layout | Tests/RuntimeLayout/Run.cmd |
| Native reflection and callbacks | Tests/NativeReflect/Run.cmd, Tests/DelegateProjection/Run.cmd, Tests/NativeCallbacks/Run.cmd |
| Source tools | Tests/SourceModel/Run.cmd |
| Tetris | Tests/HLTetris/Run.cmd, Tests/ScreenTetris/Run.cmd |
| Live source editor | Source/VoidScriptEditor/VoidScriptTextEditor/FlaxUIBs/Tests/RunHost.ps1 |
| Flax VM/native template parity | Tools/Diagnostics/RunTemplateRuntime.ps1 |

Tests and PowerShell scripts are currently ignored by this checkout's .gitignore. The table documents local entry points, not a claim that every fixture is distributed. Platform claims should identify the tested target; current native integration coverage is Windows x64/MSVC ABI.

Inspect process exit status and diagnostics, and run generated native executables. Successfully emitting C++ text is not a native execution test. Retain source-to-diagnostic provenance and compare VM/native behavior where both backends implement the feature.

## Boundaries for future cleanup

Keep parser/source anchors, semantic resolution, compile-time expansion, ISA validation, optimization and host behavior distinct. No backend-only helper name should silently become a source node. Native calls must resolve real declarations. UI changes must preserve source layout and use the shared reader/builder.

This consolidation changes documentation organization. Larger implementation refactors should preserve these boundaries and have focused parity checks.

## Designer runtime checks

`Validation/RunCompiledCallbacks.cmd` checks callback revocation, host-owned
payload deletion, nullable graph slots and destruction exactly once. The opt-in
`VOID_SCRIPT_UI_ASSET_TEST` editor check creates a temporary `.VEUIBlueprint`,
opens its actual content proxy, requires `UsingNative`, and closes through its
command file. Run only one editor process and remove any verified shutdown ghost.

`Validation/UIRuntime/DesignerPerf.cpp` invokes the real designer with headless
render stubs. On the Windows x64 optimized interpreter, POD layout/copy caching
reduced the measured warm frame from about 4,040 ms to 9–10 ms (grid alone from
3,328 ms to 5 ms). These are headless CPU timings, not live render FPS. Managed
values, graph handles and Wildcards retain their lifecycle operations.

Validation/RunInitializerFormat.cmd checks initializer shapes, scalar/array mismatches, literal element kinds, inferred dimensions and the current project descriptor without launching Flax Editor.

Validation/RunInitializerTypes.cmd checks initializer type compatibility and literal ranges in raw and optimized lowering, both with and without the real standard library. It does not launch Flax Editor.

Validation/RunExecFlow.cmd checks node pin direction/existence, producer availability, exec connections and macro scope isolation. Valid flow cases execute in raw/optimized interpreter and compiled C++.
