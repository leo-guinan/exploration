A Markov Decision Process (MDP) is a mathematical framework used to model decision-making under uncertainty — situations where outcomes are partly random and partly controlled by an agent’s choices. 
It’s foundational to reinforcement learning, control theory, and sequential decision analysis.

# 🧩 1. Core Components

An MDP is defined by a tuple (S, A, P, R, γ):
| Symbol      | Meaning                     | Description                                                               |                                                                                                                                                                                        |
| :---------- | :-------------------------- | :------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **S**       | States                      | The set of all possible states the system can be in.                      |                                                                                                                                                                                        |
| **A**       | Actions                     | The set of all possible actions the agent can take.                       |                                                                                                                                                                                        |
| **P(s'      | s, a)**                     | Transition probability                                                    | The probability that taking action *a* in state *s* will lead to next state *s’*. This is the **Markov property** — future depends only on the current state and action, not the past. |
| **R(s, a)** | Reward function             | The immediate reward received after taking action *a* in state *s*.       |                                                                                                                                                                                        |
| **γ**       | Discount factor (0 ≤ γ < 1) | Determines how much future rewards are valued compared to immediate ones. |                                                                                                                                                                                        |

# 🔁 2. The Markov Property
>The system is memoryless:
>P(st+1​∣st​,at​,st−1​,at−1​,…)=P(st+1​∣st​,at​)

This means that the current state contains all relevant information about the past necessary to predict the future.

# 🧠 3. Policy and Value Functions

A policy (π) defines the agent’s behavior — what action to take in each state.

* Deterministic policy: π(s) → a

* Stochastic policy: π(a|s) = probability of taking action a in state s

Two key evaluation functions:

* State-value function:
  * Vπ(s)=Eπ​[∑t=0∞​γtR(st​,at​)∣s0​=s]
  * - expected total reward starting from state s under policy π.
* Action-value function (Q-function):
  * Qπ(s,a)=Eπ​[∑t=0∞​γtR(st​,at​)∣s0​=s,a0​=a]

# 🧮 4. The Bellman Equations

These recursive relationships tie together values of states and actions:

* Bellman expectation equation:
  * Vπ(s)=∑a​π(a∣s)∑s′​P(s′∣s,a)[R(s,a)+γVπ(s′)]
* Bellman optimality equation:
  * V∗(s)=maxa​∑s′​P(s′∣s,a)[R(s,a)+γV∗(s′)]

The optimal policy (π*) chooses actions that maximize expected return.

# ⚙️ 5. Solving MDPs

There are several standard methods:
| Method                        | Description                                                              |
| :---------------------------- | :----------------------------------------------------------------------- |
| **Value Iteration**           | Iteratively apply Bellman optimality update until convergence.           |
| **Policy Iteration**          | Alternate between evaluating a policy and improving it.                  |
| **Q-learning**                | Learn Q-values directly from experience (model-free RL).                 |
| **Monte Carlo / TD Learning** | Estimate returns via sampling rather than full knowledge of transitions. |


# 🧭 6. Example Intuition

Imagine a robot in a grid world:

States: its position on the grid

Actions: move north, south, east, west

Rewards: +1 for reaching the goal, -1 for hitting a wall

Transitions: depend on movement success probability (may slip)

The robot’s goal is to learn the policy that maximizes its expected total reward over time.

# 🔮 7. Applications

Reinforcement Learning (e.g., AlphaGo, robotics, game AI)

Finance (portfolio optimization)

Operations research (inventory management, logistics)

Healthcare (treatment planning)

Autonomous systems (navigation, control)
     
