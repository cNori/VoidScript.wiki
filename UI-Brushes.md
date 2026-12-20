# Graph brushes

The three concrete brush types are graphs implementing UI.IBrush. Each has explicit Make, destination.Copy(source), Destroy, GetDesiredSize and Draw nodes. They have separate data and behavior; none is a blueprint or value struct. General interface event binding is still unfinished, so current widget consumers use explicitly typed brush calls.

| Graph | Behavior |
| --- | --- |
| UI.ColorBrush | Solid fill or outline; RGBA tint, desired size, border thickness, context opacity and clipping. Marked scalar fields can be saved through ScriptableAsset<ColorBrush>. |
| UI.TextBrush | Owns Array<char8>; Make(text), SetText, deep Copy, glyph scale, tint and bitmap drawing. A final NUL is excluded from displayed length. This backend supports the existing ASCII glyph set, not Unicode shaping or a font asset. |
| UI.ImageBrush | Owns Array<uint> pixels, width and height; SetPixels validates extent/count before replacing data. Packed pixels are 0xRRGGBBAA, row-major. Draw uses nearest-neighbor pixel rectangles, with opacity and clipping. |

ImageBrush is an explicit software fallback limited to 64 by 64 pixels. It does not claim texture loading, image decoding, GPU texture sampling or filtering bindings that the host does not expose. Failed extent/count checks preserve the previous image. Empty images draw nothing. Explicit Copy produces independent pixel/text storage; ordinary graph references retain identity according to the graph lifetime rules.

The designer BrushSurface now owns ColorBrush; LabelSurface owns TextBrush. BrushWidget/Button expose a typed ColorBrush paint overload, and TextBlock's typed bitmap text paint path uses TextBrush. The legacy ScriptableBrush remains for existing callers and asset fixtures. These changes add no native or C# application code.

All three graphs and modified consumers pass the current parser. Native-window rendering and interpreter/C++ behavioral parity for these new brush implementations have not yet been verified.