# Native reflection runtime API

Standalone C++14 reflection metadata and native call bridges, generated from
libclang's compiler AST. No Flax reflection annotations are required. The runtime
uses C allocation functions and plain native storage, without `std` containers,
C# wrappers or a runtime dependency on Python/libclang.

The generator itself is native too. See [native tool commands](Native-Reflection).

A VoidScript `#include "Types.h"` or `#include <Library.hpp>` requests this generation automatically in the Flax host; see [native includes](VoidScript-Namespaces#c-and-c-includes).

## Generate and register

```powershell
Binaries/Tools/VE_Reflect.exe reflect MyTypes.h --module MyTypes --output Generated -- -IPath/To/Includes -DMY_BUILD=1
```

Use the owning translation unit's exact target, include paths, definitions,
language standard and packing options. Arguments after `--` are passed to Clang;
the default is C++14. `--root` can include additional source files/directories in
the catalogue. Pass `--libclang` or set `VE_REFLECT_LIBCLANG` if discovery fails.
Visual Studio's installed LLVM tools are discovered automatically on Windows.
Flax compiler context is captured through the module build; explicit standalone commands also accept compiler arguments.

Compile the generated `.reflect.cpp` with the reflected native implementation and
`VE_Reflect.cpp`. Generated code asserts pointer width, accessible type sizes,
alignment and public field offsets against the consuming compiler.

```cpp
#include "VE_Reflect.h"
extern "C" const VE_Reflect::Module* VE_Reflect_Get_MyTypes();
VE_Reflect::Registry registry;
// Register once before concurrent readers. Descriptors must outlive the registry.
const bool registered = registry.Register(*VE_Reflect_Get_MyTypes());
const auto* type = registry.FindType("MyNamespace::MyClass");
```

The Flax `VE_Reflect.Build.cs` adapter exposes the runtime as a native-only module.
The standalone CMake target has no engine dependency. The generated entry point
can be registered explicitly from the owning module; dynamic-library export of
that entry point is the host's responsibility.

## Metadata and access

- Record/enum/alias names, declaration kind, compiler size and alignment.
- Fields including private metadata, bit offsets, bit widths, flags and types.
- Inheritance with compiler-generated multiple/virtual-base pointer adjustment.
- Enum underlying types and exact 64-bit value bits.
- Functions, overload signatures, access, calling convention, defaults, source
  locations, cv/ref qualifiers, native function type and availability reason.

- Layered pointer/reference/array qualifiers, preserving native type spelling.
- Namespace/global-variable views in `Module.Scopes`, separate from registered
  types. Functions are indexed by their exact emitted `Signature`.

`Function.Invoke` is an unchecked typed bridge. Each argument entry points to
storage of the actual native parameter type (for references, the referenced
object). Pointer arguments use pointer cells. Member calls take the correct native
receiver as `object`. Return storage must have `ResultStorageSize` and alignment;
value results are placement-constructed there and their destruction is the
caller's responsibility. Reference results are returned in a pointer cell without
copying. Constructors placement-construct in `object`; destructors destroy it.
Exceptions propagate normally. There is no conversion, allocation or ownership
transfer in a bridge.

`NativeHandle` points to a typed function/member-pointer object; it is **not** a
cast of a member pointer to `void*`. Retrieve it only with the exact native pointer
type and matching ABI. Public fields expose native addresses; scalar bitfields
use compiler-generated read/write bridges. Const fields have no mutable address.

Private/protected members remain metadata-only unless a future explicit friend
adapter grants access. Dependent templates, deleted/variadic/internal-linkage
functions, unsupported calling conventions, inaccessible signature types and
non-POD records passed/returned by value have no invocation bridge. Inspect
`UnavailableReason`. Accessible implicit lifecycle operations are discovered through compiler witnesses. Anonymous records are skipped. Static constexpr and
volatile fields currently have metadata without address bridges. Unknown layouts
and virtual-base offsets use negative values rather than fabricated offsets.

The JSON index is a generated tooling catalogue/cache, not a VoidScript save
format. NativeBindings in the VoidScript runtime automatically matches source external
events to generated native signatures; see [external binding and native generation](Cpp-Generation#external-calls). Native projection supplies readonly VoidScript declarations for compiler/editor lookup.

## Cache and tests

The scanner caches compiler configuration, generator/runtime schema, working
directory, include environment, response-file content and included-file hashes.
Edited outputs regenerate; a failed compiler scan preserves previous outputs.
Nested response files and newly introduced headers shadowing an existing include
are not tracked: remove the module's `.cache.json` after changing those searches.

Run `Tests/VE_Reflect/Run.cmd` from the plugin. It generates a compiler fixture,
checks cache invalidation and builds/runs native ABI tests with MSVC AddressSanitizer.
Build the native generator with `Tools/BuildVEReflect.cmd` from the plugin root. The fixture covers overloads,
private layouts, reference returns, pointer/member-pointer arguments, bitfields,
multiple/virtual inheritance, constructors/destructors and registry rollback.

Compiler API reference: <https://clang.llvm.org/doxygen/group__CINDEX__TYPES.html>.

The Flax editor target was also built successfully with this module. If the build
tool links dependent DLLs concurrently before producing their import libraries,
use its `-maxConcurrency=1` option for the link verification.

The optional --include-spelling argument supplies the generated C++ header include
path (for example ../MyTypes.h for portable checked-in output). It participates
in the reflection cache identity. It does not change the header being scanned.

## VoidScript native type projection

Run Binaries/Tools/VE_Reflect.exe project Module.reflect.json --output Generated after reflection generation.
It emits Module.VoidScript, an embedded source .cpp, and a projection report with
per-signature unsupported reasons. This is generated API source, not a graph save
format. Native types are tagged NativeCppType and validated by NativeBindings.Project
against compiled metadata before lowering. Actual native record layout/trivial
storage traits are verified by the consuming compiler. Supported native constructors, lifecycle operations and concrete template projection are described in [the native tool](Native-Reflection). Unsupported signatures keep explicit reasons.

Tests/NativeProjection/Run.cmd exercises generated constructors, native record
arguments, over-aligned storage and the actual Flax demo/projection in both raw and
optimized execution. The standalone rendering test uses a matching native test API;
the Flax build separately compiles the real renderer bridges.

Generated external nodes are impure by default, including constructors. Trivial
storage does not prove that a C++ function has no side effects. Purity is an
explicit source/host contract, not inferred from the native return type.

## Include-scoped binding generation

Use the native tool's explicit-header bind command for a narrow API surface, or configure VEReflectSourceFolders for project-wide discovery. Include/allowlist filters narrow the API roots; dependency headers remain compiler context rather than automatically exposed APIs.

```powershell
Binaries/Tools/VE_Reflect.exe bind MyAPI.h MyTypes.h --module MyAPI --output Generated --cpp-global-default-namespace FlaxEngine -- -IMyIncludes
```

The global override applies only to the global C++ namespace. Existing native namespaces retain their paths. Projected constructors share their type API scope, for example FlaxEngine.Rectangle.Make. Generated namespace/using directives provide source-facing names; original C++ names and signatures remain the native link identity.

The native folder scanner records unavailable translation units and their compiler diagnostics. Implementation-only declarations remain metadata; they are not included as source into generated bridges. A scan report does not prove that every bridge compiles or that every reflected type can be constructed at runtime. See [tool commands and compiler capture](Native-Reflection).

## Runtime source reflection

ReflectionServices exposes general type/field inspection, source-record construction/parsing, staged value writes and text/file I/O. Its VoidScript events and native call catalogue are generated by Tools/GenerateRuntimeReflection.cmd using the native libclang tool. EngineBindings publishes this catalogue alongside the Flax catalogue. Asset filtering stays in the standard ScriptableAsset blueprint; see [scriptable assets](Scriptable-Assets). Raw void pointers project as pointer; dependent/native template signatures still require concrete supported bindings.
