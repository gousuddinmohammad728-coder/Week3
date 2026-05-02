# Monte Carlo Control for Blackjack (Gymnasium)

## Overview
This project implements First-Visit Monte Carlo (MC) Control using ε-soft policies to learn an optimal strategy for the Blackjack-v1 environment from Gymnasium. The agent learns purely from experience by generating complete episodes and estimating action-value functions without relying on a model of the environment.

## Features
- First-Visit Monte Carlo Control
- ε-soft (epsilon-greedy) on-policy learning
- Episode-based learning with full trajectory storage
- Backward return computation for efficiency
- Value function estimation from learned Q-values
- 3D visualization of value function (usable ace and no usable ace)
- Smoothed learning curve for performance analysis

## Environment
- Gymnasium: Blackjack-v1
- State Space: (player sum, dealer showing card, usable ace)
- Action Space:
  - 0: Stick
  - 1: Hit
- Rewards:
  - +1: Win
  - 0: Draw
  - -1: Loss

## Algorithm
The implementation follows First-Visit Monte Carlo Control:
- Generate complete episodes using ε-soft policy
- Store (state, action, reward) tuples
- Compute returns using backward iteration
- Update Q-values using average returns
- Improve policy based on updated Q-values

## Training Details
- Episodes: 500,000
- Discount factor (γ): 1.0
- Exploration rate (ε): 0.1
- Data structures:
  - defaultdict for Q-values
  - Python lists for episode storage

## Outputs
- Value Function (Usable Ace)
- Value Function (No Usable Ace)
- Learning Curve (Smoothed Average Reward)

## How to Run
1. Install dependencies:

pip install -r requirements.txt


2. Run the script:

python mc_blackjack_control.py
or
run all the cell


## Project Structure

.
├── mc_blackjack_control.py
├── README.md
├── requirements.txt


## Notes
- The implementation uses only NumPy and standard Python libraries.
- No model of the environment is used (model-free learning).
- Results may vary due to stochastic nature of the environment.
