# Cooking and runtime chip programs

Flax cooking generates linked C++ before the native scripts build. The editor plugin
registers a synchronous handler on Flax's native cook-start delegate. Flax waits
for that handler to validate and publish the manifest before starting
CompileScriptsStep. The editor-only FinalCompiler reads the loaded VoidProjectInfo,
collects SourceFolders, resolves imports, projects native binding metadata,
and performs final C++ lowering.

Final output uses `CppOutputFolder/Cooked/Project.cpp` (or the cooker staging folder when no output folder is configured). Target compiler flags come from Flax.Build; editor `USE_EDITOR` defines are not inserted into the generated game source. Generation errors cancel cooking and remove the readiness manifest. A successful generation publishes `Cache/VoidScript/Cooked/Project.inputs` last. The manifest fingerprints settings, imported files, source folder listings, generated C++ and the plugin's compiler/runtime source. Direct non-editor builds reject missing/stale manifests and ask for another cook.

The initial integration supports Windows x64, using the active editor's native reflection ABI. Cross-platform or 32-bit cooking is rejected until matching target reflection is available. The final compiler retains host lifecycle callbacks (`main`, `Make`, `Tick`, `Draw`, `Destroy`) and `[Export]` roots, plus their dependencies. Mark additional externally invoked functions `[Export]`.

`CppGenerator::Options::EmitCookedModule` emits a static registry beside the ordinary generated C++ bodies. It is compatible with `FinalCompile` and does not export a dynamic-loader entry point. All owners share one translation unit and one set of library globals; graph contexts hold separate instances. The host chooses GraphName, or the unique library exposing `main(out int)` when GraphName is empty.

Non-editor `VoidScript.Build.cs` uses an explicit source allowlist. It links the generated project, the compiled-only VEInterpreter host, screen/input adapters and the restricted automation VM. It excludes the high-level compiler, native compiler process launcher, dynamic loader, source watcher, replacement jobs, source reflection editor and graph interpreter. `AutoReload`, runtime Compile/CompileCpp and source submission do not activate JIT in cooked games. Host callbacks currently support no arguments, one input float, or an output integer status. `ExecuteText` needs an explicit native text contract and reports an error rather than guessing a string representation. The draw-command inspection counter is unavailable in this static host.

## Restricted VASM remains available

Player automation is a separate `VoidScriptRuntime::AutomationProgram` API, not the trusted VEInterpreter graph host. See [chip programs](Chip-Programs). Cooking does not remove this interpreter or its text assembler and binary encoder/decoder. It exposes only host-bound declared scalar parameters and has no reflection/native/engine/global resolver.

## Checks

- `Validation/RunCooked.cmd`: lower and generate a static registry; run two independent graph instances and library lifecycle callbacks. The generated executable deliberately does not link VoidScriptCore.lib.
- `Validation/RunAutomation.cmd`: text/binary execution parity, canonical disassembly, malformed payload rejection, IO permissions and resumable budgets.
- A non-editor `VoidScriptTarget` build exercises the shipping allowlist and generated scripting bindings. A fixture build is distinct from an end-to-end cook of the game's sources.
