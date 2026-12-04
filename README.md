<div align="center">

<img src="./assets/hero.svg" alt="Moquan Sha — Embodied AI Systems: Observe, Recover, Continue" width="100%" />

<h1>Moquan Sha · 沙漠泉</h1>

<p>
  <strong>Long-Horizon Robot Learning · Policy-Aware Recovery · Reliable Execution</strong><br>
  <sub>Southeast University (B.Eng. Info. Eng. + B.A. English) · Research Assistant @&nbsp;HKUST(GZ)&nbsp;PAIRS&nbsp;Lab · Prev.&nbsp;Intern&nbsp;@&nbsp;CASIA</sub>
</p>

<p>
  <a href="https://github.com/MoquanSha/embodied-model-architecture-atlas">Embodied Architecture Atlas</a>
  · <a href="https://moquansha.github.io/MAPS-Must-Read-zh/">MAPS&nbsp;Must-Read&nbsp;(ZH)</a>
  · <a href="mailto:quan_0504@qq.com">quan_0504@qq.com</a>
</p>

</div>

> I care about what a robot does after the first failure.

### About

I am a senior undergraduate at **Southeast University** pursuing a double bachelor's degree in **Information Engineering and English**, and currently a Research Assistant in the **PAIRS Lab at HKUST(GZ)** (advised by Prof. Fangqiang Ding; previously a research intern at **CASIA**). My work connects high-level task intelligence to executable robot skills—building systems that remain useful in the physical world and legible when reality breaks the plan.

### Current focus

<p align="center">
  <img src="./assets/loop.svg" alt="Closed-loop execution, failure diagnosis, policy-aware recovery, and continuation check" width="760" />
</p>

My current research centers on **failure-driven long-horizon manipulation and embodied agent harnesses**. Rather than optimizing only nominal first-rollout success, I study how an agent embeds explicit checks into skill execution, diagnoses off-manifold deviations, steers failed states back into a nominal policy's continuation domain, and audits resumption under matched budgets.

### Selected work

| Project | What it represents |
| --- | --- |
| **Self-Checking Robot Programs** | Language-model synthesis of manipulation programs on perturbed long-horizon tabletop benchmarks; embeds pre/postcondition checks and corrective loops so smaller models approach frontier reliability on unseen tasks. |
| **ForesightSafety-VLA** | Diagnostic VLA safety benchmark across `RoboTwin` and `BEHAVIOR-1K`, formalizing a 6D constraint space (`Safe-Core`), visual/instruction perturbations, and process-level risk metrics (**IROS 2026 Accepted**). |
| **Policy-Aware VLA Recovery** | Ongoing study at HKUST(GZ) PAIRS on fail-closed continuation: estimating recoverability after deviation, steering states back to a frozen nominal VLA's domain, and auditing resumption via independent checks. |
| **UR5 & Humanoid Sim2Sim** | Physical `ROS 2` + `MoveIt 2` bring-up and controller-chain debugging on a UR5 arm, plus 29-DoF humanoid whole-body tracking across `IsaacLab` and `MuJoCo` (`ONNX` export, DoF alignment, PD tuning). |
| **Field Quadruped Autonomy** | Captain of `PAIRS-Pi` (**2nd Place**, Track 4 Field Competition, 2026 Rescue Robot Competition), adapting a quadruped for `30 kg` payload delivery over mud, slopes, steps, and rubble; `PAIRS-Rescue` (**2nd Prize**, Creative). |

<details>
<summary><sub>Earlier undergraduate robotics, embedded &amp; hardware projects</sub></summary>

- **RoboCup Service Robot** — Sixth place in the campus service-robot track; `YOLOv5` dataset curation and fine-tuning, `ROS 2` waypoint navigation nodes, and full-system integration.
- **Signal-Processing IoT Control Unit** — University-level key SRTP (`ESP8266` / Arduino C++), current sensing, charging-state detection, `MQTT` messaging, and cloud-device closed-loop control.
- **Edge Blind Super-Resolution** — SRTP on degradation modeling, restoration quality evaluation, and `RK3588`-oriented deployment.
- **BK4802 Open-Source Radio Replication** — Component sourcing, PCB soldering, and RF/MCU bring-up of the `LXB Nano Radio` handheld transceiver (Class-A amateur radio operator).

</details>

### Toolbox

**Build** · `Python` `C/C++` `PyTorch` `MATLAB` `LaTeX`<br>
**Robot** · `ROS 2` `MoveIt 2` `IsaacLab` `MuJoCo` `RoboTwin` `LIBERO` `OpenPI` `ONNX`<br>
**Systems** · `UR5 bring-up` `STM32 / ESP8266` `MQTT` `embedded & PCB debugging`<br>
**Evaluate** · `fail-closed gates` `postcondition checks` `safety & risk metrics` `rollout provenance`

### Beyond the lab

I maintain an [Embodied Architecture Atlas](https://github.com/MoquanSha/embodied-model-architecture-atlas) and a structured paper-reading workflow to translate fast-moving VLA and robot-learning literature into comparable technical notes, alongside a Chinese translation of [MAPS Must-Read (ZH)](https://moquansha.github.io/MAPS-Must-Read-zh/) on research habits. My background in English and amateur radio keeps me fond of clear prose, hands-on hardware, and cross-disciplinary collaboration.

### Connect

I am preparing for **2027 Fall PhD applications** in embodied intelligence and robot learning, and welcome conversations on failure recovery, reliable robot execution, evaluation harnesses, and sim-to-real systems at <a href="mailto:quan_0504@qq.com">quan_0504@qq.com</a>.

<sub>Make robot behavior measurable before calling it reliable.</sub>
