# Tetris example

The maintained source is Content/Examples/HL-Tetris.VoidScript, with the playable frontend in Content/Examples/HL-Tetris-Screen.VoidScript and scene Content/Examples/HL-Tetris.scene.

## Gameplay library

The high-level source implements seven-bag randomization, four-by-four pivot rotation with simple kicks (not SRS), collision, soft/hard drop, row compaction, scoring, pause/restart and a ghost snapshot. Buffer helpers and input state are ordinary VoidScript libraries, not imaginary TetrisHost/TetrisBuffer native functions.

The frontend owns an actual HLTetrisGame game graph field. Its Entry library constructs, updates, draws and destroys that instance. A library is static storage and does not stand in for the graph receiver. Flax runs this as a library; there is no ProgramEnttry marker.

Typed memory holds the board and bag. Explicit Make/Destroy manage allocations. Snapshot data uses flat y*10+x indexing. Native rendering/input crosses the generated binding boundary, keeping gameplay compatible with the generic interpreter.

## Play in Flax

Open the scene, press Play and focus the Game view.

| Input | Action |
| --- | --- |
| Left / right | Move; initial repeat delay 0.18 s, then 0.07 s |
| Up | Rotate |
| Down | Repeated soft drop |
| Space | Hard drop |
| P | Pause/resume |
| R | Restart |

The C++ screen component supplies the rendering context. The source frontend draws the board, ghost, next piece, HUD and overlays using reflected Screen calls. Use project source folders or explicit component source/library overrides to select the example; component paths depend on whether the plugin is hosted at project root or under Plugins/VoidScript.

## Validation

Tests/HLTetris/Run.cmd covers gameplay and emitted C++; Tests/ScreenTetris/Run.cmd reflects the screen API and compares recorded input/draw behavior across VM and native modes. The tests are local developer fixtures under the currently ignored Tests directory; they are not shipped executable APIs.

Old manually expanded listings are historical regression fixtures, not the authoritative language reference. Put generated assembly/C++ in cache or test output, not beside authored Content source.
