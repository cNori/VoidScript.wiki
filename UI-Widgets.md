# Core widgets and panels

Import `Content/VE_UILayer/UI.VoidScript`. Widgets are blueprints with stable handles into a `UI.WidgetTree`; they use the existing ColorBrush, TextBrush and ImageBrush drawing path.

This inventory follows Unreal's [widget reference](https://dev.epicgames.com/documentation/en-us/unreal-engine/widget-type-reference?application_version=4.27), with [StackBox](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/UMG/UStackBox) and the modern collection views added. It is a VoidScript implementation, with the limits below.

## Controls

| Area | Public blueprints |
| --- | --- |
| Basic | Button, CheckBox, TextBlock, RichTextBlock, Image, BrushWidget, Spacer |
| Values | Slider, ProgressBar, SpinBox, ScrollBar |
| Editing | TextBox, EditableTextBox, EditableText, MultiLineEditableTextBox, MultiLineEditableText |
| Selection | ComboBoxString, InputKeySelector |
| Composition | ExpandableArea, MenuAnchor, NamedSlot, UserWidget |
| Loading | Throbber, CircularThrobber |
| Collections | ListView, TileView, TreeView |

CheckBox supports unchecked, checked and mixed states. SpinBox supports decimal entry, range clamping, step keys and pointer dragging. Editable controls support caret navigation, insertion/deletion, readonly/password modes and length limits. InputKeySelector stores key and Shift/Control/Alt modifiers.

MenuAnchor and ComboBoxString paint their popup above ordinary siblings. Outside clicks and Escape dismiss it; popup placement is currently below its header inside the client area. ExpandableArea toggles its content from its header.

## Layout

CanvasPanel, HorizontalBox, VerticalBox, StackBox, Overlay, Border, SizeBox, ScaleBox, ScrollBox, WrapBox, UniformGridPanel, GridPanel, WidgetSwitcher, SafeZone and DynamicEntryBox share the retained layout engine. GridPanel supports explicit cells and spans on equal-size tracks. SafeZone receives insets from its caller. DynamicEntryBox creates/removes children through stable tree handles.

Call `Tree.Tick(deltaTime)` for loading indicators, `Tree.Arrange(bounds)` before input/paint and `Tree.Paint()` in the drawing callback. Forward pointer input through `Pointer`, keyboard modifiers through `KeyChord`, and character input through `TextInput`. Child content bubbles pointer activation to a focusable button/row ancestor. Drain `Tree.Poll()` for application actions.

`Content/Examples/UIWidgets.VoidScript` contains a gallery graph for embedding in an existing host; it does not spawn another window.

## Collection views

Following Unreal's distinction between [items and reusable entries](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/UMG/UListView?application_version=5.8), logical item indexes are separate from row handles. ListView allocates 16 rows and TileView 32 by default, rather than one widget per item. Use `SetItemCount`, `SetFirstVisible`, and `GetEntry` to populate visible rows. Selection reports the logical index. Scrolling these pools is explicit; automatic mouse-wheel range changes are not implemented.

TreeView stores parents and expansion state, then maps visible items into its row pool. Use `SetExpanded` and `ScrollTo`; disclosure-button interaction is not automatic. Call `Release(tree)` to release its model arrays. Hierarchy traversal is bounded to 32 levels. Views currently support single selection.

## Limits and checks

Text uses the current ASCII bitmap backend. Rich markup, shaping, IME, clipboard and text selection remain outside this implementation. Grid tracks do not implement Slate's weighted sizing. Browser, video, 3D/native viewport, window chrome, background blur and retained render-target effects require additional host features and are not represented by placeholder widgets.

Run `Validation/RunWidgets.cmd` for actual imported UI source in raw/optimized interpreter and generated C++. The draw recorder checks brush commands and dimensions; it does not test GPU output or OS mouse delivery. The earlier live quick-click issue remains recorded in `Validation/UIRuntime/LiveResults.md`.