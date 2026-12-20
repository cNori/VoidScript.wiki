# Native VE_Reflect tool

`VE_Reflect` is a standalone C++14 executable that calls libclang's C API directly.
Generation does not invoke Python, a managed runtime, or a compiler subprocess.
The resulting application/runtime modules do not depend on libclang either.
The tool uses the existing private utility string/array implementation, not std
containers. Only the libclang shared library is loaded dynamically.

Build from the plugin root:

```powershell
Tools/BuildVEReflect.cmd
```

The executable is `Binaries/Tools/VE_Reflect.exe`. Visual Studio's x64 libclang is
found automatically. `--libclang PATH` or `VE_REFLECT_LIBCLANG` can select another
installation. On POSIX, `sh Tools/BuildVEReflect.sh` builds the same source with
`c++`; that platform build is provided but has not been exercised on this Windows
machine. The standalone CMake project under `Source/VE_Reflect` also provides a
`VE_ReflectTool` target. No LLVM C++ ABI or libclang import library is required.

```powershell
# Metadata and typed raw native bridges.
Binaries/Tools/VE_Reflect.exe reflect MyTypes.h --module MyTypes --output Generated -- -IMyIncludes -DMY_BUILD=1

# Also generate readonly VoidScript declarations and the embedded source export.
Binaries/Tools/VE_Reflect.exe bind MyAPI.h MyTypes.h --module MyAPI --output Generated --cpp-global-default-namespace MyEngine --instance-methods -- -IMyIncludes

# Compiler-resolved class templates and native graph blueprint bases.
Binaries/Tools/VE_Reflect.exe bind MyAPI.h --module MyAPI --output Generated --instance-methods --instantiate "Signal<int>" --native-class NativeWindow=Window

# Regenerate the current Flax host profile explicitly.
Binaries/Tools/VE_Reflect.exe bind

# Read the existing named generation settings without a Python loader.
Binaries/Tools/VE_Reflect.exe bind --print-settings
```

`bind` with no headers, no-argument invocation, and the compatibility alias
`host-bindings` read the discovered `.VoidProject` source descriptor. The shared
VoidScript parser reads `library VoidProjectInfo` and its const fields; there is no
hard-coded Flax generation profile or JSON project loader. Explicit `--project`
selects another descriptor. [Project schema and fields](Projects).
Explicit-header `bind`/`reflect` commands remain available for standalone libraries.
Compiler flags must match the consuming C++ build.

The tool retains private/protected fields as layout metadata, with no illegal
accessors; emits exact typed free/member-function handles; handles cv/ref returns,
bit fields and public MI/virtual-base casts; asks Clang about accessible implicit
lifecycle operations; and uses compiler witnesses for concrete template methods.
Unsupported operations keep explicit reasons in metadata/reports. No imaginary
call targets or runtime adapters are added to the language.

`--lifetime-policy QualifiedName --lifetime-header Header.h` selects the native
allocation/deletion/observation policy. Without a policy, C++14 over-aligned types
keep their metadata and placement invocation, but allocation factories require
aligned-new support from the consuming C++ standard. `--metadata-only-field PATTERN`
retains a field without address/read/write bridges when its symbol is not exported.
The Flax profile uses this for `CreateWindowSettings::TypeInitializer`.

Additional actions:

- `project Module.reflect.json --output Generated`: project existing metadata.
- `emit Module.reflect.json --output Generated --metadata-only`: emit independent
  inspection descriptors with no native invokers, accessors or allocation/deletion.

- `--registrations Name`: emit `Name.bindings.h/.cpp` registrations for ordinary
  functions. `--registration-namespace` and `--registration-api` configure the C++
  wrapper. Construction/destruction remain explicit host lifetime operations.

- `--include PATTERN`: narrow root-header selection; never widen into dependencies.
- `--include-root PATH`: supply a compiler include root and emit portable includes.

Cache keys cover the native tool binary, compiler version, target/flags, roots,
projection/lifetime settings and include environment. Transitive headers and
response files are content checked; modified/missing outputs invalidate the cache.
`--force` bypasses reuse. Native diagnostics are reported with a nonzero exit code.
Generated metadata/report JSON is an interchange/cache format, not a script save file.

Verification entry points contain no Python generation commands:

- `Tests/NativeReflect/Run.cmd`: real layout and bridge execution with ASan.
- `Tests/NativeReflect/CacheTest.ps1`: cache behavior, failed-scan preservation,
  compiler/dependency invalidation and Unicode/spaced paths.

- `Tests/DelegateProjection/Run.cmd`: concrete template/pack discovery and native
  blueprint execution through interpreter and generated C++.

- `Tests/NativeClassInheritance/Run.cmd`: reflected native constructors, copying,
  base calls, deletion observation and generated C++ subclasses.

- `Tests/WindowProjection/CheckHostBindings.cmd ENGINE_ROOT`: actual Flax headers.

Historical Python generators are kept only under `Tests/Reference/Legacy/PythonReflect`.
There is no automatic generator invocation in the Flax module build.
## Compiler context supplied by Flax

The VoidScript module exports its resolved compile task in
`SetupEnvironment(BuildOptions)`, after Flax merges dependency definitions and
include paths. `Source/VEReflectBuildContext.Build.cs` records the task produced
by the selected `Toolchain.CompileCppFiles` API in an isolated task graph. It
never executes that graph or automatically runs binding generation. This
preserves the selected compiler, standard, ABI options, target/configuration,
system headers, module headers and all `/D` definitions from Flax itself.

The selected module's .Build.cs captures the resolved Flax compiler task
after dependency definitions and include paths are merged. It invokes only
capture-build-context, not a reflection scan or native compilation.

The native source parser updates two fields in VoidProjectInfo:

    const char[,] Defines = [
        "PLATFORM_WIN32",
        "WINVER 0x0A00"
    ];
    const char[,] CompilerArguments = [
        "--target=x86_64-pc-windows-msvc",
        "-std=c++14"
    ];

Bare names represent flag definitions; replacement text follows the first
space. Settings readers convert these strings to the compiler's -DNAME=value
form. Existing name/value pairs remain readable for compatibility. Capture
refreshes both fields from the selected target, preserves surrounding source
layout, and does not rewrite unchanged files. Additional one-off reflection
arguments can be supplied after --.

There is no VEReflectBuildContext project setting dependency. The complete
native task remains diagnostic/intermediate data at
Cache/VE_Reflect/Build/<target>/<platform>/<architecture>/<configuration>/<module>/compile.json.
An explicit --flax-build-context option remains available for standalone tools
and tests. Changed task or descriptor contents invalidate the capture stamp.

MSVC options are converted to equivalent Clang parsing/runtime options.
Definitions, include paths, target, C++ standard, exceptions, RTTI, runtime
library and SIMD flags are retained. Native object/debug/PCH artifacts and
MSVC-only diagnostic tuning are removed; forced includes use the original
source header instead of a binary PCH. Unrecognized MSVC semantic options and
unexpanded response files report an error rather than silently dropping them.

VEReflectSourceFolders scans existing folders recursively for C++ headers
and implementation files. Generated, cache, binary, obj and bin directories,
plus .Gen.* and .Generated.* files, are excluded. Engine location is inferred
from Flax's captured source include root. Module names default to the project
descriptor name. Old source-file/include-folder/per-type project settings no
longer control normal folder reflection.

Files are parsed independently. Unavailable translation units retain their
diagnostics in unavailable_sources; implementation-only declarations remain
metadata and are not included into generated native bridges. Accessible
supported structs and enums are projected even if no function references them.

Reflection-owned temporary files are grouped beneath Cache/VE_Reflect/:
Tool, Build, FullReflection, FolderProbe and FlaxContextTests.
Required generated binding compilation sources retain their configured output
folder. Missing optional script SourceFolders and reflection folders are
silently skipped; relative paths resolve from the project descriptor folder.

Run Tools/VEReflect/Tests/RunContext.cmd after building the module and native
tool. It covers compiler quoting, flag translation, inherited layout/defines,
source-backed capture without JSON settings, unchanged comments/spacing,
idempotent writes, cache invalidation, full-source discovery and emitted C++
compilation. The real Windows/MSVC x64 path is tested; other targets need
platform-specific validation.

## Native enums

Referenced C++ enum definitions are generated as VoidScript enums even when their headers are dependencies outside the selected scan roots. The declaration preserves its native namespace, integer underlying type, member values and aliases, and carries NativeCppType/NativeCppHeader metadata. Native calls require the exact projected enum identity and layout; a same-sized integer or unrelated enum is rejected.

Qualified constants such as `FlaxEngine.MouseButton.Left`, enum fields, return values and reference parameters use the same type through lowering, the interpreter and generated C++. Registers hold the enum's underlying integer representation. Native C++ storage retains the actual enum type.

Run `Validation/RunNativeEnums.cmd` for focused headless regression checks in raw and optimized modes.