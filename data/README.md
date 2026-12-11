# data/

| Path | Contents |
|---|---|
| `trajectories/` | the 211 runs, one folder each (below) |
| `maps/` | `columbine/` (2 floors) and `parkland/` (3 floors): `map*.csv` walls, `nodes*.csv` room ids, `def.csv` accessible rooms; `columbine/doors.csv` door positions (Unity coordinates) |
| `pedestrian/` | ETH/UCY pedestrian tracks (five scenes), a third-party benchmark used to train a baseline |

## Runs

| Folder in `trajectories/` | Label | Runs | Contents |
|---|---|---|---|
| `empty-school/` | E1 | 30 | no other people; position and gun use only |
| `no-robot-2023/` | E2 | 30 | occupied school, collected September-October 2023 |
| `no-robot-2024/` | E3 | 30 | occupied school, collected October-December 2024; also the control group of the robot study |
| `robot-aggressive-low/` | E4 | 30 | robot approaches aggressively, low distraction (`AL`) |
| `robot-aggressive-medium/` | E4 | 30 | robot approaches aggressively, medium distraction (`AM`) |
| `robot-aggressive-high/` | E4 | 30 | robot approaches aggressively, high distraction (`AH`) |
| `robot-passive-high/` | E4 | 30 | robot approaches passively, high distraction (`PH`) |
| `parkland-reconstruction/` | R1 | 1 | reconstruction of the Parkland shooting |

Each folder holds `P00`, `P01`, ... `trajectories/runs.csv` lists every run with its label,
condition and where it came from.

## Files in a run

All files are CSV with one value per cell, sampled at 2 Hz. An empty cell means not recorded.

| File | Columns |
|---|---|
| `shooter.csv` | see below, one row per time step |
| `npcs.csv` | `step, npc, x, y, z, alive, visible`, one row per person per step |
| `doors.csv` | `step, door, x, y, z, open, visible`, one row per door per step (not in `empty-school`) |
| `robots.csv` | `step, robot, x, y, z, visible, in_fovea, in_central_view` (robot runs only) |

| `shooter.csv` column | Meaning |
|---|---|
| `step`, `t` | row number from 0; seconds since shooting began |
| `x, y, z` | position as recorded (`z` is height) |
| `x_smooth, y_smooth, z_smooth` | moving-average position (`no-robot-2024` and robot runs) |
| `heading` | facing direction in map coordinates, degrees |
| `rot_x, rot_y, rot_z` | head rotation as reported by Unity, degrees (all but `empty-school` and `parkland-reconstruction`). `heading = (180 - rot_y) mod 360` |
| `eye_x, eye_y, eye_z` | gaze point |
| `eye_diam_left, eye_diam_right` | pupil diameters (-1 when not measured) |
| `eye_object` | object looked at |
| `gun_shots, gun_reloads, gun_dryfires` | cumulative counts |
| `shots_at_robot` | cumulative count (`no-robot-2024` and robot runs) |

Positions are in map units. `npc` and `door` identify the same one across the steps of a run.

## Loading

```python
import pandas as pd

shooter = pd.read_csv("data/trajectories/robot-aggressive-high/P00/shooter.csv")
runs = pd.read_csv("data/trajectories/runs.csv")
```

## Matching other releases

`trajectories/runs.csv` gives each run's earlier Excel file (`old_excel`, available in this repository's git
history) and its folder in the analysis repositories (`vr_shooter_lstm`, `vr_shooter_hri`).
In `robot-passive-high/` the participant numbers differ from the old Excel files.

`data/pedestrian/` is not covered by this repository's license; cite the ETH (Pellegrini et al.,
2009) and UCY (Lerner et al., 2007) datasets if you use it.
