<h1 align="center">Qualitative Analysis of Robotic Signal Components<br>Using Inductive Logic Programming</h1>

<p align="center"><strong>Learning readable action rules from robot telemetry</strong></p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB">
  <img alt="ROS 2 Humble" src="https://img.shields.io/badge/ROS%202-Humble-22314E">
  <img alt="Popper ILP" src="https://img.shields.io/badge/Popper-ILP-22314E">
  <img alt="SWI-Prolog" src="https://img.shields.io/badge/SWI--Prolog-475569">
</p>

<p align="center">
  <a href="#case-studies">Case studies</a> ·
  <a href="#from-telemetry-to-rules">Workflow</a> ·
  <a href="#results-at-a-glance">Results</a> ·
  <a href="#quick-start">Quick start</a>
</p>

## Case studies

Can a robot’s action phase be recognized from a few readable signal patterns? We use **Popper**, an inductive logic programming (ILP) system, to learn Prolog rules for a simulated manipulator and a mobile robot.

| **xArm6 · Pick-and-place** | **Kelo Robile · Wall following** |
| :---: | :---: |
| <a href="xarm/Pipeline/xarm6_plots_with_phases/position_vs_time_with_phases.png"><img src="xarm/Pipeline/xarm6_plots_with_phases/position_vs_time_with_phases.png" alt="xArm6 joint positions across labelled pick-and-place phases" width="370"></a> | <a href="robile/phase_plots/pill_good_02/check_one_run_pill_good_02.png"><img src="robile/phase_plots/pill_good_02/check_one_run_pill_good_02.png" alt="Robile signal traces and phase-rule matches for a pillar run" width="370"></a> |
| Arm and gripper position and velocity during a simulated motion cycle. | Four lidar beams and odometry-derived speed during wall following and pillar avoidance. |
| [Project guide](xarm/README.md) · [Reproduce the experiments](xarm/docs/reproduction.md) | [Project guide](robile/README.md) · [Watch the robot demo](robile/video/robile_demo.mp4) |

## From telemetry to rules

```mermaid
flowchart TD
    A["xArm6 joint and gripper telemetry"] --> B["Sample-to-sample changes / PLA"]
    C["Robile lidar and odometry"] --> D["Stepwise or slope-based trends + entry jumps"]
    B --> E["Symbolic facts and labelled examples"]
    D --> E
    E --> F["Popper ILP"]
    F --> G["Readable rules for action phases"]
    classDef features fill:#22314e,stroke:#607594,color:#ffffff
    class B,D features
```

<details>
<summary>Read a learned xArm6 rule</summary>

```prolog
pick(V0) :-
    joint1_position_constant(V0),
    joint5_position_decreases(V0).
```

The rule predicts the pick phase for a window where joint 1 stays steady and joint 5 position decreases. [Saved xArm6 rules](xarm/README.md#learned-logical-rules-for-xarm6-actions)

</details>

## Results at a glance

| Study | Finding | Evaluation |
| --- | --- | --- |
| **xArm6** | Raw features had higher mean F1 (**0.870** vs. **0.841**). Piecewise linear approximation (PLA) yielded smaller mean hypotheses (**2.750** vs. **10.175**). | Saved training examples · [Results](xarm/README.md#experimental-results) |
| **Robile** | Slope-and-spread features (QTA) averaged **0.96 recall** and **1.00 precision**. Stepwise features (RAW) averaged **0.93** for both. | Leave-one-run-out across seven pillar runs · [Results](robile/README.md#results-final-lidar--total-speed-noisy-popper) |

## Quick start

Run these commands in Bash from the repository root with Python 3. They apply saved xArm6 rules to a labelled training recording and summarize Robile's saved evaluation results. Both steps run offline with the checked-in files.

<details>
<summary>Show the offline setup and commands</summary>

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r xarm/requirements-analysis.txt -r robile/requirements.txt
run_dir=$(mktemp -d)

(
  cd xarm
  python Pipeline/xarm6_unlabelled_rule_evaluator_updated/compare_unlabelled.py \
    'Pipeline/full_motion_joint_states(20261111-191003).csv' \
    --ground-truth embedded --out "$run_dir/xarm"
)

(
  cd robile/src/robile_wall_follower/signal_processing/pipeline
  python recall_precision.py
)
```

The xArm6 command writes CSV reports and plots under `$run_dir/xarm`. The Robile command prints per-phase recall and precision. For rule training, follow the project guides to set up Popper and SWI-Prolog. For simulation or new data collection, see the [xArm6 ROS 2 and Gazebo setup](xarm/xarm6_simulation/README.md) and the [Robile ROS 2 packages](robile/src/).

</details>

## Authors and license

Trushar Ghanekar (xArm6) and Alisha Syed Karimulla (Kelo Robile) · MSc Autonomous Systems, Hochschule Bonn-Rhein-Sieg (H-BRS).

[MIT License](LICENSE)
