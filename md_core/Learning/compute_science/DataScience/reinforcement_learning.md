# **Volume I — Data Science**

## **Chapter 18 — Reinforcement Learning and Sequential Decision-Making**

18 / 24 CHAPTERS · INTELLIGENT AGENTS · OPTIMAL CONTROL · LEARNING THROUGH EXPERIENCE

**Central question:** How can an intelligent system learn which actions to take over time when its decisions influence future states, rewards, and opportunities?

Reinforcement Learning (RL) is a branch of machine learning concerned with learning through interaction.

Unlike supervised learning, where a model learns from labeled examples, reinforcement learning learns from the consequences of actions.

An agent interacts with an environment, receives observations and rewards, and gradually develops a policy for selecting actions.

Examples include:

- Robotics: learning movement and manipulation.
- Energy systems: optimizing battery charging and discharging.
- Finance: sequential portfolio allocation and execution.
- Industrial systems: adaptive process control.
- Networking: traffic routing and resource allocation.
- Healthcare: sequential treatment strategies.
- Games: learning strategies through simulated interaction.
- Autonomous systems: navigation and decision-making.

RL connects machine learning with control theory, dynamic programming, optimization, probability, and operations research.

## **1. Foundations, Philosophy, and History of Reinforcement Learning**

### **1.1 What is reinforcement learning?**

Reinforcement learning studies how an agent learns to make decisions by interacting with an environment.

The agent:

1. Observes the current situation.
2. Selects an action.
3. Changes the environment.
4. Receives a reward or penalty.
5. Observes the next situation.
6. Updates its decision-making strategy.

The objective is not necessarily to maximize immediate reward. It is to maximize expected cumulative reward over time.

### **1.2 Mathematical objective**

A typical objective is:

\\[ \max\_\pi J(\pi) \\]

Where:

- \\(\pi\\): policy followed by the agent.
- \\(J(\pi)\\): expected cumulative return.

The agent must learn a policy that performs well across sequences of decisions, not just individual actions.

### **1.3 Historical foundations**

Important intellectual foundations include:

- Classical conditioning and behavioral learning.
- Thorndike's Law of Effect.
- Dynamic programming developed by Richard Bellman.
- Optimal control theory.
- Markov decision processes.
- Temporal-difference learning.
- Q-learning.
- Deep reinforcement learning.
- Policy-gradient methods.
- Modern offline RL and foundation-model-based decision systems.

### **1.4 Connection to behavioral learning**

Thorndike's Law of Effect proposed that behaviors followed by satisfying consequences become more likely to recur.

RL formalizes a related concept mathematically:

- Actions produce consequences.
- Consequences influence future action selection.
- The agent improves through experience.

However, computational RL is not a direct model of human psychology. It is a mathematical framework for sequential decision-making.

### **1.5 RL versus other learning paradigms**

| Paradigm                 | Learning signal            | Main objective               |
| ------------------------ | -------------------------- | ---------------------------- |
| Supervised learning      | Correct labels             | Predict targets              |
| Unsupervised learning    | Data structure             | Discover patterns            |
| Self-supervised learning | Generated learning targets | Learn representations        |
| Reinforcement learning   | Rewards and transitions    | Optimize sequential behavior |
| Imitation learning       | Demonstrated actions       | Reproduce expert behavior    |

### **1.6 The exploration problem**

An RL agent faces a fundamental dilemma:

- Exploitation: choose actions believed to produce high rewards.
- Exploration: try actions to discover whether better alternatives exist.

An agent that never explores may settle on a poor policy. An agent that explores excessively may perform poorly in the short term.

Balancing these objectives is central to RL.

## **2. Agents, Environments, States, Actions, and Rewards**

### **2.1 Core components**

An RL system contains five fundamental elements.

| Component   | Meaning                                 |
| ----------- | --------------------------------------- |
| Agent       | Decision-making system                  |
| Environment | System with which the agent interacts   |
| State       | Representation of the current situation |
| Action      | Decision made by the agent              |
| Reward      | Feedback evaluating the outcome         |

### **2.2 Interaction loop**

**Agent**

Selects action \\(a_t\\)

Action \\(a_t\\)

**Environment**

Transitions to the next state

Next state \\(s\_{t+1}\\), reward \\(r\_{t+1}\\)

**Agent updates its policy**

Learns from the outcome

The cycle repeats until an episode ends or the continuing task proceeds indefinitely.

### **2.3 State**

A state represents the information needed to make a decision.

For a home energy management system, the state could contain:

\\[ s_t= \begin{bmatrix} SOC_t\\\ PV_t\\\ Load_t\\\ Price_t\\\ Weather_t\\\ Time_t \end{bmatrix} \\]

Where:

- \\(SOC_t\\): battery state of charge.
- \\(PV_t\\): solar generation.
- \\(Load_t\\): energy consumption.
- \\(Price_t\\): electricity price.
- \\(Weather_t\\): weather information.
- \\(Time_t\\): temporal context.

A state representation should contain information relevant to future outcomes.

### **2.4 Action**

An action represents a decision available to the agent.

For an energy system:

\\[ a_t=P\_{\text{battery},t} \\]

A positive value may represent discharging and a negative value charging, depending on the chosen sign convention.

Actions can be:

- Discrete: choose one of several predefined actions.
- Continuous: choose a numerical control value.
- Hybrid: combine discrete and continuous decisions.

### **2.5 Reward**

The reward communicates the desirability of an outcome.

For an energy management system:

\\[ r_t= -C\_{\text{energy},t} -\lambda_1 C\_{\text{degradation},t} -\lambda_2 C\_{\text{constraint},t} \\]

Where:

- \\(C\_{\text{energy}}\\): electricity cost.
- \\(C\_{\text{degradation}}\\): battery degradation cost.
- \\(C\_{\text{constraint}}\\): penalty for violating system constraints.
- \\(\lambda_1,\lambda_2\\): weighting coefficients.

Reward design is critical. A poorly designed reward can encourage undesirable behavior.

### **2.6 Episode and horizon**

An episode is a sequence of interactions that ends at a terminal condition.

Examples:

- A robot completing a task.
- A game reaching its end.
- A daily energy scheduling period.
- A simulation completing a fixed horizon.

Some RL problems are continuing tasks without natural termination.

### **2.7 Observations versus states**

In a fully observable environment, the agent can access the complete state.

In partially observable environments, the agent receives only an observation:

\\[ o_t\sim O(o_t\mid s_t) \\]

This distinction becomes important in robotics, financial systems, and environments with hidden variables.

## **3. Markov Decision Processes (MDPs)**

The Markov Decision Process is the mathematical foundation of classical reinforcement learning.

### **3.1 Markov property**

A process has the Markov property if the future depends on the present state rather than the complete history, given the current state.

\\[ P(S\_{t+1}\mid S_t,A_t,S\_{t-1},A\_{t-1},\ldots) = P(S\_{t+1}\mid S_t,A_t) \\]

This is the memoryless property of the state representation, not necessarily of the entire physical system.

### **3.2 MDP definition**

An MDP is commonly represented by:

\\[ \mathcal{M}=(S,A,P,R,\gamma) \\]

Where:

- \\(S\\): state space.
- \\(A\\): action space.
- \\(P(s'\mid s,a)\\): transition probability.
- \\(R(s,a,s')\\): reward function.
- \\(\gamma\\): discount factor.

### **3.3 Transition dynamics**

The transition model describes how the environment changes after an action.

\\[ P(s\_{t+1}\mid s_t,a_t) \\]

For a battery system, the next state of charge depends on:

- Current state of charge.
- Charging or discharging power.
- Battery efficiency.
- Time interval.
- Physical limits.

A simplified transition equation is:

\\[ SOC\_{t+1}=SOC_t+ \frac{\eta_cP\_{c,t}\Delta t}{E\_{\max}} - \frac{P\_{d,t}\Delta t}{\eta_dE\_{\max}} \\]

Where:

- \\(\eta_c\\): charging efficiency.
- \\(\eta_d\\): discharging efficiency.
- \\(E\_{\max}\\): battery capacity.

### **3.4 Discount factor**

The discount factor determines how much future rewards contribute to current value.

\\[ 0\leq\gamma\leq1 \\]

- Smaller \\(\gamma\\): more emphasis on immediate reward.
- Larger \\(\gamma\\): more emphasis on future reward.

### **3.5 Finite and infinite horizons**

Finite-horizon problems have a defined end time.

Infinite-horizon problems consider continuing operation, often using discounting or average reward objectives.

### **3.6 Fully observable MDP versus POMDP**

A partially observable Markov decision process (POMDP) includes hidden states and observations.

It is represented by additional components such as:

- Observation space.
- Observation probability model.
- Initial-state distribution.

The agent may need to maintain a belief distribution over possible states.

## **4. Markov Reward Processes and Bellman Equations**

### **4.1 Return**

The return is the cumulative discounted reward from a particular time onward.

\\[ G_t=\sum\_{k=0}^{\infty}\gamma^kR\_{t+k+1} \\]

For finite episodes, the summation ends at the terminal time.

### **4.2 State-value function**

The value function measures expected return from a state under policy \\(\pi\\).

\\[ V^\pi(s)= E\_\pi[G_t\mid S_t=s] \\]

### **4.3 Action-value function**

The Q-function measures expected return from taking action \\(a\\) in state \\(s\\), then following policy \\(\pi\\).

\\[ Q^\pi(s,a)= E\_\pi[G_t\mid S_t=s,A_t=a] \\]

### **4.4 Bellman expectation equation**

For state values:

\\[ V^\pi(s)= \sum_a\pi(a\mid s) \sum\_{s'}P(s'\mid s,a) \left[ R(s,a,s')+\gamma V^\pi(s') \right] \\]

This equation expresses the value of a state in terms of immediate reward and expected future value.

### **4.5 Bellman optimality equation**

The optimal value function is:

\\[ V^\*(s)= \max_a \sum\_{s'}P(s'\mid s,a) \left[ R(s,a,s')+\gamma V^\*(s') \right] \\]

The optimal action-value function is:

\\[ Q^\*(s,a)= \sum\_{s'}P(s'\mid s,a) \left[ R(s,a,s')+ \gamma\max\_{a'}Q^\*(s',a') \right] \\]

### **4.6 Why Bellman equations matter**

They provide the mathematical foundation for:

- Dynamic programming.
- Value iteration.
- Policy iteration.
- Q-learning.
- Deep Q-networks.
- Actor–critic algorithms.

They also connect RL to optimal control and dynamic optimization.

## **5. Dynamic Programming and Optimality**

Dynamic programming solves sequential decision problems by decomposing them into smaller subproblems.

It is especially useful when the environment model is known.

### **5.1 Policy evaluation**

Policy evaluation calculates the value function for a fixed policy.

\\[ V^\pi(s)= E\_\pi[ R\_{t+1}+\gamma V^\pi(S\_{t+1}) \mid S_t=s ] \\]

### **5.2 Policy improvement**

Once a policy has been evaluated, it can be improved by choosing actions with greater estimated value.

\\[ \pi\_{\text{new}}(s)= \arg\max_a Q^\pi(s,a) \\]

### **5.3 Policy iteration**

Policy iteration alternates between:

1. Policy evaluation.
2. Policy improvement.

The process continues until the policy stabilizes or reaches a specified convergence criterion.

### **5.4 Value iteration**

Value iteration directly applies the Bellman optimality operator.

\\[ V\_{k+1}(s)= \max_a \sum\_{s'}P(s'\mid s,a) [ R(s,a,s')+\gamma V_k(s') ] \\]

### **5.5 Dynamic programming limitations**

Traditional dynamic programming may become impractical when:

- State spaces are enormous.
- Action spaces are continuous.
- Transition models are unknown.
- The environment is highly stochastic.
- The state representation is complex.

This motivates approximate and model-free reinforcement learning.

## **6. Monte Carlo Methods and Temporal-Difference Learning**

These methods learn from experience rather than requiring a complete environment model.

### **6.1 Monte Carlo learning**

Monte Carlo methods estimate values using complete returns from episodes.

For a state \\(s\\):

\\[ V(s)\leftarrow V(s)+\alpha[G_t-V(s)] \\]

Where:

- \\(G_t\\): observed return.
- \\(\alpha\\): learning rate.

They do not require a known transition model.

However, they generally need completed episodes to calculate returns.

### **6.2 Temporal-difference learning**

Temporal-difference (TD) learning updates estimates using current rewards and estimated future values.

The TD error is:

\\[ \delta_t= R\_{t+1}+\gamma V(S\_{t+1})-V(S_t) \\]

The update is:

\\[ V(S_t)\leftarrow V(S_t)+\alpha\delta_t \\]

### **6.3 Monte Carlo versus TD**

| Feature               | Monte Carlo                | Temporal difference           |
| --------------------- | -------------------------- | ----------------------------- |
| Update timing         | After episode completion   | After each transition         |
| Uses bootstrapping    | No                         | Yes                           |
| Requires full returns | Yes                        | No                            |
| Bias                  | Depends on sampled returns | Introduces bootstrapping bias |
| Variance              | Often higher               | Often lower                   |
| Continuing tasks      | Less convenient            | More suitable                 |

### **6.4 TD(**\\(\lambda\\)**)**

TD(\\(\lambda\\)) combines aspects of Monte Carlo and one-step TD learning through eligibility traces.

The parameter \\(\lambda\\) controls how much longer-term return information influences updates.

### **6.5 On-policy and off-policy learning**

**On-policy:** Learns about the policy currently being followed.

**Off-policy:** Learns about a target policy using data generated by another behavior policy.

This distinction becomes essential in Q-learning and offline RL.

## **7. Q-Learning, SARSA, and Value-Based Methods**

Value-based reinforcement learning estimates how valuable states or actions are and selects actions using those estimates.

### **7.1 Q-learning**

Q-learning is a model-free, off-policy temporal-difference algorithm.

Its update rule is:

\\[ Q(s_t,a_t)\leftarrow Q(s_t,a_t)+ \alpha[ r\_{t+1}+ \gamma\max_aQ(s\_{t+1},a) -Q(s_t,a_t) ] \\]

Where:

- \\(\alpha\\): learning rate.
- \\(\gamma\\): discount factor.
- \\(r\_{t+1}\\): observed reward.
- \\(\max_a Q(s\_{t+1},a)\\): estimated best future action value.

The algorithm learns the optimal action-value function under suitable conditions, such as adequate exploration and appropriate learning-rate behavior in finite tabular problems.

### **7.2 SARSA**

SARSA is an on-policy TD control algorithm.

Its update rule is:

\\[ Q(s_t,a_t)\leftarrow Q(s_t,a_t)+ \alpha[ r\_{t+1}+ \gamma Q(s\_{t+1},a\_{t+1}) -Q(s_t,a_t) ] \\]

The update uses the next action actually selected by the current behavior policy.

### **7.3 Q-learning versus SARSA**

| Characteristic        | Q-learning                         | SARSA                               |
| --------------------- | ---------------------------------- | ----------------------------------- |
| Learning type         | Off-policy                         | On-policy                           |
| Future action         | Greedy maximum                     | Actual selected action              |
| Target                | Optimal action value               | Current policy action value         |
| Exploration influence | Not directly represented in target | Reflected in target                 |
| Typical use           | Learning optimal value estimates   | Learning behavior under exploration |

### **7.4 Exploration using epsilon-greedy**

An epsilon-greedy policy selects:

- A random action with probability \\(\epsilon\\).
- The currently highest-valued action with probability \\(1-\epsilon\\).

A decay schedule may reduce exploration over training.

However, exploration schedules must be designed carefully. Prematurely reducing exploration can prevent discovery of better strategies.

### **7.5 Tabular Q-learning**

Tabular methods store values in a table:

\\[ Q:S\times A\rightarrow\mathbb{R} \\]

They are suitable for small discrete state and action spaces.

For large or continuous spaces, storing every state-action pair is impractical.

This motivates function approximation.

### **7.6 Value-based applications**

- Discrete energy management actions.
- Game playing.
- Inventory decisions.
- Queue management.
- Adaptive routing among predefined alternatives.
- Scheduling problems with manageable state spaces.

## **8. Deep Q-Networks and Modern Value Learning**

Deep Q-Networks (DQN) combine Q-learning with neural networks.

Instead of storing Q-values in a table, a neural network approximates the action-value function.

\\[ Q(s,a;\theta)\approx Q^\*(s,a) \\]

Where \\(\theta\\) represents network parameters.

### **8.1 DQN architecture**

The input is a state representation.

The neural network outputs estimated Q-values for available actions.

The agent selects an action using an exploration strategy, commonly epsilon-greedy.

### **8.2 Experience replay**

DQN stores transitions in a replay buffer:

\\[ (s_t,a_t,r\_{t+1},s\_{t+1},d_t) \\]

Where \\(d_t\\) indicates termination.

Training samples random minibatches from this buffer.

Benefits include:

- Reduced correlation between consecutive training samples.
- Improved data reuse.
- More stable learning.

### **8.3 Target network**

DQN uses a separate target network to calculate learning targets.

A typical target is:

\\[ y_t=r\_{t+1}+ \gamma(1-d_t)\max\_{a'}Q(s\_{t+1},a';\theta^-) \\]

Where \\(\theta^-\\) represents target-network parameters.

The target network is updated periodically or through a soft-update mechanism.

### **8.4 Loss function**

A common training objective is:

\\[ L(\theta)= E[ (y_t-Q(s_t,a_t;\theta))^2 ] \\]

In practice, Huber loss is often used to reduce sensitivity to large errors.

### **8.5 DQN improvements**

| Algorithm          | Main contribution                             |
| ------------------ | --------------------------------------------- |
| Double DQN         | Reduces overestimation bias                   |
| Dueling DQN        | Separates state value and action advantage    |
| Prioritized replay | Samples important transitions more frequently |
| Rainbow DQN        | Combines several DQN improvements             |
| Distributional RL  | Models return distributions                   |
| Noisy Networks     | Learns parameter-based exploration            |

### **8.6 Double DQN**

Double DQN separates action selection and action evaluation.

\\[ y_t=r\_{t+1}+ \gamma Q( s\_{t+1}, \arg\max_aQ(s\_{t+1},a;\theta); \theta^- ) \\]

This helps reduce overestimation caused by using the same estimates for both selection and evaluation.

### **8.7 Limitations**

Standard DQN is primarily designed for discrete action spaces.

It is not directly appropriate for unrestricted continuous control, where alternatives include actor–critic algorithms.

## **9. Policy Gradients and Policy Optimization**

Value-based algorithms estimate the value of actions. Policy-based methods directly learn a policy.

### **9.1 Parameterized policy**

A policy can be represented as:

\\[ \pi\_\theta(a\mid s) \\]

Where \\(\theta\\) represents the parameters of a neural network or another function approximator.

The policy may output:

- Probabilities over discrete actions.
- Parameters of a continuous probability distribution.
- Deterministic continuous actions.

### **9.2 Objective function**

A policy objective is:

\\[ J(\theta)= E\_{\tau\sim\pi\_\theta}[R(\tau)] \\]

Where \\(\tau\\) represents a trajectory of states, actions, and rewards.

The objective is optimized using gradient-based methods.

### **9.3 Policy gradient theorem**

A common form is:

\\[ \nabla\_\theta J(\theta)= E[ \nabla\_\theta\log\pi\_\theta(a_t\mid s_t) Q^\pi(s_t,a_t) ] \\]

The policy is updated in the direction that increases the expected return.

### **9.4 REINFORCE**

REINFORCE is a Monte Carlo policy-gradient algorithm.

A simplified update is:

\\[ \theta\leftarrow\theta+ \alpha G_t\nabla\_\theta \log\pi\_\theta(a_t\mid s_t) \\]

It uses sampled returns to reinforce actions associated with higher rewards.

### **9.5 Baselines**

Policy-gradient estimates can have high variance.

A baseline \\(b(s)\\) can be subtracted without changing the expected policy gradient under appropriate conditions.

\\[ \nabla\_\theta J(\theta)= E[ \nabla\_\theta\log\pi\_\theta(a\mid s) (Q^\pi(s,a)-b(s)) ] \\]

A common baseline is the state-value function.

### **9.6 Advantages**

Policy-based methods are useful when:

- Actions are continuous.
- Policies need stochastic behavior.
- Multiple actions have similar values.
- The optimal policy is easier to represent directly than through a Q-function.

## **10. Actor–Critic Architectures and Advantage Estimation**

Actor–critic methods combine policy learning with value estimation.

### **10.1 Actor**

The actor selects actions:

\\[ a_t\sim\pi\_\theta(a\mid s_t) \\]

It represents the policy.

### **10.2 Critic**

The critic evaluates states or actions:

\\[ V\_\phi(s) \quad\text{or}\quad Q\_\phi(s,a) \\]

It estimates expected future returns.

### **10.3 Advantage function**

The advantage function measures how much better an action is than the average expected action in the same state.

\\[ A^\pi(s,a)=Q^\pi(s,a)-V^\pi(s) \\]

Positive advantage indicates an action that performs better than the policy's expected baseline.

### **10.4 Actor–critic learning**

A typical architecture has:

1. An actor network producing an action distribution.
2. A critic network estimating value.
3. A policy update using advantage estimates.
4. A critic update using value-prediction errors.

### **10.5 Advantage Actor–Critic**

A2C uses advantage estimates to update the actor and train the critic.

A3C extends the idea with asynchronous parallel workers.

### **10.6 Generalized Advantage Estimation**

GAE balances bias and variance when estimating advantages.

A common expression is:

\\[ \hat A_t^{GAE(\gamma,\lambda)} = \sum\_{l=0}^{\infty} (\gamma\lambda)^l\delta\_{t+l} \\]

Where \\(\delta_t\\) is the TD error.

### **10.7 Why actor–critic matters**

Actor–critic methods are widely used in:

- Continuous control.
- Robotics.
- Energy optimization.
- Autonomous systems.
- High-dimensional action spaces.

## **11. Exploration, Exploitation, and Uncertainty**

Exploration is not simply random action selection. It is a problem of learning under uncertainty.

### **11.1 Exploration–exploitation trade-off**

The agent must decide between:

- Using actions with known rewards.
- Trying actions with uncertain rewards that may be better.

This is closely related to the multi-armed bandit problem.

### **11.2 Multi-armed bandits**

A bandit problem involves selecting among actions with unknown reward distributions.

Each action has an expected reward:

\\[ \mu_a=E[R\mid A=a] \\]

The objective is to maximize cumulative reward while learning the reward distributions.

### **11.3 Exploration strategies**

**Epsilon-greedy:** Random action selection with probability \\(\epsilon\\).

**Softmax exploration:** Selects actions according to a probability distribution based on estimated values.

**Upper Confidence Bound (UCB):** Considers both estimated reward and uncertainty.

\\[ UCB(a)=\hat\mu_a+ c\sqrt{\frac{\ln t}{N_t(a)}} \\]

Where:

- \\(\hat\mu_a\\): estimated reward.
- \\(N_t(a)\\): number of times action \\(a\\) has been selected.
- \\(c\\): exploration parameter.

**Thompson sampling:** Samples from a posterior distribution over action values and selects the best sampled action.

### **11.4 Intrinsic motivation**

Some agents receive additional intrinsic rewards for exploring unfamiliar states.

Examples include:

- Prediction-error bonuses.
- Novelty rewards.
- Information gain.
- Curiosity-driven exploration.

### **11.5 Safe exploration**

In real-world systems, exploration can be dangerous or expensive.

Examples:

- A robot may damage equipment.
- A battery controller may violate operating limits.
- A payment system may route live transactions incorrectly.
- An industrial controller may disrupt production.

Safe exploration uses constraints, simulations, conservative policies, or controlled experiments to limit risk.

## **12. Continuous Control and Advanced Policy Learning**

Many engineering problems involve continuous actions rather than a small set of predefined choices.

For example, a battery controller may select any charging or discharging power within its operating range.

### **12.1 Continuous action spaces**

A continuous action can be represented as:

\\[ a_t\in\mathbb{R}^n \\]

For a battery:

\\[ -P\_{\max}^{charge} \leq P_t \leq P\_{\max}^{discharge} \\]

The action must also satisfy state-dependent constraints, such as battery capacity and minimum state of charge.

### **12.2 Deterministic policy gradients**

A deterministic policy produces a specific action:

\\[ a_t=\mu\_\theta(s_t) \\]

The deterministic policy gradient is:

\\[ \nabla\_\theta J(\theta)= E[ \nabla\_\theta\mu\_\theta(s) \nabla_aQ^\mu(s,a) |\_{a=\mu\_\theta(s)} ] \\]

This is useful for continuous control.

### **12.3 Deep Deterministic Policy Gradient (DDPG)**

DDPG combines:

- Deterministic actor.
- Critic network.
- Experience replay.
- Target networks.
- Exploration noise.

It extends Q-learning ideas to continuous actions.

### **12.4 Twin Delayed DDPG (TD3)**

TD3 improves DDPG through:

1. Two critic networks to reduce overestimation.
2. Delayed actor updates.
3. Target policy smoothing.

It is often more stable than basic DDPG.

### **12.5 Soft Actor-Critic (SAC)**

SAC is an off-policy actor–critic algorithm based on maximum-entropy reinforcement learning.

It maximizes reward while encouraging policy entropy:

\\[ J(\pi)= E\left[ \sum_t r_t+\alpha\mathcal{H}(\pi(\cdot\mid s_t)) \right] \\]

Where:

- \\(\mathcal H\\): policy entropy.
- \\(\alpha\\): entropy temperature.

The entropy term encourages sufficient exploration.

### **12.6 PPO**

Proximal Policy Optimization is an on-policy policy-gradient algorithm designed to limit excessively large policy updates.

Its clipped objective is:

\\[ L^{CLIP}(\theta)= E_t[ \min( r_t(\theta)\hat A_t, clip(r_t(\theta),1-\epsilon,1+\epsilon)\hat A_t ) ] \\]

Where:

\\[ r_t(\theta)= \frac{\pi\_\theta(a_t\mid s_t)} {\pi\_{\theta\_{old}}(a_t\mid s_t)} \\]

PPO is widely used because of its practical balance between implementation simplicity and performance.

### **12.7 Algorithm comparison**

| Algorithm | Policy type                | Action space                       | Learning style |
| --------- | -------------------------- | ---------------------------------- | -------------- |
| DQN       | Value-based                | Discrete                           | Off-policy     |
| REINFORCE | Stochastic                 | Discrete/continuous                | On-policy      |
| A2C       | Actor–critic               | Discrete/continuous                | On-policy      |
| PPO       | Actor–critic               | Discrete/continuous                | On-policy      |
| DDPG      | Deterministic actor–critic | Continuous                         | Off-policy     |
| TD3       | Deterministic actor–critic | Continuous                         | Off-policy     |
| SAC       | Stochastic actor–critic    | Continuous, with discrete variants | Off-policy     |

### **12.8 Choosing an algorithm**

- Small discrete problems: tabular Q-learning or SARSA.
- Large discrete problems: DQN variants.
- General-purpose policy optimization: PPO.
- Continuous control: SAC or TD3.
- Offline datasets: offline RL methods.
- Known environment dynamics: model-based or dynamic programming methods.

There is no universally best RL algorithm. The choice depends on action space, data availability, environment dynamics, safety requirements, and computational budget.

## **13. Model-Based, Offline, and Batch Reinforcement Learning**

Not all RL systems need to learn exclusively through direct interaction with the real environment.

Three important approaches address this limitation.

### **13.1 Model-free reinforcement learning**

Model-free RL learns value functions or policies directly from interaction data.

It does not explicitly need a learned transition model.

Advantages:

- Conceptually straightforward.
- Can handle complicated environments.
- Avoids requiring an accurate explicit dynamics model.

Limitations:

- May require many interactions.
- Can be expensive in real systems.
- Can be difficult to deploy safely.

### **13.2 Model-based reinforcement learning**

Model-based RL learns or uses an environment model.

A learned model estimates:

\\[ \hat P(s\_{t+1}\mid s_t,a_t) \\]

and potentially:

\\[ \hat R(s_t,a_t) \\]

The agent can use the model to simulate possible future trajectories.

### **13.3 Planning and learning**

A model-based agent may:

1. Learn the environment dynamics.
2. Predict possible future states.
3. Evaluate candidate actions.
4. Select a promising action.
5. Observe the real outcome.
6. Update its model.

This can improve sample efficiency, but model errors can accumulate over long simulated trajectories.

### **13.4 Model predictive control**

Model Predictive Control (MPC) repeatedly solves a finite-horizon optimization problem.

At each time step:

1. Observe the current system state.
2. Predict future system behavior.
3. Optimize a sequence of actions.
4. Execute the first action.
5. Observe the new state.
6. Recalculate the plan.

MPC is especially relevant for energy systems, industrial control, and robotics.

### **13.5 Offline reinforcement learning**

Offline RL learns from a fixed dataset of previously collected transitions.

\\[ D=\\{(s_t,a_t,r_t,s\_{t+1})\\} \\]

The agent does not freely interact with the environment during the main training process.

Applications include:

- Healthcare treatment records.
- Historical industrial control data.
- Previously collected robot trajectories.
- Financial execution histories.
- Historical energy-management operations.

### **13.6 The offline RL distribution problem**

A policy may choose actions that are poorly represented in the training dataset.

The learned value estimates for these actions can be unreliable.

This is known as distribution shift or out-of-distribution action selection.

### **13.7 Offline RL algorithms**

| Algorithm            | Main idea                                                     |
| -------------------- | ------------------------------------------------------------- |
| BCQ                  | Restricts actions toward dataset-supported behavior           |
| CQL                  | Penalizes overestimation of unsupported actions               |
| IQL                  | Learns values without directly maximizing over unseen actions |
| TD3+BC               | Combines TD3 with behavior-cloning regularization             |
| Decision Transformer | Models decisions through sequence prediction                  |

### **13.8 Imitation learning**

Imitation learning learns from expert demonstrations.

Behavior cloning directly learns:

\\[ \pi\_\theta(a\mid s) \\]

using supervised learning on state-action examples.

Inverse reinforcement learning attempts to infer the reward function underlying expert behavior.

Imitation learning can provide a useful starting policy before reinforcement learning fine-tunes performance.

### **13.9 When these approaches are useful**

For safety-critical or expensive systems, learning from historical data and simulation can be preferable to uncontrolled real-world exploration.

A practical architecture may combine:

- Historical-data training.
- Expert demonstrations.
- Simulation-based learning.
- Offline policy evaluation.
- Controlled deployment.

## **14. Multi-Agent, Hierarchical, and Distributed Reinforcement Learning**

Some environments contain several decision-making agents interacting with one another.

### **14.1 Multi-agent reinforcement learning**

Multi-agent RL (MARL) studies environments with multiple agents.

Each agent may:

- Cooperate.
- Compete.
- Coordinate.
- Negotiate.
- Share resources.

Examples:

- Multiple robots operating in a warehouse.
- Distributed energy resources.
- Traffic management.
- Communication networks.
- Multi-merchant or multi-service resource allocation.

### **14.2 Cooperative and competitive settings**

**Cooperative:** Agents optimize a shared objective.

**Competitive:** Agents have opposing or conflicting objectives.

**Mixed:** Agents cooperate in some dimensions and compete in others.

### **14.3 Centralized training, decentralized execution**

A common architecture is centralized training with decentralized execution (CTDE).

During training, agents may access shared information.

During execution, each agent acts using its own observations and policy.

This can simplify coordination while supporting distributed operation.

### **14.4 Multi-agent challenges**

- Non-stationary environments.
- Coordination.
- Credit assignment.
- Communication overhead.
- Partial observability.
- Scalability.
- Emergent behavior.

### **14.5 Hierarchical reinforcement learning**

Hierarchical RL decomposes complex tasks into higher-level and lower-level decisions.

A high-level controller selects a subtask; a low-level controller executes it.

### **14.6 Options framework**

An option is a temporally extended action defined by:

- Initiation set: where the option can begin.
- Internal policy: how it acts.
- Termination condition: when it ends.

For example, a robot may have an option called *navigate to charging station* that consists of many lower-level movements.

### **14.7 Hierarchical benefits**

- Reusable behavior.
- Better abstraction.
- Longer planning horizons.
- More structured exploration.
- Easier decomposition of complex tasks.

### **14.8 Distributed reinforcement learning**

Distributed RL uses multiple workers or environments to generate experience and accelerate training.

Architectures include:

- Parallel environment simulation.
- Distributed replay buffers.
- Parameter servers.
- Actor–learner systems.
- Asynchronous training.

Distributed execution introduces challenges involving synchronization, stale parameters, communication cost, and reproducibility.

## **15. Safe RL, Constrained Optimization, and Real-World Deployment**

High-performing policies are not necessarily safe or acceptable.

A real-world RL system must satisfy operational, physical, economic, and regulatory constraints.

### **15.1 Reward maximization is insufficient**

Suppose a battery agent learns to maximize electricity savings by discharging below its safe operating limit.

Its reward may look attractive, but its behavior is unacceptable.

A proper RL system must account for constraints independently of reward maximization.

### **15.2 Constrained Markov decision processes**

A constrained MDP extends the ordinary MDP with cost functions and constraints.

A simplified formulation is:

\\[ \max\_\pi J_R(\pi) \\]

Subject to:

\\[ J\_{C_i}(\pi)\leq d_i \\]

Where:

- \\(J_R\\): expected cumulative reward.
- \\(J\_{C_i}\\): expected cumulative cost or constraint measure.
- \\(d_i\\): allowed limit.

### **15.3 Types of constraints**

**Physical constraints**

- Battery charge limits.
- Motor speed limits.
- Temperature boundaries.
- Robot movement limits.

**Operational constraints**

- Latency requirements.
- Throughput limits.
- Availability requirements.
- Resource budgets.

**Safety constraints**

- Collision avoidance.
- Equipment protection.
- System stability.
- Human safety.

**Business constraints**

- Transaction costs.
- Risk exposure.
- Service-level objectives.
- Budget limits.

### **15.4 Safe RL techniques**

- Action masking.
- Safety filters.
- Control barrier functions.
- Constrained policy optimization.
- Conservative policy updates.
- Risk-sensitive objectives.
- Runtime monitoring.
- Shielded RL.
- Simulation-based validation.

### **15.5 Risk-sensitive reinforcement learning**

Ordinary expected return can hide rare but severe negative outcomes.

Risk-sensitive methods consider the distribution of returns.

One example is Conditional Value at Risk (CVaR):

\\[ CVaR\_\alpha(L) \\]

It measures expected loss in the worst \\((1-\alpha)\\) fraction of outcomes, depending on the chosen convention.

This is useful in systems where rare failures are disproportionately costly.

### **15.6 Sim-to-real transfer**

Policies trained in simulation may perform differently in the real world.

This is known as the simulation-to-reality gap.

Common strategies:

- Domain randomization.
- System identification.
- Parameter calibration.
- Hardware-in-the-loop testing.
- Digital twins.
- Conservative real-world fine-tuning.

### **15.7 Deployment lifecycle**

**Problem definition and constraints**

**Environment modeling and simulation**

**Training and offline evaluation**

**Safety validation and controlled testing**

**Deployment with safety controls**

**Monitoring, rollback, and policy improvement**

### **15.8 Production considerations**

An RL deployment should monitor:

- Cumulative reward.
- Constraint violations.
- Policy action distribution.
- State distribution drift.
- Inference latency.
- Policy version.
- Safety-filter interventions.
- Environment changes.
- Performance against baseline controllers.

For important systems, the RL agent should not have unrestricted authority to bypass independent safety mechanisms.

## **16. Modern Research: World Models, Decision Transformers, RLHF, and Autonomous Decision Intelligence**

Modern RL research increasingly integrates learned environment models, large sequence models, generative AI, and advanced planning.

### **16.1 World models**

A world model learns an internal representation of how the environment evolves.

It can predict:

- Future observations.
- Rewards.
- State transitions.
- Possible outcomes of actions.

The agent can use this internal model to plan without repeatedly interacting with the real environment.

### **16.2 Model-based deep reinforcement learning**

Modern approaches combine neural representations, learned dynamics, and planning.

Representative research includes:

- Dreamer.
- MuZero.
- EfficientZero.
- PlaNet.

These methods differ in their use of latent dynamics, planning, and value estimation.

### **16.3 Decision Transformers**

Decision Transformers formulate reinforcement learning as a sequence-modeling problem.

Instead of directly applying a conventional RL update, a transformer learns relationships among:

- Returns-to-go.
- States.
- Actions.

A simplified sequence is:

\\[ (R_1,s_1,a_1,R_2,s_2,a_2,\ldots) \\]

At inference time, a desired return can condition the model's predicted actions.

This connects offline RL with sequence modeling and foundation-model architectures.

### **16.4 Reinforcement Learning from Human Feedback**

RLHF uses human preferences to improve model behavior.

A simplified process is:

1. Collect model outputs.
2. Obtain human preference comparisons.
3. Train a reward model.
4. Optimize a policy against the reward model.
5. Evaluate and refine behavior.

RLHF became especially important in language-model alignment.

However, modern alignment systems may also use supervised fine-tuning, preference optimization, and other methods that do not require conventional online RL at every stage.

### **16.5 Preference optimization**

Methods such as Direct Preference Optimization (DPO) learn from preference comparisons without requiring the same explicit reward-model-plus-policy-optimization pipeline as traditional RLHF.

This is an important connection between reinforcement learning, generative AI, and human feedback.

### **16.6 Offline-to-online RL**

Research increasingly explores how agents can:

1. Learn from historical datasets.
2. Initialize a policy.
3. Evaluate the policy safely.
4. Collect limited new experience.
5. Improve through controlled online interaction.

This approach can reduce the cost and risk of exploration.

### **16.7 Reinforcement learning for science and engineering**

Potential applications include:

- Autonomous laboratory experimentation.
- Molecular discovery.
- Materials optimization.
- Energy-grid control.
- Robotics.
- Industrial process optimization.
- Network resource management.
- Autonomous infrastructure.

### **16.8 Major open research problems**

- Reliable long-horizon planning.
- Generalization to unfamiliar environments.
- Sample-efficient learning.
- Safe exploration.
- Robust offline evaluation.
- Multi-agent coordination.
- Interpretability of learned policies.
- Distribution shift.
- Human-agent collaboration.
- Reliable world models.
- Long-term alignment and reward specification.

# **Technology Ecosystem**

The RL ecosystem includes environment simulation, algorithm implementations, experiment tracking, distributed training, and production deployment.

## **Python and RL frameworks**

| Framework         | Primary use                              |
| ----------------- | ---------------------------------------- |
| Gymnasium         | Standard RL environments and interfaces  |
| Stable-Baselines3 | Implementations of popular RL algorithms |
| CleanRL           | Readable single-file RL implementations  |
| Ray RLlib         | Distributed reinforcement learning       |
| Tianshou          | Modular RL research framework            |
| TorchRL           | PyTorch reinforcement learning library   |
| TF-Agents         | TensorFlow-based RL                      |
| Acme              | RL research framework                    |
| PFRL              | PyTorch-based reinforcement learning     |
| Sample Factory    | High-throughput policy training          |

## **Simulation and robotics**

| Technology | Primary use                                    |
| ---------- | ---------------------------------------------- |
| MuJoCo     | Physics-based robotics simulation              |
| PyBullet   | Physics and robot simulation                   |
| Isaac Sim  | Robotics simulation and synthetic data         |
| Isaac Lab  | Robot learning and simulation                  |
| Gazebo     | Robotics and ROS simulation                    |
| Webots     | Robot simulation                               |
| Brax       | JAX-based physics simulation                   |
| PettingZoo | Multi-agent RL environments                    |
| MiniGrid   | Lightweight grid-based environments            |
| SUMO       | Traffic simulation                             |
| EnergyPlus | Building energy simulation                     |
| CityLearn  | Building and energy-management RL environments |

## **Optimization and control**

- SciPy: numerical optimization.
- CasADi: nonlinear optimization and optimal control.
- CVXPY: convex optimization.
- do-mpc: model predictive control.
- acados: embedded optimization and optimal control.
- Pyomo: mathematical optimization.
- GEKKO: dynamic optimization and control.
- Control Systems Library: classical control and system analysis.

## **Deep learning and computation**

- PyTorch.
- TensorFlow.
- JAX.
- NumPy.
- SciPy.
- CUDA.
- Distributed GPU training frameworks.

## **Experiment tracking and deployment**

- MLflow.
- Weights & Biases.
- TensorBoard.
- Optuna.
- Ray Tune.
- Hydra.
- Docker.
- FastAPI.
- ONNX Runtime.
- NVIDIA TensorRT.
- Prometheus.
- Grafana.

# **Practical Engineering Projects**

The following projects progressively connect RL theory to real engineering systems.

[flow: Smartes Energiemanagement für Ihr Zuhause](https://images.openai.com/static-rsc-4/Hg0Vc3_TLWIGBTEODrY2ksLOFGaoLFvMpbfehyY37ktvh8Bak3ttCjxBC0FM_a-DJqZuDpTjfE0a1mO-lwEDvg8553ak8jkZTe82oBsbJ1-ePoRBwXk_z_g6p7Mwt-IDk3n_u16IXUzthY4pcSlRXec5MxQydhj4HbXEv6Xka0k?purpose=inline)

**1. Home Energy Management System (HEMS)**

Develop an RL controller for PV generation, household consumption, battery charging/discharging, and electricity-cost optimization.

**State:** Battery SOC, PV output, demand, tariff, weather, time.

**Action:** Continuous battery power.

**Reward:** Reduced energy cost, improved self-consumption, controlled degradation, and constraint compliance.

Methods: PPO, SAC, TD3, MPC baseline, Gymnasium, CityLearn.

[The future of autonomous science with AI](https://images.openai.com/static-rsc-4/bMcO3BgYO_OoVPEFPWrLogwe7sTFEbDvPGJH3sr5o7xt_LjLcpCxQkzvKXBr-nsYl2hf_dFcqkfTGjaxwD9eLUC-X-Ao63hmkZguRCnslBpkUTpEuW5oNHnIDncLEa33tMR_8yU80_F2Oy0glzkoTg0RrcTCOMV9MB47Lhe1D4Y?purpose=inline)

**2. Robotic Manipulation**

Train a simulated robotic arm to reach, grasp, and manipulate objects.

**State:** Joint positions, velocities, object pose.

**Action:** Joint torque or position commands.

**Reward:** Task completion, accuracy, stability, and safe motion.

Methods: SAC, PPO, TD3, MuJoCo, Isaac Lab.

[Fintech Investment Portfolio Website Design by Ronas IT | UI/UX Team on Dribbble](https://images.openai.com/static-rsc-4/EXtT2nT6g51G7TBvtn9B3UKO6txK6U9m8SQBeYI1ZDmagVSyXhHzpvtyNQOmAJKn-SYv7dcvbElSsmMSch7CG1xQ_6ao8YjFEW5zX8s05mVxXl9NQFcxg7ap45tSqsgiWhdsRkB99Asbi4zcztpXmv0E5DUGU6Pi6cqfyYTZLKI?purpose=inline)

**3. Financial Portfolio Allocation**

Investigate sequential asset allocation while accounting for transaction costs, risk, and market changes.

**State:** Market observations, portfolio weights, historical volatility.

**Action:** Portfolio allocation.

**Reward:** Risk-adjusted performance with transaction-cost and drawdown penalties.

Methods: PPO, SAC, offline RL, risk-sensitive optimization.

[CommandLink](https://images.openai.com/static-rsc-4/H_4yYfvVv-14TInIqIFGwNYAwY_9vgUeMrxanoaT9nnJAHsmxkB1H5l706llWfpRNlyvTSRbLoajTpECM8DHFC0xu6XdrFiN5WeNojL0WEjeY84D4Qxzh_jH9sUdfPSXVAJm61VrjiRkqb82cNAJVFjH2P9cnrNoBMfWHq2eS5o?purpose=inline)

**4. Adaptive Network Traffic Management**

Optimize routing or resource allocation in a simulated network.

**State:** Queue lengths, bandwidth, latency, packet loss.

**Action:** Routing choice or resource allocation.

**Reward:** Lower latency, reduced congestion, and controlled packet loss.

Methods: DQN, PPO, multi-agent RL, network simulation.

[Briqpay](https://images.openai.com/static-rsc-4/iRrwdZt2Q8C_BNYhdtJj1MzXSqPTp3z8fG-X0opIIgutFhrcsY3EwF3CLYBzkerS8qsKwG3u5lwz9f0a7MZTVE8ZLxzmQhir0LYt-jk9-a2b4tkOo2XjQKC7dDIrYr0IIjg54YAo10f-MrNJUaQ3agWjARkq__qni-zbSsUQWHk?purpose=inline)

**5. Payment Switch Decision Optimization**

Investigate adaptive routing among available acquirers using historical performance and controlled simulation.

**State:** Transaction characteristics, route health, latency, success history.

**Action:** Select an eligible route.

**Reward:** Authorization success, latency, and transaction cost, subject to scheme, compliance, and routing constraints.

Methods: Contextual bandits, constrained RL, offline policy evaluation.

[Eltech Srl - Automazione Industriale e Componenti a Catania](https://images.openai.com/static-rsc-4/vbVjW32lSr0X_m056Oo8MXec1SE50En546yazUhRNVcfuBhsgGweeISjM5OxG9uyUa8bPJHFV3FmyxYfE6BmuU959hV3jB56qm8Isf-0EZNydspQtlUeV2Zo2uJy3UqYaeDlKND8QmFmbZzaBG8VSPlX_rldoJ7MM-DYZ6gVn3E?purpose=inline)

**6. Industrial Process Control**

Develop a controller for simulated industrial processes under physical operating constraints.

**State:** Sensor measurements, process variables, system health.

**Action:** Control inputs.

**Reward:** Efficiency, stability, product quality, and safety.

Methods: Model-based RL, MPC, SAC, constrained RL.

# **RL Research and Engineering Methodology**

A practical RL project should not begin with selecting an algorithm. It should begin by defining the decision problem.

| Stage                    | Engineering question                               |
| ------------------------ | -------------------------------------------------- |
| 1. Problem formulation   | What decisions need to be optimized?               |
| 2. Environment design    | What system does the agent interact with?          |
| 3. State representation  | What information is available?                     |
| 4. Action design         | What decisions are permitted?                      |
| 5. Reward design         | What outcomes should be encouraged?                |
| 6. Constraint design     | What behavior is unacceptable?                     |
| 7. Baseline construction | How does a conventional controller perform?        |
| 8. Algorithm selection   | Which RL method fits the problem?                  |
| 9. Training              | How does the policy improve?                       |
| 10. Evaluation           | Does it outperform the baseline reliably?          |
| 11. Safety validation    | Does it respect all critical constraints?          |
| 12. Deployment           | Can it operate reliably in the target environment? |

### **Essential experimental metrics**

- Average episodic return.
- Reward variance.
- Task success rate.
- Constraint violation frequency.
- Sample efficiency.
- Training stability.
- Policy inference latency.
- Performance across different random seeds.
- Generalization to unseen scenarios.
- Performance against conventional baselines.

**Research principle:** An RL agent should not be considered successful merely because its training reward increases. Its policy must demonstrate reliable performance under realistic, unseen conditions.

# **Conceptual Relationships**

Reinforcement learning is a meeting point for several major disciplines.

| Field                | Contribution to RL                                 |
| -------------------- | -------------------------------------------------- |
| Probability theory   | Stochastic transitions and uncertainty             |
| Statistics           | Estimation and experimental evaluation             |
| Linear algebra       | State representations and neural networks          |
| Optimization         | Policy and value-function optimization             |
| Dynamic programming  | Bellman equations and optimality                   |
| Control theory       | Feedback and dynamic system control                |
| Information theory   | Exploration and information gain                   |
| Time-series analysis | Temporal state estimation and forecasting          |
| Causal inference     | Intervention effects and counterfactual evaluation |
| Game theory          | Multi-agent decision-making                        |
| Operations research  | Scheduling and resource allocation                 |
| Deep learning        | Function approximation and representation learning |

### **The progression from prediction to intelligent control**

**Statistics and machine learning**

Learn patterns from data.

**Time-series forecasting**

Estimate what happens next.

**Causal inference**

Understand the effects of interventions.

**Reinforcement learning**

Learn which actions to take over time.

**Autonomous decision intelligence**

Perceive, predict, decide, act, and adapt.

# **Chapter 18 — Progress**

**Reinforcement Learning and Sequential Decision-Making**

Completed

# **16 / 16**

All 16 sections covered.

- RL foundations and mathematical formulation.
- Agents, environments, states, actions, and rewards.
- MDPs, Bellman equations, and dynamic programming.
- Monte Carlo, TD learning, Q-learning, and SARSA.
- DQN and advanced value learning.
- Policy gradients and actor–critic methods.
- Exploration, exploitation, and uncertainty.
- Continuous control: PPO, SAC, TD3, and DDPG.
- Model-based, offline, and imitation learning.
- Multi-agent and hierarchical RL.
- Safe RL and real-world deployment.
- World models, Decision Transformers, and RLHF.

# **Next — Chapter 19: Optimization, Operations Research, and Decision Science**

This chapter studies how to formulate and solve optimization problems, allocate limited resources, and make mathematically defensible decisions.

It connects machine learning with mathematical programming, industrial engineering, economics, and control.

The next chapter covers:

1. Foundations, history, and mathematical philosophy of optimization.
2. Problem formulation, objective functions, and constraints.
3. Linear programming and geometric interpretation.
4. Simplex methods and duality theory.
5. Integer, binary, and mixed-integer optimization.
6. Nonlinear and convex optimization.
7. Gradient-based and derivative-free optimization.
8. Combinatorial optimization and graph optimization.
9. Dynamic programming and optimal control.
10. Stochastic optimization and uncertainty-aware decisions.
11. Robust optimization and worst-case decision-making.
12. Multi-objective optimization and Pareto optimality.
13. Operations research: scheduling, routing, inventory, and resource allocation.
14. Simulation optimization and metaheuristics.
15. Decision theory, utility, risk, and multi-criteria analysis.
16. Modern research: differentiable optimization, neural combinatorial optimization, and AI-driven operations research.