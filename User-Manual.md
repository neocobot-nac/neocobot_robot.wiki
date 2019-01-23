# ROS软件包说明
## 简介
NeoROS软件包包含了机械臂在ROS上的模型描述、控制驱动以及MoveIt!的功能使用。
### 软件包组成说明
NeoROS软件包主要分为八个ROS-package。以下进行简单介绍：
1. neo_bringup：包含了机械臂在ROS下的功能启动文件，内部集成了一个实时监控机械臂关节坐标、速度、电流参数的工具。
2. neo_description：包含了机械臂的可视化模型及其描述文件。可将模型加载到ROS可视化工具rviz中。
3. neo_driver：机械臂在ROS下的控制驱动接口。
4. neo_gazebo：包含机械臂在ROS下的物理仿真描述。这个包利用了ROS的开源工具Gazebo。
5. neo_kinematics：包含机械臂的运动学解算。目前解算工具由底层代码提供，所以内容为空。
6. neo_msgs：包含了机械臂在ROS下的自定义消息。
7. neo_robot：包含了NeoROS包描述，无实际功能。
8. omni_6_moveit_config：包含了机械臂在ROS下进行MoveIt!轨迹规划仿真的配置。
### 软件包维护状态说明
1. 维护状态：在开发
2. 维护者：shaojie@neocobot.com
3. 测试工作环境：Ubuntu Kinetic 16.04 LTS(32bit/64bit)
4. 软件源：https://github.com/neocobot-nac/NeoROS.git

# 使用说明
## 环境准备
### 电脑系统准备
目前使用的ROS版本为ROS Kinetic Kame，此版本只支持Wily (Ubuntu 15.10), Xenial (Ubuntu 16.04) and Jessie (Debian 8)。所以请务必先确认电脑已安装了Ubuntu16.04 LTS(32bit/64bit)。










