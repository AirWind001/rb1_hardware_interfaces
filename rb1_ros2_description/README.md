# The rb1_ros2_description package

This package contains a ROS2 robot model description for Robotnik's RB-1 mobile base.   

### Build the Workspace

```bash
cd ~/ros2_ws

colcon build --symlink-install

source install/setup.bash
```

## Start the Simulation

Open a terminal and execute:

```bash
cd ~/ros2_ws

source install/setup.bash

ros2 launch rb1_ros2_description rb1_ros2_xacro.launch.py
```

Keep the simulation running while executing the following commands in separate terminals.

## Controller Configuration and Activation

The controllers are configured in:

```text
rb1_ros2_description/config/rb1_controller.yaml
```

The ROS 2 Control hardware interfaces are defined in:

```text
rb1_ros2_description/xacro/rb1_ros2_base.urdf.xacro
```

### Available Controllers

| Controller | Plugin | Purpose |
| --- | --- | --- |
| `joint_state_broadcaster` | `joint_state_broadcaster/JointStateBroadcaster` | Publishes joint states |
| `rb1_base_controller` | `diff_drive_controller/DiffDriveController` | Controls wheel velocities |
| `rb1_elevator_controller` | `position_controllers/JointGroupPositionController` | Controls elevator position |

### Verify Controller Status

```bash
ros2 control list_controllers
```

Expected output:

```text
rb1_elevator_controller  position_controllers/JointGroupPositionController  active
rb1_base_controller      diff_drive_controller/DiffDriveController          active
joint_state_broadcaster  joint_state_broadcaster/JointStateBroadcaster      active
```

### Verify Hardware Interfaces

```bash
ros2 control list_hardware_interfaces
```

The following physical command interfaces must be available and claimed:

| Hardware Interface | Interface Type | Status |
| --- | --- | --- |
| `robot_left_wheel_joint/velocity` | Velocity | Claimed |
| `robot_right_wheel_joint/velocity` | Velocity | Claimed |
| `robot_elevator_platform_joint/position` | Position | Claimed |

## Move the Robot

The differential drive controller receives velocity commands through:

```text
/rb1_base_controller/cmd_vel
```

The message type is:

```text
geometry_msgs/msg/TwistStamped
```

### Commands to make the robot move around

Move the robot forward at 0.05 m/s:

```bash
ros2 topic pub --rate 10 \
  /rb1_base_controller/cmd_vel \
  geometry_msgs/msg/TwistStamped \
  "{header: {stamp: {sec: 0, nanosec: 0}}, twist: {linear: {x: 0.05}, angular: {z: 0.0}}}"
```
Move the robot backward at 0.05 m/s:

```bash
ros2 topic pub --rate 10 \
  /rb1_base_controller/cmd_vel \
  geometry_msgs/msg/TwistStamped \
  "{header: {stamp: {sec: 0, nanosec: 0}}, twist: {linear: {x: -0.05}, angular: {z: 0.0}}}"
```

Rotate the robot clockwise at 0.2 rad/s:

```bash
ros2 topic pub --rate 10 \
  /rb1_base_controller/cmd_vel \
  geometry_msgs/msg/TwistStamped \
  "{header: {stamp: {sec: 0, nanosec: 0}}, twist: {linear: {x: 0.0}, angular: {z: 0.2}}}"
```


## Elevator Lifting Unit

The lifting platform is implemented using a prismatic joint and the ROS 2 Control JointGroupPositionController.

The elevator joint is defined in:

```text
rb1_ros2_description/urdf/elevator/elevator.urdf.xacro
```

### Activate the elevator controller

The elevator controllers are already activated while launching the simulation. 

Verify the topics by running the following commands.
```bash
ros2 topic info /rb1_elevator_controller/commands -v
```

Expected message type:

```text
std_msgs/msg/Float64MultiArray
```

The elevator controller should appear as a subscriber.

### Raise the Elevator

Raise the lifting platform to a position of 30 mm:

```bash
ros2 topic pub --once \
  /rb1_elevator_controller/commands \
  std_msgs/msg/Float64MultiArray \
  "{data: [0.03]}"
```

### Lower the Elevator

Lower the lifting platform to a position of 5 mm:

```bash
ros2 topic pub --once \
  /rb1_elevator_controller/commands \
  std_msgs/msg/Float64MultiArray \
  "{data: [0.005]}"
```


## Disclaimer:  
This package only modifies/adapts files from these repositories/packages:  
- [RobotnikAutomation/rb1_base_sim](https://github.com/RobotnikAutomation/rb1_base_sim) licensed under the BSD 2-Clause "Simplified" License
- [RobotnikAutomation/rb1_base_common/rb1_base_description](https://github.com/RobotnikAutomation/rb1_base_common/tree/melodic-devel/rb1_base_description), licensed under the BSD License
- [RobotnikAutomation/robotnik_sensors],(https://github.com/RobotnikAutomation/robotnik_sensors) licensed under the BSD License