Cliff Walking using Reinforcement Learning (Q-Learning & SARSA)
Project Overview

This project implements the Cliff Walking environment using two classic Reinforcement Learning (RL) algorithms: Q-Learning and SARSA. The objective is to train an agent to navigate from the start state to the goal while avoiding the cliff, learning an optimal policy through trial-and-error interactions with the environment.

The project highlights the difference between off-policy and on-policy learning by comparing the behavior and performance of both algorithms.

Objectives
Understand the fundamentals of Reinforcement Learning.
Implement Q-Learning and SARSA from scratch.
Compare the learning behavior of both algorithms.
Visualize the learned optimal paths and cumulative rewards.
Analyze the exploration-exploitation trade-off using the ε-greedy strategy.
Algorithms Used
Q-Learning (Off-Policy)

Q-Learning learns the optimal action-value function by updating Q-values using the maximum estimated future reward, regardless of the action actually taken.

Update Equation:

Q(s,a)←Q(s,a)+α[r+γ
a
′
max
	​

Q(s
′
,a
′
)−Q(s,a)]

Characteristics:

Off-policy learning
Learns the optimal policy independently of the exploration strategy
Often converges faster
May choose paths closer to the cliff due to higher expected rewards
SARSA (On-Policy)

SARSA updates Q-values based on the actual action selected in the next state, making it more conservative during learning.

Update Equation:

Q(s,a)←Q(s,a)+α[r+γQ(s
′
,a
′
)−Q(s,a)]

Characteristics:

On-policy learning
Considers the current exploration policy
Produces safer paths in environments with risk
More cautious near the cliff
Environment
Environment: Cliff Walking (Grid World)
Agent starts from the bottom-left corner.
Goal is located at the bottom-right corner.
Stepping into the cliff results in a large negative reward and resets the agent to the start state.
The objective is to maximize cumulative reward while reaching the goal efficiently.
Key Features
Implementation of Q-Learning and SARSA from scratch
ε-greedy exploration strategy
Configurable learning rate (α), discount factor (γ), and exploration rate (ε)
Training over multiple episodes
Reward tracking and convergence analysis
Policy visualization
Performance comparison between both algorithms
Results & Insights
Q-Learning learns the optimal shortest path but often travels dangerously close to the cliff because it assumes optimal future actions.
SARSA learns a safer path by accounting for exploratory actions during training.
The comparison demonstrates how off-policy and on-policy learning influence an agent's behavior in risky environments.
Both algorithms eventually converge, but their learned policies differ significantly due to their update strategies.
Technologies Used
Python
NumPy
Matplotlib
Jupyter Notebook
Learning Outcomes

Through this project, I gained practical experience in:

Reinforcement Learning fundamentals
Markov Decision Processes (MDPs)
Temporal Difference (TD) Learning
Exploration vs Exploitation
Q-value updates
Policy learning
Reward optimization
On-policy vs Off-policy learning
Future Improvements
Implement Expected SARSA
Compare with Deep Q-Networks (DQN)
Add stochastic environments
Hyperparameter tuning
Interactive visualization of agent learning
Performance benchmarking across different grid sizes
