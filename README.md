# ROS1, ROS2, and ROS1 Bridge Tasks

## Overview
This repository contains the implementation of three tasks:

1. Install ROS Noetic and ROS2 Foxy.
2. Manipulate the TurtleSim package in both ROS1 and ROS2.
3. Use ROS1 Bridge to transfer and display topics between ROS1 and ROS2.

---

# Task 1: Install ROS Noetic and ROS2 Foxy

## Verify Installed ROS Distributions

### Check available ROS distributions

```bash
ls /opt/ros
```

Expected output:

```text
foxy  noetic
```

Screenshot:

![ROS Install](task1_ros_install.png)

---

### Verify ROS Noetic

```bash
source /opt/ros/noetic/setup.bash
echo $ROS_DISTRO
```

Expected output:

```text
noetic
```

Screenshot:

![Noetic Check](task1_noetic_check.png)

---

### Verify ROS2 Foxy

```bash
source /opt/ros/foxy/setup.bash
echo $ROS_DISTRO
```

Expected output:

```text
foxy
```

Screenshot:

![Foxy Check](task1_foxy_check.png)

---

# Task 2: TurtleSim Manipulation

## ROS1 TurtleSim

### Start ROS Master

```bash
source /opt/ros/noetic/setup.bash
roscore
```

### Run TurtleSim

```bash
rosrun turtlesim turtlesim_node
```

Screenshot:

![ROS1 TurtleSim](task2_ros1_turtlesim.png)

---

### View ROS1 Topics

```bash
rostopic list
```

Screenshot:

![ROS1 Topic List](task2_ros1_topic_list.png)

---

### Echo Turtle Position

```bash
rostopic echo /turtle1/pose
```

Screenshot:

![ROS1 Pose Echo](task2_ros1_pose_echo.png)

---

### Move the Turtle

```bash
rosrun turtlesim turtle_teleop_key
```

Use keyboard arrows to move the turtle.

Screenshot:

![ROS1 Move](task2_ros1_move.png)

---

## ROS2 TurtleSim

### Run TurtleSim

```bash
source /opt/ros/foxy/setup.bash
ros2 run turtlesim turtlesim_node
```

Screenshot:

![ROS2 TurtleSim](task2_ros2_turtlesim.png)

---

### View ROS2 Nodes and Topics

```bash
ros2 node list
ros2 topic list
```

Screenshot:

![ROS2 Nodes Topics](task2_ros2_node_topic_lists.png)

---

### Echo Turtle Position

```bash
ros2 topic echo /turtle1/pose
```

Screenshot:

![ROS2 Pose Echo](task2_ros2_pose_echo.png)

---

### Move the Turtle

```bash
ros2 run turtlesim turtle_teleop_key
```

Use keyboard arrows to move the turtle.

Screenshot:

![ROS2 Move](task2_ros2_move.png)

---

# Task 3: ROS1 Bridge

## Clone ROS1 Bridge

```bash
mkdir -p ~/ros1_bridge_ws/src
cd ~/ros1_bridge_ws/src

git clone -b foxy https://github.com/ros2/ros1_bridge.git
```

Screenshot:

![Clone Bridge](task3_1_clone_ros1_bridge.png)

---

## Build ROS1 Bridge

```bash
cd ~/ros1_bridge_ws

source /opt/ros/noetic/setup.bash
source /opt/ros/foxy/setup.bash

colcon build --packages-select ros1_bridge \
--cmake-force-configure \
--cmake-args -DBUILD_TESTING=FALSE
```

Screenshot:

![Build Bridge](task3_2_build_ros1_bridge.png)

---

## Display Supported Message Pairs

```bash
source ~/ros1_bridge_ws/install/setup.bash

ros2 run ros1_bridge dynamic_bridge --print-pairs
```

Screenshots:

![Print Pairs Part 1](task3_3_print_pairs_part1.png)

![Print Pairs Part 2](task3_3_print_pairs_part2.png)

![Print Pairs Part 3](task3_3_print_pairs_part3.png)

![Print Pairs Part 4](task3_3_print_pairs_part4.png)

---

## Bridge ROS1 Topic to ROS2

### Terminal 1 (ROS1)

```bash
source /opt/ros/noetic/setup.bash

roscore

rosrun turtlesim turtlesim_node
```

### Terminal 2 (ROS1 Bridge)

```bash
source /opt/ros/noetic/setup.bash
source /opt/ros/foxy/setup.bash
source ~/ros1_bridge_ws/install/setup.bash

ros2 run ros1_bridge dynamic_bridge
```

### Terminal 3 (ROS2)

```bash
source /opt/ros/foxy/setup.bash

ros2 topic echo /turtle1/pose
```

Expected Result:

The ROS1 topic `/turtle1/pose` is successfully bridged and displayed in ROS2.

Screenshot:

![Bridge Topic Echo](task3_4_bridge_topic_echo.png)

---

# Conclusion

Successfully completed the following:

- Installed ROS Noetic and ROS2 Foxy.
- Manipulated TurtleSim in ROS1 and ROS2.
- Built and tested ROS1 Bridge.
- Verified supported ROS1 ↔ ROS2 message conversion pairs.
- Bridged the `/turtle1/pose` topic from ROS1 to ROS2.
- Confirmed communication between ROS1 and ROS2 using Dynamic Bridge.
