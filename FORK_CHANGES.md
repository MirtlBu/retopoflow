# Changes in this fork

Based on RetopoFlow 3.4.11 by CG Cookie (GPL 3.0). Modified in December 2026.
Changed places in the code are marked with `[fork]`.

## Flatten selection (`retopoflow/rf/rf_fsm.py`)
Select verts or edges, press `S`, then `X`, `Y` or `Z`. The selection is aligned
to its average position on that world axis and stays on the source surface.
Click or `Enter` to confirm, `Esc` to cancel.

## View shortcuts without a numpad (`retopoflow/rf/rf_fsm.py`)
| Keys | View |
|---|---|
| `Option/Alt+1` | Front |
| `Option/Alt+3` | Right |
| `Option/Alt+7` | Top |
| `Shift+Option/Alt+1/3/7` | Back / Left / Bottom |
| `Option/Alt+5` | Perspective / Orthographic |

## Brighter wireframe defaults (`config/options.py`)
Bigger verts, thicker edges, more opaque verts and edges, lighter faces,
and geometry below the surface stays visible.
