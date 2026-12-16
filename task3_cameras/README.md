# Task 3: cameras instead of the lidar

[← Overview](../README.md)

![Task 3](../media/task3_cameras.gif)

*4x speed. [Video at normal speed](../videos/task3_cameras.mp4). Left: Gazebo. Right: RViz with the map RTAB-Map made from the cameras,
the scan from the cameras (red) and the costmap (top), and what YOLOv8 sees in the wrist camera (bottom). In this run the yellow cube on the
lowest rack was only found on the second trip.*

The same job as [task 2](../task2_lidar_and_yolo/README.md), but the robot has no lidar. A lidar is the
expensive part of a mobile robot; depth cameras are cheaper and see more: colour, height, what things are. Task 3
asks how far the robot gets with cameras alone, and how much it loses against the lidar.

Two things are new besides the sensors:

- **Visual SLAM.** RTAB-Map makes the map from the camera images and finds the robot in it, instead of slam_toolbox
  and AMCL with the lidar.
- **The robot finds the shelf and the table itself.** In tasks 1 and 2 the two places to drive to were given in
  the map frame. Here the robot looks for the shelf and the table in its 3D map, by what they look like, and works
  out where to stop.

| Sensor | What it gives |
|---|---|
| Four RGB-D cameras on the base (front, left, right, rear) | The 3D map and the robot's place in it (RTAB-Map); where the shelf and the table are (`find_places`); a scan in the plane the lidar had, for Nav2, the docking and the measurement of the shelf and the table (`camera_scan`) |
| Wrist camera | YOLOv8 finds the cubes, as in task 2 |
| Wheel odometry | Between camera images, with the same errors as before (2 % on straight lines, 4 % on turns) |

## The cameras

Four RGB-D cameras about the size and field of view of a RealSense D435: 87 x 58 degrees, 424 x 240 pixels,
10 Hz, depth from 0.15 to 6 m. All are level at 0.475 m, where the lidar was: front, left and right on a mast at
the front of the top plate, one at the back. The side cameras are turned 15 degrees forward, so that their images
overlap the front camera's.

Gazebo's depth images are exact. `depth_noise` adds noise like a stereo camera's, whose error grows with the square
of the distance: 2 mm + 0.4 % of the distance squared (6 mm at 1 m, 1.8 cm at 2 m, 3.8 cm at 3 m), and 0.5 % of the
pixels have no depth. Everything below sees only the noisy images.

The walls of the room now have posters, signs and a door on them. A camera needs
something to see: on plain walls visual SLAM has no features to track. The lidar tasks run in the same room.

## The scan from the cameras (`camera_scan`)

The middle row of a level camera's depth image lies in the plane at the camera's height, the plane the lidar
scanned. The middle rows of the four cameras are turned into points, moved into `camera_scan_link` (where the lidar
was) and sorted by angle into one 360 degree `LaserScan` on `/camera_scan`. Points on the robot itself are dropped.

So Nav2's costmaps, RTAB-Map's 2D grid and the docking work as with the lidar. The shelf and the table are measured
from it as in task 2, by fitting a line to the front and finding its ends.

## The map (RTAB-Map)

Nav2 drives the same round of 8 points as in task 1. RTAB-Map takes the images of all four cameras together
(`rgbdx_sync`), the wheel odometry and the camera scan:

- A new node of the map graph every 5 cm or 3 degrees, at most twice a second.
- **Loop closures** are found visually: features in the images (bag of words) that match an earlier place. The
  transform between the two is refined with ICP on the scans.
- **Proximity links** between nodes close to each other, from the scans.
- The graph is optimised after every new link. The 2D grid for Nav2 comes from the camera scan, the 3D map from the
  depth images.

After the round RTAB-Map writes its database. For the trips it runs again in **localization mode**: the map stays as
it is, and every loop closure with it corrects where the robot is (the transform `map -> odom`).

## Finding the shelf and the table (`find_places`)

`rtabmap-export` turns the database into one point cloud of the room (2 cm voxels, in the map frame). The points are
sorted into a grid seen from above, 2 cm cells, counting the points in each height band:

| | Rule |
|---|---|
| Shelf | Higher than everything else in the room (walls and pillar 1.2 m): cells with points between 1.3 and 2.0 m. The blob must be 1.45 to 1.8 m long, 0.2 to 0.45 m deep and 1.5 to 2.0 m high |
| Table | A top at 0.72 to 0.84 m with open space below it (between 0.55 and 0.68 m only the legs) and nothing above 0.97 m. The last rule matters: a wall behind the table is hidden below the top, but it goes on above it. The blob must be 0.85 to 1.15 m long, 0.35 to 0.75 m deep and 0.75 to 0.97 m high |

Each blob gets the smallest rectangle around it; its size and middle come from its points, leaving out the outermost
3 %. The **front** is the long side with fewer points in the 0.9 m in front of it: the other side faces a wall. The
robot stops where it stopped in task 2 relative to the front: 0.9 m before the shelf and 0.2 m to the right of its
middle, 0.85 m before the middle of the table.

![Map from the cameras, with what find_places found](../media/map_cameras.png)

The 2D map RTAB-Map made from the camera scan, with the shelf and the table that `find_places` found in the 3D map and
the places the robot drives to (arrows: the way it faces).

Only the kind of object is known, not where it stands. The shapes used for the planning scene (boards and uprights of
the shelf, table, bin) are still known, as in task 2.

### What did not work first

- **Taking out the walls as long straight lines** (Hough transform), then looking at what is left. The shelf with a few
  stray points at its ends was itself longer than 2 m, and the wall's noisy band cut into the shelf and the table
  next to it. The height bands do not need to know where the walls are.
- **Only horizontal surfaces** (by the normals of the points): on the noisy walls many normals point up or down too.
- **Two side cameras at 90 degrees**: from 35 cm in front of the shelf the front camera and the side cameras left an
  11 cm gap on the shelf's front, and the measurement takes the line only as far as there is no gap of more than 10 cm.
  Turned 15 degrees forward, they overlap.

## Results

| Test | Result |
|---|---|
| Four cubes, the layout of `workspace.world` | Without a screen: 5 of 5 runs with all four cubes in the bin, 464 to 622 s (3 before the last two fixes below, 2 after) |
| The same on the screen, while three windows were recorded | 2 of 5 runs with all four cubes. The failures: the arm caught in front of the lowest rack and the controller hanging on a path of one point (both fixed, see below), and once the docking timed out while the laptop was overloaded by the recording (load 40 on 16 threads). The last run, with both fixes, is the video above: four cubes in 591 s, the yellow one found on the second trip |
| Four cubes in random places, the same 4 layouts as in tasks 1 and 2 | 4 of 4 runs with all four cubes, 16 of 16. 434 to 454 s for the cubes, after the map (73 to 75 s) |
| Shelf and table found in the map | 8 of 8 (4 runs) |

The wrist camera's "the cube is in the bin" agreed with Gazebo in every run.

| Measured (4 random layouts) | Compared with Gazebo, median | Largest |
|---|---|---|
| Robot's place, 1.5 s after Nav2 stops (RTAB-Map, 32 times) | 29 mm, 0.5 degrees | 51 mm, 1.0 degrees |
| Shelf found in the 3D map, front middle | 6.2 cm | 7.1 cm |
| Table found in the 3D map, front middle | 4.9 cm | 5.7 cm |
| Shelf's front, middle (camera scan, 16 times) | 10.4 mm | 16.5 mm |
| Table's edge, middle (camera scan, 16 times) | 3.4 mm | 7.6 mm |
| Angle of the shelf or table (camera scan) | 0.2 degrees | 0.3 degrees |
| Cube, first look (wrist camera, 24 times) | 0.5 mm | 2.8 mm |
| Cube, close look before the grasp (16 times) | 0.4 mm | 0.4 mm |

The places found in the map are 5 to 7 cm off, always towards the robot: the noise of the depth images puts a few points
in front of every surface. That is good enough to drive to: the docking measures the front again from close by.

### Cameras against the lidar

Task 2 (lidar) and task 3 (cameras) on the same 4 random layouts, with the same code for docking, measuring, searching
and grasping; only the sensors and the SLAM differ. Medians of all measurements:

| | Lidar: slam_toolbox, AMCL | Cameras: RTAB-Map |
|---|---|---|
| Cubes in the bin | 16 of 16 | 16 of 16 |
| Time for the four cubes, median | 454 s | 441 s |
| Robot's place after Nav2 (32 times) | 37 mm, 1.0 degrees (largest 60 mm) | 29 mm, 0.5 degrees (largest 51 mm) |
| Shelf's front, middle | 4.6 mm (largest 24 mm) | 10.4 mm (largest 17 mm) |
| Table's edge, middle | 4.3 mm | 3.4 mm |
| Angle of the shelf or table | 0.1 degrees | 0.2 degrees |
| Where to drive to | given | found in the map, 5 to 7 cm off |

- **Localization** is as good with the cameras, in this room even a little better: RTAB-Map matches whole images and
  3D points, AMCL only one plane of points. Both errors include how far each map itself is off from Gazebo.
- **Measuring the shelf** is worse with the cameras. The depth noise grows with the distance, and the shelf's ends,
  which give its middle, are seen by the side cameras at a flat angle. For the arm this does not matter: the cube's
  position comes from the wrist camera, and the boards run across the whole width.
- **What only the cameras can do**: tell a shelf from a table. With the lidar the robot sees lines and has to be told
  where to go; with the cameras it finds the places itself.
- **What only the lidar can do**: work in the dark, see glass and plain white walls. Without the posters the visual
  loop closures would be rare (see the limits).

## What went wrong on the way

- **The depth noise node took a whole CPU core** and the images came 1.5 s late; Nav2 then often did not start in time.
  Assigning the noisy image as `bytes` made ROS check every byte in Python. Now the image is handed over as an
  `array`, and the noise is read from a pool drawn once: 30 % of a core.
- **The arm could not reach any view of the shelf**: the new camera masts were not in MoveIt's list of links that may
  touch the base, so every pose counted as a collision.
- **The robot's heading seemed 5 to 7 degrees off** at the shelf. It was measured the moment Nav2 stopped, before
  RTAB-Map had corrected the last turn (the wheel odometry is 4 % short on turns, 7 degrees on a half turn). A second
  later it is within 1 degree. Now both AMCL and RTAB-Map are measured 1.5 s after the stop.
- **The arm was caught in front of the lowest rack** (seen when recording the demo). The search moves the camera from
  view to view; from one of them there was no way back to the folded pose, neither direct nor around, and the run
  ended with the yellow cube in the shelf. A view is now only taken if the direct way back to the folded pose is free
  from there too, and if folding still fails in front of the shelf, the tool first moves 12 cm straight back out.
- **The controller hung on a path of one point.** When the arm was already folded, MoveIt sent a path of a single
  point; once the controller accepted it and never finished, and every later move failed. Such a path is no longer
  sent.
- **Nav2 sometimes did not finish its start** (a lifecycle call timed out). The demo now starts it again; the check for
  that was broken before, because "inactive" contains "active".

## Limits

- The robot still knows what a shelf and a table look like (their size and height), and their shapes for the planning
  scene. It does not know where they are.
- The camera images have noise; the colours are perfect, the light never changes. Real cameras struggle with dark
  rooms, reflections and glass, a lidar does not.
- The scan from the cameras has small gaps behind the robot, where the side and rear cameras do not overlap.
- Without the posters on the walls the visual loop closures would be rare.
