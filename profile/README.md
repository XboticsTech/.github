**English** · [简体中文](https://github.com/XboticsTech/.github/blob/main/profile/README.zh-CN.md)

<img width="2172" height="366" alt="Xbotics — Built by Developers, For Developers" src="https://raw.githubusercontent.com/XboticsTech/.github/main/profile/xbotics-banner.png" />

Xbotics builds humanoid robots and tools for developing, simulating and deploying robot control software.
Our work spans the following areas.

- Model-Based Robot Gait Planning
- Whole-Body Motion Control Technology
- Embodied Intelligence Algorithms
- Deep Reinforcement Learning (DRL)-based motion control technology

[![X · @XboticsTech](https://img.shields.io/badge/X-%40XboticsTech-111111?logo=x&logoColor=white)](https://x.com/XboticsTech)
[![YouTube · @XboticsTech](https://img.shields.io/badge/YouTube-%40XboticsTech-FF0000?logo=youtube&logoColor=white)](https://www.youtube.com/@XboticsTech)
[![Bilibili](https://img.shields.io/badge/-bilibili-ff69b4?style=flat&labelColor=ff69b4&logo=bilibili&logoColor=white)](https://space.bilibili.com/303744535)

# Open Source Projects

<table>
  <thead>
    <tr><th>Category</th><th>Title</th><th>Description</th></tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="2">Actuator</td>
      <td><a href="https://github.com/XboticsTech/xbotics_actuator_sdk_cpp">xbotics_actuator_sdk_cpp</a></td>
      <td>Prebuilt Xbotics C++ SDK for Linux x86_64, ARM64 and ARMv7, with API headers and a <a href="https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki">Wiki</a>.</td>
    </tr>
    <tr>
      <td><a href="https://github.com/XboticsTech/xbotics_actuator_sdk_python">xbotics_actuator_sdk_python</a></td>
      <td>Xbotics Python SDK for actuator discovery, group commands and feedback, with bundled native libraries.</td>
    </tr>
    <tr>
      <td rowspan="2">Robot SDK</td>
      <td><a href="https://github.com/XboticsTech/xbotics_sdk_python">xbotics_sdk_python</a></td>
      <td>Python interface for Xbotics SDK</td>
    </tr>
    <tr>
      <td><a href="https://github.com/XboticsTech/xbotics_ros2">xbotics_ros2</a></td>
      <td>ROS 2 integration for Xbotics Adam robots using CycloneDDS for direct communication and control.</td>
    </tr>
    <tr>
      <td>Models</td>
      <td><a href="https://github.com/XboticsTech/xbotics_models">xbotics_models</a></td>
      <td>This repository contains Xbotics model files for simulation and control, including URDF/MJCF descriptions, mesh assets, and more.</td>
    </tr>
    <tr>
      <td>Simulation</td>
      <td><a href="https://github.com/XboticsTech/xbotics_mujoco">xbotics_mujoco</a></td>
      <td>MuJoCo simulation environment, supporting dual data modes (raw for training/simulation, scaled for real-world teleoperation) and integrated with ROS2 Humble for control and configuration.</td>
    </tr>
    <tr>
      <td rowspan="2">Reinforcement Learning</td>
      <td><a href="https://github.com/XboticsTech/xbotics_rl_gym">xbotics_rl_gym</a></td>
      <td>Training environment for Xbotics Adam humanoid robots based on Legged Gym.</td>
    </tr>
    <tr>
      <td><a href="https://github.com/XboticsTech/adam_u_isaac_lab">adam_u_isaac_lab</a></td>
      <td>This repository provides a minimal example of loading the Adam into Isaac Lab and running simple RL training tasks. It is intended as a starting point for robot manipulation with Isaac Lab — both the RL algorithm and the environment design can (and should) be further extended.</td>
    </tr>
    <tr>
      <td rowspan="2">Teleoperation</td>
      <td><a href="https://github.com/XboticsTech/xbotics_teleoperation">xbotics_teleoperation</a></td>
      <td>A ROS2-based motion capture retargeting system that converts human motion data to robot control commands using CasADi optimization. Supports real-time processing from Noitom mocap systems and provides both simulation preview and robot control capabilities for Adam SP/Adam U configurations.</td>
    </tr>
    <tr>
      <td><a href="https://github.com/XboticsTech/xbotics_adam_ros2_publish">xbotics_adam_ros2_publish</a></td>
      <td>ROS2 deployment package for publishing real-time motion commands to Adam. Enables control of body posture, height, upper limbs, and fingers through Xbox-activated data transmission mode.</td>
    </tr>
    <tr>
      <td>Deployment</td>
      <td><a href="https://github.com/XboticsTech/adam_u_deploy">adam_u_deploy</a></td>
      <td>DDS and ROS2 deployment package for Adam-U control. Provides real-time joint command and state communication for motion retargeting applications, supporting both hand-included and handless configurations of the Adam-U.</td>
    </tr>
  </tbody>
</table>
