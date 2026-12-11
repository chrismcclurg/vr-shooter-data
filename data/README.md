# data/

| Path | Contents |
|---|---|
| `trajectories/` | the 211 runs, one folder each (below) |
| `maps/` | building layouts for `columbine`, `parkland`, `newtown` and `uvalde` ([below](#maps)) |
| `incidents/` | timelines of five real shootings ([below](#incidents)) |
| `pedestrian/` | ETH/UCY pedestrian tracks (five scenes), a third-party benchmark used to train a baseline |

## Runs

| Folder in `trajectories/` | Label | Runs | Contents |
|---|---|---|---|
| `2023_preliminary/` | E1 | 30 | early 2023 study with incomplete data collection: position and gun use only ([note](#2023_preliminary)) |
| `2023_no-robot/` | E2 | 30 | occupied school, collected September-October 2023 |
| `2024_no-robot/` | E3 | 30 | occupied school, collected October-December 2024; also the control group of the robot study |
| `2024_robot-aggressive-low/` | E4 | 30 | robot approaches aggressively, low distraction (`AL`) |
| `2024_robot-aggressive-medium/` | E4 | 30 | robot approaches aggressively, medium distraction (`AM`) |
| `2024_robot-aggressive-high/` | E4 | 30 | robot approaches aggressively, high distraction (`AH`) |
| `2024_robot-passive-high/` | E4 | 30 | robot approaches passively, high distraction (`PH`) |
| `2018_parkland-reconstruction/` | R1 | 1 | reconstruction of the Parkland shooting |

Each folder holds `P00`, `P01`, ... `trajectories/runs.csv` lists every run with its label,
condition and where it came from.

### 2023_preliminary

This was an early study, run before data collection was complete. It was used only for a
meta-analysis of participants' subjective responses and tendencies (the responses are not in this
repository). No people or doors were logged, and its coordinates do not share the origin of the
other runs, so do not plot these positions on `maps/` or pool them with the other trajectories.

## Files in a run

All files are CSV with one value per cell, sampled at 2 Hz. An empty cell means not recorded.

| File | Columns |
|---|---|
| `shooter.csv` | see below, one row per time step |
| `npcs.csv` | `step, npc, x, y, z, alive, visible`, one row per person per step |
| `doors.csv` | `step, door, x, y, z, open, visible`, one row per door per step (not in `2023_preliminary`) |
| `robots.csv` | `step, robot, x, y, z, visible, in_fovea, in_central_view` (robot runs only) |

| `shooter.csv` column | Meaning |
|---|---|
| `step`, `t` | row number from 0; seconds since shooting began |
| `x, y, z` | position as recorded (`z` is height) |
| `x_smooth, y_smooth, z_smooth` | moving-average position (`2024_no-robot` and robot runs) |
| `heading` | facing direction in map coordinates, degrees |
| `rot_x, rot_y, rot_z` | head rotation as reported by Unity, degrees (all but `2023_preliminary` and `2018_parkland-reconstruction`). `heading = (180 - rot_y) mod 360` |
| `eye_x, eye_y, eye_z` | gaze point |
| `eye_diam_left, eye_diam_right` | pupil diameters (-1 when not measured) |
| `eye_object` | object looked at |
| `gun_shots, gun_reloads, gun_dryfires` | cumulative counts |
| `shots_at_robot` | cumulative count (`2024_no-robot` and robot runs) |

Positions are in map units (but see `2023_preliminary`). `npc` and `door` identify the same one across the steps of a run.

## Maps

One folder per building. Cells are 3 map units wide.

| File in `maps/<building>/` | Contents |
|---|---|
| `nodes<floor>.csv` | grid of room ids |
| `map<floor>.csv` | grid of walls (`columbine`, `parkland`) |
| `def.csv` | one row per room: `node, access, location, connectivity` (neighboring rooms), `inside` (cell count) and room-type flags |
| `floor<floor>.png`, `connectivity.png` | pictures of the floors and the room graph |

`columbine/` also has `doors.csv` (door positions, Unity coordinates), `distances.csv` (distance for
each path through three adjacent rooms) and `R1`, `R2` columns in `def.csv`.

In `parkland/def.csv`, rooms 108, 118 and 128 differ between analyses: `access` (trajectory
prediction) marks them inaccessible and `access_des` (discrete-event simulation) accessible.

## Incidents

`incidents/<school>-<shooter>/` follows a shooter through a real event. Nodes are the room ids in that
building's `def.csv`.

| File | Columns |
|---|---|
| `shooter.csv` | `step, time, node`: one row per observation, with the clock time (`hh:mm:ss`) and the shooter's node |
| `targets.csv` | `step, node_1, node_2, ...`: the target nodes, one row for every step |
| `victims.csv` | `step, node_1, node_2, ...`: the victim nodes, one row for every step |

Rows have as many `node_` columns as the busiest step needs; unused ones are empty.

## Loading

```python
import pandas as pd

shooter = pd.read_csv("data/trajectories/2024_robot-aggressive-high/P00/shooter.csv")
runs = pd.read_csv("data/trajectories/runs.csv")
```

## Matching other releases

`trajectories/runs.csv` gives each run's earlier Excel file (`old_excel`, available in this repository's git
history) and its folder in the analysis repositories (`vr_shooter_lstm`, `vr_shooter_hri`).
In `2024_robot-passive-high/` the participant numbers differ from the old Excel files.

The discrete-event simulation repository ([vr-shooter-des](https://github.com/chrismcclurg/vr-shooter-des))
numbers these runs as `E2` and `E3` (no robot), `E4` (aggressive, high distraction) and `E5` (passive,
high distraction), with the same participant numbers as the old Excel files.

`data/pedestrian/` is not covered by this repository's license; cite the ETH (Pellegrini et al.,
2009) and UCY (Lerner et al., 2007) datasets if you use it.
