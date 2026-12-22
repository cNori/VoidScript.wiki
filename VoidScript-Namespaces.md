# Namespaces and imports

Namespaces and imports use source syntax. Attributes remain host metadata.
Both C# namespace forms are supported:

```voidscript
using FlaxEngine;
namespace UI.Components;

graph Example
{
    node Draw()
    {
        node rect = Rectangle.Make(0.0f, 0.0f, 100.0f, 40.0f);
    }
}
```

```voidscript
namespace UI
{
    using FlaxEngine;
    namespace Layout
    {
        struct Cell { int X; int Y; }
    }
}
```

A file-scoped namespace applies to that file's following declarations. Namespace
blocks can be repeated or nested; nested paths are joined to their enclosing
namespace. A file cannot mix file-scoped and block namespaces. Using directives
must precede declarations in their scope and affect that scope and its children,
not sibling scopes or other source files. A type and its API library can share a
logical name. Fully qualified names remain authoritative; local scopes precede
global and imported names. Ambiguous imports require qualification.

Parsing/generation preserves directive text, comments and line endings. Combined
compilation snapshots keep each file's lexical namespace/import metadata, so
file-scoped directives never leak into another file. Reflected C++ declarations
are emitted in namespace blocks. Namespace and import lookup uses only namespace/using directives.

Native generation accepts an explicit SourceFiles/include list plus
CPPGlobalDefaultNamespaceOverride. Only C++ declarations in the global namespace
receive the override. Existing C++ namespaces keep their own names. For example,
global Rectangle maps to FlaxEngine.Rectangle while ThirdParty::Sample maps to
ThirdParty.Sample. Original C++ signatures remain the native link identity.

## File imports

`#include "path.VoidScript"` loads source, preserving each file's source positions and lexical namespace/import context. Resolve beside the importing file first, then through configured source folders and the project root. Transitive files load once, including duplicate/cyclic references.

With explicit imports, unrelated files in source folders are excluded from that compilation. Files without imports retain folder-based source selection for compatibility. Using changes name lookup; it does not load a source file by itself.

### C and C++ includes

```voidscript
#include "Shared.VoidScript"
#include "Native/Types.h"
#include <ThirdParty/Library.hpp>
```

A quoted `.VoidScript` path imports language source. Other quoted paths and angle
includes are native headers. Quoted paths search beside the importing file first;
angle includes skip that location. Native lookup also searches the project's
native include directories and captured compiler `-I`/`/I` arguments.

The Flax host runs the native VE_Reflect tool for each resolved C/C++ header,
using VoidProjectInfo compiler options, definitions and namespace mapping. It
then compiles and loads a native reflection bridge, exposes the generated
readonly declarations, and links calls through their reflected signatures.
C linkage blocks are traversed. Header declarations still need their actual
implementations or libraries; CppLibraries/CppLinkArguments supply those inputs.

Repeated includes are resolved once per compilation. Reflection outputs and
bridge binaries live below `OutputCasheFolder/VE_Reflect/Includes`; the tool and
native compiler validate their dependency caches. A source snapshot retains its
loaded bridges while its interpreter instances use them. Failures are reported
at the include directive with the reflection/compiler diagnostic attached.

The core loader delegates native generation to its host; it never parses C/C++
text as VoidScript. Runtime bridge compilation currently uses the existing
Windows/Clang native compilation host.
