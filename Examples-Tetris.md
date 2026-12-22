# Tetris example

The maintained source is `Content/Examples/HL-Tetris.VoidScript`, with the playable frontend in `Content/Examples/HL-Tetris-Screen.VoidScript` and scene `Content/Examples/HL-Tetris.scene`.

## Gameplay

The game implements a seven-piece bag, four-by-four pivot rotation with simple kicks (not SRS), collision, soft/hard drop, row compaction, scoring, pause/restart and a ghost snapshot. HLTetrisGame owns the board and bag, with explicit Make, deep Copy and Destroy implementations. TetrisBuffer contains real typed-memory instructions; it has no external game helpers.

Both files include Standard.VoidScript. Math, pointer assignment, Branch, ForLoop, ForLoopWithBreak and While come from the standard library. Tetris has no private loop macros. Each branch/loop has explicit execution connections; ordinary helper nodes provide clear sequential stages.

The frontend owns an actual `HLTetrisGame game` graph field. Its Entry library constructs, updates, draws and destroys that instance. Flax runs this as a library, with GraphName set to Entry; there is no ProgramEnttry marker.

## Flax bindings

Input uses generated `FlaxEngine.Input` nodes and `KeyboardKeys`. Drawing constructs native Rectangle/Color values in declared library storage, then calls generated Render2D nodes. Bitmap glyphs and decimal formatting live in VoidScript. The screen component supplies the rendering context; Screen.Width/Height report its current viewport dimensions.

Regenerate the host bindings with `Tools/GenerateHostBindings.cmd <active Flax checkout>`. The generator reads compiler options from VoidScriptProject.VoidProject. The unexported CreateWindowSettings::TypeInitializer remains metadata-only.

## Play

Open the scene, press Play and focus the Game view.

| Input | Action |
| --- | --- |
| Left/right | Move; initial repeat delay 0.18 s, then 0.07 s |
| Up | Rotate |
| Down | Repeated soft drop |
| Space | Hard drop |
| P | Pause/resume |
| R | Restart |

Scene paths are relative to the project root. When hosted as a plugin in another project, select the corresponding Plugins/VoidScript/Content paths in the screen component.

## Validation

`Validation/RunTetrisGame.cmd` checks movement, pause, hard drop, restart, line clearing/compaction, rendering snapshots and compatible live-state migration in debug/optimized instruction execution, plus emitted C++ execution. It also checks collection of independent semantic, attribute and function diagnostics. Parser errors stop dependent validation.

`Validation/RunNativeEnums.cmd` checks exact enum identity and raw ASM calls through the generated native bridge. `Validation/RunFunctionJit.cmd` checks safe publication and native/interpreter state sharing.

The live Flax test changed the background tint during one play session (revision 1 to 2) with the board intact. An unresolved Draw call was rejected while revision 2 kept rendering and gameplay continued. Restoring valid source installed revision 3 without restarting play. Test edits were removed.

Generated assembly and C++ belong in Cache, not beside authored Content source.
