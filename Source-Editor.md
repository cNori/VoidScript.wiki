# Bootstrap VoidScript source editor

Implementation uses only C#, C++ and Flax's generated bindings.

- `Intelisence`: immutable parser snapshots, cached source index and completion.
  `VECodeTools` reads the real parser and VE_Reflect's generated native catalogue.

- `FlaxUIBs`: temporary C# editing control, completion UI and dockable window.
  These controls can be replaced by the future VoidScript UI without replacing
  the native declaration services.

Double-click a `.VoidScript` content file, or use **Tools -> VoidScript: Open
Source Editor**. The path field can open another existing file. Ctrl+S saves,
Ctrl+Space requests completion, arrows select a suggestion, Tab or Enter accepts the selected suggestion; Escape dismisses completion. F12 or Ctrl+click opens a source declaration. With no active suggestion, Enter inserts an indented newline. Ctrl+Z/Ctrl+Y undo and redo; double-click selects a word.

Completion includes project declarations from the active VoidProjectInfo source
folders, template parameters, fields, node outputs, global library functions,
Using imports and inherited members. Native suggestions come from projected
VoidScript declarations, not arbitrary C++ symbols. Their descriptions show
available native sizes, alignment, field offsets, headers and external signatures.
Inside ASM, instruction suggestions come from the compiler's instruction contracts.
Registers and mnemonics are not added to high-level node completion.

Parsing runs after a 250 ms typing pause on a worker; obsolete results are dropped.
Library snapshots cache unchanged source files. Saving refreshes the index; the
Refresh symbols button picks up external file edits. Parsing does not execute
scripts or compile native code. Background auto compilation supplies compiler
diagnostics separately from the fast parser/completion pass. Completion does not
yet select overloads by argument types
or fully substitute nested generic shapes.

Saving preserves the original encoding/BOM and newline convention and checks for
external file changes before replacing a file. The editor uses a temporary file
and an atomic replacement. No graph/source regeneration runs when saving.

Integration test: `Source/VoidScriptEditor/VoidScriptTextEditor/FlaxUIBs/Tests/RunHost.ps1`.

Unsaved buffers are preserved in Cache/VoidScript/EditorRecovery during plugin
shutdown/reload. Reopening automatically restores the preserved unsaved buffer without a prompt, even if the disk file was modified later. Recovery does not save over the source file.
Tab/Shift+Tab indent selections; triple-click selects a line.

## Code editor rendering and multiline editing

The editing surface draws its own visible lines and text runs instead of calling
Flax TextBox's whole-document drawing/layout path. Line numbers, syntax tokens,
tab stops and pointer hit testing share one monospace layout. Unchanged lines keep
their lexical state, column maps and visible text slices. Both vertical and
horizontal bounds are culled, including very long single lines. Scrollbar thumbs
are proportional and update immediately without smoothing or delayed routing.

Syntax colors include keywords, types, calls, literals, strings, block/line
comments and preprocessors; `event` is red. Interpreter source, assembly and C++
previews share the same control with independent syntax modes.

- Alt+Shift+arrows extends a rectangular selection, including virtual columns.
- Alt+drag selects a rectangle; Ctrl+click adds a caret.
- Ctrl+Alt+Up/Down adds a caret on the neighboring line.
- Type, Backspace/Delete, cut and paste operate on all carets. A matching number
  of clipboard lines is distributed across them; otherwise each gets the paste.

- Undo/redo restores text, selections and scroll position together.
- Alt+Up/Down moves the selected lines. Alt+Left/Right leaves them in place.
- Shift+wheel scrolls horizontally; ordinary wheel scrolls vertically.
- Escape exits column/multicaret mode before dismissing completion.

The integration test exercises 20,000 lines and a 200,000-column line and checks
that draw submissions remain bounded by the viewport. It also checks scrollbar
thumb dragging, tab-aware rectangular edits, short-line padding and clipboard
state restoration.

Wheel input is routed through the dock window to the source viewport. Ctrl+wheel
zooms from 50% to 300%, keeping the text under the pointer in place; toolbar -,
percentage/reset and + controls provide the same zoom without the keyboard.
The toolbar and completion pane adapt to small dock sizes. Docked windows retain
zero stretch offsets so their content and scrollbars stay inside the dock space.

`global`, `base` and `this` are keywords. Compiler literal types are highlighted
in their `const byte` / `const int` form; bare `byte` / `int` names are type names,
not language keywords. Comments and line breaks between const and the literal
type preserve that lexical context.


## Automatic compilation

The open unsaved buffer is compiled after a 650 ms typing pause, independently
of the fast 250 ms completion/parser pass. The native compiler uses the loaded
VoidProjectInfo dependencies and native reflection, resolves types/calls, expands
nodes/macros, lowers and optimizes typed VoidAssembly, and validates instructions.
It returns diagnostics and an assembly snapshot without executing any script,
allocating a running instance, invoking lifecycle callbacks, writing generated
files or launching a native C++ compiler.

The bottom panel shows waiting/compiling/success/error status and elapsed time.
F5 requests another check. New edits and refreshed dependencies invalidate old
results; one compiler job runs per document, and only its current result is shown.
Invalid syntax is reported by the parser before scheduling the heavier pass.

Known type names come from declarations and VE_Reflect's projected source. An
uppercase parameter name such as A is not automatically colored as a type.

## Compiler diagnostics

Compiler failures use Visual Studio format:
`file(line,column): error CODE: message` (one-based line/column).
The editor parses these records, draws red underlines for errors in the current
source, and shows the complete diagnostic on hover. Click a bottom-panel row to
open its file and place the caret at the reported location. Dependency-file
errors navigate to that dependency; already open unsaved buffers are reused.
Warnings use an amber underline. Messages without a reliable location remain
listed without inventing a source range. Edits immediately clear old ranges and
stale compiler results never restore them.

Source provenance is retained through lowering, then mapped through original
source anchors. The native/editor boundary uses UTF-8 and converts columns to
UTF-16 for the C# editor, including supplementary characters before an error.
## Labels, enum members and compiler targets

Callback labels (`true:`, `false:`, `then 0:` and `then[1]:`) use label coloring;
boolean expressions retain literal coloring. Enum member declarations use a
constant color across single-line and multiline enums. Each execution scope may
have one `local { ... }` field block; duplicate blocks produce a located parser
error. Distinct nested callback scopes retain their own local blocks.

Tools -> **VoidScript: Compiler Targets** shows the active build target/platform/
architecture/configuration from `ScriptsBuilder.GetBinariesConfiguration`, the
build tool path, running runtime, loaded script assembly framework and installed
engine target. C# tools can call `CompilerTargetInfo.Query()` directly. The SDK
policy comes from the installed engine's Flax project configuration. The build captures definitions and compiler options directly into VoidProjectInfo.Defines and CompilerArguments. The query reads the source-backed compiler options without loading a JSON context.

Engine build/runtime SDK selection must agree with the installed engine. Treat machine-specific SDK overrides as installation configuration, not language rules.

Attributes have a dedicated pale-green name color in VoidScript mode. Bare
[Attribute], callable [Attribute(...)], nested brackets, qualified names and
multiline sections use the same name color. Attribute arguments retain ordinary
string/literal/type/function colors; array type dimensions and indexing retain
their ordinary colors.

On ScriptsReloadBegin the editor snapshots its open source windows into a
process-specific binary session under Cache/VoidScript/EditorRecovery. The next
plugin lifetime restores the windows automatically, including unsaved buffers,
caret/multiple selections, undo/redo history, zoom, scroll and floating bounds.
Source files are not saved by this process. Ordinary user window closure does
not create a reopen session.

## Scoped variable colors

| Name | Color |
| --- | --- |
| Container fields and member access | Neutral white |
| Local variables, named placements and template names such as T | Light blue |
| Node input variables | Gray |
| Node output/return variables and placement output pins | Soft red |

Declaration and reference colors follow lexical ownership. Parameters and locals shadow outer fields; this.field still names the field. A template name is local to its owning declaration and does not become a globally highlighted type. Sibling nodes can use the same name with different input/output directions.

Colors update from the edited buffer, including incomplete signatures. Recoloring a binding updates references on unchanged lines without re-tokenizing those lines, and invalidates their cached paint slices. The scope colors apply to VoidScript; C++ and standalone assembly previews retain their own syntax rules.

Member completion follows template restrictions. For a field of T in Component<UI.ISlot T>, Slot. lists the members of UI.ISlot, including SetBounds and GetBounds. Dependency files, unqualified restrictions resolved through the namespace, inherited members and chained property access use the same lookup; unrestricted Wildcard does not acquire interface members.

## Parameter-name hints

While the caret is inside a call, the editor draws non-editable input parameter labels. For example, the visual call can read:

```text
Slot.SetBounds(x: 0.0f, y: 0.0f, width: 100.0f, height: 40.0f)
```

The saved source remains positional: Slot.SetBounds(0.0f, 0.0f, 100.0f, 40.0f). These labels do not introduce named-argument syntax. They are excluded from editing, copying, source positions and undo history.

The innermost active call owns the hints. The current parameter is emphasized and advances after top-level commas; commas inside strings, arrays and nested calls do not advance it. Overloads show a label only where the matching signatures agree on its name. Output pins are not supplied as high-level call arguments and are not displayed as input labels.

Hint widths participate in caret placement, mouse hit testing, horizontal scrolling and viewport clipping. Clicking a label maps to its argument; typing and undo operate on the original source. C++ and standalone assembly previews retain their existing layouts.


## Window responsiveness and worker lifetime

Opening a source window schedules instruction metadata and project symbol indexing
on background workers. Project folder scanning and cache refresh do not run on the
window thread. Refreshes cancel queued obsolete indexing work; cache access is
serialized on the workers.

Closing a source window cancels its queued analysis/compile jobs and releases the
controls immediately. An already-running native call finishes against its source
snapshot without referencing the closed window. Plugin unload drains these calls
before unloading their native code; that wait belongs to plugin teardown, not tab
closure.

`Tools/EditorSyntaxTests` includes stalled native-call checks for nonblocking close,
background folder scanning, safe unload and restart. It also reports managed
loading/highlighting times for the standard library and generated declarations.
These checks do not measure live Flax window timings.

## Shutdown and hanging-process diagnosis

Accepted main-window close and script reload stop new symbol/analysis/compiler jobs and cancel LLMLink accept/read operations before teardown starts. Window disposal saves recovery text before native workers are drained. Repeated window and pipe cleanup is safe. Running native code must finish before its DLL is unloaded; a timed wait does not force-unload it.

The log records `VoidScript shutdown: begin/finished ...` for text windows/background work, LLMLink, content proxies and project settings. A drain taking more than five seconds reports its operation name, task ID, worker thread and elapsed time. `editor.status.backgroundJobs` also lists active jobs while the link is available.

If a process has no windows but remains alive, preserve its log and capture a hang dump before terminating it. The last completed stage separates plugin cleanup from earlier Flax close/reload handling. These safeguards and isolated shutdown tests do not establish the cause of every historical ghost process; a live hang stack is still needed for a remaining stall.
Native/source/instruction symbol indexing now crosses the worker interop boundary
as a JSON string and constructs the managed symbol snapshots in C#. This avoids
Flax custom-struct array marshalling during managed type recreation after reload.
The change follows the crash dump from `FlaxEditor.exe.24112` in
`VECodeTools.GetNativeSymbols`; that dump failed inside CLR type loading while the
native binding returned `VECodeSymbol[]`. A live reload retest is still required.