[English](https://github.com/XboticsTech) · **简体中文**

<img width="2172" height="366" alt="Xbotics — Built by Developers, For Developers" src="https://raw.githubusercontent.com/XboticsTech/.github/main/profile/xbotics-banner.png" />

Xbotics 研发人形机器人，并为机器人控制软件的开发、仿真和部署提供工具。我们专注于以下四个研究方向。

- 基于模型的机器人步态规划
- 全身运动控制
- 具身智能算法
- 基于深度强化学习的运动控制

[![X · @XboticsTech](https://img.shields.io/badge/X-%40XboticsTech-111111?logo=x&logoColor=white)](https://x.com/XboticsTech)
[![YouTube · @XboticsTech](https://img.shields.io/badge/YouTube-%40XboticsTech-FF0000?logo=youtube&logoColor=white)](https://www.youtube.com/@XboticsTech)
[![Bilibili](https://img.shields.io/badge/-bilibili-ff69b4?style=flat&labelColor=ff69b4&logo=bilibili&logoColor=white)](https://space.bilibili.com/303744535)

# 开源项目

<table>
  <thead>
    <tr><th>分类</th><th>项目</th><th>简介</th></tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="2">执行器</td>
      <td><a href="https://github.com/XboticsTech/xbotics_actuator_sdk_cpp">xbotics_actuator_sdk_cpp</a></td>
      <td>执行器 C++ SDK，提供 Linux x86_64、ARM64 和 ARMv7 预编译库、接口头文件及<a href="https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki/Home-zh-CN">中文指南</a>。</td>
    </tr>
    <tr>
      <td><a href="https://github.com/XboticsTech/xbotics_actuator_sdk_python">xbotics_actuator_sdk_python</a></td>
      <td>执行器 Python SDK，内含原生库，支持设备发现、分组控制和反馈读取。</td>
    </tr>
    <tr>
      <td rowspan="2">机器人 SDK</td>
      <td><a href="https://github.com/XboticsTech/xbotics_sdk_python">xbotics_sdk_python</a></td>
      <td>Xbotics 机器人 SDK 的 Python 接口。</td>
    </tr>
    <tr>
      <td><a href="https://github.com/XboticsTech/xbotics_ros2">xbotics_ros2</a></td>
      <td>基于 CycloneDDS 的 ROS 2 接口，可与 Xbotics Adam 机器人直接通信并发送控制指令。</td>
    </tr>
    <tr>
      <td>模型</td>
      <td><a href="https://github.com/XboticsTech/xbotics_models">xbotics_models</a></td>
      <td>用于仿真和控制的机器人模型，包含 URDF、MJCF 描述文件和网格资源。</td>
    </tr>
    <tr>
      <td>仿真</td>
      <td><a href="https://github.com/XboticsTech/xbotics_mujoco">xbotics_mujoco</a></td>
      <td>集成 ROS 2 Humble 的 MuJoCo 仿真环境。训练和仿真使用原始数据，实机遥操作使用缩放后的数据。</td>
    </tr>
    <tr>
      <td rowspan="2">强化学习</td>
      <td><a href="https://github.com/XboticsTech/xbotics_rl_gym">xbotics_rl_gym</a></td>
      <td>基于 Legged Gym 的 Xbotics Adam 人形机器人强化学习训练环境。</td>
    </tr>
    <tr>
      <td><a href="https://github.com/XboticsTech/adam_u_isaac_lab">adam_u_isaac_lab</a></td>
      <td>演示如何在 Isaac Lab 中加载 Adam 模型并运行基础强化学习任务，可在此基础上扩展机器人操作算法和训练环境。</td>
    </tr>
    <tr>
      <td rowspan="2">遥操作</td>
      <td><a href="https://github.com/XboticsTech/xbotics_teleoperation">xbotics_teleoperation</a></td>
      <td>基于 ROS 2 和 CasADi 的动作重定向系统。支持实时处理诺亦腾动捕数据，在仿真中预览动作，并控制 Adam SP 和 Adam U。</td>
    </tr>
    <tr>
      <td><a href="https://github.com/XboticsTech/xbotics_adam_ros2_publish">xbotics_adam_ros2_publish</a></td>
      <td>通过 ROS 2 向 Adam 实时发送运动指令。使用 Xbox 手柄开启数据传输后，可控制身体姿态、高度、上肢和手指。</td>
    </tr>
    <tr>
      <td>部署</td>
      <td><a href="https://github.com/XboticsTech/adam_u_deploy">adam_u_deploy</a></td>
      <td>基于 DDS 和 ROS 2 的 Adam-U 部署包，为动作重定向提供实时关节指令和状态通信，支持带手和不带手的配置。</td>
    </tr>
  </tbody>
</table>
