# Flax integration

The standalone core parses, resolves, lowers and executes VoidScript. Flax supplies rendering, input, editor UI, files, native bindings and build context. It remains the executable; hosted VoidScript projects are libraries with Info=0.

## VEInterpreter

Add the native VoidScript.VEInterpreter component to run a source module without a rendering surface. SourcePath selects an optional entry file; source dependencies and output settings come from loaded VoidProjectInfo. StandardLibraryPath and ApplicationLibraryPath are explicit overrides.

Compile validates and binds source. It does not execute main merely by loading it. Run a parameterless library node/ASM using Execute("Library.Function"); GetExecutableFunctions lists supported targets. The inspector provides a function list, qualified-name input and explicit Run action.

Show Source displays the submitted buffer/current file. Show Compiled Source displays the typed lowered assembly from the same execution pipeline. C++ source previews are separate actions and do not by themselves build/load a native module.

## Live compilation

| Setting | Behavior |
| --- | --- |
| Enabled=false | Generate configured C++ output; do not execute VM code or load runtime DLLs |
| Enabled=true, JustInTimeCompile=false | Compile explicitly; saved edits do not schedule live jobs |
| Enabled=true, JustInTimeCompile=true | Run the current revision while a worker prepares an unoptimized replacement; swap after the active call returns |
| PreferedCppCompile=true | Prefer current optimized native functions; compile missing native units in the background |

An edit dirties its function and dependent compiled callers. The last good revision keeps running while a replacement snapshot is parsed and its previously used functions are lowered without optional optimization. Unused bodies remain lazy. A ready revision replaces it after the active call returns. Invalid edits leave the current instance running and retain their diagnostics. Editor diagnostic compilation also skips optional optimization; final/native generation still optimizes.

Compatible state survives replacement. Native function units with unchanged bodies, dependencies and declaration/layout schema can be rebound to that state. Changed signatures/layouts conservatively invalidate native units and may require Reload. An already-started native invocation is never replayed through interpreter fallback. See [Function JIT](Function-JIT) for stages and current native dispatch limits.

The host build can compile generated C++ from a watched source directory when configured. Enabled=false does not force an engine build or move generated files into build sources.

## Native bindings and rendering

EngineBindings registers generated native metadata and embedded readonly VoidScript declarations. External events resolve through that catalogue. The C++ screen component derives from VEInterpreter and supplies the Render2D context around drawing.

ScreenHost.h exposes viewport, keyboard and drawing helpers; names such as DrawNumber are helpers in this plugin, not assertions that Flax provides that exact API. Reflection generates their source declarations and call bridges. See [Tetris](Examples-Tetris).

Native window classes, constructors and delegates can be projected into blueprint/native base declarations. The generic interpreter routes calls through reflected bridges. No UI framework or
docking shell is provided by these native declarations.

## Editor and build context

The C# editor uses generated native bindings for source services. Flax's ScriptsBuilder reports target/platform/architecture/configuration; the module build captures actual definitions/compiler arguments into project source fields. Runtime target information is available from the Compiler Targets tool.

Flax asset/editor integration uses a small managed bridge where the editor API requires C#. Native compiler/runtime code remains in the standalone core and host modules.

Windows can keep DLLs loaded in a background Flax process after closing a window. A linker file-lock error is not fixed by deleting build outputs. Save work and close the owning editor process; distinguish a responsive editor from a stale background instance.
