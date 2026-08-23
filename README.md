## 1. Project Overview
This ROS 2 Jazzy project implements autonomous robot localization using AMCL
-------------------------------------------------------------------------------------------------------
## 2. Package Structure
amcl-localization-[Salma-Hossam]/
└── robot_navigation/
    ├── config/
    │   └── amcl.yaml
    ├── launch/
    │   └── amcl.launch.py
    ├── map/
    │   ├── turtlebot3_world_map.yaml
    │   └── turtlebot3_world_map.pgm
    ├── images/
    │   ├── correct_initial_pose.png
    │   ├── particle_cloud.png
    │   └── tf_tree.png
    ├── CMakeLists.txt
    ├── package.xml
    └── README.md
    -------------------------------------------------------------------------------------------------
## 3. Build Instructions
 Navigate to the root of the workspace, build the package, and source the environment:

- Move to workspace root
```
cd ~/workspaces/nav_ws
```

-Build the robot_navigation package
```
colcon build --packages-select robot_navigation
```
- Source the workspace
 ```
source install/setup.bash
```
----------------------------------------------------------------------------------------------------------------

## 4. Launch Commands
Step 1: Launch Gazebo Simulation 

Step 2: Launch AMCL Nodes (Terminal 1)
```
source ~/workspaces/nav_ws/install/setup.bash
ros2 launch robot_navigation amcl.launch.py
```
Step 3: Launch RViz2 & Teleoperation (Terminals 2 & 3)
```
 Run RViz2
rviz2
Teleoperate robot to drive and observe localization
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```
-----------------------------------------------------------------------------------------
## 5. RViz Configuration
To visualize the map, particle cloud, and transforms correctly in RViz2:

Global Options: Set Fixed Frame = map.

Map Display: Set Topic = /map, and Durability Policy = Transient Local (matches map_server QoS).

LaserScan Display: Set Topic = /scan.

ParticleCloud Display: Set Topic = /particle_cloud , and Reliability Policy = Best Effort.

RobotModel & TF: Add displays to verify spatial frames and linkages.
----------------------------------------------------------------------------------------------------

## 6,7. Screenshot for the Correct Intial Pose and Particle Cloud:
Observation: Using the 2D Pose Estimate tool in RViz2 publishes the initial position to /initialpose. 
When the correct initial pose is estimated, the red LiDAR scan lines (/scan) overlap accurately with the obstacles and boundaries of the pre-loaded static map (/map)
.<img width="1838" height="892" alt="intial pose- particle cloud" src="https://github.com/user-attachments/assets/09ef96a8-2ed4-4acd-ae2a-5e0b0747e0ea" />

Observation: Initially, particles are spread around the estimated pose representing high uncertainty. As the robot is driven slowly using teleoperation,
AMCL updates the particle weights based on sensor observations, causing the particle cloud (/particle_cloud) to converge tightly around the true position of the robot
-----------------------------------------------------------------------------------------------------------
## 8. TF Tree Screenshot
<img width="1174" height="613" alt="tf" src="https://github.com/user-attachments/assets/9d7b2556-3fb5-4e09-bf5f-49f7d01018cb" />

--------------------------------------------------------------------------------------
## 9.9. Required Topic and Transform Outputs
/map: Published by nav2_map_server (OccupancyGrid) and subscribed by amcl and rviz2.

/particle_cloud: Published by amcl (ParticleCloud) and subscribed by rviz2.

/initialpose: Published by rviz2 (PoseWithCovarianceStamped) and subscribed by amcl.

/amcl_pose: Published continuously by amcl to provide position and orientation estimates.


----------------------------------------------------------------------------------------
## 10. Demo Video Link

https://github.com/user-attachments/assets/88968c59-0270-46fc-9d89-d58304855e8f

-----------------------------------------------------------------------------------------

## 11. Common Problems Faced and Solutions

QoS Policy Mismatch in RViz2 (/particle_cloud):

Cause: RViz default QoS settings conflicted with AMCL QoS publisher policies.
Solution: Set Durability Policy = Transient Local for /map and Reliability Policy = Best Effort for /particle_cloud.
Set Intial Pose and make the robot Move.











