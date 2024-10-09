#  **Multi-Agent Reinforcement Learning (MARL) – Centralized and Decentralized**


###  1. Summary

Multi-Agent Reinforcement Learning (MARL) is a branch of reinforcement learning which deals with multiple agents interacting with each other and in the respective environment. In MARL each agent in the environment learns to maximize its own cumulative reward, but since there are multiple other agents in the same environment, it causes a complexity for cooperation. In fields like autonomous robotics, swarm robotics and resource management MARL is important. 

There are two approaches in MARL, which are centralized and decentralized learning. In centralized MARL, the learner has access to all the agents observations and actions, which allows more coordinated and efficient learning. But in the presence of multiple agents, this approach may not be scalable as the number of agents increases. Contrastively in a decentralized MARL, each of the agent uses only its local observations and actions therefore it learns and acts independently. Though method is more scalable but has few drawback or challenges such as non-stationarity, where the environment changes as other agents learn and adapt.

### 2. Formal Definition
...

### 3. Overview of Key Results

...

### 4. Relation to Decision-Making in Robotics

...
### 5. Variants
## 1. Centralized Training and Execution (CTE)
# a. Centralized Q Learning
•	Paper: “Playing Atari with Deep Reinforcement Learning" by Volodymyr Mnih et al.
In this paper a deep convolutional neural network is used to approximate the Q value function. The model is centrally trained to learn policies from the raw pixel input (end to end without any handcrafted features) and rewards with also a centralized execution. Here past actions are stored and the model learn from it to improve the training stability
2. Centralized Training for Decentralized Execution (CTDE)
a. Centralized Critic with Decentralized Actors (CCDA)
•	Paper: "Multi-Agent Actor-Critic for Mixed Cooperative-Competitive Environments" by Ryan Lowe et al. (2017)
This paper implements a Multi-Agent Deep Deterministic Policy Gradient and uses a centralized critic to evaluate actions during training and each agent learns its own decentralized policy. This allows the agents to use global information during training but act independently using local information during deployment. This method is designed to work well in both competitive and cooperative tasks.
b. Centralized Value Function with Decentralized Policies
3. Decentralized Training and Execution (DTE)


### 6. Applications

...

### 7. Open Research Questions

...
### 8. References

...