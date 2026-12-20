# VoidScript

VoidScript is a typed language and source representation for visual graphs. Source layout, comments and attributes remain available to editors; compilation operates on a separate resolved view. The executable backends currently are the interpreter and generated C++. Direct x86, WebAssembly and GPU emission remain target designs.

## Declarations

| Declaration | Purpose |
| --- | --- |
| `library` | Static nodes, events and global fields; no library instance |
| `graph` | Shared, reference-counted instance with fields and callable members |
| `struct` | Inline value data, with compiler-generated lifecycle operations; literal-backed standard structs also expose their scalar API |
| `enum` | Named values restricted to supported core value representations |
| `interface` | Contract containing event/function-pointer members |
| `blueprint` | Compile-time generator inserting fields and nodes into its owner; no runtime blueprint object |

```voidscript
namespace Example;

struct Point
{
    int X;
    int Y;
}

graph Counter
{
private:
    int Value = 0;
public:
    node Make() { int.Assign(Value, 0); }
    node Copy(in const Counter& source) { int.Assign(Value, source.Value); }
    node Destroy() { }
    node Tick() { int.Assign(Value, int.Add(Value, 1)); }
}

library Tools : global
{
    node Reset(in int& target) { int.Assign(target, 0); }
}
```

Access uses sections such as `public:`, `private:`, `internal:` and `protected:`. C# declaration prefixes such as `public enum Name` are not the access syntax.

## Fields, properties and nodes

Fields use `Type name` with an optional initializer. `=` introduces a field, default, local or named node placement. General C#/C++ assignment and arithmetic expressions are not implemented: call `int.Assign`, `int.Add` and the corresponding declared type nodes.

Graph properties contain get/set node declarations. Reads and writes must resolve through their declared accessors. Getter results are writable only when their reference and const contract permits it. Structs contain data fields; ordinary user methods belong in graphs, libraries or generated APIs.

Nodes use `node`, `asm`, `macro` or `event`. A graph call needs an instance. Inside its own graph, a node may use the current `this`; a library is not an implicit singleton graph.

## Construction and inheritance

Graphs define Make, destination Copy(source), and Destroy. Struct lifecycle nodes are compiler-generated from their fields. Graph fields begin with null handles until constructed. Handle retention and a user-defined Copy call are different operations; see [types and lifetime](VoidScript-Types).

A base follows `:`. Ordinary graph/interface inheritance, literal-backed extensions and blueprint inheritance have different storage behavior. `base.Member(...)` selects the inherited implementation with the current receiver. Blueprint fields and nodes expand into the receiving declaration; they do not allocate another runtime object.

See [templates and extensions](VoidScript-Templates) and [blueprints](VoidScript-Blueprints).

## Source files and entry points

Use `.VoidScript` for high-level source. Namespaces and using directives provide logical name lookup; `#include "File.VoidScript"` imports a file. These are separate mechanisms.

Flax hosts libraries: loading or compiling one does not execute main. Explicitly run a library function through VEInterpreter.Execute. Standalone executable projects may select one `[ProgramEnttry]` global library with `node|asm main(out int errorcode)`; multiple entries are an error. See [C++ generation](Cpp-Generation).

[Nodes and execution](VoidScript-Nodes) define connections and call semantics. [Void Assembly](Void-Assembly) defines the low-level instruction language inside ASM nodes.
