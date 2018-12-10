# Description

This page documents my master's research work assisting in an Acoustic Impedance Mapping project conducted by Dr. Michael Zavlanos' Laboratory Group at Duke University.

For potential future contributors to this project, refer to the [Computer Environment Set-Up] page for details regarding initial steps needed to navigate the Jackal and for code development.

The motion planning algorithm used in this project decomposes the robot's domain into cells and determines a sequence of cells for each robot to move to along with an action to perform at each cell, either _play_ or _listen_. When a robot is moved to a target cell marked for _listening_, it must perform several navigation steps in order to be properly positioned for impedance measuring. The navigation steps for each _listening_ target cell is as follows:

1. Move to the designated cell.
2. Rotate the robot toward the sample material.
3. Drive to within a specified distance of the material.
4. After measurements are completed, recover to a safe distance from wall.
5. Proceed to the next target cell.

The _listen_-action navigation was tested using the [jackal-simulator](https://www.clearpathrobotics.com/assets/guides/jackal/simulation.html) with Gazebo and [navigation with a map](https://www.clearpathrobotics.com/assets/guides/jackal/navigation.html) set-up. Results of a test simulation moving to a sequence of target cells and performing the listener navigation actions is displayed below.

<p align="center">
    <img src="https://github.com/RCConnolly/Jackal_Velodyne_Duke/wiki/images/jackal_full_path.gif">
</p>

## Navigating to target cells

Path planning to a target cell with obstacle-avoidance is performed using the [move_base](http://wiki.ros.org/move_base) node of the ROS navigation stack. The move_base node is provided the target cell location as it's goal pose, and attempts to navigate the robot to that pose by generating a global path plan based on the obstacle map of the domain and performing dynamic obstacle-avoidance with the use of the attached LiDAR sensor. 

The [move_base_client.py](https://github.com/RCConnolly/Jackal_Velodyne_Duke/blob/master/navigation/move_base_client.py) module was created for this project to provide a simple interface for sending goals to the move_base node.

<p align="center">
    <img src="https://github.com/RCConnolly/Jackal_Velodyne_Duke/wiki/images/jackal_rviz_move_base.gif">
</p>

## Rotating to sample

Once the robot has reached the target cell, it must rotate to face toward the sample material. The function _findNearestObject()_ in [nav_module.py](https://github.com/RCConnolly/Jackal_Velodyne_Duke/blob/master/navigation/nav_module.py) was created to calculate the rotation angle required to turn toward the wall. This function queries the most recent LiDAR scan, and uses this measurement to determine the direction of the closest object to the sensor. Based on the assumption that the sample material will be the closest object once the robot has reached its target cell, the angle provided by this function can be used as a goal pose to pass to the move_base node using the [move_base_client.py](https://github.com/RCConnolly/Jackal_Velodyne_Duke/blob/master/navigation/move_base_client.py) mentioned above.

<p align="center">
    <img src="https://github.com/RCConnolly/Jackal_Velodyne_Duke/wiki/images/jackal_lidar_rotate.gif">
</p>

## Driving to & Reversing from sample

In order to perform impedance measurements the acoustic sensor needs to be positioned very close to the sample material, which can be accomplished by driving the robot sufficiently close to the sample. With the robot now rotated toward the wall, 
a simple _drive straight_ command is needed to position the robot close to the sample. Since the robot is navigating with such close proximity to obstacles, the _move_base_ node cannot be used since its obstacle-avoidance features will likely determine that there is no feasible path to the goal. Instead, the [odom_drive_to_wall.py](https://github.com/RCConnolly/Jackal_Velodyne_Duke/blob/master/navigation/odom_drive_to_wall.py) module was created, which provides an interface for driving a goal distance measured only by wheel odometry and without obstacle-avoidance. The goal distance required to obtain the desired separation from the wall is calculated using the robot's footprint size and by measuring the distance to the nearest object using the findNearestObject() function mentioned above. This distance is short enough that odometry drift is negligible, providing sufficiently accurate measurement of the robot's movement.

After the robot has performed its _listening_ task, it must reverse away from the wall to a separation distance large enough for _move_base_ to calculate a feasible path to the next target cell. This reversal is accomplished by moving the robot 0.5m backward using the same [odom_drive_to_wall.py](https://github.com/RCConnolly/Jackal_Velodyne_Duke/blob/master/navigation/odom_drive_to_wall.py) module as before.

// insert gif/vid driving to and reversing

# Next-steps:
1. multiple robots
2. performance validation with real robots in hudson; accuracy concerns of rotation and closeness to wall; movement precision limited due to wheel actuators, affects rotation goal tolerance and 
3. pose estimation with cameras



