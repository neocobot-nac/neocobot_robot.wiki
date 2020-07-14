# ROS软件包说明
## 简介
NeoROS软件包包含了机械臂在ROS上的模型描述、控制驱动以及MoveIt!的功能使用。

### 软件包组成说明
NeoROS软件包主要分为9部分。以下进行简单介绍：
1. neo_bringup：包含了真实的机械臂在ROS下的启动文件。
2. neo_description：包含了机械臂的可视化模型及其描述文件。
3. neo_driver：机械臂在ROS下的控制驱动接口。
4. neo_gazebo：包含机械臂在ROS下的物理仿真描述和Gazebo环境的启动文件。
5. neo_kinematics：包含机械臂的运动学解算。目前解算工具由底层代码提供，所以内容为空。
6. neo_msgs：包含了机械臂在ROS下的自定义消息。
7. neocobot_robot：包含了NeoROS包描述，无实际功能。
8. neo_moveit_config：包含了机械臂在ROS下进行MoveIt!轨迹规划仿真的配置。
9. dependencies: 包含插件源码以及部分编译依赖源码。

### 软件包维护状态说明
1. 维护状态：在开发
2. 维护者：shaojie@neocobot.com
3. 测试工作环境：Ubuntu Kinetic 16.04 LTS(64bit)
4. 软件源：https://github.com/neocobot-nac/neocobot_robot.git

# 使用说明
## 环境准备
### 电脑系统准备
目前使用的ROS版本为ROS Kinetic Kame，此版本只支持Wily (Ubuntu 15.10), Xenial (Ubuntu 16.04) and Jessie (Debian 8)。
所以请务必先确认电脑已安装了Ubuntu16.04 LTS(32bit/64bit)。

### 确认Ubuntu软件仓库
在系统设置（System Settings）-> 软件&更新（Software&Updates）中，勾选universe、restricted、multiverse这三种安装模式。

### 配置ROS源
请务必打开网络连接。
1. 官方源：

`$ sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'`

2. 清华大学源：

`$ sudo sh -c '. /etc/lsb-release && echo "deb http://mirrors.tuna.tsinghua.edu.cn/ros/ubuntu/ $DISTRIB_CODENAME main" > /etc/apt/sources.list.d/ros-latest.list'`

3. 易科实验室源：

`$ sudo sh -c '. /etc/lsb-release && echo "deb http://ros.exbot.net/rospackage/ros/ubuntu/ $DISTRIB_CODENAME main" > /etc/apt/sources.list.d/ros-latest.list'`

### 配置key

`$ sudo apt-key adv --keyserver hkp://ha.pool.sks-keyservers.net:80 --recv-key 421C365BD9FF1F717815A3895523BAEEB01FA116`

### 安装ROS
首先，先更新apt源
`$ sudo apt-get update`

**执行时有可能因为网络原因导致更新出现错误，可重新执行改命令，或者更换源。**

安装ROS Desktop-full，其中包含rqt、rviz、机械臂通用库等，基本满足使用。
安装python ROS下载插件。

`$ sudo apt-get install ros-kinetic-desktop-full`

`$ sudo apt-get install python-rosinstall`

### 初始化ROS依赖

`$ sudo rosdep init`

`$ rosdep update`

### 环境配置

`$ echo "source /opt/ros/kinetic/setup.bash" >> ~/.bashrc`

`$ source ~/.bashrc`

如此，ROS就安装成功了。

### 安装ROS功能包

安装gazebo相关功能包

`$ sudo apt-get install ros-kinetic-gazebo-ros-pkgs ros-kinetic-gazebo-ros-control`

安装ROS控制器功能包

`$ sudo apt-get install ros-kinetic-ros-control ros-kinetic-ros-controllers`

安装Moveit!功能包

`$ sudo apt-get install ros-kinetic-moveit`

安装ROS-Industrial功能包

`$ sudo apt-get install ros-kinetic-industrial-core`

安装rviz工具包

`$ sudo apt-get install ros-kinetic-rviz-visual-tools`

## 下载并安装Neocobot-ROS软件包
### 创建ROS工作空间
ROS工作空间是对用户创建的功能包和其他开发人员公开的功能包进行存储和构建的空间。
用户在该目录中执行与ROS有关的大部分操作。
1. 运行如下命令创建ROS工作空间：

`$ mkdir -p ~/catkin_ws/src`

2. 通过catkin_make工具编译ROS工作空间

`$ cd ~/catkin_ws/`

`$ catkin_make`

如此ROS工作空间就创建完成了。

### 下载安装软件包
此软件包上传于Github上，可方便的从Github上下载最新的软件包。
请确保电脑已经按照之前的步骤配置好了ROS的运行环境。
此下载此软件包需要用到git工具，安装命令如下：

`$ sudo apt-get install git`

安装好工具之后，选择安装目录，并运行如下命令即可从Github上下载软件包，并进行编译：

`$ cd ~/catkin_ws/src/`

`$ git clone https://github.com/neocobot-nac/neocobot_robot.git`

`$ cd ~/catkin_ws/`

`$ catkin_make`

编译通过即安装成功。

### 其他
每次打开新的终端，都要运行2.7的步骤进行环境配置。为了避免这个繁琐的环境配置过程。
可以修改bachrc文件，来简化该操作。

`$ gedit ~/.bashrc`

添加如下内容到文件最后面：

**# Set ROS Kinetic**

**source /opt/ros/kinetic/setup.bash**

**source ~/catkin_ws/devel/setup.bash**

**export POS_PACKAGE_PATH=$ROS_PACKAGE_PATH:~/catkin_ws/src**

**注：行后不要有空格**

保存退出即可。

**注：以上所使用的工作空间名catkin_ws皆可用户自定义**

## NeoROS软件包的使用

**注：该软件包为通用软件包，内部包含了机械臂本体以及适配的末端工具和传感器，所以启动功能时需注意相关参数**

**robot_name表示机械臂名称**

**ee_name表示机械臂末端工具**

**sensor_name表示机械臂传感器名称**

**无参数输入表示不加载**

### 在rviz中预览机械臂模型
在rviz中启动机械臂可以进行模型的可视化操作，该功能自带一个角度控制界面，可进行快速动作预览。
运行如下命令启动：

`$ roslaunch neo_description view_rviz.launch robot_name:=XXXXXX ee_name:=XXXXXX sensor_name:=XXXXXX`

**注：可根据robot_name、ee_name、sensor_name三个参数自动加载已支持的模型。**

拖动joint_state_publisher窗口中的滑动条，可以控制模型。

### 在Gazebo中利用MoveIt!进行机械臂仿真
1. 首先，先将模型加载到Gazebo物理仿真引擎中。
运行命令：

`$ roslaunch neo_gazebo gazebo.launch robot_name:=XXXXXX ee_name:=XXXXXX sensor_name:=XXXXXX`

**注：可根据robot_name、ee_name、sensor_name三个参数自动加载已支持的模型。**

_Gazebo具有物理仿真功能，在左侧的工具栏中可以设置机械臂的惯性重力等等，也会根据机械臂模型描述文件中的质量、转动惯量等参数进行仿真。机械臂的模型描述文件位于neo_description中。_

2. 配置MoveIt!节点，与仿真模型控制器建立连接，允许运动规划
所有的MoveIt!相关配置都存放在neo_moveit_config包中，只需要启动相应的文件即可建立连接。

运行命令：

`$ roslaunch neo_moveit_config moveit_planning_execution.launch robot_name:=XXXXXX ee_name:=XXXXXX sensor_name:=XXXXXX sim:=true`

**注：此时输入的robot_name、ee_name、sensor_name三个参数需要和Gazebo中加载的模型匹配。**

命令其中的sim参数代表了是否开启仿真，与Gazebo进行连接。

MoveIt!仿真中使用的轨迹规划算法和解算，利用了MoveIt!中的开源算法。

启动完毕后，可以在启动的rviz界面中使用MoveIt!的相关功能进行仿真。

用户可以直接拖动末端的方位球进行机械臂的末端移动操作，拖动机械臂末端移动到某一位置，此时机械臂的位姿会发生改变。

回到Gazebo中发现，仿真模型并没有任何的改变。

原因是用户只在rviz中进行了末端点的预设，并没有规划机械臂的运动。

此时切换到Planning标签下，点击Plan and Excute，后机械臂进行自动的轨迹规划。

Gazebo中的机械臂按照规划路径进行运动。

如此就完成了机械臂在Gazebo中，结合MoveIt!进行仿真。

### 连接真实机械臂
与机械臂通讯方式为TCP/IP，想要控制机械臂，就必须和机械臂处于同一局域网下，并在局域网中确定机械臂的IP。

1. 建立连接
运行如下命令建立通讯连接：

`$ roslaunch neo_bringup XXXXXX_bringup.launch`

**robot_ip 表示机械臂ip**

**robot_port 表示机械臂端口号**

**robot_serial 表示机械臂序列号**

**robot_timeout 表示机械臂连接超时时间**

**robot_transport 表示机械臂连接方式，支持局域网socket和4G/5G通讯（需搭配模块）**

**robot_name 表示机械臂名称**

**robot_mode 表示机械臂启动模式，支持仿真启动和真实启动**

可通过rostopic list查看启动之后的ROS节点情况。
驱动启动后可通过相关服务节点控制机械臂。

### 控制真实机械臂
根据机械臂与其末端工具和传感器的连接情况启动MoveIt!
`$ roslaunch neo_moveit_config moveit_planning_execution.launch robot_name:=XXXXXX ee_name:=XXXXXX sensor_name:=XXXXXX`

**注：此时输入的robot_name、ee_name、sensor_name三个参数需要和真实的硬件连接情况相同。**

启动后可通过MoveIt!相关操作控制机械臂运动。



