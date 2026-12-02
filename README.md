# Hi, I'm C29999 👋

<img align="right" src="https://raw.github.com/C29999/C29999/e9fcfd8fcdb3f81fdc3199fccc32bfba1063865a/assets/c29999-avatar.gif" width="160" height="200" alt="C29999 的动态人物形象" />

**嵌入式软硬件开发 · 电机控制 · 移动机器人**

我是一名电子信息科学与技术专业的学生，喜欢把驱动、电路与控制算法落到真实硬件上。

从智能车竞赛到水下 / 水面机器人项目，我持续积累外设驱动、控制算法、PCB 设计与整机联调经验，也用 Python / PyQt 制作调试工具。

[技术博客](https://czxsblog.netlify.app/) · [我的开源项目](https://github.com/C29999?tab=repositories)

<br clear="right" />

## 用 C 介绍一下自己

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

## 实践方向

- **驱动与控制**：STM32 / ESP32 外设驱动、FreeRTOS 多任务、姿态解算；无刷电机 FOC / 六步换向与电流、速度、位置闭环调试。
- **Linux 与视觉**：龙芯 2K0300 视觉巡线智能车，涉及 UVC 图像采集、赛道识别、路径决策，以及 TCP / PyQt5 联调。
- **机器人**：参与 ROV 遥控与运动控制，以及 USV 的 ROS 2 / SLAM 导航集成、仿真验证和实机测试。
- **硬件与结构**：嘉立创 EDA 双层 / 四层 PCB、Buck 电源、电机驱动、信号调理、CAN / RS-485 接口，以及 SolidWorks 结构设计。

## 精选项目

| 项目 | 内容 | 技术 |
| :--- | :--- | :--- |
| [FOC-Study](https://github.com/C29999/FOC-Study) | TC264D / DRV8313 开环无刷电机驱动实验，包含 PWM、故障关断与串口调试 | C · TC264D · PWM |
| [longxingcoding](https://github.com/C29999/longxingcoding) | 龙芯主控智能车工程 | C++ · Linux · 龙芯 |
| [春之雪上位机](https://github.com/C29999/host-computer) | GNSS / 船控、智能车图传与 CAN 电机调试工具 | Python · PyQt5 · CAN |

欢迎在相关仓库的 Issues 中交流实现、调试问题与改进思路。更多项目记录见[技术博客](https://czxsblog.netlify.app/)。

## GitHub

<div align="center">

![GitHub stats](https://github-readme-stats.vercel.app/api?username=C29999&show_icons=true&theme=tokyonight&hide_border=true)

![Top languages](https://github-readme-stats.vercel.app/api/top-langs/?username=C29999&layout=compact&langs_count=6&theme=tokyonight&hide_border=true)

![GitHub](https://img.shields.io/badge/GitHub-C29999-181717?style=flat-square&logo=github)

</div>

---

<sub>页面布局灵感来自 <a href="https://github.com/00lllooolll00">N1netyNine99</a>；人物形象、简介与项目内容为 C29999 的个人展示。</sub>
