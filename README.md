# ROS 移动机器人导航与 AprilTag 探测

第 13 组期末项目 · Wang Yi 与 Chen Lian

[主程序 wy_onedeep_try.py](ros_class_ws/src/my_class_pkg/scripts/wy_onedeep_try.py) 使用 move_base 依次前往两个房间，在目标位置通过相机检测 AprilTag，播报检测结果，再经过中间点前往终点。

## 代码与接口

| 模块 | 用途 |
| --- | --- |
| [my_class_pkg](ros_class_ws/src/my_class_pkg) | 导航、视觉检测、控制与语音实验 |
| [upros_message](ros_class_ws/src/upros_message) | 课程平台的消息定义 |
| `move_base` | 发送导航目标 |
| `/camera/color/image_raw`、`/odom` | 读取彩色图像和里程计 |
| `/talk`、`/cmd_vel` | 发布播报文本与底盘速度指令 |

## 复现实验

项目使用 ROS 1 Noetic、catkin、OpenCV、cv_bridge 和 Python apriltag。需另外配置 UPROS 底盘、相机、导航地图和语音功能包。原项目只记录了 `upros_class_code` 的 Git 引用 `b422b847cfd29455706fd14e3e2038d62531a080`，未提供子模块地址。

```bash
source /opt/ros/noetic/setup.bash
cd ros_class_ws
catkin_make
source devel/setup.bash
```

原实验使用下列启动文件，每条命令在单独加载了环境的终端运行。

```bash
roslaunch upros_bringup bringup_w2a.launch
roslaunch upros_navigation navigation.launch
roslaunch upros_chat word_to_speed.launch
```

主程序会发送运动指令，并在导航失败时重试。请先在仿真中核对地图坐标、速度、后退距离和停止机制。确认环境匹配后，入口为 `rosrun my_class_pkg wy_onedeep_try.py`。

可选的 [对话节点](ros_class_ws/src/my_class_pkg/scripts/llm_chat.py) 通过环境变量 `MOONSHOT_API_KEY` 读取密钥，主程序无需该密钥。
