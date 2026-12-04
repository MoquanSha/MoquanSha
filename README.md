<div align="center">

<img src="./assets/hero.svg" alt="Moquan Sha — Embodied AI Systems and Failure Recovery" width="100%" />

<p>
  <a href="mailto:quan_0504@qq.com"><img alt="Email" src="https://img.shields.io/badge/Email-quan__0504%40qq.com-BF4520?style=flat-square&labelColor=EFEFEA&logo=gmail&logoColor=BF4520"></a>
  <a href="https://moquansha.github.io/embodied-model-architecture-atlas/"><img alt="Embodied Architecture Atlas" src="https://img.shields.io/badge/Atlas-Embodied_Models-2E5AA8?style=flat-square&labelColor=EFEFEA&logo=githubpages&logoColor=2E5AA8"></a>
  <a href="https://moquansha.github.io/reinforcement-learning-algorithm-map/"><img alt="RL Algorithm Map" src="https://img.shields.io/badge/Map-RL_Algorithms-4F5D75?style=flat-square&labelColor=EFEFEA&logo=githubpages&logoColor=4F5D75"></a>
  <a href="https://moquansha.github.io/MAPS-Must-Read-zh/"><img alt="MAPS Handbook ZH" src="https://img.shields.io/badge/Handbook-MAPS_Must--Read_(ZH)-4F5D75?style=flat-square&labelColor=EFEFEA&logo=readthedocs&logoColor=4F5D75"></a>
</p>

</div>

### About

I am a senior undergraduate at **Southeast University (SEU)** pursuing a **Double Bachelor's Degree in Information Engineering (B.Eng.) and English (B.A.)** *(Zheng Geru First-Prize Scholarship · SEU Zhishan Scholarship)*. Currently, I am a **Research Assistant at HKUST(GZ) PAIRS Lab** advised by Prof. Fangqiang Ding, following my embodied AI safety research internship at the **Institute of Automation, Chinese Academy of Sciences (CASIA)** advised by Prof. Yi Zeng.

My work focuses on **failure-driven long-horizon embodied intelligence**. Rather than treating perception, offline policy training, or low-level control as isolated modules, I care about the closed-loop execution harness connecting foundation models to physical robots: **self-checking motion primitives**, **failure diagnosis & recoverability estimation**, **policy-aware recovery**, and **post-recovery continuation verification**.

- **2027 Fall PhD**: Preparing for PhD opportunities in Embodied AI, Robot Learning, and Reliable Autonomous Systems.
- **Contact**: [quan_0504@qq.com](mailto:quan_0504@qq.com)

---

### Research & Robotics Systems

| Work / System | Scope & Verified Milestones |
| :--- | :--- |
| **Self-Checking Programmatic Robot Control**<br><sub>*HKUST(GZ) PAIRS Lab · Under Submission to RSS 2027*</sub> | Led a study on language models that control robots by writing executable programs (built on ASPIRE, evaluated on LIBERO-PRO). Self-checking motion primitives narrowed the strong–weak model gap from **`83.7` to `1.5` percentage points**, primarily by lifting weaker models (**`+52.0` points** across five unseen tasks). *Code withheld during double-blind review.* |
| **Policy-Aware VLA Recovery & Continuation**<br><sub>*HKUST(GZ) PAIRS Lab · Ongoing Research*</sub> | Exploring an agentic harness for returning off-course robots to states where a frozen nominal VLA policy can reliably resume—connecting failure detection, recoverability estimation, matched-budget evaluation, and independent continuation checks. |
| **ForesightSafety-VLA**<br><sub>*CASIA · **Accepted at IROS 2026***</sub> | Co-authored *ForesightSafety-VLA: A Unified Diagnostic Safety Benchmark for Vision-Language-Action Models*. Formalized physical safety boundaries in a 6D `Safe-Core` constraint space across RoboTwin and BEHAVIOR-1K with process-level risk metrics under visual perturbations and instruction injection. |
| **Mountain Rescue Quadruped (`PAIRS-Pi`)**<br><sub>*Rescue Robot Competition 2026 · **2nd Place (Track 4)***</sub> | Served as **Team Captain** of a five-member team adapting a D1 MaxPro quadruped robot to carry a **`30 kg` supply payload** across a post-disaster mountain course (mud, steep slopes, steps, logs, and rubble); also contributed to sister team `PAIRS-Rescue` (*Second Prize, Creative Competition*). |
| **Physical UR5 & Humanoid Sim2Sim**<br><sub>*Real-Robot & Simulation Infrastructure*</sub> | Validated **ROS 2 + MoveIt 2** integration on a physical **UR5** manipulator and diagnosed conflicting controller execution paths; built **IsaacLab → MuJoCo** Sim2Sim whole-body tracking pipelines with ONNX export, 29-DoF joint-order alignment, rollout inspection, and PD tuning. |
| **Service Robotics & Embedded Hardware**<br><sub>*SEU Key SRTP & RoboCup (6th Place)*</sub> | Fine-tuned YOLOv5 perception and ROS 2 autonomous navigation nodes for campus service robots; built ESP8266/MQTT cloud-connected control firmware, RK3588-oriented blind super-resolution pipelines, and hand-soldered BK4802 RF hardware (*Class A Amateur Radio License*). |

---

### Open-Source Atlases & Tools

| Project | Links | What It Covers |
| :--- | :---: | :--- |
| **Embodied Model Architecture Atlas** | [Live](https://moquansha.github.io/embodied-model-architecture-atlas/) · [Repo](https://github.com/MoquanSha/embodied-model-architecture-atlas) | Source-linked visual atlas comparing backbones, action heads, and conditioning flows across VLA and embodied foundation models. |
| **RL Algorithm Map** | [Live](https://moquansha.github.io/reinforcement-learning-algorithm-map/) · [Repo](https://github.com/MoquanSha/reinforcement-learning-algorithm-map) | Interactive visual map organizing value-based, policy-gradient, actor-critic, and model-based reinforcement learning algorithms. |
| **MAPS Must-Read Handbook (ZH)** | [Live](https://moquansha.github.io/MAPS-Must-Read-zh/) · [Repo](https://github.com/MoquanSha/MAPS-Must-Read-zh) | Chinese web translation of the MAPS handbook on research problem selection, experimental rigor, and scientific communication. |
| **Mainline Smart Notebook** | [Repo](https://github.com/MoquanSha/mainline-smart-notebook) | Cross-platform personal task workbench spanning a desktop app, WeChat Mini Program, and CloudBase sync. |
| **t3code — Project Dialogue Tree** | [Fork](https://github.com/MoquanSha/t3code) · [Upstream](https://github.com/pingdotgg/t3code/discussions/34694#discussioncomment-19834319) | Open-source contribution implementing dual project conversation trees, fork folding, and source-entry navigation for multi-agent coding sessions. |
| **TEM4-Notes** | [Repo](https://github.com/MoquanSha/TEM4-Notes) | Structured Markdown study notes from my English second bachelor's degree. |

---

### Technical Stack

**Robotics & Simulation** · `ROS 2` `MoveIt 2` `IsaacLab` `MuJoCo` `RoboTwin` `LIBERO` `OpenPI` `UR5` `Quadruped Field Ops`<br>
**Learning & Vision** · `Python` `PyTorch` `ONNX` `VLA Evaluation` `Programmatic Control` `YOLOv5` `OpenCV`<br>
**Embedded & Systems** · `C / C++` `MATLAB` `STM32 / 8051` `ESP8266` `Arduino` `MQTT` `Linux` `Git` `LaTeX`<br>
**Verification & Metrics** · `Self-Checking Primitives` `Continuation Checks` `Safety Constraints` `Rollout Diagnostics`

---

<div align="center">
  <sub>Make robot behavior measurable and recoverable before calling it reliable.</sub>
</div>
