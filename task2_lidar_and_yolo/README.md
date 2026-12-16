# Task 2: without ground truth, with the lidar and YOLOv8

[← Overview](../README.md)

![Task 2](../media/task2_lidar_and_yolo.gif)

*10x speed. [Video at normal speed](../videos/task2_lidar_and_yolo.mp4). Left: Gazebo. Right: RViz (top) and what YOLOv8 sees in the wrist camera (bottom).*

The same job as [task 1](../task1_map_and_fetch/README.md), but the robot uses only its own sensors. Gazebo's positions are
only used afterwards, to say how far off the measurements were.

| Sensor | What it gives |
|---|---|
| Lidar | The map (slam_toolbox), the robot's place in it (AMCL), the docking, and the exact place of the shelf and the table. The planning scene is built from these measurements |
| Wrist camera | YOLOv8 finds the cubes in the racks; a second look from close by before each grasp; a look into the bin after each drop |

## The shelf and the table from the lidar

After docking, the front of the shelf (its second beam) or of the table (its lower board) is a straight line in the scan. The line fit of
the docking gives its distance and angle. Then all lidar points within 3 cm of the line are taken, and the piece of the line that goes
through the middle without a gap of more than 10 cm is found; its two ends give the middle of the shelf or the table. The width is a check:
the shelf has to be 1.4 to 1.75 m wide, the table 0.85 to 1.1 m. The median of 5 scans is used.

The shapes of the shelf, the table and the bin are known, and so is the place of the bin on the table (17 cm behind the edge, in the middle).
From the measured front, MoveIt gets every board and upright of the shelf, or the table and the bin.

## The cubes from the wrist camera

The detector is the one from [ur5e-sim-perception](https://github.com/anandpulikkaparambe/ur5e-sim-perception-public): YOLOv8n-OBB marks the front of
each cube, the depth image gives its distance, and the camera's pose turns that into a position in the robot's frame. Only cubes that lie on
a rack of the measured shelf count.

1. The arm holds the camera in front of each rack, 30 to 44 cm before the shelf, at three places side by side, until the wanted cube is found.
   If a level view cannot be reached with a direct move (often at the lowest rack, close to the base), the camera looks into the rack from
   18 cm higher, tilted 30 degrees down. A view that the arm cannot reach either way is left out.
2. The robot remembers each cube relative to the shelf's front. On the next trip it looks there first.
3. In front of the cube the camera looks again, from 32 cm. This position is used for the grasp.
4. After the drop the arm is above the bin, with the camera looking down into it. The cube has to be seen there.

## Results

| Test | Result |
|---|---|
| Four cubes, the layout of `workspace.world` | 4 of 4 in the bin, 436 s; on the screen, with the mapping before it, 484 s |
| Four cubes in random places, the same 4 layouts as in task 1 | 3 of 4 runs with all four cubes, 15 of 16 cubes, 414 to 456 s. In the failed one, the camera did not find the green cube, see below |
| The failed layout and the one where a cube was only found at the second try, with the last changes | 2 of 2 runs with all four cubes, 422 and 475 s. Both times every cube was found at the first try, so the outer views were not needed |
| The same 4 random layouts again, with the views from above (task 3's room, with posters) | 4 of 4 runs with all four cubes, 16 of 16, 436 to 508 s. Robot's place after Nav2 (AMCL, 32 times): median 37 mm, 1.0 degrees |

The wrist camera's "the cube is in the bin" agreed with Gazebo in every run.

| Measured | Compared with Gazebo, median | Largest |
|---|---|---|
| Shelf's front, middle (lidar, 18 times) | 4.5 mm | 22 mm |
| Table's edge, middle (lidar, 15 times) | 4.0 mm | 16 mm |
| Angle of the shelf or table (lidar) | 0.11 degrees | 0.35 degrees |
| Cube, first look (wrist camera, 26 times) | 0.6 mm | 6.7 mm |
| Cube, close look before the grasp (15 times) | 0.4 mm | 0.4 mm |

The middle of the shelf or the table is the less exact part of the lidar's measurement, because the ends of the line are only as good as the
spacing of the beams (8 mm at 0.8 m). For the arm this is uncritical: the cube's position comes from the camera, and the shelf's boards run
across the whole width.

## What went wrong on the way

- **The cube at the end of the shelf was not seen** with two views per rack: it was at the edge of the image. Now there are three.
- **A cube at the end of the shelf was missed** once, in one of the random layouts: it was right at the edge of the outer images. If the
  wanted cube is not found, the camera now also looks 45 cm to each side.
- **The camera window crashed the detector** when it ran with a window on the screen (OpenCV in the container could not use the X server's
  shared memory). The container now shares the host's IPC.
- **The table was 4 cm off.** The top's edge is 2 cm nearer than the lower board that the lidar sees; the correction had the wrong sign.
- **The arm found no way to the second cube.** The planning scene is in the robot's frame. The table and the bin, measured at the table,
  stayed in the scene when the robot was back at the shelf, where they now stood right in front of it. What was measured at the other place
  is now removed.
- **Cubes on the lowest rack were missed** (found while working on task 3): the level views of the 0.5 m rack were often out of direct
  reach, so only the outer views saw into it. Now the camera looks into it from above instead.
- **The search took minutes** when a view was out of reach, because the arm looked for a way around for each. Views now only use direct moves.
- **The arm could be caught in front of the lowest rack** (found in task 3, the same code): from one view there was no
  way back to the folded pose. A view is now only taken if the direct way back is free too, and if folding still fails
  in front of the shelf, the tool first moves 12 cm straight back out.

## Limits

- The shapes of the shelf, the table and the bin, and the place of the bin on the table, are known. Their places in the room are measured.
- The cubes must lie on a rack and be visible from the front. A cube hidden behind another one is not found.
- The search covers about 0.9 m of the shelf's width in front of the robot.
- In the simulation the camera and the lidar are almost perfect (1 cm lidar noise, no camera noise). Real sensors would be less accurate.
