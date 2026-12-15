# Task 1: map the room, then fetch the cubes

[← Overview](../README.md)

![Task 1](../media/task1_map_and_fetch.gif)

*8x speed. [Video at normal speed](../videos/task1_map_and_fetch.mp4). Left: Gazebo. Right: RViz with the map that the robot made, the lidar points (red), the costmap and the planned path (blue).*

The robot starts at the west side of the room and knows nothing about it. It makes a map with the lidar, then takes the four
cubes out of the shelf, one after the other, and drops each into the bin on the table (`workspace.world`).

In this task the positions of the cubes come from Gazebo (ground truth). Driving, the map and the docking use only the lidar and
the wheel odometry. Task 2 does without ground truth.

## 1. The map

`slam_toolbox` (online, asynchronous) builds the map while Nav2 drives along 8 points around the room and back to the start.
Nav2 plans in the map as it grows; unknown cells may be driven through. The robot drives at up to 0.35 m/s.

| | |
|---|---|
| Resolution | 5 cm |
| Size | 6.1 x 4.6 m (121 x 92 cells) |
| Time | 71 to 77 s for the round |

![Map](../media/map.png)

Walls, the pillar, the crates, the cabinet and the small box are solid. The shelf is the dotted line at the right: the lidar
sees its second beam and the uprights. The table at the bottom right is the outline of its lower board.

## 2. The trips

For each cube:

| Step | How |
|---|---|
| Drive to the shelf | Nav2 to a point 0.5 m in front of it, AMCL for the position in the map |
| Dock | The lidar fits a line to the shelf's beam; the robot turns square to it and drives in until the bumper is 27 cm away |
| Take the cube | MoveIt: in front of the cube, straight in, close, 2 cm up, straight out (Pilz PTP and LIN) |
| Fold | The arm with the cube folds over the base |
| Back off | 35 cm straight back, then Nav2 to the table |
| Dock | At the table's lower board, 6 cm |
| Drop | Above its corner of the bin, open |

### Docking

The lidar points within 30 cm to the left and right of the middle that are less than 1.5 m away are fitted with a line
$x = a\,y + b$ (least squares, in the lidar's frame). $b$ is the distance straight ahead, $\arctan a$ the angle of the surface.
The robot turns with $\omega = -1.5 \arctan a$ and, once it is square within 3 degrees, drives with $v = 0.8\,(b - b_{wanted})$,
both limited. It stops when it is within 4 mm and 0.35 degrees.

Nav2 alone stops within 6 cm and 3 degrees (its goal tolerance). The arm needs more: the shelf is the obstacle it has to reach into.

### Why the arm stands where it stands

The UR5e reaches about 0.85 m from its shoulder. The cubes are 0.6 m in front of the arm's base after docking, between 0.5 and 1.2 m high.
For the bin the robot docks closer: the bin's corners are 0.48 to 0.60 m away and the gripper has to be 1.19 m high, 0.55 m above the shoulder,
so the wrist is $\sqrt{0.6^2 + 0.55^2}$ = 0.81 m from the shoulder at most.

## Results

| Test | Result |
|---|---|
| Mapping round, 5 times (after the last change of the route) | 8 of 8 points reached every time, 71 to 77 s |
| Four cubes, the layout of `workspace.world` (with the mapping before it), 4 runs | 3 of 4 with all four cubes in the bin (362 to 387 s). In one, Nav2 could not leave the table after the first cube, see below |
| Four cubes in random places on random racks, turned by up to 12 degrees, 4 layouts | 4 of 4 with all four cubes in the bin, 16 of 16 cubes, 338 to 423 s |

Success was judged with Gazebo's positions of the cubes. The docking ended 27 cm from the shelf and 6 cm from the table, square within
0.0 to 0.3 degrees. A trip from the shelf to the table took 7 to 10 s of driving, back 14 to 26 s (Nav2 goes around the pillar).

## What went wrong on the way

- **The base slipped.** A four-wheeled base that turns in place drags its wheels sideways. In Gazebo it turned 76 degrees when 172 were commanded,
  and moved 0.5 m sideways while doing it, in both physics engines tried. The base is now moved by its velocity, and the odometry gets the errors
  of real wheels added (see the [overview](../README.md#the-robot)).
- **The lidar did not see the table.** At first it was 0.4 m high, below the shelf's beam and above nothing of the table but its legs. Now it is
  0.475 m high, and the table has a lower board, as many workbenches do.
- **The bin was out of reach** from where the robot docked. The bin is now nearer the table's edge, and the robot docks 6 cm from the table.
- **Nav2 could not leave the table** in one of the runs on screen: three times in a row it did not reach the shelf. The cause was not
  found, as the log of that run was lost. The likely one is that after the drop the robot still stood inside the space that the
  costmap keeps free around the table. Now Nav2 gets three tries, and before each new one the robot backs off another 25 cm. This
  retry has not been needed since, so it is not tested yet.
- **The mapping stack kept running.** After the mapping, slam_toolbox still published the map and the robot's pose next to AMCL.
  The demo now stops its whole process group.

## Limits

- The base is an ideal velocity-controlled base, without wheel slip; only its odometry has errors.
- The two places to go to are given in the map. The positions of the cubes come from Gazebo (task 2: from the camera).
- The lidar sees only one plane, 0.475 m high. What is lower or higher, like the table's top, is not in the map: the table is only in it
  because of its lower board.
- One cube per trip. The robot goes back and forth four times.
