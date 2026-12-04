<div align="center">

<img src="./assets/hero.svg" alt="Moquan Sha — embodied AI systems" width="100%" />

<h1>Moquan Sha · 沙漠泉</h1>

<p><strong>Embodied AI Systems · Failure Recovery · Simulation → Robot</strong></p>

<p>
  <a href="https://github.com/MoquanSha/embodied-model-architecture-atlas">Research atlas</a>
  · <a href="mailto:moquan_sha@seu.edu">Email</a>
  · <a href="https://github.com/MoquanSha">GitHub</a>
</p>

</div>

> I care about what a robot does after the first failure.

### About

I am an undergraduate at **Southeast University** with a double bachelor's background in **Information Engineering and English**. My work sits between embodied intelligence, robotics, and reliable intelligent systems.

I like the complete loop from human intent to physical execution: planning, skill orchestration, world-state tracking, feedback, failure diagnosis, recovery, and verification. I want robot behavior to be useful in the real world and legible when it breaks.

### Current focus

```text
Task intent → World state → Skill execution → Feedback
                  ↑                         ↓
            Verification ← Recovery ← Failure diagnosis
```

My current direction is **failure-driven long-horizon robot learning**. I am exploring how a robot can detect that execution has gone off course, estimate whether recovery is possible, choose a recovery action, and verify that the nominal policy can continue.

### Selected work

| Project | What it represents |
| --- | --- |
| **ForesightSafety-VLA** | A diagnostic safety benchmark for vision-language-action models, with a safety taxonomy, RoboTwin scenarios, executable constraints, and process-level risk metrics. **Accepted as a contributed paper at IROS 2026.** |
| **Learning to Hand Back** | An ongoing research direction on returning a failed state to a region where a specified nominal VLA can continue. |
| **Humanoid Sim2Sim** | Whole-body tracking across IsaacLab and MuJoCo, including ONNX export, DoF alignment, joint-order checks, rollout inspection, and PD debugging. |
| **RoboCup Service Robot** | Sixth place in the service-robot track, with YOLOv5 data work, ROS 2 control nodes, waypoint navigation, and system integration. |
| **Embedded Super-Resolution** | Blind image restoration connected to degradation modeling, quality evaluation, and RK3588-oriented deployment. |
| **IoT Control Unit** | ESP8266/Arduino C++, current sensing, charging-state detection, MQTT, and cloud-device control. |

### Toolbox

**Build** · `Python` `C++` `PyTorch` `OpenCV`<br>
**Robot** · `ROS 2` `MuJoCo` `IsaacLab` `RoboTwin` `ONNX`<br>
**Systems** · `MQTT` `ESP8266` `embedded debugging` `edge inference`<br>
**Evaluate** · `rollout traces` `safety metrics` `failure analysis` `experiment logging`

### Beyond the lab

I also build small tools, maintain a structured embodied-AI reading workflow, and enjoy translating messy experiments into clear, reproducible case studies. My background in English helps me move between implementation, technical writing, and collaboration.

For research-work habits, I also keep a Chinese translation of the [MAPS Must-Read handbook](https://moquansha.github.io/MAPS-Must-Read-zh/).

### Connect

I am open to conversations around long-horizon robot learning, recovery, evaluation, simulation-to-robot workflows, and reliable deployment.

<p>
  <a href="https://github.com/MoquanSha/embodied-model-architecture-atlas"><img alt="Research atlas" src="https://img.shields.io/badge/Research%20atlas-0B7285?style=flat-square&logo=githubpages&logoColor=white"></a>
  <a href="mailto:moquan_sha@seu.edu"><img alt="Email" src="https://img.shields.io/badge/Email-C85C3A?style=flat-square&logo=gmail&logoColor=white"></a>
  <a href="https://github.com/MoquanSha"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-172025?style=flat-square&logo=github&logoColor=white"></a>
</p>

<sub>Make robot behavior measurable before calling it reliable.</sub>
