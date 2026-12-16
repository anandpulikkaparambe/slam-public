# SLAM: a mobile manipulator that maps a room and fetches cubes

A four-wheeled robot with a UR5e arm in Gazebo. It makes a map of the room on its own, then drives between a shelf
and a table, takes the cubes out of the shelf and drops them into a bin on the table, 1.6 to 2.2 m away. Tasks 1 and 2 use a lidar;
task 3 does without it, with four depth cameras and visual SLAM, and finds the shelf and the table in its 3D map by itself.
ROS 2 Humble, Ignition Gazebo Fortress, slam_toolbox, RTAB-Map, Nav2, MoveIt 2, YOLOv8.

| Task 1: map, then fetch | Task 2: lidar and camera only |
|---|---|
| ![Task 1](media/task1_map_and_fetch.gif) | ![Task 2](media/task2_lidar_and_yolo.gif) |

**Task 3: cameras only, no lidar**

![Task 3](media/task3_cameras.gif)

*8x speed (task 2: 10x, task 3: 4x). Left in each: Gazebo. Right: RViz with the map, the lidar points (red), the costmap and the planned path (blue); in task 2 also what
YOLOv8 sees in the wrist camera. In task 3 the RViz map is the one RTAB-Map made from the cameras, and the red points are the scan from the cameras.
Videos at normal speed: [Task 1](videos/task1_map_and_fetch.mp4) · [Task 2](videos/task2_lidar_and_yolo.mp4) · [Task 3](videos/task3_cameras.mp4)*

| # | Task | Result |
|---|---|---|
| 1 | [Map the room, then fetch the cubes](task1_map_and_fetch/README.md) | Map in 71 to 77 s. 4 of 4 random cube layouts with all four cubes in the bin (16 of 16), 338 to 423 s |
| 2 | [The same without ground truth: lidar and YOLOv8](task2_lidar_and_yolo/README.md) | Without ground truth. The lidar measures the shelf and the table to about 4 mm, the camera the cubes to 0.4 mm. After the last changes 4 of 4 random layouts, 16 of 16 cubes |
| 3 | [Cameras instead of the lidar: visual SLAM, and the shelf and the table found in the 3D map](task3_cameras/README.md) | Four depth cameras, no lidar. RTAB-Map finds the robot to 29 mm (lidar: 37 mm); the shelf and the table are found in the map to 5 to 7 cm, then measured to 3 to 10 mm. 4 of 4 random layouts, 16 of 16 cubes |

## How it finds its way

1. **Map (SLAM).** Nav2 drives once around the room while `slam_toolbox` builds an occupancy grid from the lidar scans and
   corrects the odometry by matching the scans. Back at the start the loop closes, and the map is saved.
2. **Where am I.** With the saved map, AMCL (a particle filter) compares each scan with the map.
3. **Path.** Nav2's planner (A*) finds the shortest way through the costmap, the map grown by the robot's size, plus what the lidar sees now.
   The Regulated Pure Pursuit controller follows it. There is no line on the floor: the robot can drive anywhere the map is free.
4. **Docking.** Nav2 stops half a metre in front of the shelf or the table. The lidar sees their front as a straight line; a least-squares fit
   gives the distance and angle. The robot turns square and drives in to within 4 mm.
5. **Arm.** MoveIt 2 plans in the robot's own frame: a direct move first (Pilz PTP or LIN), a way around (OMPL RRTConnect) only if needed.

In tasks 1 and 2 only the two places to go to are given. Everything else the robot finds itself. In task 3 the cameras replace the lidar:
RTAB-Map makes the map from the images and finds the robot in it, a scan made from the middle rows of the depth images replaces the lidar
scan for Nav2 and the docking, and the shelf and the table are found in the 3D map by their height and shape.

## The robot

| Part | |
|---|---|
| Base | 0.78 x 0.48 m, four wheels, 70 kg |
| Lidar (tasks 1, 2) | 270 degrees, 540 beams, 10 Hz, 0.475 m high |
| Cameras (task 3) | Four RGB-D cameras like a RealSense D435 (87 x 58 degrees, 424 x 240, 10 Hz), front, left, right and rear, 0.475 m high, with stereo-like depth noise |
| Arm | UR5e on a pedestal, folded over the base while driving; Robotiq 2F-140 gripper; RGB-D camera on the wrist |

The base is moved by setting its velocity in Gazebo: a skid-steer base slipped badly in the simulation when it turned. Its odometry gets the errors
of real wheels added (2 % too long, 4 % too short on turns, 1 % noise), which SLAM and AMCL correct with the lidar.

## What I learned

- **A simulated robot can be harder than a real one.** The four-wheeled base slipped so much when turning that wheel odometry was useless.
  Moving it by its velocity and adding realistic odometry errors gave SLAM a fair, honest job instead.
- **A map is only as good as the plane the lidar sees.** At 0.4 m the lidar missed the table entirely; at 0.475 m it sees the shelf's beam
  and the table's lower board, and the robot can dock at both.
- **Nav2 gets the robot close, the lidar gets it exact.** Nav2 stops within 6 cm; a line fit on the scan brings it to within 4 mm, square to the shelf.
- **A planning scene in the robot's frame moves with the robot.** What was measured at the table stood in front of the shelf on the next trip,
  until it was removed when the robot moved on.
- **Cameras can replace the lidar, at a price.** RTAB-Map with four depth cameras found the robot as well as AMCL with the lidar, and
  only cameras can tell a shelf from a table. But on plain walls visual SLAM has nothing to track: the room needed posters.
- **Restart what can fail at random.** Now and then Nav2's bringup aborted on a service timeout. The demo checks that it is up and starts it again.

## Tech

ROS 2 Humble · Nav2 · slam_toolbox · AMCL · RTAB-Map · MoveIt 2 · Ignition Gazebo Fortress · YOLOv8n-OBB · ONNX Runtime · Python · Docker · UR5e · Robotiq 2F-140

---

> **Code:** the source code is kept in a private repository. It is available on request for interviews and technical discussions.
