# Retained VoidScript UI

Import `Content/VE_UILayer/UI.VoidScript`. Product implementation is VoidScript; it uses the existing Flax window and drawing bindings. The public panel/control blueprints inject a stable handle, not another shared widget object. They take the owning `UI.WidgetTree&` explicitly.

```voidscript
UI.WidgetTree Tree;
UI.VerticalBox Column;
UI.Button Confirm;

node Build()
{
    Tree.Make();
    Column.Make(Tree,0);
    Column.SetPadding(Tree,8.0f);
    Column.SetSpacing(Tree,6.0f);
    Confirm.Make(Tree,Column.Handle);
    Confirm.SetText(Tree,u8"CONFIRM");
    Confirm.SetUserId(Tree,10);
}
```

Call `Tree.Arrange(bounds)` before input and painting, then `Tree.Paint()` within the host's drawing callback. The root handle is zero. Set its child canvas slots/bounds to describe the available window area. A clean tree with unchanged bounds skips layout.

## Ownership and layout

A tree owns POD widget records, text bytes, images and action storage. Handles remain stable until `Clear`/`Destroy`; removing a node tombstones its subtree. The current explicit capacities are 1,024 records and 32 hierarchy levels. A parent owns the child's canvas slot. `Read`/`Write` expose record settings for advanced construction; callers must preserve parent/child links.

Canvas anchors use `anchor * parent extent + offset`, for both fixed and stretched axes. Box layouts support desired sizes, fill weights, spacing, padding and cross-axis alignment. Overlay, single-content border/size/scale layouts, scroll offsets, wrapping, uniform grid cells and active-child switching share one layout pass. Hidden widgets retain layout; collapsed widgets consume no layout space. Visibility, enabled state, clipping and opacity propagate down the tree.

`LayoutPass` keeps algorithm call boundaries explicit. `ElementStorage` contains only POD records and performs bounds-checked typed memory operations. It must not be extended with graph handles or other managed fields without replacing its POD-copy implementation.

## Controls and painting

The public API includes canvas, horizontal/vertical boxes, overlay, border, size/scale/scroll/wrap/grid panels and widget switcher; brush/text/image controls, buttons, check boxes, spacers, text boxes and sliders. Blueprints forward to their retained records. `UserWidget` injects a retained root canvas.

Painting uses ColorBrush, TextBrush and ImageBrush, with ancestor clips, visibility culling, disabled/hover/pressed states and a focus outline. Text currently uses the existing ASCII bitmap backend. RichTextBlock currently shares that backend; markup, font shaping and font assets are not implemented. ImageBrush remains the bounded RGBA pixel-rectangle fallback, not a texture decoder.

## Input

`Pointer(x,y,down,wheel)`, `Key(key,shift)` and `TextInput(code)` are host-independent inputs. Pointer capture is released on up or cancellation. Keyboard focus skips nonfocusable, hidden and disabled records. Buttons activate on release over the captured element; check boxes toggle and sliders update a normalized value. Text input supports ASCII insertion, caret navigation, deletion and multiline controls. `KeyChord` also supplies Control and Alt modifiers.

`Poll()` returns `available` and `action`. Action kinds are 1 activation, 2 value/text change, 3 focus change 4 captured drag, 5 text commit and 6 invalid numeric commit. Actions carry the element handle, application UserId and pointer position. Drain the queue each update. Its capacity is 256; ActionOverflow reports exhaustion.

The generated Flax catalogue includes MouseButton and GetMouseButton/GetMouseButtonDown/GetMouseButtonUp. The designer uses GetMouseButton(FlaxEngine.MouseButton.Left) for pointer input, plus Tab/Enter and keyboard shortcuts. Native enum calls are covered by headless interpreter/C++ tests; live window interaction remains unverified.

## Verification

Validation/WidgetTree.VoidScript contains behavioral fixtures. Headless checks use actual source, POD math types and drawing stubs; they do not prove Flax's rendering ABI or live editor behavior. Element creation, stable counts, ordering, measurement and arrangement have completed in these checks. Pointer capture, checkbox toggling and FIFO focus/change/activation dispatch also pass the isolated interpreter check. The additional core widget suite covers raw/optimized interpreter and generated C++ behavior; live retained-editor verification is separate. See [Core widgets and panels](UI-Widgets) and run Validation/RunWidgets.cmd. Run Validation/RunUI.cmd layout or Validation/RunUI.cmd input. No editor instances are needed for these checks.

