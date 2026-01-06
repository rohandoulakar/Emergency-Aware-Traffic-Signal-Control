# EmergeRL - Emergency-Aware Traffic Signal Control

## Description
**EmergeRL** is a custom reinforcement learning environment built using **Gymnasium**. It simulates a realistic four-way traffic intersection with turning lanes, dynamic queues, emergency vehicles, and programmable traffic signal control.  

The project implements **SARSA** and **MAPPO (Multi-Agent PPO)** reinforcement learning agents, and provides a real-time, animated visualization using **Pygame**.

## Project Focus
The goal of EmergeRL is to develop an intelligent agent that can control traffic lights at a four-way intersection:

- **Dynamic Signal Control:** Adjusts signal timings based on current traffic to reduce congestion and waiting times.
- **Safe Transitions:** Ensures smooth and secure traffic light changes.
- **Emergency Vehicle Prioritization:** The agent learns to identify emergency vehicles and adapt its behavior to minimize their waiting times.
- **Efficiency Balance:** Optimizes overall traffic flow while effectively prioritizing emergency responses.

## Features
- Realistic intersection simulation with turning lanes and dynamic traffic queues.
- Emergency vehicle detection and adaptive signal management.
- Reinforcement learning agents: **SARSA** and **MAPPO**.
- Real-time visualization with **Pygame**.

## Requirements
- **Python version:** 3.10
- Install dependencies: pip install -r requirements.txt

## Instructions
- Run the full Pygame simulation with RL: python pygame_test.py
- Run the environment in terminal mode: python run_gymnasium_env.py
