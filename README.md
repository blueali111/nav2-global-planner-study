# Nav2 Global Planner Study

Controlled study of how obstacle layout, robot radius, inflation radius, and global planner choice affect global path planning in ROS 2 Nav2.

## Question

When the map, start, and goal stay fixed, which factors actually change the global path? The study isolates:

- obstacle layout;
- robot radius and inflation radius;
- global planner: NavFn-Dijkstra, NavFn-A*, Smac 2D.

## Setup

- Ubuntu 22.04.5, ROS 2 Humble
- 10 m × 8 m grid maps, 0.05 m per cell
- Pure planning: `map_server` + `planner_server` + static TF; no controller and no `/cmd_vel`
- Metrics: path length, path points, minimum obstacle clearance, planning time, success rate
- 22 configurations / 36 planning runs

## Key results

- **Layout topology matters most.** Blocking the lower corridor increased path length from 8.47 m to 13.06 m (+54.2%). Sealing an already-unused 0.6 m gap changed length by only 2.6%.
- **Robot radius decides narrow-passage feasibility.** In the only-door scene, radius 0.26 m planned successfully; 0.30 m failed.
- **Inflation is not always the bottleneck.** In L0, inflation radius 0.10–0.55 m did not change the path; 0.70 m added only 0.04 m.
- **Planner choice is a trade-off.** NavFn-A* and Smac 2D produced paths 15–17% shorter than Dijkstra, but with smaller minimum obstacle clearance.

## Stack

`ROS 2 Humble` `Nav2` `NavFn` `Smac 2D` `Python` `RViz`
