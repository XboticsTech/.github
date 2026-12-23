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
    <tr><th>Category</th><th>Area</th><th>Project</th><th>Description</th></tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="2"><strong>Actuator</strong></td>
      <td rowspan="2">SDK</td>
      <td><a href="https://github.com/XboticsTech/xbotics_actuator_sdk_cpp">C++ Actuator SDK</a></td>
      <td>Control actuators with prebuilt Linux libraries for x86_64, ARM64 and ARMv7. <a href="https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki">Wiki</a></td>
    </tr>
    <tr>
      <td><a href="https://github.com/XboticsTech/xbotics_actuator_sdk_python">Python Actuator SDK</a></td>
      <td>Discover actuators, send group commands and read feedback with bundled native libraries.</td>
    </tr>
    <tr>
      <td rowspan="9"><strong>Robot</strong></td>
      <td rowspan="2">SDK &amp; Interfaces</td>
      <td><a href="https://github.com/XboticsTech/xbotics_sdk_python">Python Robot SDK</a></td>
      <td>Read robot state and send low-level commands over DDS.</td>
    </tr>
    <tr>
      <td><a href="https://github.com/XboticsTech/xbotics_ros2">ROS 2 Interface</a></td>
      <td>Communicate with Adam directly through ROS 2 and CycloneDDS.</td>
    </tr>
    <tr>
      <td>Models</td>
      <td><a href="https://github.com/XboticsTech/xbotics_models">Robot Models</a></td>
      <td>Use URDF, MJCF and mesh files for simulation and control.</td>
    </tr>
    <tr>
      <td>Simulation</td>
      <td><a href="https://github.com/XboticsTech/xbotics_mujoco">MuJoCo Simulator</a></td>
      <td>Simulate Adam with ROS 2 Humble using raw training data or scaled teleoperation data.</td>
    </tr>
    <tr>
      <td rowspan="2">Reinforcement Learning</td>
      <td><a href="https://github.com/XboticsTech/xbotics_rl_gym">Legged Gym Training</a></td>
      <td>Train locomotion policies for Adam in Legged Gym.</td>
    </tr>
    <tr>
      <td><a href="https://github.com/XboticsTech/adam_u_isaac_lab">Adam-U in Isaac Lab</a></td>
      <td>Load Adam-U in Isaac Lab and run a basic reinforcement learning task.</td>
    </tr>
    <tr>
      <td rowspan="2">Teleoperation</td>
      <td><a href="https://github.com/XboticsTech/xbotics_teleoperation">Motion Retargeting</a></td>
      <td>Retarget Noitom motion capture data with CasADi and preview or control Adam SP and Adam U in real time.</td>
    </tr>
    <tr>
      <td><a href="https://github.com/XboticsTech/xbotics_adam_ros2_publish">ROS 2 Motion Publisher</a></td>
      <td>Use an Xbox controller to start streaming posture, height, arm and finger commands to Adam.</td>
    </tr>
    <tr>
      <td>Deployment</td>
      <td><a href="https://github.com/XboticsTech/adam_u_deploy">Adam-U Deployment</a></td>
      <td>Stream joint commands and state over DDS and ROS 2 for Adam-U configurations with or without hands.</td>
    </tr>
  </tbody>
</table>
