📘 Day 1 – ROS2 环境搭建（WSL + Gazebo + Turtlebot3）
🎯 今日目标

完成 Robotics 开发环境搭建，跑通 ROS2 + Gazebo 仿真。

🖥️ 环境搭建
Windows → WSL2 → Ubuntu 22.04

Today I successfully installed a full Linux development environment using Windows Subsystem for Linux (WSL2).

Key steps:

Installed Ubuntu 22.04 LTS

Created Linux user and configured terminal

Solved proxy & networking issues in WSL

Learned basic Linux terminal usage

This marks the official start of my robotics software journey 🚀

🤖 ROS2 Humble 安装

Installed ROS2 Humble Hawksbill (official LTS version).

Key learning:

ROS2 package management via apt

Environment setup using .bashrc

Understanding ROS2 workspace concept

Verified installation using:

ros2 run demo_nodes_cpp talker
ros2 run demo_nodes_py listener


Result:
ROS2 nodes successfully communicated via topics.

This is my first real ROS2 milestone 🎉

🌍 Gazebo 仿真环境

Installed and launched Gazebo simulator inside WSLg.

Successfully ran:

ros2 launch turtlebot3_gazebo empty_world.launch.py


Gazebo GUI launched correctly with GPU acceleration.

This confirms the simulation pipeline works.

🐢 Turtlebot3 Teleoperation

Installed Turtlebot3 packages and ran full simulation stack.

Launched teleop keyboard control:

ros2 run turtlebot3_teleop teleop_keyboard


Learned:

ROS2 topic communication (/cmd_vel)

Robot velocity control (linear / angular)

Multi-terminal ROS workflow

🧠 今日关键理解

Today I understood the core ROS architecture:

Nodes → Topics → Messages → Robot Motion

For the first time, I controlled a simulated robot in Gazebo 🎮

This is a huge milestone for me.

🚀 下一步计划

Next session goals:

Learn ROS2 workspace & colcon build

Create first ROS2 package

Start SLAM learning path

📅 Learning Streak

Day 1 of Robotics Journey ✅
