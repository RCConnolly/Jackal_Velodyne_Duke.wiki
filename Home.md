# Description

This page documents my independent study work with Dr. Michael Zavlanos' Laboratory Group at Duke University. For this project, I am implementing motion plans using ROS for a team of Jackal Unmanned Ground Vehicle robots to perform acoustic impedance mapping of an indoor environment.

The motion planning algorithm used in this project decomposes the robot's domain into cells and determines a sequence of target cells for each robot to move to. Additionally, each target cell is assigned an action for the robot to perform, either _play_ or _listen_. When a robot is moved to a target cell marked for _listening_, it must perform several navigation steps in order to be properly positioned for acoustic impedance measuring. The navigation steps for each _listening_ target cell is as follows:

1. Move to the designated cell.
2. Rotate the robot toward the sample material.
3. Drive to within a specified distance of the material.
4. After measurements are completed, reverse to a safe distance away from the sample.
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

Once the robot has reached the target cell, it must rotate to face toward the sample material. The function _findNearestObject()_ in [nav_module.py](https://github.com/RCConnolly/Jackal_Velodyne_Duke/blob/master/navigation/nav_module.py) was created to calculate the rotation angle required to turn toward the sample. This function queries the most recent LiDAR scan, and uses this measurement to determine the direction of the closest object to the sensor. 

Based on the assumption that the sample material will be the closest object once the robot has reached its target cell, the angle provided by this function can be used as a goal pose to pass to the _move_base_ node. The visualization below displays the robot performing the rotation step as it turns clockwise, with obstacle boundaries measured by the LiDAR sensor shown in red.

<p align="center">
    <img src="https://github.com/RCConnolly/Jackal_Velodyne_Duke/wiki/images/jackal_lidar_rotate.gif">
</p>

## Driving to and reversing from sample

In order to perform impedance measurements, the acoustic sensor needs to be positioned very close to the sample material, which can be accomplished by driving the robot sufficiently close to the sample. To accomplish this, the robot must drive straight toward the wall after it has finished the rotation step described above. 

Since the robot must navigate with such close proximity to obstacles during this step, the _move_base_ node cannot be used. This is because the _move_base_ node relies on an obstacle map to calculate it's trajectories, and this map adds an "inflation radius" to each obstacle. Object inflation propagates cost values out from occupied cells that decrease with distance. It is often the case that when navigating within the inflation radius, the _move_base_ node will determine the robot to be stuck and thus try to execute "escape" behaviors, which too are often unsuccessful. Once escape behaviors fail, the goal navigation is aborted. 

Instead, the [odom_drive_to_wall.py](https://github.com/RCConnolly/Jackal_Velodyne_Duke/blob/master/navigation/odom_drive_to_wall.py) module was created, which provides an interface for driving a specified distance measured only by wheel odometry and without obstacle-avoidance. The target distance is calculated using the robot's footprint size and by measuring the distance to the nearest object using the findNearestObject() function mentioned above. This distance is short enough that odometry drift is negligible, providing sufficiently accurate measurements of the robot's movement.

<p align="center">
    <img src="https://github.com/RCConnolly/Jackal_Velodyne_Duke/wiki/images/lidar_to_wall.gif">
</p>

After the robot has performed its _listening_ task, it must reverse away from the wall to a separation distance outside of the inflation radius and large enough for _move_base_ to calculate a feasible path to the next target cell. This reversal is accomplished by moving the robot backward using the same [odom_drive_to_wall.py](https://github.com/RCConnolly/Jackal_Velodyne_Duke/blob/master/navigation/odom_drive_to_wall.py) module as before.

# Real-World Navigation

ROS tools such as Gazebo and RViz are useful for proof-of-concept purposes and for testing new code, but the results need to be tested on the actual Jackal robot to get a true understanding of the performance. Several testing scenarios were conducted to evaluate the performance of Jackal navigation, including:

1. Navigating a single Jackal as the "listener" robot.
2. Distance accuracy testing for odometry driving.
3. Coordinated completion of Move_Base ROS goals with two Jackal robots using the multi-master framework.
4. Coordinated navigation of both Jackals as "speaker" and "listener".

## Single Jackal "Listener" Navigation

## Odometry Accuracy Testing

## Coordinated move_base goal completion with two Jackals

<video src="https://github.com/RCConnolly/Jackal_Velodyne_Duke/wiki/images/coord_move_base.mp4" width="400" height="300" controls preload></video>


## Coordinated "listener" and "speaker" navigation with two Jackals