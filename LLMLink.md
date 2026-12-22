# LLMLink

Editor-side C++ interaction layer for VoidScript, with a standard stdio MCP client and a persistent live-editor JSON-RPC bridge.


## Connect from Codex

Build `Source/VoidScriptEditor/LLMLink/Build.cmd`, then click **Tools > VoidScript: Start MCP Link** in Flax. Use Codex as the local MCP client:

```toml
[mcp_servers.voidscript]
command = 'D:\FlaxProjects\FDOS\Plugins\VoidScript\Source\VoidScriptEditor\LLMLink\bin\LLMLink.exe'
args = ['--mcp', '--endpoint', 'C:\Users\BlackBack\AppData\Local\VoidScript\LLMLink\active.json']
startup_timeout_sec = 10
tool_timeout_sec = 180
```

Restart/reload the client after configuration. The editor button starts the named-pipe service; Codex launches the stdio MCP client. There is no Python runtime dependency or public listener. The discovery file selects the most recently started project; check `voidscript_status` before editing. The pipe accepts only the current Windows user.

The link stays active until the user stops it or Flax exits. Ordinary compilation does not stop it. Script reload cancels and drains active work before module teardown, then automatically restores the service. The client reconnects on its next request. A disconnected request may already have run: inspect before retrying a mutation. Native module replacement can reset unsaved document/debug state; reopen the source snapshot afterward. The bridge never launches extra editor instances.

| MCP tool | Purpose |
| --- | --- |
| `voidscript_status` | Current project, play mode and compiler activity |
| `voidscript_compile` | Compile `{source?,path?}` through the editor pipeline without executing it |
| `voidscript_read_file` | Read `{path}` within the active project |
| `voidscript_write_file` | Save `{path,source,expectedSource?}`; an existing file requires its exact previous contents |
| `voidscript_methods` | Discover available JSON-RPC commands |
| `voidscript_rpc` | Invoke an allowlisted source, graph, node or assembly command |

`project.info` and `editor.status` return `isPlayMode`, `isCompilingScripts` (Flax's compilation), `sourceCompileJobs` (text-editor compilation), `rpcCompileJobs` and `isReloading`. These are snapshots sampled on editor update. A single pipe processes requests sequentially, so it cannot answer a status request while processing another request from that client.

Use `source.open {source,path?}` or `graph.open {source,path?}` to establish an in-memory document, then inspect/edit and call `graph.generate {}` to obtain its current source. `source.generate {source}` is a stateless roundtrip. Supply a project-relative or absolute `path` to associate the document with an open text editor. Source edits and completed graph edits then refresh that editor on its UI thread, including highlighting and diagnostics. Reopening the same linked path replaces its previous snapshot. Caret, selections, scroll position and undo history are retained. Divergent unsaved edits are preserved and reported through `editor.status.documents[].externalConflict`. Edits remain unsaved until explicitly written. Save explicitly with the checked file tool. File writes use Flax's existing change/compile pipeline; compilation requests do not start play mode. Assembly execution is the limited scalar/debug path, not a game debugger.

MCP mode uses unprefixed newline-delimited JSON on stdin/stdout; logs belong on stderr. It implements initialization, tools/list and tools/call. See the [MCP stdio transport](https://modelcontextprotocol.io/specification/2025-06-18/basic/transports) and [tools protocol](https://modelcontextprotocol.io/specification/2025-06-18/server/tools). The legacy prefix protocol below remains available when the executable is run without `--mcp`.

## Legacy wire format

One UTF-8 packet per line. Embedded newlines must be escaped inside JSON strings.
The prefix spellings below are intentional:

```text
VECommand:{"jsonrpc":"2.0","id":1,"method":"ping","params":{}}
VERresponce:{"jsonrpc":"2.0","id":1,"result":{"protocol":"LLMLink","version":2}}
```

Request IDs may be numbers, strings or null. Requests without an ID are
notifications and receive no reply. Arrays of requests are not supported.
`params` may be an object or array and defaults to `{}`. Invalid requests return
JSON-RPC error objects. Unprefixed lines are ignored. Request lines are limited
to 4 MiB; oversized lines are drained before reading the next packet. Each reply
is flushed immediately. Keep logs on stderr.

## Host integration

Implement `LLMLink::Host::Invoke` and pass it to `LLMLink::Run(host, input, output)`.
The method and params are borrowed only during the call. Return `false` for an
unknown method, or fill `resultJson` with one valid JSON value and return `true`.
`ping` and `shutdown` are handled by the transport. `shutdown` ends the link loop,
not the editor process. The host owns the streams and their lifetime.

The loop blocks: run it on a dedicated host thread and marshal editor changes
to the editor thread. Do not write to the response stream from other threads.
`Session::Process` is available for hosts that already manage their own I/O.
On Windows set stdin/stdout to binary mode when using the standard streams;
the standalone entry point demonstrates this.

The plugin can replace the standalone host process while clients keep the same
wire format. The supplied Python `Client(command)` accepts an executable and its
arguments and keeps that process alive for multiple requests. It is synchronous;
the caller must impose a timeout/watchdog for an unresponsive host.

## Build and test

Run `Source/VoidScriptEditor/LLMLink/Build.cmd` with MSVC installed. Optional Python client/smoke fixtures in that folder test the stdin/stdout protocol; they are not compiler or reflection-generator dependencies.
The executable is `Source/VoidScriptEditor/LLMLink/bin/LLMLink.exe`; it runs `GeneratorHost` (plus `echo`).
`Main.cpp` is enabled only with `VOID_SCRIPT_LLMLINK_STANDALONE`, so it contributes
no `main` function to the Flax editor module. `Link.cpp` is in the editor module's
source tree for the normal Flax build.

## Generator commands

`source.generate`: `{ "source": "graph A {}" }` parses and generates the complete
source while retaining existing layout. On parse failure it returns `ok:false`,
diagnostics and the retained source text.

`node.build`: `{ "source": "node N(in int x) {}", "declaration": "N" }` invokes
`NodeDeclaration.Build()` and returns the complete node definition, not a call.
The core builder regenerates the signature from parameter metadata, keeps the
existing body and emits manually added locals and instances. Generated instance
placements remain attached to their instances. Repeated Build calls replace
those placements rather than duplicate them.

`node.generate` emits a call through `NodeInstance.TryGenerate()`:

```json
{
  "source": "library Math { node Add(in int a, in int b = 2, out int value) {} }",
  "declaration": "Math.Add",
  "name": "add0",
  "inputs": { "a": "1" },
  "attributes": "[Position(10, 20)]",
  "pinAttributes": { "a": "[Route(3, 4)]" }
}
```

This returns `[Position(10, 20)] node add0 = Math.Add([Route(3, 4)] 1, 2);`.
Each command returns `{ "ok": true, "source": "...", "error": "", "diagnostics": [] }`
on success. Commands are stateless and do not write files. A qualified declaration
name selects the node to build/call. Input expressions are strings; defaults fill
unspecified inputs. These expressions are source fragments, not type-checked
connections yet. Missing required inputs and stale instance pins fail generation.
Output expressions/attributes are rejected until output-connection generation
exists. Existing body statements remain source-backed; the construction session does not reconstruct all source calls as editable instances.
Compilation of source-backed bodies belongs to NodeLowerer.

Run `python generator_test.py` to test these commands through a persistent process.
The core uses a host-independent export macro so the editor module can link to
the language module as well as build the standalone executable.

The live editor bridge supplies project compilation, checked file saves and status. Source/graph construction uses the same persistent GeneratorHost commands documented below.

## In-memory construction session

One `GeneratorHost` owns one document session across requests. These commands do
not read/write project files. Each mutation returns `ok`; failures include `error`
and `diagnostics` and do not commit a partially configured instance.

| Method | Parameters | Result/action |
| --- | --- | --- |
| `graph.open` | `source` | Parse/replace the document; an empty string starts a new one. Failed parsing preserves the old session. |
| `graph.declare` | `source` | Append one top-level node/asm/macro/event definition. Reject duplicate names. |
| `graph.addNode` | `owner`, `declaration`, optional `name`, `inputs`, `attributes`, `pinAttributes` | Add a call instance to a node or macro body; return its `name`. Uses the same input/attribute format as `node.generate`. |
| `graph.inspect` | `owner` | List constructed instances and their pin names, directions, expressions and attribute counts. |
| `graph.members` | `owner` | List variables, properties and node definitions in source order, including their access scope. |
| `graph.setInput` | `owner`, `node`, `pin`, `expression` | Set an input's source expression. Output pins cannot be written through this command. |
| `graph.setAttributes` | `owner`, `node`, `attributes`, optional `pin` | Replace instance or pin attributes; `""` clears them. |
| `graph.removeNode` | `owner`, `node` | Remove the call instance from its owner. |
| `graph.generate` | none | Build edited definitions and return the complete document in `source`. |

`owner` and `declaration` are qualified declaration names. `node` is the instance
name returned by `graph.addNode`, unique inside its owner. Auto names are assigned
when `name` is omitted. Incomplete calls may be constructed; generation reports
missing required inputs until supplied. Inputs may reference another instance
using source text such as `sum.value`. This is not yet a typed graph-link model.

Graph properties use C# syntax (`int Health { get { ... } private set { ... } }`).
Each accessor is a node declaration with an implicit typed `value` pin: `out` for
the getter, `in` for the setter. `Player.Health.get` and `Player.Health.set` are
valid owner paths for accessor bodies. Automatic accessors (`get;`, `set;`) are
preserved as bodyless declarations and cannot receive call instances. Automatic
backing storage and accessor execution lowering are not implemented yet.

Interfaces contain only `event` signatures and property signatures, for example
`interface I { event Tick(in int value); float Health { get; set; } }`.
Interface getter/setter declarations have event/function-pointer type, not
automatic-property implementation state. Variables, regular nodes, asm/macros,
nested containers and implementation bodies are rejected with diagnostics.
`graph.members` identifies these signatures as `event`. Run `interface_test.py`
for the end-to-end interface checks.

Structs contain fields, nonvirtual node/ASM functions, function-pointer events and properties. Libraries contain fields and function declarations
(`node`, `asm`, `macro`, `event`), exposed in `LibraryDeclaration.Functions`.
Properties and nested containers are rejected in structs/libraries. Enums contain
enum fields only and record `UnderlyingType`. That type must be a fixed-size core
numeric or character scalar, excluding arrays, `Wildcard` and user-defined types.
Omitting the enum base type uses `int`; enum values are not automatically numbered
or constant-evaluated by this parser. Run `container_test.py` for these rules and
construction of a library function body through the link.

Access scopes apply to variables, properties and node definitions. An explicit
member/accessor access modifier overrides its containing scope. Unspecified
access remains `default`; the parser does not impose a target-specific policy.
Run `python property_test.py` to check property/member inspection and construction
through the link.

`graph.inspect` lists instances created through these commands. Calls already in
opened source remain preserved text; source-to-instance parsing is still pending.
`graph.open` replaces the in-memory model, so constructed instance handles are
session-local. No debugger/execution commands are implemented yet.

Run `python construction_test.py` to construct, inspect, edit, generate and remove
a two-call node body through the persistent stdio connection, including failure
recovery. The stateless generator and transport checks remain in
`generator_test.py` and `smoke_test.py`.

## Global libraries and overload lookup

`library Flow : global` imports function names into unqualified lookup, so both
`Branch(...)` and `Flow.Branch(...)` can identify the function. Every registered
parsed source is searched by `FunctionLookup`; registering the same Source twice
does not duplicate candidates. Non-global libraries require qualification.
Private/protected functions are not imported as bare names. Qualified lookup in
this tooling can still inspect private declarations; this lookup endpoint is not a substitute for declaration/body validation during compilation.

`node.resolve` accepts `source`, `declaration` and `arguments`, for example:

```json
{"source":"library Flow : global { event Branch(in exec execute, in int condition, out exec yes, out exec no); }","declaration":"Branch","arguments":["int"]}
```

The result includes `ok`, `status`, `qualifiedName` and candidate input signatures.
Statuses are `found`, `not_found`, `no_matching_overload` and `ambiguous`. Arguments
may be type strings (`"int"`, `"float"`, `"int[4]"`) or objects such as
`{"type":"int","lvalue":true,"readonly":false}`. A mutable reference requires a
writable lvalue; a const reference may accept a temporary. Exec inputs and output
pins do not count as data arguments. Defaults can satisfy missing inputs, exact
types beat Wildcard matches, and tied best matches are errors. Compatibility and captured extents follow FunctionLookup; the tool does not invent
implicit numeric conversions.

The same optional `arguments` metadata selects overloads in `node.generate`,
`node.build` and `graph.addNode`. Without it, a unique name can be selected, but
multiple overloads are rejected rather than guessed. Expression strings supplied to construction commands are preserved source fragments;
compile them to validate their actual uses. `lookup_test.py` is an optional protocol
fixture. High-level compilation uses the same FunctionLookup through NodeLowerer.

## Assembly previews

`node.assembly` accepts source, declaration and optional overload arguments and
optimize flag. `graph.assembly` compiles the persistent document and may select an
instance. Both delegate to NodeLowerer and return raw/optimized assembly, typed
slots and source maps. A preview is not execution or a source round trip. See
[the compiler pipeline](Compiler) for validation boundaries.

`assembly.inlineAccessors` runs AssemblyOptimizer::InlineAccessors on explicitly
bound scalar accessor bodies. It requires actual receiver/storage bindings and
reports the transformed assembly, source maps and inlined count. It does not
introduce hidden source functions. The current request validation is in
`Source/VoidScriptEditor/LLMLink/GeneratorHost.cpp`; the pass contract is in
`Source/VoidScript/Core/ASM/Optimizer.h`.

## Shared source model

The source.open, source.inspect, source.addDeclaration, source.addMember, source.readField and source.setField commands use the shared C++ source reader/builder. See [C++/C#/RPC source tools](Source-Tools).

## Runtime backend status

`runtime.status` returns a read-only snapshot of loaded VEInterpreter components in the current scenes. Each entry includes its source revision, pending native function, last error, and per-function native call / interpreter entry counters. Counters reset on a source swap. `nativeReady` means a compatible unit is loaded; increasing `nativeCalls` proves it actually executed. `preservedNative` identifies units retained across the swap. Functions inlined into a native parent do not dispatch separately. The snapshot is sampled on the editor thread; RPC reads never touch live scene objects from the pipe thread.