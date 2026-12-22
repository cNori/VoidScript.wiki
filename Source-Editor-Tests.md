# Source editor checks

## Standalone checks

From the plugin root, run:

```text
dotnet run --project Tools/EditorSyntaxTests/EditorSyntaxTests.csproj -c Release
```

This checks the managed document, syntax/completion rules and background-job
lifetime without launching Flax. Native-call stubs exercise scheduling and
closure behavior; they do not prove native parsing or actual window timing.

## Optional live integration

The following PowerShell harness is a local development script, excluded from
source control by the current ignore rules. It is not a required clone/build
step. Use it only when available and when a live editor check is intended.
Build the plugin, then run:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File Source/VoidScriptEditor/VoidScriptTextEditor/FlaxUIBs/Tests/RunHost.ps1
```

The runner launches its own normal Flax Editor and closes only that child.
Source edits are restricted to its temporary test folder. A passing run emits
`TEXT_EDITOR_PASS`.

Checks cover parser-backed declarations and signatures, VE_Reflect native size
metadata, inherited native blueprint members, assembly/high-level completion
separation, lexical node output visibility, replacement ranges, comment handling,
completion insertion, undo/redo, duplicate-window reuse and BOM/CRLF saving.

The live test covers the custom renderer: block-comment state propagation,
red event classification, separate C++/VASM syntax rules, cached unchanged lines,
box and virtual-column edits through tabs, multicaret typing/deletion/paste,
selection-aware undo, line movement, unindent and scrollbar dragging. A large
real editor document verifies vertical/horizontal draw culling; the result reports
actual submitted line/character counts for the tested viewport.

Scroll/zoom regression checks route wheel input from Flax's WindowRootControl to
the source editor and verify drawn scrollbar children, narrow layout bounds,
Shift+wheel horizontal scrolling, Ctrl+wheel zoom-in/out, pointer anchoring and
unchanged source/selection. Highlighting checks distinguish const byte from byte
and classify global/base/this as keywords.

Auto-compile checks edit an unsaved buffer, wait for real native compiler output,
introduce a semantic missing-call error, recover after a fix, and supersede an
in-flight error with a newer valid edit. A trap in the marked entry proves no
script is executed. Project settings are isolated in the test child; source and
generated output paths are checked for unintended writes.

Diagnostic checks assert exact offsets for a missing high-level call and an
invalid assembly operand, including a supplementary Unicode character before a
call. They verify a rendered underline, hover text, root-routed error-panel
clicks, immediate clearing after an edit, and opening a dependency file at its
reported caret position. The parser also handles a Windows path containing
parentheses in Visual Studio diagnostic format.
Local-scope/highlighting checks reject the second local block at its exact source
position and distinguish callback labels, access modifiers, boolean literals and
enum members. Compiler target checks read the Flax API and assert matching .NET
10 script/runtime/engine targets for this test installation.

`RunHost.ps1 -Reload` starts an isolated editor child, opens and saves a source,
requests `ScriptsBuilder.Compile()`, and requires the new plugin lifetime to reopen
that source after the actual assembly unload/reload. It writes
`TEXT_EDITOR_RELOAD_PASS` only after the reload and .NET 10 runtime checks pass.
