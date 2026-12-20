# Windows and UI

Flax loads these scripts as libraries. The editor runner explicitly calls UIProgram.main or DockUIProgram.main through VEInterpreter.Execute, then calls the matching Destroy node when stopped. These libraries do not declare [ProgramEnttry].

## Native window sample

Open **Tools → VoidScript: Open UI Window** in Flax Editor. The program is
`Content/VE_UILayer/Window.VoidScript`. Edit its `Draw` and `Update` nodes,
then save the file to compile and update the live window. Close UI Window releases
 the program; Open UI Window can explicitly restart it.

The native constructor, callback binding and Show call are all VoidScript:

```voidscript
graph Window : FlaxEngine.Window
{
    node Make(in const FlaxEngine.CreateWindowSettings& settings)
    {
        base.Make(settings);
        BindDraw(Draw);
        BindUpdate(Update);
        Show();
    }
    node Draw() { /* reflected Render2D calls */ }
    node Update(in float deltaTime) { /* UI update */ }
    node Destroy() { base.Destroy(); }
}
```

Reflection discovers public native `Delegate<>` and `Delegate<float>` fields and
emits visible BindDraw/BindUpdate source declarations plus their C++ invocation
adapters. There is no handwritten window host, draw proxy or update proxy.
The small C# Tools launcher loads this file and pumps the generic interpreter
compilation update from EditorUpdate, so saved edits work outside play mode.

A named node used as the binding argument becomes an Event value. The compiler
checks its parameter signature against the reflected delegate; raw addresses and
incompatible targets are rejected. Instance targets capture a borrowed shared slot,
so callbacks stop when their graph dies without creating an ownership cycle.
Native delegates retain a revocable callback target; module teardown revokes it
before freeing interpreter methods. These callbacks execute on the host's calling
thread and require serialized access to the interpreter.

Current scope: no-argument and one-float void callbacks; library functions and
methods bound inside their own graph are supported. These callbacks currently use
the interpreter. PreferedCppCompile falls back with an explicit diagnostic for a
module containing callback targets. Native callback code generation, other delegate
signatures, explicit unbinding and persistent Event fields are follow-up work.
Compatible edits preserve the native window and fields, and retarget existing
Draw/Update leases to the replacement module and graph. Changed callback signatures
or incompatible fields reject the replacement and leave the last good code active.

Validation: `Tests/WindowProjection/RunLive.ps1` starts Flax with its real graphics
device and executes this source, checking signature rejection, native construction,
Show, Render2D Draw, float Update and destruction. `Tests/NativeCallbacks/Run.cmd`
uses AddressSanitizer to verify copied native callback leases and revocation.

## Dockable editor window

Tools -> VoidScript: Open Dockable UI Window runs Content/VE_UILayer/EditorWindow.VoidScript through the generic interpreter. VEEditorDockWindow is the C++ model, automatically reflected as FlaxEngine.EditorWindow. The managed EditorDockHost supplies Flax's docking shell and calls VEEditorWindowBridge for Draw, Update, size and close events. UI behavior and Render2D calls remain in VoidScript.

Call ShowDocked() or ShowFloating() from source. Updates run independently of play mode. Compatible saved edits replace callbacks while retaining the window and instance state. Close UI Window tears down the current UI program; Open UI Window still selects the separate native OS-window sample.

Tests/EditorDock/RunHost.ps1 covers creation, drawing, update, float/redock, saved-edit callback replacement, cleanup and stale handles. The old UI prototype remains a historical test fixture, not a loaded implementation.

## Canvas layout skeleton

`Content/VE_UILayer/Layout.VoidScript` uses the reflected Flax `Rectangle` and
`Float2` types. All layout operations are high-level nodes, with branchless anchor
math. Flax coordinates are top-left / Y-down.

- `UI.Anchors`: normalized Min/Max vectors. Equal values fix an axis; different values stretch it.
- `UI.CanvasSlot`: anchors, signed edge offsets and draw order for one child attachment.
- `UI.CanvasAttachment`: parent/child IDs, slot and arranged bounds, owned by a panel.
- `UI.ElementState`: blueprint injecting bounds, desired size and dirty flags.
- `UI.CanvasLayout.Arrange`: computes initial absolute bounds from anchors and offsets.
- `UI.CanvasLayout.Resize`: moves the current child's edges by the change in their parent anchor positions.

For parent `{Location={10,20},Size={800,600}}`, center anchors `.5/.5` and offsets
`{-50,-20}/{50,20}` produce `{Location={360,300},Size={100,40}}`.
Full stretch with offsets `{20,10}/{-30,-15}` produces
`{Location={30,30},Size={750,575}}`. Signed maximum offsets represent inward
margins when negative. The same edge equation covers both fixed and stretch
anchors, without a switch between position/size and margin interpretations.
Sizes clamp to zero. This storage convention is not a copy of UMG's offset serialization.

On parent changes, call Resize for every attached child, even clean children,
then update LastRect once after the pass. On slot edits/reparenting, call Arrange
from the slot configuration. Do not apply both operations for the same change.
Incremental resizing preserves user-edited child bounds; Arrange recomputes from
configured offsets. Clamping loses negative-size information, so recompute from
slot settings after an over-constrained layout if the original margins must be restored.

The future inspector should display the selected child's widget properties and
its attachment's slot properties together. The parent chooses the slot kind.
Reparenting replaces/converts attachment data, not the widget type.
Entity allocation, child collections, traversal/scheduling, rendering, anchor
handles and inspector UI are not implemented by this skeleton. Existing
component drafts are preserved.

`Validation/Run.cmd` includes `Validation/UILayout.VoidScript`: center, stretch,
mixed axes, resizing, translation and oversized margins run in interpreter and
compiled C++, with and without optimization. These standalone tests extract the
public fields of the actual generated Flax math declarations as plain data; they
test layout behavior, not Flax's native ABI. The plugin build separately compiles
the actual generated native adapters and checks native field offsets.
## UI composition skeleton

The file/type names follow Unreal's UI roles, with VoidScript blueprints preferred
for reusable behavior. `UI.Widget` supplies runtime identity and shared lifetime.
Visual state, panels, controls, text layout and slot policies are compile-time
compositions. Their fields and nodes will be inserted into the owning graph.

| Folder | Declarations |
| --- | --- |
| `Core/` | Widget graph; Visual, PanelWidget, ContentWidget, UserWidget and TextLayoutWidget blueprints |
| `Panels/` | CanvasPanel, HorizontalBox, VerticalBox, GridPanel, UniformGridPanel, Overlay, ScrollBox, WidgetSwitcher, WrapBox, SizeBox, ScaleBox and Border blueprints |
| `Widgets/` | Button, CheckBox, TextBlock, RichTextBlock, BrushWidget, Spacer and NamedSlot blueprints |
| `Slots/` | PanelSlot and parent-specific slot policy blueprints |
| `Enums/` | Visibility, HorizontalAlignment, VerticalAlignment, SizeRule, Orientation, Clipping and Stretch |
| `Blueprints/` | WidgetState, PanelChildren, SlotState, CanvasLayoutState, BoxLayoutState and GridLayoutState composition points |

Widget-capability blueprints keep `UI.Widget` as their base recipe, so a concrete
graph can be declared with `graph ButtonInstance : UI.Button { }`. Blueprint base
expansion inserts the behavior and retains the single Widget runtime base. Named
composition inserts only the behavior into an existing owning widget. No separate
shared Button, PanelWidget, TextLayoutWidget or slot-policy object is created for
those compositions.

`UserWidget` is the placeholder for UI-editor-authored reusable composition. The
future UI editor will emit the authored blueprint and generate a concrete Widget
graph when an independent instance is needed. This is the intended design, not an
implemented UI code-generation feature. A typical source shape will be
`graph MainMenuInstance : UI.UserWidget { }`.

A separate runtime widget is still needed when a child requires its own tree
identity, references, focus or events. The editor must choose those instance
boundaries explicitly. Merely switching a graph inheritance chain to blueprints
would not save base allocations: graph base data already lives in the derived
payload. The savings come from avoiding extra runtime capability/slot objects and
unnecessary wrapper widgets.

Slots are policies composed into their owner. Slot buffers are declared to hold
concrete value structs containing child references and layout settings;
`Array<CanvasPanelSlot>` is not a runtime array type because CanvasPanelSlot is a
blueprint. Slot storage and lifecycle APIs are now declared; their TODO bodies do not perform allocation, ownership, event binding, rendering or layout.

Existing Window, EditorWindow, Layout and Vector2Properties sources remain earlier
work. CanvasSlot in Layout is the earlier value configuration. The new
CanvasPanelSlot blueprint and the earlier layout code are not wired together yet.
References checked against Epic's UE5 documentation:
[UMG slots](https://dev.epicgames.com/documentation/en-us/unreal-engine/umg-slots-in-unreal-engine),
[PanelWidget](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/UMG/UPanelWidget?application_version=5.8),
[ContentWidget](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/UMG/UContentWidget?application_version=5.8),
[PanelSlot](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/UMG/UPanelSlot?application_version=5.8),
[TextLayoutWidget](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/UMG/UTextLayoutWidget),
[alignment](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/SlateCore/EHorizontalAlignment),
[size rules](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/UMG/ESlateSizeRule__Type),
[clipping](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/SlateCore/EWidgetClipping),
[stretch](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Slate/EStretch__Type?application_version=5.8).

## State and API skeleton

The skeleton now includes widget identity/state, bounds, dirty flags, visual transform, input records, measure/paint contexts, control signals and layout API signatures. All new node bodies are explicitly TODO. They are source contracts for the next implementation pass, not runnable controls; output parameters remain unset until those bodies are implemented. Event declarations describe hooks only: no binding or dispatch is wired up.

`SlotEntry<Settings>` is a value record containing a child ID and typed layout settings. `PanelChildren<Settings>` declares an `Array<SlotEntry<Settings>>`; `ContentWidget<Settings>` declares one inline entry. Parent-specific slot blueprints compose settings into the owner and are never array element types. Widget and child IDs are placeholders (zero means unset); allocation, ID lookup, retention and cycle prevention still need implementation.

The data folder supplies margin, canvas alignment/auto-size, box sizing/alignment, grid spans, wrap settings and input/reply records. CanvasPanelSlotData extends the existing CanvasSlot value configuration. Existing CanvasLayout calculations remain separate from the new TODO panel methods. FontResource is an opaque placeholder handle with no host binding or ownership policy yet. Drawing uses the IBrush contract instead of an image resource field.

Text and names declare UTF-16 storage and captured-length setters. UserWidget remains a blueprint composition recipe for future UI editor output. No visual editor or docking system is added by this pass.
## Brushes

`UI.IBrush` owns the drawing contract: `Draw(context, bounds)` and `GetDesiredSize(out size)`. A brush implementation can draw a solid fill, texture, material/shader, or custom visual. Widgets provide arranged bounds and paint context; rendering details belong to the brush. Texture and shader widgets are therefore unnecessary.

`UI.BrushWidget` is the general brush presenter, replacing the image-only skeleton. Button exposes Normal/Hovered/Pressed/Disabled brushes; CheckBox exposes Unchecked/Checked/Disabled brushes; Border exposes Background/Border brushes. Text still uses its text layout capability.

These interface fields are unbound contracts in this skeleton. Brush implementations, binding, lifetime management, state selection and drawing remain TODO. No native renderer calls or shader compiler are added here.

## Source-backed brush assets

BrushSettings and ScriptableBrush use declared Asset and Savable tags. ScriptableBrush composes the standard ScriptableAsset blueprint and exposes snapshot/file save and load methods. The implementation filters reflected fields in ordinary VoidScript, stages writes, and saves an anonymous source record. Text and versioned binary envelopes are supported. Preset libraries remain ordinary const source fixtures.

See [scriptable assets](Scriptable-Assets) for APIs, file format, ownership and current saved-type restrictions. Brush rendering, editor importing and general UI event binding remain outside this skeleton.