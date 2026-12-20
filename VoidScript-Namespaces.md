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
are emitted in namespace blocks. Existing Namespace/Using attributes are accepted
by the transitional reader; new source and generators use directives.

Native generation accepts an explicit SourceFiles/include list plus
CPPGlobalDefaultNamespaceOverride. Only C++ declarations in the global namespace
receive the override. Existing C++ namespaces keep their own names. For example,
global Rectangle maps to FlaxEngine.Rectangle while ThirdParty::Sample maps to
ThirdParty.Sample. Original C++ signatures remain the native link identity.

## File imports

`#include "path.VoidScript"` loads source, preserving each file's source positions and lexical namespace/import context. Resolve beside the importing file first, then through configured source folders and the project root. Transitive files load once, including duplicate/cyclic references.

With explicit imports, unrelated files in source folders are excluded from that compilation. Files without imports retain folder-based source selection for compatibility. Using changes name lookup; it does not load a source file by itself.
