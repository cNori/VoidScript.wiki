# Nodes and execution

Node declarations use:

```
<optional:[Attribute]> <node|event|macro|asm> <name>(<optional:[Attribute]> <in|out> <optional:const> <format-type><optional:&> <paramname><optional: = defaultvalue>, ...) <optional: const> <optional: pure>
```

## const

`const` on a value or parameter makes access through that declaration readonly.
It does not specify whether storage is a copy or a reference, does not remove
runtime storage, and does not imply compile-time evaluation. `&` independently
selects reference semantics; see [parameter flow and storage](#parameter-flow-and-storage).

The trailing function qualifier `const` is a separate restriction: the function
must not write graph, struct or global state through its execution context.
Full compiler enforcement of that function-level restriction remains incomplete.
This implementation limitation does not make parameter `const` an optional hint.

## pure

The `pure` modifier marks a function as pure:

- it does not execute by itself
- implicit `in exec` and `out exec then` are stripped
- it cannot modify variables

`pure` functions are limited by design.

`pure` may be applied to macro nodes, but macros marked as pure cannot have exec type as in or out.

## Node Types

- **macro** — copy/paste graph expansion
- **event** — function pointer with no body
- **node** — normal function
- **asm** — Void Assembly core node

## Node instance scope

A named placement (`node cell = Block(...)`) belongs to its enclosing callback or node-body scope. Disjoint callback scopes may reuse the same name: each `cell.value` or `cell.then` resolves to the instance visible in that scope. An instance declared in an outer scope remains visible in nested callbacks; names from sibling or completed inner scopes do not leak outward.

Duplicate instance names in the same scope, or redeclarations overlapping an enclosing instance name, remain errors. This check is separate from execution-order validation: a visible node must still execute before an impure output is read.

## Recursive Functions

Recursive functions are not allowed.

Registers belong to node instances. Inlining shares registers with the parent; recursive source calls are not supported.

Recursion may only exist in external/native calls.

## Parameters

Parameter syntax is:

```text
[attributes] in|out [const] FormatType[&] name [= default]
```

The order is direction, optional `const`, complete format type, optional `&`,
parameter name, and optional default. FormatType includes the recursive array/group
format described in [templates and shapes](VoidScript-Templates); `[&]` in this grammar denotes an optional reference marker. Defaults may be declared for inputs
or outputs; they do not change flow, mutability or passing mode.

Formats preserve the const/reference requirements of their resolved storage.
The scalar table below does not redefine array/group layout or ownership. Graph-handle ownership and native
pointer representation are also separate from these parameter access rules; see
[graph parameters and ownership](VoidScript-Types#graphs).

### Parameter flow and storage

The three parts of a parameter declaration are independent:

- `in` / `out` describe data flow and constrain which bindings are valid.
- `const` restricts writes through this parameter.
- `&` selects an alias to existing storage; without `&`, the parameter is a value.

Using bool as the example, with the same rules applying to other value types:

| Parameter | Meaning inside the node | Caller-visible effect |
|---|---|---|
| `in const bool& value` | Readonly reference to the input's storage. | The node cannot write through it. |
| `in const bool value` | Readonly local copy of the input. It is not a reference. | The caller's value is unaffected. |
| `in bool value` | Writable local copy of the input. | Local writes do not modify the caller. |
| `in bool& value` | Writable reference to the caller's storage. | Writes are immediately visible through the alias. |
| `out const bool& value` | Reference result exposing readonly storage. | Produces a readonly reference, not permission to overwrite its referent. |
| `out const bool value` | Reserved/rejected ordinary output form in this design revision. | No implicit compile-time interpretation is defined. |
| `out bool value` | Writable value result; see the provisional copy-back rule below. | Supplies a result to the output connection. |
| `out bool& value` | Writable output reference to external storage. | Writes update that storage directly. |

Readonly means access through the declaration, not global immutability of the
underlying object. Other valid mutable aliases may change storage observed by a
`const T&`. A readonly **copy** has its own storage and does not observe such writes.

### Copying literals and binding references

`const bool&`, `const bool`, `bool`, and `bool&` mean readonly reference, readonly
copy, writable copy, and writable reference respectively. Flow direction further
restricts their use; it does not erase `const` or `&`.

A readonly literal may be copied into a writable value. That does not grant
write access to the original literal. A mutable `T&` cannot bind to a literal,
readonly storage or a readonly reference. Any temporary storage used for a
readonly input reference must have a lifetime valid for the call.

An `out const T&` must refer to storage whose lifetime remains valid for the
consumer. A node cannot expose a dangling reference to its temporary/local copy.
Producing the reference binding and writing the referred-to value are different
operations; `const` forbids the latter through that reference.

`out const T` is normally not a useful writable result. Initialization-only or
compile-time outputs need a separately specified mechanism. Until one is defined,
this spelling is reserved for ordinary high-level outputs rather than being
silently treated as mutable or as compile-time evaluation.

### Value output versus explicit output reference

The current interpreter's working rule for `out T` is a writable local result
copied back when the invocation completes. `out T&` aliases external storage,
so writes are visible immediately. Async suspension is not completion and does
not itself publish a value output.

**Open design decision:** whether source-level `out T` should ever be promoted
automatically to `out T&` remains unresolved. The existing copy-back behavior is
the provisional baseline, not a claim that this decision has been finalized.
Any promotion must account for aliases, execution order and async visibility.

A C++ backend may use a hidden native reference to transport a value result.
That ABI choice must preserve the chosen source semantics; it must not silently
turn a value output into an immediately observable alias. Explicit `&` remains
the source spelling for reference semantics.

### Enforcement status

The declarations above record the language intent. They do not claim complete
implementation in every backend. Parsing records direction, constness and
reference flags separately. The current native interpreter uses input copies,
reference aliases and completion-time copy-back for value outputs; readonly
storage checks exist in the validator/runtime.

Full high-level enforcement still needs consistent checks for mutable-reference
binding, writes through const aliases, reference-result lifetime, output validity,
and the reserved `out const T` form. General reference-result binding is not yet
complete. Native C++ reflection must preserve the actual C++ signature and cannot
discard native const/reference requirements to satisfy a graph connection.

Example:

```text
node Inspect(in const bool& source, out bool result)
node Edit(in bool& target)
node Compute(in bool source, out bool result)
```

`Inspect` reads shared storage, `Edit` mutates shared storage, and `Compute` may
modify its local input copy. These declarations describe interfaces only.

## Node Execution Context

Non-pure declarations with no explicit exec pins receive `in exec execute` and `out exec then`. If any exec pin is declared, the explicit signature applies instead.

When used inside a graph, nodes also implicitly receive:

- `in GraphName& this`

If a node is called outside of a graph context, the target graph must be explicitly specified, even if the node is pure.

## Node body

Only **`node`** types may declare local variables using a `local {}` block.

**`macro`** types **must not** contain `local {}` blocks.

This restriction exists because macros are expanded inline and do not own storage. Any state created inside a macro must be explicitly constructed in the parent node scope.

## Local Variables (node only)

Nodes may declare local variables using a `local` block. Each lexical execution scope may define that block only once. Put all local fields for that scope inside the same block; a second `local {}` in that scope is an error. Nested callback scopes may declare their own block.

```
local
{
    <optional:[Attribute]> <type> <name> = <default>
}
```

Rules:

- Default values are **mandatory**
- Local variables are owned by the node instance
- Local variables persist for the lifetime of the node execution context

## State Creation Inside Macros

Macros **cannot** declare local variables.

To create state inside a macro, use `<type>.Make()` explicitly.

```
<optional:[Attribute]> node localVar = <type>.Make();
```

This creates a state variable in the **parent node scope**, not inside the macro.

This behavior is required due to how macros are expanded and how storage ownership works.

## Summary

- **node**
  - May declare `local {}` blocks
  - May call `<type>.Make()`

- **macro**
  - Must NOT declare `local {}`
  - May ONLY create state via `<type>.Make()`


## Calling a Node

Calls create placements. A named placement exposes output pins:

```cpp
node sum = int.Add(a, b);
int.Assign(target, sum.value);
```

Unnamed calls are valid when no output name is needed. A pure call with one
usable output can be nested directly, or explicitly select its output:

```cpp
int.Assign(target, int.Add(a, b));
Branch(execute, bool.And(bool.Not(broken), int.LessThenEqual(index, last)))
{
    true: { /* connected true body */ }
    false: { /* connected false body */ }
}
```

Required inputs must be supplied; declared defaults allow omissions. Unused
outputs can be discarded. The low-level `call` form supplies every data argument
in declaration order and uses `_` to discard an output. A graph method requires
a receiver; calls inside the declaring graph can use its current receiver.

Pure nodes have no implicit execution pins. Their value dependencies determine
evaluation order; reordering must preserve dependencies and observable reads.
Non-pure calls with implicit execute/then are connected in source statement
order. `=` introduces a field, local or named placement; assignment/arithmetic
operator expressions are deferred. Use explicit nodes such as `int.Assign` and
`int.Add` instead.

## Execution Flow (exec)

Exec is a connection, not a stored scalar value. A non-pure declaration with no
exec parameters receives implicit `in exec execute` and `out exec then`. If an
ASM or macro declares any exec pin, its explicit signature replaces both
defaults and must provide at least one input and output. Pure declarations have
no implicit exec. No extra `then` or `finally` output is inferred.

```cpp
asm Sequence(in exec execute, out exec[Count] then)
{
execute:
    #for then.Count,i
    #coppy link then[i];
    #end
    ret;
}
```

`Count` is a compile-time extent. For example `then 0:` and `then 1:` callback
scopes instantiate two outputs, with a concrete preprocessor expansion before
instruction validation/optimization. It is not a dynamic array of exec values.
Each callback belongs to the corresponding declared output. Explicit exec
inputs are connected by their argument/entry names; multiple incoming edges can
merge at an exec input.

```cpp
Sequence(execute)
{
    then 0: { First(); }
    then 1: { Second(); }
}
```

Sequence links callbacks in order. Branch selects only its matching callback.
Reaching the end of a callback continues according to the containing node's
declared execution; it does not invent an arbitrary merge or jump to an earlier
entry. `return;` exits the current node. `goto placement.execute;` explicitly
connects to an exec entry; `goto Output;` transfers to an enclosing output.
These high-level connections must be bound before lowering. At VASM level,
`jump` transfers, `link` inserts with a continuation, and `ret` ends its current
node/link context. Labels cannot be selected as data values or called through
registers.

Saved scopes remain part of the source. Editor projection may hide braces or
gray fixed callback labels without changing their meaning or stored text.

## Connection and availability validation

A named ordinary function exposes its execution input as `nodeName.exec` and its
implicit output as `nodeName.then`. Explicit-flow declarations expose exactly
the exec pins in their signature. Macros do not get implicit exec pins.

Data connections read declared output pins; another node's input pins are not
readable outputs, and its output storage is not a writable argument. The producer
must execute on every path reaching a read. Merely declaring a node, or executing
it in a different branch, does not make its output available. Pure dependencies
may be evaluated on demand, but their effectful inputs must already be available;
cycles are rejected.

Each exec output has at most one destination. Multiple outputs may merge into the same input; they cannot fork one output into two different destinations.

Exec sources must be containing-node inputs or already executed node outputs.
`goto nodeName.exec` enters an ordinary function instance. Explicit node targets
must name declared input pins; an output cannot be used as an entry. Named input
bodies and output callback bodies are checked against the declaration, including
duplicates and scalar/array direction. An explicit node placement reached through `goto` may leave its exec source argument unwired; that does not make it auto-execute. Exec array elements require constant
in-range indices. A name ending in `.then` is not proof that the pin exists.

Only implicit function outputs auto-chain the next statement. Explicit flow has
no hidden continuation: put subsequent work on an authored output connection.
Unreachable executable statements are errors. An unconnected named placement may
remain in a graph, but is not executed. Macro bodies see their own bindings and
declared symbols, rather than inheriting undeclared caller variables.

`Validation/RunExecFlow.cmd` tests valid/invalid connections in both lowering
modes, then executes named function, branch and loop cases in the interpreter and
compiles/runs their C++ output. The larger suite still contains asset/UI source
that needs its old implicit Branch continuations rewritten explicitly.