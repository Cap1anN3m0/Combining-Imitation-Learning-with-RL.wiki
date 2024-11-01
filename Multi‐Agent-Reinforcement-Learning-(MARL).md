#  **Multi-Agent Reinforcement Learning (MARL) – Centralized and Decentralized**
## Team Members: Anbarasan Kandasamy and Harshavarthan Varatharajan

##  1. Summary

Multi-Agent Reinforcement Learning (MARL) is a branch of reinforcement learning which deals with multiple agents interacting with each other and in the respective environment. In MARL each agent in the environment learns to maximize its own cumulative reward, but since there are multiple other agents in the same environment, it causes a complexity for cooperation. In fields like autonomous robotics, swarm robotics and resource management MARL is important. 

There are two approaches in MARL, which are centralized and decentralized learning. In centralized MARL, the learner has access to all the agents observations and actions, which allows more coordinated and efficient learning. But in the presence of multiple agents, this approach may not be scalable as the number of agents increases. Contrastively in a decentralized MARL, each of the agent uses only its local observations and actions therefore it learns and acts independently. Though method is more scalable but has few drawback or challenges such as non-stationarity, where the environment changes as other agents learn and adapt. 

## 2. Formal Definition
Multi-Agent Reinforcement Learning[14] is defined as a reinforcement learning framework where multiple agents interact within the same environment at the same time and learn policies by maximizing the individual or a cumulative reward. The learning process in MARL is affected not only by the environment but also by the actions of the other agents, making it a complex decision making problem.
Multi-Agent Reinforcement Learning (MARL) can be done in two ways: centralized or decentralized. In a centralized approach, one system learns the policies for all the agents together. In a decentralized approach, each agent learns its own strategy based on what it observes and how it interacts with others.

### Key Formula Similarities:

### Objective Function:
Both the centralized and decentralized MARL aims to maximize the expected cumulative reward which is expressed as:

![Cumulative Reward Formula](https://github.com/Cap1anN3m0/Combining-Imitation-Learning-with-RL/blob/main/image.png)


- **Centralized MARL**: Maximizes the reward based on joint actions ![Joint actions](https://github.com/Cap1anN3m0/Combining-Imitation-Learning-with-RL/blob/main/image%20(7).png) and joint observations ![Joint observations](https://github.com/Cap1anN3m0/Combining-Imitation-Learning-with-RL/blob/main/image%20(8).png).

- **Decentralized MARL**: Each agent maximizes its own version of the rewards based on their respective individual actions a_i and observations o_i.

### Q-Function:
The Q-function represents the expected cumulative reward from a specific observation and action. The Q-function can be represented by:

![Q funtion formula](https://github.com/Cap1anN3m0/Combining-Imitation-Learning-with-RL/blob/main/image%20(1).png)


- **Centralized MARL**: Uses a joint Q-function for all agents:

![Q funtion formula centralized](https://github.com/Cap1anN3m0/Combining-Imitation-Learning-with-RL/blob/main/image%20(2).png)

- **Decentralized MARL**: Here each agent i, uses an individual Q-function:

![Q funtion formula decentralized](https://github.com/Cap1anN3m0/Combining-Imitation-Learning-with-RL/blob/main/image%20(3).png)



### Small Differences:

### Policy:
- **Centralized MARL**: Joint policy π(a | o) governs the actions of all agents based on the joint observation space o.
- **Decentralized MARL**: Each agent follows its own individual policy ![indiviual policy](https://github.com/Cap1anN3m0/Combining-Imitation-Learning-with-RL/blob/main/image%20(6).png)
, independent of the other agents' observations.

### Reward:
- **Centralized MARL**: The reward is often a global reward shared across agents, or it can be a sum of individual rewards:
![centralized reward](https://github.com/Cap1anN3m0/Combining-Imitation-Learning-with-RL/blob/main/image%20(4).png)

- **Decentralized MARL**: Each agent i maximizes its local reward:
![decentralized reward](https://github.com/Cap1anN3m0/Combining-Imitation-Learning-with-RL/blob/main/image%20(5).png)
which depends only on its own actions and observations.

### Training & Execution:
- **Centralized MARL**: Both the joint and actions are used and the training and execution can both be centralized.
- **Decentralized MARL**: Each of agents have independent training and execution and have no access to joint information. 


## 3. Overview of Key Results  

* **"Learning Multiagent Communication with Backpropagation" (Sukhbaatar et al., 2016)[1]**
This paper implements a simple neural network to learn communication protocol alongside the policy for each agent. Each agent optimizes the communication protocol while cooperatively performing the tasks and demonstrating that model with communication protocol learned from a neural network is better.  

* **"Shared Experience Actor-Critic for Multi-Agent Reinforcement Learning" (Christianos et al., 2020)[2]**
The paper discusses on the implementation of an actor-critic MARL with experience sharing among the agents particularly also implementing in hard environnments. Without much extra computation, nor any extra parameter, SEAC outperforms state of art MARL algorithms.  

* **"QMIX: Monotonic Value Function Factorisation for Deep Multi-Agent Reinforcement Learning" (Rashid et al., 2018)[3]**
In this paper, QMIX algorithm is implemented to learn rich joint action-value functions by a monotonous mixing network. QMIX introduces a way to combine individual Q-value showing improved performance over VDN in complex multi-agent tasks with an efficient use of extra state information. 




## 4. Relation to Decision-Making in Robotics  
  
Multi-Agent Reinforcement Learning (MARL) plays a significant role in decision-making processes in robotics,  
  
**Coordination**: MARL provides a basic framework for robots to work together efficiently in robotics systems where multi-robot interactions are crucial. For example, in SWARM robotics a group of drones together communicate their future actions and their local observations so that every individual drone acts in synchronous with all other agents. These agents develop policies that they learn through interactions and experience.  
  
**Dynamic Environments**: Often robots work in dynamic environments where both the robots themselves and other stationary objects are considered dynamic obstacles concerning a particular agent. MARL facilitates robot's adaptation to policies where the environment changes unpredictably. These robots make runtime decisions based on data from their observations and those of other robots.

**Cooperative and Competitive Decision Making**: MARL provides frameworks for agents to work both in cooperative and competitive environments. In a cooperative setup, the agents learn how to coordinate with others and take actions that maximize the shared reward. Though the policies are learned individually, an agent also considers the actions of others resulting in a shared decision making. In a competitive setup, each agent learns policies to outperform other agents.

## 5. Variants
#### 1. Centralized Training and Execution (CTE)
##### a. Centralized Q Learning
* Paper: “Playing Atari with Deep Reinforcement Learning" by Volodymyr Mnih et al. [7]  
In this paper a deep convolutional neural network is used to approximate the Q value function. The model is centrally trained to learn policies from the raw pixel input (end to end without any handcrafted features) and rewards with also a centralized execution. Here past actions are stored and the model learn from it to improve the training stability

#### 2. Centralized Training for Decentralized Execution (CTDE)
##### a. Centralized Critic with Decentralized Actors (CCDA)
* Paper: "Multi-Agent Actor-Critic for Mixed Cooperative-Competitive Environments" by Ryan Lowe et al. [8]  
This paper implements a Multi-Agent Deep Deterministic Policy Gradient and uses a centralized critic to evaluate actions during training and each agent learns its own decentralized policy. This allows the agents to use global information during training but act independently using local information during deployment. This method is designed to work well in both competitive and cooperative tasks.

##### b. Centralized Value Function with Decentralized Policies  
* Paper: "QMIX: Monotonic Value Function Factorization for Deep Multi-Agent Reinforcement Learning" by Tabish Rashid et al. (2018) [9]   
This paper introduces QMIX, a CTDE approach that works by breaking down the global value function into individual value functions for each agent, allowing them to act independently. This approach enables decentralized execution while still optimizing the overall value function for the group as a whole.  

#### 3. Decentralized Training and Execution (DTE)
##### a. Communication-Augmented Decentralization
* Paper: "Learning to Communicate with Deep Multi-Agent Reinforcement Learning" by Jakob Foerster et al. (2016) [10]  
This paper proposes a method where decentralized agents learn to communicate with with each other during both training and execution phases. It explores how communication naturally develops among agents when they work together in decentralized environments. The study introduces two methods: Reinforced Inter-Agent Learning (RIAL) and Differentiable Inter-Agent Learning (DIAL). These approaches focus on using deep learning to enable agents to learn how to communicate effectively as they complete cooperative tasks.  


## 6. Applications  
Here are some applications of Multi-Agent Reinforcement Learning (MARL),  
* **Autonomous Vehicle:** MARL has been widely implemented in many autonomous vehicle systems, where self-driving cars should coordinate effectively to prevent collisions, improve traffic efficiency, and navigate through complex driving environments. The paper [11] deals with MARL to handle large-scale real-world tasks. It discusses about challenges when applying to large scale systems like difficulties in reliable and complex communication in dynamic tasks.  
The paper discusses several aspects of Connected and Automated Vehicles (CAVs). For platooning, it uses Proximal Policy Optimization (PPO) to help vehicles maintain safe distances and optimal speeds by coordinating their movements. During lane-changing, vehicles act as agents, communicating their intent to switch lanes and adjusting their actions according to the movements of nearby vehicles. And in intersection management, the Multi-Agent Deep Deterministic Policy Gradient (MADDPG) algorithm allows each vehicle to make decisions based on both its own observations and those of surrounding vehicles- helping them move smoothly through intersections.
* **Swarm Robotics:** Swarm robotics is also one of the main applications of MARL. The paper [12] addresses how deep RL can be applied to control swarm systems, mainly on tasks like multi-agent pursuit and evasion in grid-world scenarios by applying various MARL approaches such as hysteretic Q-learning and mean-field approximations. This helps agents adapt to changing environments where the actions of other agents are constantly influencing the situation and it makes the model more efficient by reducing the complexity of computation, which allows it to handle larger groups of agents more effectively.
* **Traffic Management:** Another application is using MARL for optimizing traffic flow and signal control in road networks- for managing autonomous vehicle traffic at intersections. The paper [13] investigates how MARL could optimize traffic flow by coordinating autonomous vehicles at intersections, using methods like Multi-Agent Advantage Actor-Critic. This decentralized coordination helps manage traffic signals more effectively, shortening wait times and improving the overall movement of vehicles at intersections. It also enhances travel times by using smart routing and adaptive traffic signal control methods.

## 7. References
1. Sukhbaatar, S., Szlam, A., & Fergus, R. (2016a). Learning Multiagent Communication with Backpropagation. arXiv (Cornell University). https://doi.org/10.48550/arxiv.1605.07736
2. Christianos, F., Schäfer, L., & Albrecht, S., V. (2020a). Shared Experience Actor-Critic for Multi-Agent Reinforcement learning. arXiv (Cornell University). https://doi.org/10.48550/arxiv.2006.07169 
3. RRashid, T., Samvelyan, M., Schroeder, D. W. C., Farquhar, G., Foerster, J., & Whiteson, S. (2018c). QMIX: Monotonic Value Function Factorisation for Deep Multi-Agent Reinforcement Learning. arXiv (Cornell University). https://doi.org/10.48550/arxiv.1803.11485 
 
4. Huh, D., & Mohapatra, P. (2023). Multi-agent Reinforcement Learning: A comprehensive survey. arXiv (Cornell University). https://doi.org/10.48550/arxiv.2312.10256  
5. Zhou, Z., Liu, G., & Tang, Y. (2023). Multi-Agent Reinforcement Learning: methods, applications, visionary prospects, and challenges. arXiv (Cornell University). https://doi.org/10.48550/arxiv.2305.10091 
6. Hu, S., Zhong, Y., Gao, M., Wang, W., Dong, H., Liang, X., Li, Z., Chang, X., & Yang, Y. (2023b). MARLLIB: a scalable and efficient multi-agent reinforcement learning library. https://jmlr.org/papers/v24/23-0378.html  

7. Mnih, V., Kavukcuoglu, K., Silver, D., Graves, A., Antonoglou, I., Wierstra, D., & Riedmiller, M. (2013). Playing Atari with Deep Reinforcement Learning. arXiv (Cornell University). https://doi.org/10.48550/arxiv.1312.5602  
8. Lowe, R., Wu, Y., Tamar, A., Harb, J., Abbeel, P., & Mordatch, I. (2017). Multi-Agent Actor-Critic for mixed Cooperative-Competitive environments. arXiv (Cornell University). https://doi.org/10.48550/arxiv.1706.02275  
9. Rashid, T., Samvelyan, M., Schroeder, D. W. C., Farquhar, G., Foerster, J., & Whiteson, S. (2018b). QMIX: Monotonic Value Function Factorisation for Deep Multi-Agent Reinforcement Learning. arXiv (Cornell University). https://doi.org/10.48550/arxiv.1803.11485  
10. Foerster, J. N., Assael, Y. M., De Freitas, N., & Whiteson, S. (2016). Learning to Communicate with Deep Multi-Agent Reinforcement Learning. arXiv (Cornell University). https://doi.org/10.48550/arxiv.1605.06676  

11. Hua, M., Chen, D., Qi, X., Jiang, K., Liu, Z. E., Zhou, Q., & Xu, H. (2023). Multi-Agent reinforcement learning for connected and Automated Vehicles control: recent advancements and future prospects. arXiv (Cornell University). https://doi.org/10.48550/arxiv.2312.11084  
12. Hüttenrauch, M., Šošić, A., & Neumann, G. (2018). Deep reinforcement learning for swarm systems. arXiv (Cornell University). https://doi.org/10.48550/arxiv.1807.06613  
13. Mushtaq, A., Haq, I. U., Sarwar, M. A., Khan, A., Khalil, W., & Mughal, M. A. (2023). Multi-Agent reinforcement learning for traffic flow management of autonomous vehicles. Sensors, 23(5), 2373. https://doi.org/10.3390/s23052373  

14. Busoniu, L., Babuska, R., & De Schutter, B. (2008). A comprehensive survey of multiagent reinforcement learning. IEEE Transactions on Systems Man and Cybernetics Part C (Applications and Reviews), 38(2), 156–172. https://doi.org/10.1109/tsmcc.2007.913919





