# State Value Agent Project

This project implements a GridWorld environment using Gymnasium and various Reinforcement Learning agents.

## Files

- `grid_env.py`: Contains the `GridWorldEnv` class, a custom Gymnasium environment.
- `random_agent.py`: Runs a random agent.
- `value_agent.py`: Implements **Value Iteration** (finding optimal $V^*$ via Bellman Optimality).
- `policy_iteration.py`: Implements **Policy Iteration** (evaluating $V^\pi$ using the State Value formula, then improving $\pi$).
- `q_learning_moving_goal.py`: Implements **Q-Learning** where the goal position is randomized at the start of each episode. The agent learns a policy for every (agent, goal) pair.
- `q_learning_dynamic_goal.py`: Implements an agent that chases a goal that moves *during* the episode.

## How to Run

1.  **Install Dependencies**:
    ```bash
    pip install gymnasium numpy matplotlib
    ```

2.  **Run Agents**:
    ```bash
    python random_agent.py
    python value_agent.py
    python policy_iteration.py
    python q_learning_moving_goal.py
    python q_learning_dynamic_goal.py
    ```
