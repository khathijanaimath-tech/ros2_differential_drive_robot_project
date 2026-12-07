# Differential Drive Robot – Mapping and Navigation using ROS 2

## 1. Project Overview

This project implements a Differential Drive Robot using ROS 2 Humble. It includes a robot description, differential drive control, LiDAR integration, Gazebo simulation, SLAM-based mapping configuration, and Nav2-based localization and autonomous navigation configuration.

The package supports simulation and includes configuration for real robot hardware.

## 2. Hardware Components

The following components are required for the physical robot setup:

| Component | Purpose |
|---|---|
| Differential drive chassis | Supports the robot |
| DC geared motors with encoders | Drive the left and right wheels and provide feedback |
| Motor driver | Controls motor speed and direction |
| Arduino-compatible controller | Interfaces with the motor driver and encoders |
| Raspberry Pi or computer | Runs ROS 2 |
| 2D LiDAR sensor | Provides laser scan data for mapping and obstacle detection |
| Battery and power supply | Supplies power to the robot |
| Connecting wires | Electrical connections between components |

**Note:** Confirm the exact motor driver, controller, LiDAR model, battery rating and wiring pin numbers from the physical hardware before connecting the system.

## 3. Wiring Connections

The general hardware connections are:

| Connection | Description |
|---|---|
| Left motor | Connected to the left motor output of the motor driver |
| Right motor | Connected to the right motor output of the motor driver |
| Motor driver control pins | Connected to the controller's motor control pins |
| Left and right encoders | Connected to the controller's encoder inputs |
| Controller USB/serial | Connected to the ROS 2 computer |
| LiDAR | Connected to the computer using its supported USB or serial interface |
| Battery | Supplies power to the motor driver and other components according to their voltage requirements |
| Common ground | Shared between controller and motor driver where required |

The hardware configuration in the robot description uses:

- Serial port: `/dev/ttyUSB0`
- Baud rate: `57600`
- Encoder counts per revolution: `3436`

These values must match the actual hardware configuration.

## 4. Software Requirements

| Software | Version |
|---|---|
| Operating System | Ubuntu 22.04 LTS |
| ROS 2 | Humble |
| Gazebo | Fortress |
| SLAM Toolbox | ROS 2 Humble compatible |
| Navigation2 | ROS 2 Humble compatible |
| RViz2 | ROS 2 Humble compatible |

## 5. Dependencies

Install the required ROS 2 packages:

```bash
sudo apt update

sudo apt install ros-humble-desktop

sudo apt install ros-humble-xacro
sudo apt install ros-humble-robot-state-publisher
sudo apt install ros-humble-joint-state-publisher
sudo apt install ros-humble-ros2-control
sudo apt install ros-humble-ros2-controllers
sudo apt install ros-humble-gz-ros2-control
sudo apt install ros-humble-ros-gz
sudo apt install ros-humble-slam-toolbox
sudo apt install ros-humble-navigation2
sudo apt install ros-humble-nav2-bringup
sudo apt install ros-humble-rviz2
sudo apt install ros-humble-tf2-tools
```

Install workspace dependencies:

```bash
cd ~/ros2_ws

rosdep install --from-paths src --ignore-src -r -y
```

Build the workspace:

```bash
colcon build
```

Source the workspace:

```bash
source /opt/ros/humble/setup.bash
source ~/ros2_ws/install/setup.bash
```

## 6. Repository Structure

```text
my_bot1/
│
├── config/
│   ├── mapper_params_online_async.yaml
│   ├── nav2_params.yaml
│   ├── my_controllers.yaml
│   ├── gz_bridge.yaml
│   └── RViz configuration files
│
├── description/
│   ├── robot.urdf.xacro
│   ├── robot_core.xacro
│   ├── ros2_control.xacro
│   ├── gazebo_control.xacro
│   ├── lidar.xacro
│   └── camera.xacro
│
├── launch/
│   ├── launch_sim.launch.py
│   ├── launch_robot.launch.py
│   ├── online_async_launch.py
│   ├── localization_launch.py
│   ├── navigation_launch.py
│   └── rsp.launch.py
│
├── worlds/
│   ├── empty.world
│   ├── obstacles.world
│   └── cafe.world
│
├── CMakeLists.txt
├── package.xml
└── README.md
```

## 7. Robot Simulation in Gazebo

Open a terminal and source ROS 2:

```bash
source /opt/ros/humble/setup.bash
source ~/ros2_ws/install/setup.bash
```

Launch the simulation:

```bash
ros2 launch my_bot launch_sim.launch.py
```

Check the available topics:

```bash
ros2 topic list
```

Check LiDAR data:

```bash
ros2 topic echo /scan --once
```

Check differential drive odometry:

```bash
ros2 topic echo /diff_cont/odom --once
```

Check active controllers:

```bash
ros2 control list_controllers
```

## 8. Bring Up the Physical Robot

Connect the motor controller, encoders, LiDAR and power supply.

Check the serial device:

```bash
ls /dev/ttyUSB*
```

Source the workspace:

```bash
source /opt/ros/humble/setup.bash
source ~/ros2_ws/install/setup.bash
```

Launch the robot:

```bash
ros2 launch my_bot launch_robot.launch.py
```

If the LiDAR driver is not started by the robot launch file, start it separately using the appropriate LiDAR driver launch file.

Verify the topics:

```bash
ros2 topic list
```

Check LiDAR:

```bash
ros2 topic echo /scan
```

Check odometry:

```bash
ros2 topic echo /diff_cont/odom
```

**Important:** The physical bring-up procedure must be verified with the actual hardware and its driver configuration before operating the robot.

## 9. Mapping Using SLAM Toolbox

Start the robot and ensure that LiDAR data and odometry are available.

Launch SLAM Toolbox:

```bash
ros2 launch my_bot online_async_launch.py use_sim_time:=False
```

For Gazebo simulation, use:

```bash
ros2 launch my_bot online_async_launch.py use_sim_time:=True
```

Use teleoperation to move the robot through the environment while SLAM Toolbox builds the map.

Save the generated map:

```bash
mkdir -p ~/ros2_ws/src/my_bot1/maps
```

```bash
ros2 run nav2_map_server map_saver_cli -f ~/ros2_ws/src/my_bot1/maps/my_map
```

This generates:

- `my_map.pgm`
- `my_map.yaml`

## 10. Localization Using the Saved Map

After generating and saving the map, launch localization:

```bash
ros2 launch my_bot localization_launch.py use_sim_time:=False map:=/home/asus/ros2_ws/src/my_bot1/maps/my_map.yaml
```

For simulation, change `use_sim_time` to `True`.

The localization system uses the saved map and sensor information to estimate the robot's position.

## 11. Autonomous Navigation Using Nav2

Start the navigation system:

```bash
ros2 launch my_bot navigation_launch.py use_sim_time:=False
```

For simulation:

```bash
ros2 launch my_bot navigation_launch.py use_sim_time:=True
```

Open RViz2 if it is not opened automatically:

```bash
rviz2
```

Set the initial pose using **2D Pose Estimate** and select a target location using **Nav2 Goal**.

Nav2 uses the map, localization, costmaps and planners to calculate a path and navigate toward the target.

## 12. Testing and Verification

The following simulation functions have been verified during development:

- Gazebo simulation launch.
- Differential drive controller activation.
- Robot movement using velocity commands.
- LiDAR scan publication.
- TF frame availability.
- Differential drive odometry publication.

The physical robot, saved SLAM map, localization and autonomous navigation still require their respective hardware or end-to-end tests.

## 13. Conclusion

This project provides a ROS 2-based differential drive robot framework with robot description, control configuration, Gazebo simulation, LiDAR integration, SLAM Toolbox configuration and Nav2 navigation configuration.

The package provides a foundation for integrating physical robot hardware and implementing mapping, localization and autonomous navigation.
