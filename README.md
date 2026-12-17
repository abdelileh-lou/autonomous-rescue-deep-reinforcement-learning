# Autonomous Rescue Using Deep Reinforcement Learning

### Learning to Navigate, Avoid Hazards, and Rescue Victims in Static and Dynamic Environments

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![PyTorch](https://img.shields.io/badge/PyTorch-Deep%20Learning-ee4c2c?logo=pytorch)
![Domain](https://img.shields.io/badge/Domain-Deep%20Reinforcement%20Learning-green)
![Environment](https://img.shields.io/badge/Environment-Static%20%7C%20Dynamic-orange)

## Overview

Autonomous rescue missions require intelligent agents capable of navigating complex environments, avoiding hazardous areas, locating victims, and making sequential decisions under uncertainty.

This project investigates the application of **Deep Reinforcement Learning (DRL)** to autonomous rescue missions in simulated 20 × 20 maze environments.

The objective is to train an autonomous robot to navigate through a maze, rescue a victim, and reach a designated exit. Instead of following a predefined path, the agent learns a decision-making policy through repeated interactions with its environment.

Two environmental configurations are investigated:

- **Static Environment:** Contains fixed walls, fire hazards, a victim, and an exit.
- **Dynamic Environment:** Extends the static environment with spreading fires and moving obstacles, requiring the agent to adapt to changing conditions.

The project implements and evaluates two reinforcement learning approaches: Deep Q-Network (DQN) and Proximal Policy Optimization (PPO).

Particular attention is given to training performance, generalization to unseen mazes, and the ability to complete rescue missions under dynamic environmental conditions.

## Objectives

The main objectives are:

1. Implement and train a Deep Q-Network (DQN) agent in the static rescue environment.
2. Evaluate the trained DQN agent in the dynamic environment without retraining.
3. Implement and train a Proximal Policy Optimization (PPO) agent directly in the dynamic environment.
4. Compare value-based and policy-based reinforcement learning approaches.
5. Evaluate generalization to unseen maze configurations.
6. Analyze the influence of moving obstacles and spreading fires on agent behavior and mission performance.

## Reinforcement Learning Approaches

### 1. Deep Q-Network (DQN)

DQN is a value-based reinforcement learning algorithm that uses a neural network to estimate the expected cumulative reward associated with possible actions.

The agent learns which actions are beneficial by interacting with the environment and updating its Q-value estimates based on experience.

**Role in this project:**
- Train an agent in the static environment.
- Evaluate its ability to complete rescue missions.
- Investigate transfer to the dynamic environment without additional training.

### 2. Proximal Policy Optimization (PPO)

PPO is a policy-gradient Actor–Critic algorithm that learns a policy for selecting actions.

It combines policy optimization with value estimation. Its clipped objective helps prevent excessively large policy updates, contributing to more stable training.

**Role in this project:**
- Train an agent directly in the dynamic environment.
- Learn adaptive navigation behavior in the presence of moving obstacles and spreading fires.
- Evaluate rescue performance and compare it with DQN.

## Experimental Methodology

The experiments are organized into two evaluation settings.

### Experiment 1: Training and Evaluation

Agents are trained in their designated environments and evaluated under the corresponding configurations.

| Agent | Training environment | Evaluation environment |
|---|---|---|
| DQN | Static | Static |
| DQN | Static | Dynamic (without retraining) |
| PPO | Dynamic | Dynamic |

Random-agent evaluations are also used as baseline comparisons.

### Experiment 2: Generalization to Unseen Mazes

The agents are evaluated on unseen maze configurations to investigate whether their learned policies generalize beyond the training configurations.

| Agent | Evaluation environment | Evaluation condition |
|---|---|---|
| DQN | Static | Unseen mazes |
| DQN | Dynamic | Unseen mazes, no retraining |
| PPO | Dynamic | Unseen mazes |

This distinction is important: performance on trained configurations does not necessarily indicate successful generalization to previously unseen environments.

## Evaluation Metrics

The following metrics are used to assess agent performance:

| Metric | Description |
|---|---|
| Mean Reward | Average cumulative reward obtained per episode. |
| Reward Standard Deviation | Variability in cumulative reward across episodes. |
| Success Rate | Percentage of episodes in which the complete rescue mission succeeds. |
| Victim Rescued Rate | Percentage of episodes in which the victim is successfully rescued. |
| Death Rate | Percentage of episodes in which the agent dies. |
| Mean Collisions | Average number of collisions per episode. |
| Wall Bumps | Average number of collisions with walls. |
| Hazard Hits | Average number of interactions with dangerous hazards. |
| Mean Steps | Average number of steps per episode. |
| Mean Steps on Success | Average number of steps among successfully completed episodes. |

## Experimental Results

### 1. Performance on Trained Environment Configurations

The following results compare random behavior, DQN, and PPO under their respective evaluation configurations.

| Agent | Environment | Mean Reward | Success Rate | Victim Rescued | Death Rate | Collisions | Steps |
|---|---|---:|---:|---:|---:|---:|---:|
| Random | Static | -5.43 | 0% | 30% | 0% | 140.67 | 1000 |
| Random | Dynamic | -5.64 | 0% | 20% | 0% | 143.13 | 1000 |
| DQN | Static | -5.20 | 23.33% | 43.33% | 0% | 263.37 | 958.53 |
| DQN | Dynamic (no retraining) | -7.86 | 0% | 43.33% | 13.33% | 307.83 | 966.17 |
| PPO | Dynamic (trained) | **6.35** | **83.33%** | **83.33%** | **0%** | **8.87** | **392.47** |

**Key observations:**

- The random agent did not complete any rescue missions in either environment.
- DQN achieved a 23.33% success rate in the static environment but did not successfully complete missions after being transferred to the dynamic environment without retraining.
- PPO achieved an 83.33% success rate when trained directly in the dynamic environment.
- PPO significantly reduced collisions compared with DQN and random behavior.
- The PPO agent also required fewer steps on average than the evaluated DQN agent in the dynamic environment.

These results suggest that training directly under environmental dynamics helped PPO learn a more effective rescue policy than transferring the static-trained DQN policy.

### 2. Generalization to Unseen Mazes

A separate evaluation was conducted using unseen maze configurations to investigate the generalization ability of the learned policies.

| Agent | Environment | Mean Reward | Reward Std | Success Rate | Death Rate | Collisions | Steps |
|---|---|---:|---:|---:|---:|---:|---:|
| DQN | Static | -8.92 | 6.72 | 0% | 50% | 288.80 | 619.7 |
| DQN | Dynamic | -7.21 | 5.19 | 0% | 65% | 189.15 | 463.6 |
| PPO | Dynamic | **-3.29** | **1.45** | 0% | 25% | **38.45** | 769.1 |

**Key observations:**

- None of the evaluated agents completed the entire rescue mission on unseen mazes.
- PPO obtained the highest mean reward (least negative) and the lowest collision frequency among the three approaches.
- DQN exhibited poor generalization, with particularly high collision and death rates.
- PPO demonstrated comparatively better behavior in unseen dynamic environments, but its learned policy was still insufficient to complete the rescue mission.

**Important interpretation:** A lower collision frequency and a better mean reward do not necessarily mean that the rescue mission was completed. All three agents had a 0% success rate in this evaluation.

### 3. Overall Comparison

The experiments reveal two important aspects of reinforcement learning:

**Learning performance:** PPO achieved substantially better rescue performance when trained directly in the dynamic environment.

**Generalization performance:** Even though PPO performed better than DQN on unseen mazes, neither approach achieved successful mission completion under the unseen-maze evaluation.

This highlights the difference between learning to perform well under a training configuration and developing a robust policy that generalizes to new environments.

## Visual Results

The repository includes visualizations of the training process, navigation trajectories, and comparative agent performance.

### Learning Curves

Training reward evolution and learning behavior across training episodes.

![Learning Curves](results/figures/learning_curves.png)

### Rescue Trajectories

Agent navigation trajectories inside the maze, illustrating movement and interaction with the environment.

![Rescue Trajectories](results/figures/trajectories.png)

### Performance Comparison

Comparison of reinforcement learning approaches using the experimental evaluation metrics.

![Performance Comparison](results/figures/comparison.png)

## Repository Structure

```text
autonomous-rescue-deep-reinforcement-learning/
│
├── README.md
├── requirements.txt
├── .gitignore
│
├── notebooks/
│   └── Autonomous_Rescue_DRL.ipynb
│
└── results/
    ├── results.csv
    └── figures/
        ├── trajectories.png
        ├── learning_curves.png
        └── comparison.png
```

## Installation and Execution

### Prerequisites

- Python 3.10 or later (subject to compatibility with the notebook).
- pip
- Jupyter Notebook
- A compatible PyTorch installation.

### 1. Clone the repository

```bash
git clone https://github.com/abdelileh-lou/autonomous-rescue-deep-reinforcement-learning.git
cd autonomous-rescue-deep-reinforcement-learning
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it:

**Linux / macOS**

```bash
source .venv/bin/activate
```

**Windows**

```bash
.venv\Scripts\activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open:

```text
notebooks/Autonomous_Rescue_DRL.ipynb
```

Execute the notebook cells in order to explore the implementation, training procedures, evaluation, and visualizations.

**Note:** The notebook contains the experimental implementation. The original environment configuration should be available in the notebook or supplied separately if required to reproduce the experiments.

## Technologies

- Python
- PyTorch
- NumPy
- Pandas
- Matplotlib
- Jupyter Notebook
- Deep Reinforcement Learning
- DQN
- PPO

## Academic Context

Developed as part of Practical Session 4 in the Complex Systems and Artificial Intelligence (CSAI) module.

| | |
|---|---|
| University | Abdelhamid Mehri – Constantine 2 University |
| Faculty | Faculty of New Technologies of Information and Communication (NTIC) |
| Department | Fundamental Computing and its Applications (IFA) |
| Program | Master 2 – Data Science and Artificial Intelligence (SDIA) |
| Module | Complex Systems and Artificial Intelligence (CSAI) |
| Practical Session | TP4 – Autonomous Rescue Using Deep Reinforcement Learning |
| Instructor | Dr. Hadjer Bechinia |
| Academic Year | 2026–2027 |

## Author

**Abdelileh Louhichi**

Master 2 Student in Data Science and Artificial Intelligence

GitHub: [@abdelileh-lou](https://github.com/abdelileh-lou)

---

*This project explores deep reinforcement learning for autonomous decision-making, adaptive navigation, and rescue missions in environments characterized by uncertainty and dynamic hazards.*
