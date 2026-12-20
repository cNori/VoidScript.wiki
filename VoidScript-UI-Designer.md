# VoidScript UI designer

Create an asset through **Content Browser > New > UI Blueprint**, then double-click its `.VEUIBlueprint` file. The dedicated UI blueprint proxy reads the ordinary VoidAsset snapshot data and opens the VoidScript designer. Existing `.VoidAsset` documents with the same tag remain supported. One designer instance is reused for asset opens.

`UIEditor.UIEditorProgram.Open` remains available for a standalone preview. Save requires an asset opened through the proxy. `Save`, `Load` and `Close` remain parameterless library entry points.

## Workspace

- **Palette, top left:** scrollable Common and Panels groups. Click a type to add it. A selected panel receives new children; selecting one of its ordinary children keeps additions in that same panel. Select Document Root to add at the root.
- **Hierarchy, bottom left:** scrollable depth-first rows with indentation, stable element IDs and selected-row highlighting. Clicking a row selects the matching preview element.
- **Center:** brush-drawn grid, document outline and clipped preview. Toolbar zoom changes the fitted scale from 25% to 200%; Fit restores fitted scale. Preview clicks select widgets; dragging edits slot offsets.
- **Details, right:** selected type, numeric slot offsets and size, anchor presets, RGB tint, visibility and Move to Root. Numeric fields support dragging, step keys and typed numbers committed with Enter. The details area scrolls independently.
- **Toolbar:** save/load, one-step undo/redo, delete, duplicate and zoom. Delete removes a selected panel's subtree. Duplicate currently duplicates only the selected element.

The palette currently authors Color Brush, Button, Text Block, Canvas Panel, Vertical Box, Horizontal Box, Overlay, Border, Check Box, Progress Bar, Slider, Text Box and Spacer. This is the first authoring set; it does not yet expose every runtime widget.

Canvas slots determine positioned children. Box/overlay/border parents arrange their children through the UI runtime; translating a box child's offsets does not override its parent's layout. The current anchor presets use document dimensions, so use them on root canvas children. A future panel-specific slot inspector can expose alignment/fill settings.

## Architecture and persistence

`DesignerSurface.VoidScript` is a host-independent blueprint containing the UI trees, editor commands and preview mapping. `DesignerWindow` adds the existing native window callbacks. All editor implementation remains VoidScript, using the existing bindings and brushes.

The bounded document stores at most 64 elements, each with a stable ID and ParentId (zero denotes the document root). Parents precede children in storage; hierarchy rows use runtime traversal order rather than storage order. The model rejects additional Border children and excessive nesting. Save/load uses reflection-backed ScriptableAsset snapshots at the opened asset path; selection, native handles and UI trees are not saved. The default empty asset is generated from the same document type. Loading validates the candidate before replacing the document and path, and opening another file is refused while the current document has unsaved changes. A successful open resets undo/redo history so it cannot cross asset boundaries.

This pass does not implement dock rearrangement, palette drag-and-drop, hierarchy drag reparenting, arbitrary widget names/text authoring, source generation, a file picker, multilevel undo or a graph tab. It establishes the palette/hierarchy/viewport/inspector authoring loop.

## Verification

`Validation/UIDesigner.VoidScript` and `Validation/UIRuntime/DesignerCheck.cpp` exercise pane arrangement, nested additions, subtree deletion/undo, numeric inspector edits and preview parent/zoom mapping. Run `Validation/RunDesigner.cmd` to reproduce them and compile-check the actual window bindings. The draw recorder is headless; it does not establish native mouse delivery or GPU output. The earlier live quick-click issue remains recorded in [the live test record](../Validation/UIRuntime/LiveResults.md).