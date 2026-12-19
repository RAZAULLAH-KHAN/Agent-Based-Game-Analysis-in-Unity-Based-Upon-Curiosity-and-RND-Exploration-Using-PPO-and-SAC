# Agent-Based Game Analysis in Unity Based Upon Curiosity and RND Exploration Using PPO and SAC

## Overview
This repository contains the Final Year Project (FYP) work investigating reinforcement learning (RL) agents in Unity environments. The project trains and analyzes game agents using **Unity ML-Agents**, providing an empirical comparison between **Proximal Policy Optimization (PPO)** and **Soft Actor-Critic (SAC)** across three distinct exploration styles:
1. **Baseline** (Extrinsic reward only, no intrinsic exploration bonus)
2. **Curiosity** (Next-state prediction error via Intrinsic Curiosity Module)
3. **Random Network Distillation (RND)** (Exploration bonus via prediction error of a fixed random target network)

This establishes a six-condition experimental matrix in the **Hummingbirds** environment, followed by selected validation comparisons in a second game environment.

---

## Experimental Setup & Matrix

| Algorithm | Baseline | Curiosity (ICM) | Random Network Distillation (RND) |
| :--- | :---: | :---: | :---: |
| **PPO** | Condition 1 | Condition 2 | Condition 3 |
| **SAC** | Condition 4 | Condition 5 | Condition 6 |

- **Primary Environment:** Hummingbirds
- **Transfer / Validation Environment:** Second Unity Game Environment

---

## Hummingbirds Environment
| Element | Setting |
| :--- | :--- |
| **Agent** | `HummingbirdAgent` (behavior name `Hummingbird`) |
| **Observations** | 10 vector observations (orientation, direction and distance to the nearest flower, beak alignment) + ray-perception sensors |
| **Actions** | 5 continuous actions: move x / y / z, pitch, yaw |
| **Extrinsic reward** | +0.01 per nectar sip (+ up to 0.02 for facing the flower); −0.5 for hitting the boundary |
| **Episode length** | 5,000 steps (training mode) |
| **Training scene** | `Assets/Hummingbird/Scenes/Training.unity` — 8 floating islands, 8 agents training in parallel |
| **Game scene** | `Assets/Hummingbird/Scenes/FlowerIsland.unity` — player vs. trained agent (not used for training) |

---

## Evaluation Metrics
- **Extrinsic Cumulative Return (Primary Metric):** Performance and reward obtained directly from the game task.
- **Task Progress:** Domain-specific completion and milestone metrics.
- **Exploration Coverage:** State/spatial coverage diagnostics during training.
- **Statistical Validity:** All training conditions repeated across multiple random seeds to account for stochastic variation.

---

## Planned Deliverables (Objective 4)
- **Trained Unity Agents:** Two Unity games featuring fully trained reinforcement learning agents.
- **Code & Configuration Settings:** Source code, environment wrappers, and ML-Agents YAML configuration files.
- **Weights & Biases (W&B) Dashboard:** Experiment tracking logs, training metrics, and comparative evaluation graphs.
- **Final Research Report:** Comprehensive documentation covering experimental methodology, comparative analysis, and findings.

---

## Tools & Technologies
| Layer | Version |
| :--- | :--- |
| **Game engine** | Unity 2019.3.15f1, Universal Render Pipeline 7.3.1, C# |
| **RL framework** | Unity ML-Agents package 1.0.2-preview; Python trainer `mlagents` / `mlagents-envs` 0.16.1 |
| **Python** | Python 3.7 (required by `mlagents` 0.16.1) in a separate virtual environment |
| **Experiment tracking** | TensorBoard, Weights & Biases (W&B) |
| **Version control** | Git & GitHub (feature branches → Pull Requests into `main`) |

---

## Getting Started

### 1. Open the Unity project
Open the repository folder in **Unity Hub** with **Unity 2019.3.15f1**, then open `Assets/Hummingbird/Scenes/Training.unity`.

### 2. Keyboard test (optional)
Select one Hummingbird → **Behavior Parameters → Behavior Type = Heuristic Only** → press **Play**.

| Key | Action | Key | Action |
| :---: | :--- | :---: | :--- |
| W / S | Forward / backward | ↑ / ↓ | Pitch up / down |
| A / D | Left / right | ← / → | Turn left / right |
| E / C | Up / down | | |

Set **Behavior Type** back to **Default** before training.

### 3. Python training environment (Windows, PowerShell)
The virtual environment is created in a short folder outside the repository, because TensorFlow's deep file paths combined with this repository's long name exceed the Windows 260-character path limit.
```powershell
py -3.7 -m venv D:\venvs\fyp37
D:\venvs\fyp37\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
mlagents-learn --help
```
Tested with Python 3.7.9, `mlagents` 0.16.1 and TensorFlow 2.11.0.

### 4. Train (PPO baseline — Condition 1)
```powershell
mlagents-learn config/trainer_config.yaml --run-id=ppo_baseline_s1 --seed=1
```
For the SAC baseline (Condition 4):
```powershell
mlagents-learn config/sac_baseline.yaml --run-id=sac_baseline_s1 --seed=1
```
When prompted, press **Play** in the Unity Editor. With `mlagents` 0.16.1, training output is written to:
- `models/<run-id>/` — trained model (`Hummingbird.nn`) and checkpoints
- `summaries/` — TensorBoard event files, per-run statistics (`.csv`) and timers

The exported `.nn` model and the summary files are kept in Git as results; large checkpoint files are excluded by `.gitignore`.

### 5. Monitor training
```powershell
tensorboard --logdir summaries
```
Open http://localhost:6006 to view the cumulative reward and other training curves.

---

## Training Results — Condition 1 (PPO Baseline)

**3-Seed Summary (`5,000,000` steps each):** PPO baseline achieved **38.54 ± 1.56** mean cumulative reward across 3 random seeds (mean over last 500k steps per seed), confirming consistent nectar-foraging behavior across independent runs.

| Run ID | Seed | Steps | Training Time | Mean Reward (Last 500k) | Peak 10k Mean | Model | Report |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- |
| `ppo_baseline_s1` | 1 | 5,000,000 | 5.20 h (18,717 s) | 39.97 ± 4.48 | 50.784 | [`Hummingbird.nn`](models/ppo_baseline_s1/Hummingbird.nn) | [Seed 1 Report](docs/Training_Reports/PPO_Baseline_Seed1_Training_Report.pdf) |
| `ppo_baseline_s2` | 2 | 5,000,000 | 8.39 h (30,211 s) | 36.89 ± 3.96 | 46.724 | [`Hummingbird.nn`](models/ppo_baseline_s2/Hummingbird.nn) | [Seed 2 Report](docs/Training_Reports/PPO_Baseline_Seed2_Training_Report.pdf) |
| `ppo_baseline_s3` | 3 | 5,000,000 | 10.25 h (36,912 s, 3 parts) | 38.77 ± 4.77 | 48.312 | [`Hummingbird.nn`](models/ppo_baseline_s3/Hummingbird.nn) | [Seed 3 Report](docs/Training_Reports/PPO_Baseline_Seed3_Training_Report.pdf) |
| **Aggregate (3 seeds)** | 1–3 | 5M each | — | **38.54 ± 1.56** | — | — | [3-Seed Summary](docs/Evidence_FN-04/27_ppo_baseline_3_seeds_summary.txt) |

- **Logs & Metrics:** Per-run CSVs, TensorBoard events, and timers in [`summaries/`](summaries/)
- **Full Evidence Pack (logs, stats, curves, comparisons & screenshots):** [`docs/Evidence_FN-04/`](docs/Evidence_FN-04/)

![PPO Baseline 3-Seed Mean and Std Reward](docs/Evidence_FN-04/26_ppo_baseline_3_seeds_mean_std.png)

---

## Training Results — Condition 4 (SAC Baseline, in progress)

**Seeds 1 and 2 of 3 complete.** SAC uses the same shared settings as the PPO baseline (5M steps, 2 × 256 network, gamma 0.99, time horizon 128, extrinsic reward only); configuration: [`config/sac_baseline.yaml`](config/sac_baseline.yaml).

| Run ID | Seed | Steps | Training Time | Mean Reward (Last 500k) | Peak 10k Mean | Model | Report |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- |
| `sac_baseline_s1` | 1 | 5,000,000 | 13.57 h (48,838 s, 2 parts) | 39.70 ± 3.11 | 47.688 | [`Hummingbird.nn`](models/sac_baseline_s1/Hummingbird.nn) | [Seed 1 Report](docs/Training_Reports/SAC_Baseline_Seed1_Training_Report.pdf) |
| `sac_baseline_s2` | 2 | 5,000,000 | 13.27 h (47,772 s) | 49.66 ± 2.46 | 53.977 | [`Hummingbird.nn`](models/sac_baseline_s2/Hummingbird.nn) | [Seed 2 Report](docs/Training_Reports/SAC_Baseline_Seed2_Training_Report.pdf) |
| **Mean (2 seeds)** | | | | **44.68 ± 7.04** | | | |

**PPO vs SAC comparison (SAC seeds 1 and 2):**

| | PPO baseline (3 seeds) | SAC baseline (2 seeds) |
| :--- | :---: | :---: |
| Mean reward, last 500k steps | 38.54 ± 1.56 | 44.68 ± 7.04 |
| Per-seed last-500k mean | 39.97 / 36.89 / 38.77 | 39.70 / 49.66 |
| Reward first reaches 10 | 0.74M / 1.74M / 1.39M steps | 3.29M / 1.05M steps |
| Reward first reaches 30 | 1.08M / 2.11M / 1.74M steps | 3.68M / 1.47M steps |
| Peak 10k mean reward | 50.78 / 46.72 / 48.31 | 47.69 / 53.98 |
| Training time (Unity Editor) | 5.20 / 8.39 / 10.25 h | 13.57 / 13.27 h |

SAC seed 2 started learning about 2 million steps earlier than seed 1 and reached the highest reward of any baseline run so far (49.66 over the last 500k steps). With two seeds, SAC has a higher mean reward than PPO but much larger seed-to-seed variation (std 7.04 vs 1.56). Seed 3 is needed before a final conclusion.

- **Evidence Pack (log, stats, curves, SAC losses, speed, comparison):** [`docs/Evidence_FN-05/`](docs/Evidence_FN-05/)

![PPO vs SAC Baseline Reward (2 SAC seeds)](docs/Evidence_FN-05/16_ppo_vs_sac_baseline_reward_2seeds.png)

![SAC Seed 1 vs Seed 2](docs/Evidence_FN-05/15_sac_seed1_vs_seed2_reward.png)

---

## Project Timeline
- **Total Duration:** 8 Months (M1 – M8), 16 two-week milestones (FN-01 – FN-16), starting 7 October 2026
- **Semester 7 (ends 25 December 2026):** FN-01 – FN-06 — environment setup, PPO and SAC baselines, Curiosity
- **Semester 8:** FN-07 – FN-16 — RND, full six-condition matrix, second game, analysis, report and defense

| Milestone | Description | Status |
| :--- | :--- | :---: |
| FN-01 | Project initialization, development environment & version control | ✅ Done |
| FN-02 | Hummingbirds 3D flight arena & flower setup | ✅ Done |
| FN-03 | Agent observations, continuous actions & keyboard testing | ✅ Done |
| FN-04 | Python bridge connection & first PPO baseline training run (PPO baseline **38.54 ± 1.56** over 3 seeds) | ✅ Done |
| FN-05 | SAC baseline & side-by-side comparison (SAC seeds 1–2 done: **44.68 ± 7.04**; seed 3 next) | 🟡 In progress |
| FN-06 | Intrinsic Curiosity Module (ICM) integration & tuning | ⏳ Planned |

---

## Project Team & Supervision
- **Student Researcher:** Raza Ullah Khan (bscs23f28@namal.edu.pk)
- **Supervisor:** Dr. Malik M Ali Shahid
- **Co-Supervisor:** Mr. Abdul Rafay
- **Industrial Partner:** Inspired Square

---

## Repository Structure
```
Agent-Based-Game-Analysis-in-Unity-Based-Upon-Curiosity-and-RND-Exploration-Using-PPO-and-SAC/
├── README.md
├── requirements.txt            # Python dependencies (mlagents==0.16.1)
├── config/
│   ├── trainer_config.yaml     # PPO baseline training configuration (Condition 1)
│   └── sac_baseline.yaml       # SAC baseline training configuration (Condition 4)
├── Assets/
│   ├── Hummingbird/
│   │   ├── Scripts/            # HummingbirdAgent, Flower, FlowerArea, GameManager, UIController
│   │   ├── Prefabs/            # Hummingbird agent, FloatingIsland, flowers, obstacles, UI
│   │   ├── Scenes/             # Training.unity (8 parallel areas), FlowerIsland.unity (game)
│   │   ├── Meshes/ Materials/ Textures/
│   │   └── NNModels/           # Pre-trained reference model (not a project result)
│   ├── Scripts/                # SimpleCameraController
│   ├── Settings/ Presets/      # Universal Render Pipeline settings and import presets
│   └── TextMesh Pro/           # UI text resources
├── docs/                       # Proposal, presentation, meeting logs, training reports, evidence (FN-04, FN-05), course README
├── img/                        # Images used in documentation
├── models/                     # Exported trained .nn models (ppo_baseline_s1/s2/s3, sac_baseline_s1)
├── summaries/                  # TensorBoard events, CSV training stats, and timers
├── Packages/                   # Unity package dependencies & ML-Agents
├── ProjectSettings/            # Unity physics, tag, input, and editor settings
└── .gitignore
```

---

## Acknowledgements
The Hummingbirds training environment is based on the Unity Learn course **"ML-Agents: Hummingbirds"** by Adam Kelly (Immersive Limit). The original course notes are kept in [`docs/Hummingbird_Course_README.md`](docs/Hummingbird_Course_README.md). The pre-trained model in `Assets/Hummingbird/NNModels/` is kept for reference only; all results reported in this project come from agents trained in this repository.
