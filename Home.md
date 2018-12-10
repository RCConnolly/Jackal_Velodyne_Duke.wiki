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

// insert gif / video of full sequence navigation

## Navigating to cells

Path planning to a target cell with obstacle-avoidance is performed using the [move_base](http://wiki.ros.org/move_base) node of the ROS navigation stack. The move_base node is provided the target cell location as it's goal pose, and attempts to navigate the robot to that pose by generating a global path plan based on the obstacle map of the domain and performing dynamic obstacle-avoidance with the use of the attached LiDAR sensor. 

The [move_base_client.py](https://github.com/RCConnolly/Jackal_Velodyne_Duke/blob/master/navigation/move_base_client.py) module was created for this project to provide a simple interface for sending goals to the move_base node.

// insert gif/vid of RViz path plan to target cell

## Rotating to sample

// insert image of LiDAR view

// insert gif of rotating to wall

## Driving to & Reversing from sample

// insert gif/vid driving to and reversing

# Next-steps:
1. multiple robots
2. performance validation with real robots in hudson
3. pose estimation with cameras



