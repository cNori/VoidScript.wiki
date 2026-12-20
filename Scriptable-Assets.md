# Scriptable assets

Asset selection and save/load orchestration are implemented in `Content/Standard/ScriptableAsset.VoidScript`. The compiler supplies ordinary typed reflection views. Automatically generated native bindings expose general field inspection, source records, value conversion and file I/O. Native helpers contain no Asset/Savable policy.

```voidscript
[Asset(false,u8"Example.Settings")]
struct Settings
{
    [Savable] int Width = 96;
    int PreviewRevision = 0;
}

graph SettingsOwner
{
    Settings Value;
    ScriptableAsset<Settings> Persistence;
public:
    node Make() {}
    node Copy(in const SettingsOwner& source)
    {
        Settings.Copy(Value,source.Value);
    }
    node Destroy() {}
}
```

`ScriptableAsset<T>` is a fieldless blueprint. Its methods inline into its owner. `AssetAttributeSaveSnapshot(value)` returns an owned source-text handle and success. `AssetAttributeLoadSnapshot(value,snapshot)` mutates writable data and returns success. Release a snapshot with `VoidScriptRuntime.ReflectionServices.ReleaseText`. `SaveFile(value,path)` and `LoadFile(value,path)` manage those temporary handles themselves. Paths use captured UTF-8 character arrays.

Saving requires `[Asset]` on T and includes only its `[Savable]` fields. Loading checks the type tag, field names, writable storage and exact field types. It prepares all values first, then commits them; a rejected field cannot leave earlier fields partially updated. Missing fields preserve their current values. Present unmarked/unknown fields are rejected. Saving a marked struct field includes that struct's complete value.

## File shape

Files contain an anonymous source record, without a library or executable wrapper:

```voidscript
{
    const char8[] Tag = u8"Settings";
    const char8[] MetadataSource = u8"u8\"Example.Settings\"";
    const {int Width} Data = {96};
}
```

Tag stores the qualified type identity. MetadataSource preserves the second Asset argument as source text; this version does not evaluate arbitrary metadata expressions into a second runtime object. Parsing reuses the ordinary field parser through a temporary Document struct. The temporary wrapper is never written to disk.

`Asset(true,header)` selects a versioned binary source-record envelope: VSRC plus version byte 1, an eight-byte little-endian source length, then UTF-8 source. It is not a native memory dump and does not contain process pointers. Truncated or inconsistent lengths fail.

## Reflection and lifetime

Generated `Type.GetReflection(value)` returns borrowed type and data addresses. A graph view points to its live payload and fails when the graph is null/destroyed. Runtime descriptors retain declaration and field attributes in both execution backends. Reflection text, record and prepared-write handles have explicit release functions. These low-level addresses must not outlive their source object.

Supported saved values currently include scalar numbers/bools, reflected data structs, fixed arrays and owned arrays of unmanaged elements, including character arrays. Source snapshots copy array storage independently.

Saved graph/interface/Wildcard handles, memory addresses and events require a persistent identity representation and are explicitly rejected. Managed array elements, active union selection, opaque native records, half conversion and nonfinite floats are also rejected. Root graphs with supported saved data fields are supported. This version does not add an editor content importer or automatic graph-reference reconstruction.

## Brushes

`UI.ScriptableBrush` composes `ScriptableAsset<UI.ScriptableBrush>` and exposes snapshot and file methods directly. Its marked Settings field contains desired size, RGBA values, margins, border/corner settings and a resource path. The path is persisted as text, not a renderer pointer. GetSettings/Apply and graph Copy retain independent text storage. Brush drawing and interface event binding remain UI skeleton work.

Validation runs text/binary/file and brush graph roundtrips, wrong tags, type/value mismatches, malformed records and atomic failure checks through raw/optimized interpreter and both generated C++ modes. `Assets/EditorBrushes.VoidScript` remains a const preset library, separate from anonymous saved asset files.
## Content browser registration

Use .VoidAsset for saved content to keep it separate from compilable source. [VEContentFileProxy](Native-Content-Proxy) registers native editors and creation templates by the saved Tag. A single managed adapter connects those registrations to Flax's content database. Adding Asset metadata does not itself register a native editor or convert a snapshot into a Flax binary Asset.
