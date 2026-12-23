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
    <tr><th>分类</th><th>方向</th><th>项目</th><th>简介</th></tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="2"><strong>执行器</strong></td>
      <td rowspan="2">SDK</td>
      <td><a href="https://github.com/XboticsTech/xbotics_actuator_sdk_cpp">执行器 C++ SDK</a></td>
      <td>提供 Linux x86_64、ARM64 和 ARMv7 预编译库，用于控制执行器。 <a href="https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki/Home-zh-CN">中文指南</a></td>
    </tr>
    <tr>
      <td><a href="https://github.com/XboticsTech/xbotics_actuator_sdk_python">执行器 Python SDK</a></td>
      <td>发现执行器、发送分组指令并读取反馈，内含原生库。</td>
    </tr>
    <tr>
      <td rowspan="9"><strong>机器人</strong></td>
      <td rowspan="2">SDK 与接口</td>
      <td><a href="https://github.com/XboticsTech/xbotics_sdk_python">机器人 Python SDK</a></td>
      <td>通过 DDS 读取机器人状态并发送底层控制指令。</td>
    </tr>
    <tr>
      <td><a href="https://github.com/XboticsTech/xbotics_ros2">ROS 2 接口</a></td>
      <td>通过 ROS 2 和 CycloneDDS 与 Adam 直接通信。</td>
    </tr>
    <tr>
      <td>模型</td>
      <td><a href="https://github.com/XboticsTech/xbotics_models">机器人模型</a></td>
      <td>提供用于仿真与控制的 URDF、MJCF 文件和网格资源。</td>
    </tr>
    <tr>
      <td>仿真</td>
      <td><a href="https://github.com/XboticsTech/xbotics_mujoco">MuJoCo 仿真器</a></td>
      <td>集成 ROS 2 Humble，支持训练用的原始数据和遥操作用的缩放数据。</td>
    </tr>
    <tr>
      <td rowspan="2">强化学习</td>
      <td><a href="https://github.com/XboticsTech/xbotics_rl_gym">Legged Gym 训练环境</a></td>
      <td>在 Legged Gym 中训练 Adam 的运动控制策略。</td>
    </tr>
    <tr>
      <td><a href="https://github.com/XboticsTech/adam_u_isaac_lab">Adam-U Isaac Lab 示例</a></td>
      <td>在 Isaac Lab 中加载 Adam-U，运行基础强化学习任务。</td>
    </tr>
    <tr>
      <td rowspan="2">遥操作</td>
      <td><a href="https://github.com/XboticsTech/xbotics_teleoperation">动捕重定向</a></td>
      <td>用 CasADi 处理诺亦腾动捕数据，实时预览动作或控制 Adam SP 和 Adam U。</td>
    </tr>
    <tr>
      <td><a href="https://github.com/XboticsTech/xbotics_adam_ros2_publish">ROS 2 运动指令发布工具</a></td>
      <td>使用 Xbox 手柄开启指令传输，控制 Adam 的姿态、高度、手臂和手指。</td>
    </tr>
    <tr>
      <td>部署</td>
      <td><a href="https://github.com/XboticsTech/adam_u_deploy">Adam-U 部署包</a></td>
      <td>通过 DDS 和 ROS 2 实时传输关节指令与状态，支持带手和不带手的 Adam-U。</td>
    </tr>
  </tbody>
</table>
