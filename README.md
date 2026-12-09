[English](#english) · [简体中文](#chinese)

<a id="english"></a>

# Hi, I'm C29999 👋

<img align="right" src="https://raw.github.com/C29999/C29999/e9fcfd8fcdb3f81fdc3199fccc32bfba1063865a/assets/c29999-avatar.gif" width="160" height="200" alt="C29999's animated avatar" />

**Embedded Software & Hardware · Motor Control · Mobile Robotics**

I'm studying Electronic Information Science and Technology at Chengdu Jincheng College and am currently based in Chongqing, China. I enjoy bringing drivers, circuits, and control algorithms to life on real hardware.

From smart car competitions to underwater and surface robotics projects, I build experience in peripheral drivers, control algorithms, PCB design, and system integration. I also develop debugging tools with Python and PyQt.

[Technical Blog](https://czxsblog.netlify.app/) · [Open Source Projects](https://github.com/C29999?tab=repositories)

<br clear="right" />

## About Me, in C

```c
typedef struct {
    const char *name;
    const char *languages[3];
    const char *platforms[3];
    const char *focus[3];
} Developer;

const Developer c29999 = {
    .name      = "C29999",
    .languages = {"C", "C++", "Python"},
    .platforms = {"STM32 / ESP32", "FreeRTOS", "Embedded Linux"},
    .focus     = {"Motor Control", "Mobile Robotics", "PCB Design"}
};
```

## What I Work On

- **Drivers & Control:** STM32 / ESP32 peripheral drivers, FreeRTOS multitasking, and attitude estimation; brushless motor FOC / six-step commutation and closed-loop current, speed, and position tuning.
- **Linux & Computer Vision:** A vision-guided smart car based on the Loongson 2K0300, covering UVC image capture, track detection, path planning, and TCP / PyQt5 integration and debugging.
- **Robotics:** Contributing to robotics R&D, with responsibilities including motor firmware development, PCB mainboard hardware design, and BSP software development and maintenance.
- **Hardware & Mechanical Design:** Two- and four-layer PCBs in JLCEDA, buck converters, motor drivers, signal conditioning, CAN / RS-485 interfaces, and mechanical design in SolidWorks.

## In Progress

1. **Underwater Robotics:** Hardware and BSP software development.
2. **22nd Smart Car Competition:** Sensored FOC design.
3. **ROS 2 + SLAM:** Learning path planning.
4. **AI Workflow Optimization:** Developing [AI-SKILL tools for embedded development](https://github.com/C29999/pcb-jlc-design.2.0).

## Featured Projects

| Project | Description | Technologies |
| :--- | :--- | :--- |
| [FOC-Study](https://github.com/C29999/FOC-Study) | Open-loop brushless motor experiments with TC264D / DRV8313, including PWM, fault shutdown, and serial debugging | C · TC264D · PWM |
| [longxingcoding](https://github.com/C29999/longxingcoding) | A smart car project built around a Loongson controller | C++ · Linux · Loongson |
| [Desktop Control & Debugging Tools](https://github.com/C29999/host-computer) | Tools for GNSS / boat control, smart car video streaming, and CAN motor debugging | Python · PyQt5 · CAN |

Feel free to open an issue in the relevant repository to discuss implementation details, debugging, or improvements. More project notes are available on my [technical blog](https://czxsblog.netlify.app/).

---

<a id="chinese"></a>

# 你好，我是 C29999 👋

<img align="right" src="https://raw.github.com/C29999/C29999/e9fcfd8fcdb3f81fdc3199fccc32bfba1063865a/assets/c29999-avatar.gif" width="160" height="200" alt="C29999 的动态头像" />

**嵌入式软硬件 · 电机控制 · 移动机器人**

我就读于成都锦城学院，专业是电子信息科学与技术，目前在重庆。我喜欢把驱动程序、电路和控制算法落到真实硬件上，让它们运行起来。

从智能车竞赛到水下机器人和无人船项目，我持续积累外设驱动、控制算法、PCB 设计与系统集成方面的经验，也使用 Python 和 PyQt 开发调试工具。

[技术博客](https://czxsblog.netlify.app/) · [开源项目](https://github.com/C29999?tab=repositories)

<br clear="right" />

## 用 C 语言介绍我

```c
typedef struct {
    const char *name;
    const char *languages[3];
    const char *platforms[3];
    const char *focus[3];
} Developer;

const Developer c29999 = {
    .name      = "C29999",
    .languages = {"C", "C++", "Python"},
    .platforms = {"STM32 / ESP32", "FreeRTOS", "Embedded Linux"},
    .focus     = {"电机控制", "移动机器人", "PCB 设计"}
};
```

## 我在做什么

- **驱动与控制：** STM32 / ESP32 外设驱动、FreeRTOS 多任务与姿态估计；无刷电机 FOC / 六步换相，以及电流、速度和位置闭环调试。
- **Linux 与机器视觉：** 基于龙芯 2K0300 的视觉智能车，涉及 UVC 图像采集、赛道检测、路径规划，以及 TCP / PyQt5 联调。
- **机器人：** 参与机器人研发，负责电机固件开发，PCB主板硬件设计，BSP软件编写维护。
- **硬件与机械设计：** 使用嘉立创 EDA 设计双层、四层 PCB，涉及降压电源、电机驱动、信号调理、CAN / RS-485 接口，并使用 SolidWorks 进行机械设计。

## 开发 / 学习中

1. **水下机器人：** 硬件 + 软件 BSP 开发。
2. **第22届智能车竞赛：** 有感 FOC 设计。
3. **ROS 2 + SLAM：** 路径规划学习中。
4. **AI 工作流优化：** [嵌入式开发 AI-SKILL 工具](https://github.com/C29999/pcb-jlc-design.2.0)。

## 代表项目

| 项目 | 简介 | 技术 |
| :--- | :--- | :--- |
| [FOC-Study](https://github.com/C29999/FOC-Study) | 基于 TC264D / DRV8313 的无刷电机开环实验，包含 PWM、故障关断和串口调试 | C · TC264D · PWM |
| [longxingcoding](https://github.com/C29999/longxingcoding) | 基于龙芯控制器的智能车项目 | C++ · Linux · 龙芯 |
| [上位机控制与调试工具](https://github.com/C29999/host-computer) | 用于 GNSS / 船舶控制、智能车视频传输和 CAN 电机调试的工具 | Python · PyQt5 · CAN |

欢迎在对应仓库发起 Issue，交流实现细节、调试问题或改进建议。更多项目记录可以在我的[技术博客](https://czxsblog.netlify.app/)中查看。

## GitHub Stats / GitHub 统计

<div align="center">

![GitHub stats](https://github-stats-extended.vercel.app/api?username=C29999&show_icons=true&theme=tokyonight&hide_border=true&locale=en)

![Top languages](https://github-stats-extended.vercel.app/api/top-langs/?username=C29999&layout=compact&langs_count=6&theme=tokyonight&hide_border=true&locale=en)

![GitHub](https://img.shields.io/badge/GitHub-C29999-181717?style=flat-square&logo=github)

</div>

---

<sub>Layout inspired by <a href="https://github.com/00lllooolll00">N1netyNine99</a>. The avatar, introduction, and projects showcase C29999's work.</sub>
