# Native content files

`VEContentFileProxy` lets C++ register saved VoidScript content in Flax's content browser. The native object owns its type tag, filename defaults, optional snapshot template and create/open callbacks. `NativeContentHost` supplies one small managed ContentProxy adapter because Flax's content database API is C#.

All registered types use `.VoidAsset`. Their payload remains the [anonymous VoidScript source record](Scriptable-Assets), in either text or the versioned binary envelope. This keeps saved data out of `.VoidScript` source discovery. The exact record `Tag` selects the native handler; Asset's second metadata argument is not that type identifier.

## C++ usage

```cpp
#include "VoidScript/Host/ContentFiles/VEContentFileProxy.h"
#include "Engine/Platform/File.h"

// Keep this pointer in your editor/plugin owner.
auto* settingsProxy = ScriptingObject::NewObject<VEContentFileProxy>();
if (!settingsProxy->Register(TEXT("Example.Settings"), TEXT("Settings"), TEXT("NewSettings")))
{
    // Inspect settingsProxy->GetLastError().
    settingsProxy->DeleteObject();
    return;
}
settingsProxy->OpenRequested.Bind([](const String& path)
{
    // Load the asset and show your native or custom asset editor here.
});
```

To enable creation, provide a saved template or bind `CreateRequested`:

```cpp
Array<byte> snapshot;
if (!File::ReadAllBytes(defaultSnapshotPath, snapshot))
    settingsProxy->SetDefaultSnapshot(snapshot);

// Alternatively, bind CreateRequested to write the initial snapshot.
// settingsProxy->CreateRequested.Bind([](const String& path) { ... });

// Show the normal Flax create/rename flow in the current content folder.
settingsProxy->BeginCreate();
```

The template must parse and have the registered Tag. Both text and binary snapshots are accepted. A rejected replacement preserves the previous template. An empty template clears it. A custom CreateRequested callback takes precedence over the template and must finish writing a matching record before returning.

CreateFile rejects existing paths; default template writes use exclusive CreateNew. It also checks the extension and the completed file's Tag. Custom callbacks own their I/O and error reporting. OpenFile checks the current on-disk tag and dispatches only to a matching live registration with a bound OpenRequested callback. The callback opens its own UI; the adapter does not invent an editor window.

## Browser and lifetime

Registration, file actions and callbacks run on the editor thread. The caller retains the VEContentFileProxy object and unregisters it before its owner unloads:

```cpp
settingsProxy->Unregister();
settingsProxy->DeleteObject();
settingsProxy = nullptr;
```

Destruction also unregisters. Tags are unique, and registration handles are never reused. Removing one handler leaves other types registered and never deletes content files. Unknown or invalid `.VoidAsset` files still have browser items; Open reports that a handler or valid record is missing.

Right-click a content folder to use **New > VoidScript Asset > type**. BeginCreate uses Flax's ordinary filename/rename flow. The browser labels registered items with their type display name. Multiple native handlers share one managed proxy: Flax AddProxy replaces proxies of the same managed type, so registering a separate adapter instance per type would silently remove earlier registrations.

The adapter unregisters from ContentDatabase during plugin teardown and reattaches to existing native registrations during managed-host setup. Whole native module replacement still requires native owners to recreate their objects. This registers plain content files, not Flax binary Asset objects; Content.Load is not a loader for these snapshots. Asset serialization remains the ordinary ScriptableAsset blueprint.

## Validation

Set VOID_SCRIPT_CONTENT_PROXY_TEST to a temporary output folder when starting the separate validation editor project. ContentProxySmoke exercises the generated native/managed APIs, multiple registered types, duplicate rejection, text/binary creation, overwrite rejection, content database item discovery and labels, Open/Create callbacks, host detachment/reattachment, independent removal and stale handles. The opt-in test removes only its own uniquely named files and exits its editor process.