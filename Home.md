# Description

This page documents my independent study work with Dr. Michael Zavlanos' Laboratory Group at Duke University. For this project, I am implementing motion plans using ROS for a team of Jackal Unmanned Ground Vehicle robots to perform acoustic impedance mapping of an indoor environment.

The motion planning algorithm used in this project decomposes the robot's domain into cells and determines a sequence of cells for each robot to move to. Additionally, each target cell is assigned an action for the robot to perform, either _play_ or _listen_. When a robot is moved to a target cell marked for _listening_, it must perform several navigation steps in order to be properly positioned for acoustic impedance measuring. The navigation steps for each _listening_ target cell is as follows:

1. Move to the designated cell.
2. Rotate the robot toward the sample material.
3. Drive to within a specified distance of the material.
4. After measurements are completed, recover to a safe distance from the sample.
5. Proceed to the next target cell.

These navigation steps were implemented using ROS's Python API and were tested using the [jackal-simulator](https://www.clearpathrobotics.com/assets/guides/jackal/simulation.html) with Gazebo and the [Jackal navigation with a map](https://www.clearpathrobotics.com/assets/guides/jackal/navigation.html) set-up. 

An example test simulation is displayed below, in which a Jackal robot performs each of the specified navigation tasks while moving to a sequence of three target locations.

<p align="center">
    <img src="https://github.com/RCConnolly/Jackal_Velodyne_Duke/wiki/images/jackal_full_path.gif">
</p>

## Navigating to target cells

Path planning to a target cell with obstacle-avoidance is performed using the [move_base](http://wiki.ros.org/move_base) node of the ROS navigation stack. The _move_base_ node receives a specified goal pose, and attempts to navigate the robot to that pose. It does this by generating a path plan based on the saved obstacle map of the domain and by performing dynamic obstacle-avoidance using measurements from the attached LiDAR sensor.

The [move_base_client.py](https://github.com/RCConnolly/Jackal_Velodyne_Duke/blob/master/navigation/move_base_client.py) module was created for this project to provide a simple interface for sending goals to the _move_base_ node. Below is a visualization using [RViz](http://wiki.ros.org/rviz) which displays the robot moving toward a target pose by following a light-blue trajectory line calculated by _move_base_.

<p align="center">
    <img src="https://github.com/RCConnolly/Jackal_Velodyne_Duke/wiki/images/jackal_rviz_move_base.gif">
</p>

## Rotating to sample

Once the robot has reached the target cell, it must rotate to face toward the sample material. The function _findNearestObject()_ in [nav_module.py](https://github.com/RCConnolly/Jackal_Velodyne_Duke/blob/master/navigation/nav_module.py) was created to calculate the rotation angle required to turn toward the samplw. This function queries the most recent LiDAR scan, and uses this measurement to determine the direction of the closest object to the sensor. Based on the assumption that the sample material will be the closest object once the robot has reached its target cell, the angle provided by this function can be used as a goal pose to pass to the _move_base_ node using the [move_base_client.py](https://github.com/RCConnolly/Jackal_Velodyne_Duke/blob/master/navigation/move_base_client.py) mentioned above. The visualization below displays the obstacle boundaries measured by the LiDAR sensor in red, and shows the robot performing the rotation step as it turns clockwise.

<p align="center">
    <img src="https://github.com/RCConnolly/Jackal_Velodyne_Duke/wiki/images/jackal_lidar_rotate.gif">
</p>

## Driving to and reversing from sample

In order to perform impedance measurements, the acoustic sensor needs to be positioned very close to the sample material. This can be accomplished by driving the robot sufficiently close to the sample. To accomplish this, the robot must drive straight toward the wall to after it has finished the rotation described above. Since the robot is navigating with such close proximity to obstacles, the _move_base_ node cannot be used since the LiDAR measurements at such a close range will be inaccurate and may lead to the obstacle-avoidance feature determining that there is no feasible path to the goal. The affects of LiDAR inaccuracy at very close range to obstacles is displayed in the visualization below, in which new "blobs" of obstacles appear in the map where there should be free space. These false-positives are then erased as the robot reverses away from the wall.

<p align="center">
    <img src="https://github.com/RCConnolly/Jackal_Velodyne_Duke/wiki/images/jackal_corrupt_lidar.gif">
</p>

Instead, the [odom_drive_to_wall.py](https://github.com/RCConnolly/Jackal_Velodyne_Duke/blob/master/navigation/odom_drive_to_wall.py) module was created, which provides an interface for driving a specified distance measured only by wheel odometry and without obstacle-avoidance. The goal distance required to obtain the desired separation from the wall is calculated using the robot's footprint size and by measuring the distance to the nearest object using the findNearestObject() function mentioned above. This distance is short enough that odometry drift is negligible, providing sufficiently accurate measurement of the robot's movement.

<p align="center">
    <img src="https://github.com/RCConnolly/Jackal_Velodyne_Duke/wiki/images/lidar_to_wall.gif">
</p>

After the robot has performed its _listening_ task, it must reverse away from the wall to a separation distance large enough for _move_base_ to calculate a feasible path to the next target cell. This reversal is accomplished by moving the robot backward using the same [odom_drive_to_wall.py](https://github.com/RCConnolly/Jackal_Velodyne_Duke/blob/master/navigation/odom_drive_to_wall.py) module as before.

# Next-steps:

## Simulation Performance Validation

ROS tools such as Gazebo and RViz are useful for proof-of-concept purposes and testing new code, but the results need to be tested on the actual Jackal robot to get a true understanding of the performance. We are currently working with Duke Networking to allow connecting to the Jackal robots over Duke's wireless and wired connections in Hudson Hall.

## Sample Separation Accuracy

One issue that needs to be evaluated is the positional accuracy of the robot when driving close to the sample material. Acoustic impedance measurements require a distance of approximately 0.012m between the material and the acoustic sensor.
This translational precision in unobtainable by the robot due to two important factors:
1. Based on limitations of the Jackal's wheel motors and other specifications of it's design, the yaw goal tolerance used by the _move_base_ node is [specified by Clearpath Robotics](https://github.com/jackal/jackal/blob/kinetic-devel/jackal_navigation/params/base_local_planner_params.yaml) to be 0.157 radians (~ 9 degrees). This tolerance impacts robot's ability to face directly toward the sample during rotation, and reducing this tolerance may cause the robot to oscillate by repeatedly overshooting the specified goal during rotation.
2. The datasheet of the [Velodyne LiDAR Puck](https://velodynelidar.com/vlp-16.html) states that the range resolution of each scan is typically +/- 3cm. Thus when calculating the distance to the wall using LiDAR measurements, it's accuracy cannot be within 0.012m.

My current recommendation is to drive the robot toward the sample until it actually makes contact with it, and have the acoustic sensor offset from the front of the robot at the required distance of 0.012m. Making contact with the obstacle is the only method of ensuring an exact position of the robot.

## Multiple robots

Code is currently underdevelopment for simulating multiple Jackal robots that can each following a sequence of _listening_ targets in a shared environment.

## Pose estimation with cameras

Image processing needs to be integrated from the on-board cameras to determine pose estimates of the robot with respect to sample materials so that a target position can be calculated for the robot to move toward.

