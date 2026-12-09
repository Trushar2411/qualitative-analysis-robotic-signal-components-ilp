# Qualitative Analysis of Robotic Signal Components Using Inductive Logic Programming

This project studies how to turn robot telemetry into readable rules for recognizing action phases. It uses **Popper**, an inductive logic programming (ILP) system, to learn Prolog rules from qualitative signal patterns such as decreasing joint position or a sudden drop in lidar distance.

| Case study | Task and signals | Explore |
| --- | --- | --- |
| [**xArm6**](xarm/README.md) | Simulated pick-and-place using arm and gripper position and velocity. | [Phase-labelled telemetry plot](xarm/Pipeline/xarm6_plots_with_phases/position_vs_time_with_phases.png) · [Reproduction guide](xarm/docs/reproduction.md) |
| [**Kelo Robile**](robile/README.md) | Wall following and pillar avoidance using four lidar beams and speed derived from odometry. | [Robot demo](robile/video/robile_demo.mp4) · [Reproduction guide](robile/README.md#reproduction-main-steps) |

## From telemetry to rules

Both studies segment recordings using reference phase labels, convert signal changes into symbolic facts, and give Popper positive and negative examples for each phase. The learned rules describe which conditions characterize a phase.

- **xArm6** compares adjacent-sample changes with piecewise linear approximation (PLA) over 20-sample windows. On the saved training examples, raw features achieved a higher mean F1 score (**0.870** vs. **0.841**), while PLA produced smaller hypotheses (**2.750** vs. **10.175** in mean Popper hypothesis size). [xArm6 results](xarm/README.md#experimental-results)
- **Kelo Robile** compares stepwise changes (RAW) with slope-and-spread features (QTA), using jumps at phase boundaries in both representations. In leave-one-run-out evaluation on seven pillar runs, QTA averaged **0.96 recall** and **1.00 precision**. RAW averaged **0.93** for both. [Robile results](robile/README.md#results-final-lidar--total-speed-noisy-popper)

The xArm6 scores describe training fit. The Robile scores describe held-out runs from one room and pillar setup.

## Quick start

Run these commands in Bash from the repository root with Python 3. They apply saved xArm6 rules to a labelled training recording and summarize Robile's saved evaluation results. Both steps run offline with the checked-in files.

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

## Authors and license

Trushar Ghanekar (xArm6) and Alisha Syed Karimulla (Kelo Robile) · MSc Autonomous Systems, Hochschule Bonn-Rhein-Sieg (H-BRS).

[MIT License](LICENSE)
