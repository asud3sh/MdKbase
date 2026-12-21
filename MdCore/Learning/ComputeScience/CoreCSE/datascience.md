# 18 · DATA SCIENCE, ARTIFICIAL INTELLIGENCE & MACHINE LEARNING

**Scope:** Mathematical and computational foundations of AI, classical machine learning, deep learning, foundation models, responsible AI, ML systems, NLP, computer vision, generative AI, information retrieval, and recommender systems.

**Objective:** Understand how intelligent systems represent knowledge, search for solutions, learn from data, make predictions, generate content, interact with environments, and operate reliably in production.

---

# 18.1 AI FOUNDATIONS

## 18.1.1 Artificial Intelligence Basics

**Definition:** Artificial Intelligence (AI) is the field of computer science concerned with building systems capable of performing tasks associated with intelligence, such as reasoning, learning, perception, planning, language understanding, and decision-making.

### Major approaches

| Approach         | Principle                                         | Examples               |
| ---------------- | ------------------------------------------------- | ---------------------- |
| Symbolic AI      | Explicit rules, logic, and symbols                | Expert systems, Prolog |
| Connectionist AI | Distributed numerical representations             | Neural networks        |
| Statistical AI   | Infer patterns from probability and data          | Bayesian models        |
| Evolutionary AI  | Search through populations of candidate solutions | Genetic algorithms     |
| Hybrid AI        | Combine symbolic and learned methods              | Neuro-symbolic systems |

### Intelligent agents

**Agent:** An entity that perceives an environment through sensors and acts through actuators.

```
             Environment
             /         \
            v           ^
         Sensors     Actuators
            |           ^
            v           |
          +---------------+
          |     Agent     |
          | Perception    |
          | Reasoning     |
          | Planning      |
          | Learning      |
          +---------------+
```

**Agent function:** Maps percept history to an action.

[\
f:P^\*\rightarrow A\
]

Where:

- (P^\*): Possible percept histories.
- (A): Available actions.

### Rationality

A rational agent selects actions that maximize expected performance according to its information and objectives.

[\
a^\*=\arg\max_a \mathbb{E}[U(a)]\
]

Rationality does not mean omniscience. An agent may make a rational decision with incomplete information and still receive an unfavorable outcome.

### Types of agents

1. **Simple reflex:** Uses condition-action rules.
2. **Model-based reflex:** Maintains an internal state.
3. **Goal-based:** Selects actions to reach goals.
4. **Utility-based:** Maximizes expected utility.
5. **Learning agent:** Improves through experience.

### Learning agent architecture

- **Performance element:** Chooses actions.
- **Learning element:** Improves performance.
- **Critic:** Evaluates outcomes.
- **Problem generator:** Suggests exploratory actions.

**Recall:** *AI builds systems that perceive, reason, learn, and act.*

---

## 18.1.2 Problem Solving and State-Space Search

**State-space search:** Explore possible states and transitions to find a path from an initial state to a goal state.

A search problem is defined by:

- Initial state.
- Available actions.
- Transition model.
- Goal test.
- Path-cost function.

```
Initial State
     |
     v
  State A
  /     \
 v       v
State B  State C
 |         |
 v         v
State D   Goal
```

### Search terminology

| Symbol | Meaning                         |
| ------ | ------------------------------- |
| (b)    | Branching factor                |
| (d)    | Depth of shallowest goal        |
| (m)    | Maximum search depth            |
| (g(n)) | Cost from start to node (n)     |
| (h(n)) | Estimated cost from (n) to goal |
| (f(n)) | Evaluation function             |

### Uninformed search

Uninformed algorithms do not use domain-specific estimates of distance to the goal.

| Algorithm     | Strategy                   | Complete?                            | Optimal?              |
| ------------- | -------------------------- | ------------------------------------ | --------------------- |
| BFS           | Explore level by level     | Yes, finite branching                | Yes, equal step costs |
| DFS           | Explore deeply first       | Not generally                        | No                    |
| UCS           | Expand lowest path cost    | Yes, under positive cost assumptions | Yes                   |
| IDDFS         | Repeated depth-limited DFS | Yes, finite branching                | Yes, equal step costs |
| Bidirectional | Search from start and goal | Depends on implementation            | Depends on cost model |

Approximate complexity:

| Algorithm | Time     | Space    |
| --------- | -------- | -------- |
| BFS       | (O(b^d)) | (O(b^d)) |
| DFS       | (O(b^m)) | (O(bm))  |
| IDDFS     | (O(b^d)) | (O(bd))  |

### Informed search

Uses a heuristic to guide exploration.

- **Greedy best-first:** Selects the node with the smallest estimated remaining cost.
- **A\*:** Combines known path cost and estimated remaining cost.
- **Beam search:** Retains only a fixed number of promising candidates at each level.

**Recall:** *Search explores a state space to find a goal.*

---

## 18.1.3 Heuristics

**Heuristic:** An estimate of the cost or distance from a current state to a goal.

A heuristic is written as:

[\
h(n)\approx h^\*(n)\
]

Where (h^\*(n)) is the actual minimum remaining cost.

### Admissibility

A heuristic is admissible if it never overestimates the optimal remaining cost.

[\
0\leq h(n)\leq h^\*(n)\
]

### Consistency

A heuristic is consistent if it satisfies the triangle inequality for every transition:

[\
h(n)\leq c(n,n')+h(n')\
]

Consistency implies admissibility under the usual goal and nonnegative-cost assumptions.

### Common distance heuristics

**Manhattan distance:**

[\
d_1=|x_1-x_2|+|y_1-y_2|\
]

Useful for grid movement restricted to horizontal and vertical directions.

**Euclidean distance:**

[\
d_2=\sqrt{(x_1-x_2)^2+(y_1-y_2)^2}\
]

Useful when direct geometric distance is relevant.

**Chebyshev distance:**

[\
d\_\infty=\max(|x_1-x_2|,|y_1-y_2|)\
]

Useful for grids where diagonal movement costs the same as straight movement.

**Recall:** *A heuristic estimates the remaining cost; admissibility protects optimality.*

---

## 18.1.4 A\* Search

**Definition:** A best-first search algorithm that evaluates nodes using both the cost already incurred and the estimated remaining cost.

[\
f(n)=g(n)+h(n)\
]

Where:

- (g(n)): Actual cost from the initial state.
- (h(n)): Estimated cost to the goal.
- (f(n)): Estimated total solution cost through (n).

### Conceptual algorithm

```
OPEN = priority queue containing start
CLOSED = empty set

g[start] = 0
f[start] = h(start)

while OPEN is not empty:
    n = node with lowest f value

    if n is goal:
        return reconstructed path

    move n from OPEN to CLOSED

    for each neighbor m:
        tentative_g = g[n] + cost(n, m)

        if tentative_g improves g[m]:
            parent[m] = n
            g[m] = tentative_g
            f[m] = g[m] + h(m)

            update or insert m in OPEN
```

### Properties

- **Completeness:** Under appropriate finite branching and positive minimum step-cost assumptions.
- **Optimality:** With an admissible heuristic and suitable graph-search handling; consistency simplifies the requirements.
- **Memory:** Can be expensive because many frontier nodes may be retained.

### Applications

- Route planning.
- Robotics navigation.
- Game pathfinding.
- Scheduling.
- Automated planning.

**Recall:** *A\* = actual cost + estimated remaining cost.*

---

## 18.1.5 Game Playing and Adversarial Search

**Adversarial search:** Search in environments where other agents have competing objectives.

### Minimax

Assumes both players act optimally.

- **MAX:** Maximizes the utility.
- **MIN:** Minimizes the utility.
- **Terminal utility:** Value assigned to a final game state.

[\
V(s)=\
\begin{cases}\
\max\limits\_{a}V(Result(s,a)), & \text{MAX}\\\
\min\limits\_{a}V(Result(s,a)), & \text{MIN}\
\end{cases}\
]

### Alpha-beta pruning

Reduces the search tree by eliminating branches that cannot influence the final minimax decision.

- (\alpha): Best value MAX can guarantee.
- (\beta): Best value MIN can guarantee.
- Prune when:

[\
\alpha\geq\beta\
]

With good move ordering, alpha-beta can substantially reduce the number of evaluated nodes.

### Monte Carlo Tree Search (MCTS)

Uses repeated simulations to estimate the value of possible actions.

Typical stages:

1. Selection.
2. Expansion.
3. Simulation.
4. Backpropagation.

### Other techniques

- Iterative deepening.
- Transposition tables.
- Evaluation functions.
- Opening books.
- Endgame databases.

**Recall:** *Minimax assumes an optimal opponent; alpha-beta avoids irrelevant branches.*

---

## 18.1.6 Knowledge Representation

**Knowledge representation:** Encoding facts, relationships, rules, and constraints in a form that a computer can reason about.

### Major forms

| Representation      | Description                               |
| ------------------- | ----------------------------------------- |
| Propositional logic | Statements that are true or false         |
| Predicate logic     | Objects, relations, and quantifiers       |
| Frames              | Structured objects with attributes        |
| Semantic networks   | Graphs of concepts and relationships      |
| Ontologies          | Formal domain concepts and relationships  |
| Knowledge graphs    | Entities connected by typed relationships |
| Production rules    | IF-THEN rules                             |

### Predicate logic example

[\
Human(x)\rightarrow Mortal(x)\
]

[\
Human(Socrates)\
]

Therefore:

[\
Mortal(Socrates)\
]

### Ontologies

An ontology formally describes:

- Classes.
- Properties.
- Relationships.
- Constraints.
- Individuals.
- Domain-specific concepts.

Technologies include RDF, RDFS, and OWL.

### Knowledge graphs

```
        +---------+
        | Person  |
        +---------+
             |
           works_at
             |
             v
        +---------+
        |Company  |
        +---------+
             |
          located_in
             |
             v
        +---------+
        | Country |
        +---------+
```

**Recall:** *Knowledge representation encodes facts and relationships for reasoning.*

---

## 18.1.7 Logic Programming

**Logic programming:** A declarative programming paradigm in which programs describe facts and rules, while an inference engine derives answers.

### Prolog concepts

- **Facts:** Statements about the world.
- **Rules:** Logical relationships.
- **Queries:** Questions submitted to the knowledge base.
- **Unification:** Matching logical terms.
- **Backtracking:** Searching alternative solutions.
- **Resolution:** Applying inference rules.

Example:

```
parent(alice, bob).
parent(bob, charlie).

ancestor(X, Y) :- parent(X, Y).
ancestor(X, Y) :- parent(X, Z), ancestor(Z, Y).
```

### Datalog

A declarative logic language commonly used for recursive queries, static analysis, and database reasoning.

### Applications

- Knowledge bases.
- Rule engines.
- Program analysis.
- Deductive databases.
- Constraint solving.

**Recall:** *Logic programming describes facts and rules rather than execution steps.*

---

## 18.1.8 Automated Planning

**Planning:** Computing a sequence of actions that transforms an initial state into a goal state.

### STRIPS

A classical planning representation defines:

- Initial state.
- Goal state.
- Actions.
- Preconditions.
- Add effects.
- Delete effects.

An action can be represented as:

[\
a=(Pre(a),Add(a),Del(a))\
]

### PDDL

**Planning Domain Definition Language** describes planning domains and problem instances.

### Hierarchical Task Networks

HTN planning decomposes high-level tasks into smaller subtasks until executable primitive actions are reached.

```
High-Level Goal
      |
      v
 Decomposition
   /     \
  v       v
Task A  Task B
  |       |
  v       v
Actions Actions
```

### Applications

- Robotics.
- Logistics.
- Workflow automation.
- Manufacturing.
- Autonomous agents.

**Recall:** *Planning determines which actions achieve a goal.*

---

## 18.1.9 Expert Systems

**Expert system:** A knowledge-based program that emulates decision-making in a narrow expert domain.

### Architecture

```
       User
        |
        v
   User Interface
        |
        v
   Inference Engine
        |
        v
   Knowledge Base
        |
        v
   Explanation Module
```

### Components

- **Knowledge base:** Facts and expert rules.
- **Inference engine:** Applies rules to known facts.
- **Working memory:** Stores current facts.
- **Explanation facility:** Explains conclusions.
- **User interface:** Accepts inputs and displays results.

### Inference strategies

**Forward chaining:** Start with facts and derive conclusions.

**Backward chaining:** Start with a goal and search for supporting facts.

### Examples

- MYCIN: Historical medical expert system.
- XCON: Historical computer configuration expert system.

### Limitations

- Knowledge acquisition is difficult.
- Rule bases require maintenance.
- Systems may fail outside their designed domain.
- Uncertainty and changing knowledge are challenging.

**Recall:** *Expert systems encode specialized knowledge into rules.*

---

# 18.2 MACHINE LEARNING

## 18.2.1 Machine Learning Foundations

**Definition:** Machine Learning (ML) is the study of algorithms that learn patterns from data and use those patterns to make predictions or decisions.

A learning system generally contains:

- Data.
- Model.
- Objective or loss function.
- Optimization algorithm.
- Evaluation process.

### Learning paradigms

| Type            | Training signal                         | Example              |
| --------------- | --------------------------------------- | -------------------- |
| Supervised      | Labeled examples                        | Fraud classification |
| Unsupervised    | Unlabeled data                          | Customer clustering  |
| Semi-supervised | Small labeled + large unlabeled dataset | Image classification |
| Self-supervised | Labels generated from data              | Language modeling    |
| Reinforcement   | Rewards from interaction                | Robot control        |

### Generalization

**Generalization:** The ability to perform well on previously unseen data.

A model that memorizes training examples but performs poorly on new data has overfit.

### ML workflow

```
Problem Definition
       |
       v
Data Collection
       |
       v
Data Preparation
       |
       v
Feature Engineering
       |
       v
Model Selection
       |
       v
Training and Validation
       |
       v
Testing
       |
       v
Deployment
       |
       v
Monitoring and Improvement
```

**Recall:** *Machine learning discovers patterns that generalize beyond training data.*

---

## 18.2.2 Supervised Learning

**Definition:** Learning a mapping from input features (X) to known target labels (Y).

[\
f:X\rightarrow Y\
]

### Classification

Predicts a discrete category.

Examples:

- Fraudulent vs legitimate transaction.
- Spam vs non-spam email.
- Disease category.
- Customer churn.

### Regression

Predicts a continuous numerical value.

Examples:

- House price.
- Energy demand.
- Transaction volume.
- Equipment temperature.

### Major algorithms

| Algorithm           | Main idea                                            | Typical use                   |
| ------------------- | ---------------------------------------------------- | ----------------------------- |
| Linear regression   | Linear relationship                                  | Numerical prediction          |
| Logistic regression | Probabilistic classification                         | Binary classification         |
| Decision tree       | Recursive feature-based splits                       | Interpretable predictions     |
| Random forest       | Ensemble of decision trees                           | Classification and regression |
| SVM                 | Maximum-margin separation                            | Classification                |
| k-NN                | Neighbor-based prediction                            | Classification and regression |
| Naive Bayes         | Conditional probability with independence assumption | Text classification           |
| Gradient boosting   | Sequentially improve weak learners                   | Tabular prediction            |
| XGBoost             | Regularized gradient boosting                        | Structured data               |
| LightGBM            | Efficient gradient boosting                          | Large tabular datasets        |
| CatBoost            | Boosting with categorical-feature support            | Tabular data                  |

### Linear regression

[\
\hat{y}=w_0+w_1x_1+\cdots+w_nx_n\
]

Typically trained by minimizing a loss such as mean squared error.

### Logistic regression

[\
P(y=1|x)=\sigma(w^Tx+b)\
]

Where:

[\
\sigma(z)=\frac{1}{1+e^{-z}}\
]

### Decision trees

Split data according to feature conditions to reduce impurity or prediction error.

Common split criteria:

- Gini impurity.
- Entropy and information gain.
- Variance reduction for regression.

**Recall:** *Supervised learning learns from labeled input-output examples.*

---

## 18.2.3 Unsupervised Learning

**Definition:** Discovering structure or patterns in data without explicit target labels.

### Clustering

Groups similar observations.

**K-means:**

1. Select (k) cluster centers.
2. Assign points to nearest centers.
3. Recalculate centers.
4. Repeat until convergence or a stopping condition.

Objective:

[\
\min\_{\mu_1,\ldots,\mu_k}\
\sum\_{i=1}^{n}\min_j|x_i-\mu_j|^2\
]

**Hierarchical clustering:** Builds a tree of clusters through agglomerative or divisive operations.

**DBSCAN:** Groups dense regions and identifies noise points.

### Dimensionality reduction

Reduces the number of variables while preserving useful information.

| Method      | Principle                                                |
| ----------- | -------------------------------------------------------- |
| PCA         | Linear variance-preserving projection                    |
| t-SNE       | Nonlinear visualization of local neighborhoods           |
| UMAP        | Manifold-learning-based embedding                        |
| Autoencoder | Neural network learns compressed representation          |
| LDA         | Supervised dimensionality reduction for class separation |

### Anomaly detection

Identifies observations that differ significantly from expected patterns.

Methods:

- Isolation Forest.
- One-Class SVM.
- Local Outlier Factor.
- Statistical thresholding.
- Autoencoder reconstruction error.

**Recall:** *Unsupervised learning discovers structure without predefined labels.*

---

## 18.2.4 Reinforcement Learning

**Definition:** A learning paradigm in which an agent interacts with an environment and learns actions that maximize cumulative reward.

### Components

- Agent.
- Environment.
- State (s).
- Action (a).
- Reward (r).
- Policy (\pi).
- Value function.
- Transition model.

### Markov Decision Process

An MDP is represented as:

[\
(S,A,P,R,\gamma)\
]

Where:

- (S): State space.
- (A): Action space.
- (P(s'|s,a)): Transition probability.
- (R(s,a,s')): Reward function.
- (\gamma): Discount factor.

### Return

[\
G_t=\sum\_{k=0}^{\infty}\gamma^kR\_{t+k+1}\
]

### Major algorithms

**Q-learning:** Off-policy temporal-difference learning.

[\
Q(s,a)\leftarrow Q(s,a)+\
\alpha[r+\gamma\max\_{a'}Q(s',a')-Q(s,a)]\
]

**SARSA:** On-policy temporal-difference learning.

[\
Q(s,a)\leftarrow Q(s,a)+\
\alpha[r+\gamma Q(s',a')-Q(s,a)]\
]

**Policy gradients:** Directly optimize a parameterized policy.

**Actor-critic:** Combines a policy-learning actor with a value-estimating critic.

### Deep reinforcement learning

Combines neural networks with reinforcement learning.

Examples:

- DQN.
- PPO.
- A2C/A3C.
- SAC.
- TD3.

### Exploration vs exploitation

- **Exploration:** Try actions to learn about the environment.
- **Exploitation:** Use actions currently believed to be best.

### Applications

- Robotics.
- Energy management.
- Resource allocation.
- Scheduling.
- Simulation.
- Game playing.

**Recall:** *Reinforcement learning improves behavior through interaction and reward.*

---

## 18.2.5 Self-Supervised Learning

**Definition:** A learning method that derives supervisory signals from the structure of the data itself.

### Major approaches

**Contrastive learning:** Pulls related representations closer and separates unrelated representations.

Examples:

- SimCLR.
- MoCo.

**Masked prediction:** Hides portions of the input and trains a model to reconstruct or predict them.

Examples:

- BERT.
- MAE.

**Autoregressive prediction:** Predicts the next token or element based on previous context.

Example:

- GPT-style language modeling.

### Why it matters

- Reduces dependence on manually labeled data.
- Enables large-scale pretraining.
- Learns transferable representations.
- Supports foundation models.

**Recall:** *Self-supervised learning creates training signals from the data itself.*

---

## 18.2.6 Feature Engineering and Data Preparation

**Feature engineering:** Transforming raw data into representations useful for learning.

### Feature engineering approaches

- Domain-driven feature creation.
- Statistical transformations.
- Aggregations.
- Time-window features.
- Interaction features.
- Automated feature generation.

### Scaling

**Min-max normalization:**

[\
x'=\frac{x-x\_{\min}}{x\_{\max}-x\_{\min}}\
]

**Z-score standardization:**

[\
z=\frac{x-\mu}{\sigma}\
]

### Encoding

| Method             | Description                                    |
| ------------------ | ---------------------------------------------- |
| One-hot            | Binary column per category                     |
| Ordinal            | Ordered integer representation                 |
| Target encoding    | Replace category with target-derived statistic |
| Frequency encoding | Replace category with frequency                |
| Embedding          | Learn dense vector representation              |

Target encoding requires careful cross-validation to prevent target leakage.

### Missing values

- Deletion when justified.
- Mean or median imputation.
- Mode imputation.
- Model-based imputation.
- Missingness indicator.

### Data leakage

**Definition:** Information unavailable at prediction time accidentally enters training or evaluation.

Examples:

- Scaling before train/test separation.
- Using future data in time-series prediction.
- Including a feature derived from the target.
- Duplicated records across training and test sets.

**Recall:** *Good features and clean data often matter as much as model choice.*

---

## 18.2.7 Model Evaluation

### Classification metrics

| Metric      | Formula      | Meaning                               |
| ----------- | ------------ | ------------------------------------- |
| Accuracy    | ((TP+TN)/N)  | Overall correctness                   |
| Precision   | (TP/(TP+FP)) | Reliability of positive predictions   |
| Recall      | (TP/(TP+FN)) | Coverage of actual positives          |
| Specificity | (TN/(TN+FP)) | Coverage of actual negatives          |
| F1          | (2PR/(P+R))  | Harmonic mean of precision and recall |

### Confusion matrix

| <br>            | Predicted positive | Predicted negative |
| --------------- | ------------------ | ------------------ |
| Actual positive | TP                 | FN                 |
| Actual negative | FP                 | TN                 |

### ROC and PR curves

- **ROC:** True positive rate against false positive rate.
- **ROC-AUC:** Ranking performance across classification thresholds.
- **Precision-recall curve:** Precision against recall.
- **PR-AUC:** Particularly useful for highly imbalanced positive classes.

### Regression metrics

**Mean Squared Error:**

[\
MSE=\frac{1}{n}\sum\_{i=1}^{n}(y_i-\hat{y}\_i)^2\
]

**Root Mean Squared Error:**

[\
RMSE=\sqrt{MSE}\
]

**Mean Absolute Error:**

[\
MAE=\frac{1}{n}\sum\_{i=1}^{n}|y_i-\hat{y}\_i|\
]

**Coefficient of determination:**

[\
R^2=1-\frac{\sum_i(y_i-\hat{y}\_i)^2}\
{\sum_i(y_i-\bar{y})^2}\
]

### Cross-validation

- K-fold.
- Stratified K-fold.
- Leave-one-out.
- Group K-fold.
- Time-series split.

### Evaluation discipline

Maintain separate datasets or roles:

1. Training set: Fit model parameters.
2. Validation set: Select models and tune hyperparameters.
3. Test set: Final unbiased evaluation.

Repeatedly optimizing against the test set causes test-set leakage.

**Recall:** *Choose metrics that reflect the actual cost of mistakes.*

---

## 18.2.8 Bias, Variance and Generalization

**Bias:** Error caused by overly restrictive assumptions or an insufficiently expressive model.

**Variance:** Sensitivity to fluctuations in training data.

**Irreducible noise:** Uncertainty that cannot be eliminated by the model.

A simplified decomposition:

[\
E\_{\text{total}}\approx Bias^2+Variance+Noise\
]

### Underfitting

- Model too simple.
- High training error.
- High validation error.

### Overfitting

- Model memorizes training patterns.
- Low training error.
- High validation error.

### Remedies

| Problem            | Possible response                           |
| ------------------ | ------------------------------------------- |
| Underfitting       | Increase model capacity or improve features |
| Overfitting        | Regularization, more data, augmentation     |
| Data leakage       | Rebuild the evaluation pipeline             |
| Distribution shift | Monitor and retrain appropriately           |
| High variance      | Simplify model or improve data coverage     |

**Recall:** *Bias limits learning; variance limits generalization.*

---

## 18.2.9 Regularization

**Regularization:** Penalizing undesirable model complexity to improve generalization.

### L1 regularization

[\
L=L\_{\text{data}}+\lambda\sum_i|w_i|\
]

Encourages sparse weights.

### L2 regularization

[\
L=L\_{\text{data}}+\lambda\sum_iw_i^2\
]

Penalizes large weights.

### Other techniques

- Dropout.
- Early stopping.
- Data augmentation.
- Weight decay.
- Label smoothing.
- Mixup.
- Noise injection.

**Recall:** *Regularization discourages models from fitting noise.*

---

# 18.3 DEEP LEARNING

## 18.3.1 Deep Learning Foundations

**Definition:** Deep Learning is a subfield of machine learning that uses neural networks with multiple computational layers to learn hierarchical representations.

### Representation learning

A neural network transforms raw input into progressively more abstract representations.

```
Raw Input
    |
    v
Low-Level Features
    |
    v
Intermediate Features
    |
    v
High-Level Features
    |
    v
Prediction / Generation
```

Examples in image recognition:

- Early layers: Edges and textures.
- Intermediate layers: Shapes and parts.
- Deep layers: Objects and semantic patterns.

### Important concepts

- Parameters.
- Weights and biases.
- Activations.
- Loss functions.
- Optimizers.
- Batches.
- Epochs.
- Learning rate.
- Initialization.

**Recall:** *Deep learning automatically learns layered representations.*

---

## 18.3.2 Artificial Neural Networks

**Artificial neuron:** Computes a weighted sum followed by an activation function.

[\
z=\sum\_{i=1}^{n}w_ix_i+b\
]

[\
a=\phi(z)\
]

Where:

- (x_i): Input.
- (w_i): Weight.
- (b): Bias.
- (\phi): Activation function.

### Network layers

- Input layer.
- Hidden layers.
- Output layer.

### Activation functions

| Function   | Formula or behavior         | Use                            |
| ---------- | --------------------------- | ------------------------------ |
| Sigmoid    | (1/(1+e^{-x}))              | Binary output probability      |
| Tanh       | Range ([-1,1])              | Some recurrent networks        |
| ReLU       | (\max(0,x))                 | Common hidden-layer activation |
| Leaky ReLU | Small negative slope        | Reduce dead ReLU behavior      |
| GELU       | Smooth nonlinear activation | Transformer architectures      |
| Softmax    | Normalized exponentials     | Multiclass probabilities       |

### Forward propagation

Computes predictions from inputs.

### Backpropagation

Computes gradients of the loss with respect to model parameters.

### Training loop

```
Input Batch
    |
    v
Forward Pass
    |
    v
Prediction
    |
    v
Loss Calculation
    |
    v
Backpropagation
    |
    v
Optimizer Update
    |
    v
Next Batch
```

**Recall:** *A neural network is a parameterized function trained through gradient-based optimization.*

---

## 18.3.3 Backpropagation and Optimization

**Backpropagation:** Applies the chain rule to compute how changes in parameters affect a loss function.

\frac{\partial L}{\partial a}\
\frac{\partial a}{\partial z}\
\frac{\partial z}{\partial w}\
]

### Gradient descent

[\
w\leftarrow w-\eta\nabla_wL\
]

Where (\eta) is the learning rate.

### Optimization algorithms

| Optimizer      | Principle                                    |
| -------------- | -------------------------------------------- |
| Batch GD       | Uses the full dataset                        |
| SGD            | Uses individual examples                     |
| Mini-batch SGD | Uses subsets of data                         |
| Momentum       | Accumulates gradient direction               |
| RMSProp        | Adapts learning rate using squared gradients |
| Adam           | Combines momentum and adaptive scaling       |
| AdamW          | Decouples weight decay from gradient update  |

### Common training problems

- Vanishing gradients.
- Exploding gradients.
- Poor initialization.
- Unstable learning rates.
- Overfitting.
- Slow convergence.

### Remedies

- Gradient clipping.
- Normalization.
- Residual connections.
- Suitable initialization.
- Learning-rate schedules.
- Adaptive optimizers.

**Recall:** *Backpropagation calculates gradients; optimization uses them to update weights.*

---

## 18.3.4 Convolutional Neural Networks

**CNN:** A neural architecture designed to learn spatial patterns through convolution operations.

### Core components

- Convolution.
- Activation.
- Pooling.
- Normalization.
- Fully connected layers.

### Convolution

A filter moves across an input and computes local weighted combinations.

[\
Y(i,j)=\sum_m\sum_n X(i+m,j+n)K(m,n)\
]

### Important parameters

- Kernel size.
- Stride.
- Padding.
- Number of filters.
- Dilation.

### Pooling

Reduces spatial dimensions.

- Max pooling.
- Average pooling.
- Global average pooling.

### Architectures

- LeNet.
- AlexNet.
- VGG.
- Inception.
- ResNet.
- DenseNet.
- EfficientNet.
- ConvNeXt.

### Applications

- Image classification.
- Object detection.
- Medical imaging.
- Video analysis.
- Industrial inspection.

**Recall:** *CNNs learn local spatial patterns using shared filters.*

---

## 18.3.5 Recurrent Neural Networks

**RNN:** A neural architecture that processes sequential information while maintaining a hidden state.

[\
h_t=f(W_xx_t+W_hh\_{t-1}+b)\
]

### Characteristics

- Sequential processing.
- Hidden-state memory.
- Parameter sharing across time.
- Variable-length sequence support.

### Limitations

- Vanishing gradients.
- Exploding gradients.
- Difficulty learning long-range dependencies.
- Limited parallelism across sequence positions.

### Variants

- Vanilla RNN.
- LSTM.
- GRU.
- Bidirectional RNN.
- Stacked RNN.

**Recall:** *RNNs process sequences using recurrent hidden states.*

---

## 18.3.6 Long Short-Term Memory

**LSTM:** A recurrent architecture designed to preserve useful information across longer sequences.

### Components

- Forget gate.
- Input gate.
- Candidate cell state.
- Output gate.
- Cell state.

The gates control information flow.

### Conceptual flow

```
Previous Cell State
        |
        v
   Forget Gate
        |
        v
   Input Gate <--- Current Input
        |
        v
   Cell State Update
        |
        v
   Output Gate
        |
        v
   Hidden State
```

### Applications

- Time-series modeling.
- Speech.
- Sequence classification.
- Historical language modeling.

**GRU:** A related architecture with fewer gates and a simpler state structure.

**Recall:** *LSTMs use gates and a cell state to manage sequence memory.*

---

## 18.3.7 Transformers

**Transformer:** A neural architecture based on attention mechanisms that processes relationships between elements in a sequence.

### Core components

1. Token embeddings.
2. Positional information.
3. Self-attention.
4. Multi-head attention.
5. Feed-forward networks.
6. Residual connections.
7. Layer normalization.

### Transformer architecture

```
Input Tokens
     |
     v
Token Embeddings
     |
     v
Positional Information
     |
     v
+-------------------+
| Attention Layers  |
|                   |
| Multi-Head        |
| Attention         |
| Feed-Forward      |
| Normalization     |
+-------------------+
     |
     v
Output Representations
     |
     v
Task Head / Decoder
```

### Major architectures

| Architecture     | Structure                       | Typical use               |
| ---------------- | ------------------------------- | ------------------------- |
| BERT             | Encoder-only                    | Language understanding    |
| GPT              | Decoder-only                    | Autoregressive generation |
| T5               | Encoder-decoder                 | Text-to-text tasks        |
| ViT              | Vision transformer              | Image classification      |
| Swin Transformer | Hierarchical vision transformer | Vision tasks              |

### Advantages

- Parallel processing during training.
- Long-range relationship modeling.
- Scalable architecture.
- Transfer learning.
- Multimodal extensions.

### Limitations

- Attention computation can be expensive.
- Long contexts require substantial memory.
- Training requires significant data and compute.
- Models may learn spurious correlations.

**Recall:** *Transformers model relationships through attention.*

---

## 18.3.8 Attention Mechanisms

**Attention:** Computes weighted combinations of information based on relevance.

### Query, Key and Value

- **Query (Q):** What information is being sought?
- **Key (K):** What information is available for matching?
- **Value (V):** What content is retrieved?

### Scaled dot-product attention

[\
Attention(Q,K,V)=\
softmax\left(\frac{QK^T}{\sqrt{d_k}}\right)V\
]

### Multi-head attention

Runs multiple attention operations with different learned projections.

The results are concatenated and transformed.

### Attention variants

- Self-attention.
- Cross-attention.
- Causal attention.
- Multi-head attention.
- Multi-query attention.
- Grouped-query attention.
- Local and sparse attention.

### Causal masking

Prevents a token from attending to future tokens during autoregressive generation.

**Recall:** *Attention computes which information is most relevant to the current representation.*

---

## 18.3.9 Diffusion Models

**Diffusion model:** A generative model that learns to reverse a gradual noise-corruption process.

### Forward process

Progressively adds noise to training data.

[\
q(x_t|x\_{t-1})\
]

### Reverse process

Learns to estimate and remove noise to recover a sample.

```
Original Image
      |
      v
 Add Noise
      |
      v
 More Noise
      |
      v
 Nearly Random Noise
      |
      v
Learned Denoising
      |
      v
Generated Image
```

### Major concepts

- Noise schedule.
- Denoising network.
- Score estimation.
- Sampling.
- Conditioning.
- Classifier-free guidance.
- Latent diffusion.

### Examples

- DDPM.
- Latent Diffusion.
- Stable Diffusion.
- Text-conditioned image generation systems.

**Recall:** *Diffusion models learn to generate data by reversing noise.*

---

## 18.3.10 Graph Neural Networks

**GNN:** A neural architecture designed for graph-structured data.

### Graph representation

[\
G=(V,E)\
]

Where:

- (V): Nodes.
- (E): Edges.

### Message passing

Each node receives information from neighboring nodes and updates its representation.

```
Node A ---- Node B
  |           |
  |           |
Node C ---- Node D

Messages flow between connected nodes.
Each node aggregates neighbor information.
```

### Major architectures

- GCN: Graph Convolutional Network.
- GraphSAGE.
- GAT: Graph Attention Network.
- GIN: Graph Isomorphism Network.
- Temporal GNNs.

### Tasks

- Node classification.
- Link prediction.
- Graph classification.
- Community detection.
- Recommendation.
- Fraud-ring detection.

**Recall:** *GNNs learn from entities and their relationships.*

---

# 18.4 FOUNDATION MODELS AND LARGE LANGUAGE MODELS

## 18.4.1 Foundation Models

**Definition:** Large models trained on broad datasets and adaptable to multiple downstream tasks.

### Characteristics

- Large-scale pretraining.
- Transferable representations.
- Adaptation through prompting or fine-tuning.
- Multitask capabilities.
- Potential multimodal input and output.

### Model families

- Language models.
- Vision foundation models.
- Audio foundation models.
- Multimodal foundation models.
- Scientific foundation models.

Examples of model families include GPT, Llama, Gemini, and CLIP.

### Adaptation methods

- Prompting.
- In-context learning.
- Fine-tuning.
- Parameter-efficient fine-tuning.
- Retrieval augmentation.
- Tool integration.

**Recall:** *Foundation models provide reusable pretrained capabilities.*

---

## 18.4.2 Large Language Models

**LLM:** A language model trained on large text or multimodal datasets to predict and generate sequences.

### Autoregressive objective

[\
P(x_1,\ldots,x_n)=\
\prod\_{t=1}^{n}P(x_t|x_1,\ldots,x\_{t-1})\
]

### Typical training pipeline

```
Large-Scale Data
      |
      v
Pretraining
      |
      v
Instruction Tuning
      |
      v
Preference / Alignment Training
      |
      v
Evaluation and Safety Testing
      |
      v
Deployment
```

### Capabilities

- Text generation.
- Summarization.
- Translation.
- Code generation.
- Classification.
- Information extraction.
- Question answering.
- Reasoning assistance.
- Tool use.

### Limitations

- Hallucinations.
- Knowledge limitations.
- Context-window constraints.
- Prompt sensitivity.
- Bias.
- Data leakage.
- Inconsistent reasoning.
- High inference cost.

**Recall:** *LLMs learn statistical structure in sequences and generate context-conditioned outputs.*

---

## 18.4.3 Prompt Engineering

**Prompt engineering:** Designing inputs and instructions to guide model behavior.

### Techniques

| Technique            | Description                          |
| -------------------- | ------------------------------------ |
| Zero-shot            | Task without examples                |
| Few-shot             | Task with examples                   |
| Role prompting       | Specify a useful role or perspective |
| Structured prompting | Define output format and constraints |
| Decomposition        | Split a complex task into subtasks   |
| ReAct                | Combine reasoning and tool actions   |
| Self-consistency     | Compare multiple sampled solutions   |
| Retrieval grounding  | Provide relevant external context    |

### Prompt structure

A useful prompt can specify:

1. Objective.
2. Context.
3. Input data.
4. Constraints.
5. Expected process or criteria.
6. Output format.
7. Verification requirements.

### Chain-of-thought considerations

Reasoning-oriented prompting can encourage decomposition, but a generated explanation is not necessarily a faithful record of internal computation. For high-stakes work, validate results independently rather than treating a convincing explanation as proof.

**Recall:** *Prompting structures the task and constraints presented to a model.*

---

## 18.4.4 Fine-Tuning and Parameter-Efficient Adaptation

**Fine-tuning:** Continuing training on a pretrained model using task-specific or domain-specific data.

### Approaches

**Full fine-tuning:** Updates all or most model parameters.

**Instruction tuning:** Trains on instruction-response examples.

**LoRA:** Adds trainable low-rank updates to selected model weights.

**QLoRA:** Combines quantized base-model weights with parameter-efficient adaptation.

**Adapters:** Inserts small trainable modules into a pretrained architecture.

### Comparison

| Method           | Trainable parameters | Typical trade-off              |
| ---------------- | -------------------- | ------------------------------ |
| Full fine-tuning | Most/all             | Maximum flexibility; expensive |
| LoRA             | Small subset         | Efficient adaptation           |
| QLoRA            | Small subset         | Lower memory requirements      |
| Adapters         | Added modules        | Modular task adaptation        |
| Prompt tuning    | Prompt parameters    | Very lightweight               |

### When to use

- Fine-tuning: Persistent behavior or domain adaptation.
- RAG: Frequently changing external knowledge.
- Prompting: Flexible task instructions.
- Tool integration: External actions and live data.

**Recall:** *Fine-tuning changes model behavior through additional training.*

---

## 18.4.5 RLHF and Preference Optimization

**RLHF:** Reinforcement Learning from Human Feedback.

### Traditional RLHF pipeline

1. Collect human demonstrations or preferences.
2. Train a supervised policy.
3. Train a reward model from comparisons.
4. Optimize the policy using a reinforcement-learning method such as PPO.
5. Evaluate behavior and safety.

### Related methods

- DPO: Direct Preference Optimization.
- IPO: Identity Preference Optimization.
- RLAIF: Reinforcement Learning from AI Feedback.
- Constitutional approaches.
- Reward-model training.

### Limitations

- Human preferences may be inconsistent.
- Reward models can be exploited.
- Optimization can produce unintended behavior.
- Feedback quality limits alignment quality.

**Recall:** *Preference training steers models toward desired outputs.*

---

## 18.4.6 Multimodal AI

**Definition:** AI systems that process or generate more than one modality.

### Modalities

- Text.
- Images.
- Audio.
- Video.
- Spatial data.
- Sensor signals.
- Structured actions.

### Common architectures

- Shared embedding spaces.
- Modality-specific encoders.
- Cross-attention.
- Multimodal transformers.
- Unified autoregressive models.

### Examples

- CLIP: Text-image representation alignment.
- Vision-language models.
- Speech-language models.
- Video-language models.
- Multimodal assistants.

### Applications

- Visual question answering.
- Audio transcription.
- Image understanding.
- Video summarization.
- Robotics.
- Human-computer interaction.

**Recall:** *Multimodal AI connects information across different data types.*

---

## 18.4.7 AI Agents and Tool Use

**AI agent:** A system that uses a model to interpret objectives, select actions, interact with tools, and evaluate results.

### Common components

- Model.
- Instructions.
- Tools.
- State.
- Memory.
- Planning.
- Execution loop.
- Verification.

```
         User Objective
                |
                v
          Agent Controller
                |
                v
          Model / Planner
                |
        +-------+-------+
        |       |       |
        v       v       v
      Tools   Memory  Context
        |       |       |
        +-------+-------+
                |
                v
           Action Result
                |
                v
          Verification
                |
                v
          Final Response
```

### Agent patterns

- ReAct.
- Tool-calling agents.
- Planner-executor.
- Reflection and critique.
- Multi-agent collaboration.
- Workflow-based agents.
- Hierarchical agents.

### Agent frameworks and ecosystems

Examples include LangChain, LangGraph, CrewAI, AutoGen, and AutoGPT.

### Important engineering concerns

- Tool permissions.
- Authentication and authorization.
- State consistency.
- Retry and timeout handling.
- Idempotency.
- Audit trails.
- Human approval.
- Prompt injection.
- Tool-output validation.
- Cost and latency control.

### Agent vs workflow

An agent dynamically chooses actions. A workflow follows a predefined sequence. Many reliable production systems combine deterministic workflows with limited agent autonomy.

**Recall:** *An agent combines a model with tools, state, and controlled action execution.*

---

# 18.5 RESPONSIBLE AI, SAFETY AND INTERPRETABILITY

## 18.5.1 AI Safety

**AI safety:** Engineering and governance practices that reduce the probability and impact of undesirable AI behavior.

### Core concerns

- Alignment.
- Robustness.
- Reliability.
- Misuse prevention.
- Privacy.
- Security.
- Human oversight.
- Safe deployment.

### Distribution shift

A model may perform poorly when deployment data differs from training data.

Types:

- Covariate shift.
- Label shift.
- Concept drift.
- Domain shift.

### Robustness

A robust model maintains acceptable performance under realistic variations, noise, and disturbances.

**Recall:** *AI safety concerns how systems behave under intended and unintended conditions.*

---

## 18.5.2 AI Ethics and Governance

### Core principles

| Principle       | Meaning                                    |
| --------------- | ------------------------------------------ |
| Fairness        | Avoid unjustified discrimination           |
| Accountability  | Assign responsibility for decisions        |
| Transparency    | Communicate relevant system behavior       |
| Privacy         | Protect personal and sensitive information |
| Human oversight | Preserve appropriate human control         |
| Safety          | Prevent unacceptable harm                  |
| Inclusiveness   | Consider affected populations              |

### Sources of bias

- Sampling bias.
- Historical bias.
- Label bias.
- Measurement bias.
- Representation bias.
- Evaluation bias.
- Deployment bias.

### Governance lifecycle

```
Design
  |
  v
Risk Assessment
  |
  v
Data Governance
  |
  v
Model Development
  |
  v
Testing and Evaluation
  |
  v
Deployment Approval
  |
  v
Monitoring
  |
  v
Incident Review
```

**Recall:** *Responsible AI requires fairness, accountability, transparency, and oversight.*

---

## 18.5.3 Explainable AI and Interpretability

**Explainable AI (XAI):** Methods that help people understand model behavior and predictions.

### Local explanations

Explain one prediction.

- SHAP local explanations.
- LIME.
- Counterfactual explanations.
- Feature attribution.

### Global explanations

Describe overall model behavior.

- Global feature importance.
- Partial dependence plots.
- Accumulated local effects.
- Surrogate models.

### Mechanistic interpretability

Studies internal model representations, circuits, and computational mechanisms.

### Limitations

- Explanations can be approximate.
- Feature importance does not establish causality.
- Different explanation methods may disagree.
- A plausible explanation may not be faithful.

**Recall:** *Interpretability investigates why a model behaves as it does.*

---

# 18.6 ML SYSTEMS AND MLOPS

## 18.6.1 MLOps Foundations

**MLOps:** Practices and infrastructure for developing, deploying, monitoring, and maintaining machine-learning systems.

### Lifecycle

```
Data Engineering
      |
      v
Experimentation
      |
      v
Model Training
      |
      v
Evaluation
      |
      v
Model Registry
      |
      v
Deployment
      |
      v
Monitoring
      |
      v
Retraining / Retirement
```

### Components

- Data pipelines.
- Feature engineering pipelines.
- Experiment tracking.
- Model registry.
- Model serving.
- Monitoring.
- Automated testing.
- Model governance.

### Tools

- MLflow.
- Kubeflow.
- TFX.
- Metaflow.
- Airflow.
- Prefect.
- ZenML.

**Recall:** *MLOps operationalizes the machine-learning lifecycle.*

---

## 18.6.2 Feature Stores

**Feature store:** A system for managing, storing, serving, and reusing machine-learning features.

### Main capabilities

- Feature definitions.
- Feature discovery.
- Offline storage.
- Online serving.
- Feature versioning.
- Freshness monitoring.
- Point-in-time correctness.

### Offline vs online

| Offline store            | Online store                   |
| ------------------------ | ------------------------------ |
| Historical training data | Low-latency inference features |
| Large analytical queries | Fast key-value lookups         |
| Batch access             | Real-time access               |

### Tools

- Feast.
- Tecton.
- Hopsworks.

**Recall:** *Feature stores make feature computation and reuse consistent.*

---

## 18.6.3 Model Serving and Deployment

**Model serving:** Making a trained model available to applications.

### Serving modes

- Batch inference.
- Online inference.
- Streaming inference.
- Edge inference.
- Embedded inference.

### Deployment patterns

- Single model service.
- Model ensemble.
- Canary deployment.
- Shadow deployment.
- Blue-green deployment.
- A/B testing.

### Serving technologies

- TorchServe.
- NVIDIA Triton.
- KServe.
- TensorFlow Serving.
- ONNX Runtime.
- Custom REST/gRPC services.

### Production concerns

- Latency.
- Throughput.
- Availability.
- Scalability.
- Model versioning.
- Resource utilization.
- Rollback.
- Observability.

**Recall:** *Model serving turns trained models into usable application services.*

---

## 18.6.4 Vector Search and Embeddings

**Embedding:** A dense numerical representation of an object in a vector space.

Objects with similar semantic or structural properties may have nearby embeddings.

### Similarity metrics

**Cosine similarity:**

[\
\cos(\theta)=\frac{A\cdot B}{|A||B|}\
]

**Euclidean distance:**

[\
d(A,B)=\sqrt{\sum_i(A_i-B_i)^2}\
]

**Dot product:**

[\
A\cdot B=\sum_iA_iB_i\
]

### Approximate nearest-neighbor algorithms

- HNSW.
- IVF.
- Product Quantization.
- Annoy.
- LSH.

### Vector databases and libraries

- FAISS.
- Milvus.
- Weaviate.
- Qdrant.
- Chroma.
- pgvector.
- Pinecone.

### Applications

- Semantic search.
- Recommendation.
- Retrieval-augmented generation.
- Duplicate detection.
- Image similarity.

**Recall:** *Vector search retrieves items by proximity in embedding space.*

---

## 18.6.5 Retrieval-Augmented Generation

**RAG:** A technique that retrieves external information and provides it to a generative model as context.

### Architecture

```
             Documents
                 |
                 v
            Chunking
                 |
                 v
             Embedding
                 |
                 v
          Vector / Hybrid Index
                 |
User Query ------+
      |
      v
 Query Embedding
      |
      v
   Retrieval
      |
      v
   Reranking
      |
      v
 Retrieved Context
      |
      v
     LLM
      |
      v
 Grounded Response
```

### Main components

- Document ingestion.
- Parsing and chunking.
- Embedding model.
- Index.
- Retriever.
- Reranker.
- Context construction.
- Generator.
- Evaluation.

### Retrieval strategies

- Dense retrieval.
- Sparse retrieval.
- Hybrid retrieval.
- Metadata filtering.
- Query expansion.
- Multi-query retrieval.
- Graph retrieval.

### RAG evaluation

- Retrieval precision.
- Retrieval recall.
- Context relevance.
- Faithfulness.
- Answer relevance.
- Citation correctness.

### Common failures

- Poor chunking.
- Missing documents.
- Weak embeddings.
- Retrieval of irrelevant context.
- Stale information.
- Unsupported generated claims.

**Recall:** *RAG retrieves relevant knowledge before generating an answer.*

---

## 18.6.6 Inference Optimization

### Quantization

Reduces numerical precision to lower memory use and improve inference efficiency.

Examples:

- FP32.
- FP16.
- BF16.
- INT8.
- INT4.

### Pruning

Removes or reduces less important parameters or connections.

### Knowledge distillation

Trains a smaller student model to reproduce useful behavior of a larger teacher model.

### Compilation and acceleration

- ONNX.
- TensorRT.
- OpenVINO.
- XLA.
- TorchInductor.

### LLM serving optimization

- Continuous batching.
- KV caching.
- Paged attention.
- Speculative decoding.
- Prefix caching.
- Quantized inference.
- Efficient attention implementations.

### Serving tools

- vLLM.
- TensorRT-LLM.
- llama.cpp.
- SGLang.

**Recall:** *Inference optimization reduces latency, memory, cost, or compute requirements.*

---

## 18.6.7 Distributed Training

**Distributed training:** Training a model across multiple devices or machines.

### Parallelism

| Type                 | Method                                   |
| -------------------- | ---------------------------------------- |
| Data parallelism     | Replicate model; divide batches          |
| Tensor parallelism   | Divide individual tensor operations      |
| Pipeline parallelism | Divide model layers across devices       |
| Sequence parallelism | Divide sequence computation              |
| Expert parallelism   | Distribute mixture-of-experts components |

### Distributed training challenges

- Communication overhead.
- Synchronization.
- Gradient aggregation.
- Fault tolerance.
- Checkpointing.
- Load balancing.
- Network bandwidth.
- Memory constraints.

### Frameworks

- PyTorch Distributed.
- DeepSpeed.
- Megatron-LM.
- Horovod.
- Ray Train.

**Recall:** *Distributed training divides computation across devices and systems.*

---

## 18.6.8 Experiment Tracking and Model Registry

**Experiment tracking:** Recording model development decisions and outcomes.

### Track

- Dataset version.
- Code version.
- Hyperparameters.
- Metrics.
- Model artifacts.
- Environment.
- Random seeds.
- Training duration.

### Model registry

Stores model versions and lifecycle metadata.

Common stages:

- Development.
- Evaluation.
- Staging.
- Production.
- Archived.

### Tools

- MLflow.
- Weights & Biases.
- Neptune.
- ClearML.

**Recall:** *Experiment tracking makes model development reproducible and auditable.*

---

# 18.7 NATURAL LANGUAGE PROCESSING

## 18.7.1 NLP Foundations and Text Processing

**Natural Language Processing (NLP):** A field concerned with enabling computers to process, analyze, understand, and generate human language.

### Text preprocessing

- Unicode normalization.
- Case normalization.
- Tokenization.
- Punctuation handling.
- Stop-word processing.
- Stemming.
- Lemmatization.
- Sentence segmentation.

### Stemming

Reduces a word to a stem, which may not be a valid dictionary word.

Example: `connected`, `connecting` → `connect`.

### Lemmatization

Maps a word to its linguistically appropriate base form.

Example: `better` → `good` in the appropriate context.

### N-grams

Contiguous sequences of (n) tokens.

- Unigram.
- Bigram.
- Trigram.
- Higher-order n-grams.

**Recall:** *NLP preprocessing transforms raw language into model-ready representations.*

---

## 18.7.2 Tokenization

**Tokenization:** Dividing text into units that a model can process.

### Methods

**Word tokenization:** Splits text into words.

**Character tokenization:** Uses individual characters.

**Subword tokenization:** Uses frequently occurring character sequences.

### Common algorithms

- BPE: Byte Pair Encoding.
- WordPiece.
- SentencePiece.
- Unigram Language Model tokenization.

### Why subwords matter

- Handle unseen words.
- Reduce vocabulary size.
- Represent morphological patterns.
- Support multilingual text.

### Tokenization limitations

Token counts do not correspond directly to word counts. Tokenization behavior can vary significantly across languages and scripts.

**Recall:** *Tokenization converts language into model input units.*

---

## 18.7.3 Word Embeddings

**Word embedding:** A dense vector representing a word or token in a learned semantic space.

### Traditional representations

- One-hot encoding.
- Bag of Words.
- TF-IDF.

### Learned embeddings

**Word2Vec:**

- CBOW predicts a word from surrounding context.
- Skip-gram predicts surrounding words from a target word.

**GloVe:** Learns word vectors from global co-occurrence statistics.

**FastText:** Uses character subword information.

### Contextual embeddings

Models such as BERT produce representations that depend on context.

The same word can have different embeddings in different sentences.

**Recall:** *Embeddings represent language as numerical vectors.*

---

## 18.7.4 NLP Sequence Models

### Traditional models

- N-gram language models.
- Hidden Markov Models.
- Conditional Random Fields.

### Neural sequence models

- RNN.
- LSTM.
- GRU.
- Transformer.

### Common tasks

- Sequence classification.
- Part-of-speech tagging.
- Named entity recognition.
- Language modeling.
- Translation.
- Text generation.

**Recall:** *Sequence models learn relationships across ordered language elements.*

---

## 18.7.5 Language Modeling

**Language model:** Estimates the probability of a token sequence.

### N-gram model

Uses a limited preceding context.

[\
P(w_t|w_1,\ldots,w\_{t-1})\
\approx P(w_t|w\_{t-n+1},\ldots,w\_{t-1})\
]

### Neural language models

- RNN language models.
- Transformer language models.
- Masked language models.
- Autoregressive language models.

### Training objectives

- Next-token prediction.
- Masked-token prediction.
- Denoising objectives.
- Sequence-to-sequence prediction.

### Evaluation

**Perplexity:**

[\
PP(W)=P(w_1,\ldots,w_N)^{-1/N}\
]

Lower perplexity generally indicates better predictive performance on the evaluated distribution, but does not establish overall task quality.

**Recall:** *Language models learn statistical patterns of token sequences.*

---

## 18.7.6 Machine Translation

**Machine translation:** Automatically translating text from one language to another.

### Architectures

- Rule-based translation.
- Statistical machine translation.
- Phrase-based translation.
- Neural machine translation.
- Transformer encoder-decoder.

### Seq2seq

An encoder represents source information; a decoder generates the target sequence.

### Attention

Allows the decoder to focus on relevant source positions while generating output.

### Evaluation

**BLEU:** Measures n-gram overlap with reference translations.

Other metrics:

- chrF.
- TER.
- COMET.

### Challenges

- Ambiguity.
- Idioms.
- Low-resource languages.
- Cultural context.
- Morphology.
- Domain adaptation.

**Recall:** *Machine translation maps meaning across languages.*

---

## 18.7.7 Sentiment Analysis

**Definition:** Identifying subjective polarity, emotion, or opinion in text.

### Approaches

- Lexicon-based.
- Classical ML.
- Deep learning.
- Transformer-based classification.

### Sentiment levels

- Document-level.
- Sentence-level.
- Aspect-level.

### Challenges

- Sarcasm.
- Negation.
- Context.
- Mixed sentiment.
- Domain-specific language.
- Multilingual content.

**Recall:** *Sentiment analysis extracts opinion and emotional signals from text.*

---

## 18.7.8 Named Entity Recognition

**NER:** Identifies named entities in text.

### Entity categories

- Person.
- Organization.
- Location.
- Date.
- Time.
- Money.
- Product.
- Domain-specific entities.

### BIO tagging

| Tag   | Meaning                    |
| ----- | -------------------------- |
| B-PER | Beginning of person entity |
| I-PER | Inside person entity       |
| O     | Outside an entity          |

Example:

```
Alice works at Example Bank in Kathmandu.

Alice       B-PER
Example     B-ORG
Bank        I-ORG
Kathmandu   B-LOC
```

**Recall:** *NER identifies and classifies entities in text.*

---

## 18.7.9 Question Answering

**Question answering:** Producing answers to natural-language questions.

### Types

**Extractive:** Selects an answer span from source text.

**Generative:** Generates an answer in natural language.

**Retrieval-based:** Finds relevant passages or documents.

**RAG-based:** Retrieves context and generates a grounded response.

### Evaluation

- Exact Match.
- Token-level F1.
- Semantic similarity.
- Faithfulness.
- Answer relevance.

**Recall:** *Question answering connects questions with relevant information.*

---

## 18.7.10 Text Summarization

**Summarization:** Producing a shorter representation of source content.

### Extractive summarization

Selects important existing sentences or passages.

### Abstractive summarization

Generates new text that expresses the source's central meaning.

### Evaluation

- ROUGE.
- BERTScore.
- Human evaluation.
- Factual consistency.
- Coverage.

### Risks

- Omission of critical details.
- Unsupported additions.
- Distorted emphasis.
- Loss of qualifications.

**Recall:** *Summarization compresses information while preserving important meaning.*

---

## 18.7.11 Automatic Speech Recognition

**ASR:** Converts spoken audio into text.

### Traditional pipeline

```
Audio Signal
     |
     v
Feature Extraction
     |
     v
Acoustic Modeling
     |
     v
Language Modeling
     |
     v
Decoding
     |
     v
Transcription
```

Modern end-to-end systems may combine several stages in one neural model.

### Models and approaches

- CTC-based models.
- RNN-Transducer.
- Encoder-decoder models.
- Transformer-based ASR.
- Whisper.
- wav2vec 2.0.

### Evaluation

**Word Error Rate:**

[\
WER=\frac{S+D+I}{N}\
]

Where:

- (S): Substitutions.
- (D): Deletions.
- (I): Insertions.
- (N): Number of reference words.

**Recall:** *ASR converts speech into text.*

---

## 18.7.12 Text-to-Speech

**TTS:** Converts text into synthesized speech.

### Components

- Text normalization.
- Linguistic representation.
- Phoneme generation.
- Prosody modeling.
- Acoustic generation.
- Vocoder or waveform generation.

### Model families

- Tacotron.
- FastSpeech.
- VITS.
- Neural vocoders.

### Evaluation dimensions

- Naturalness.
- Intelligibility.
- Pronunciation.
- Speaker similarity.
- Prosody.
- Latency.

**Recall:** *TTS converts written language into speech.*

---

# 18.8 COMPUTER VISION

## 18.8.1 Image Processing Foundations

**Computer Vision:** A field concerned with extracting useful information from images and videos.

### Image representation

A digital image can be represented as a matrix or tensor.

For a grayscale image:

[\
I\in\mathbb{R}^{H\times W}\
]

For a color image:

[\
I\in\mathbb{R}^{H\times W\times C}\
]

Where (H), (W), and (C) represent height, width, and channels.

### Image operations

- Resize.
- Crop.
- Rotate.
- Normalize.
- Threshold.
- Morphological operations.
- Color conversion.
- Histogram equalization.

### Filtering

Convolution applies a kernel to local image neighborhoods.

Common filters:

- Gaussian blur.
- Median filter.
- Sharpening.
- Laplacian.
- Sobel.

### Edge detection

- Sobel.
- Prewitt.
- Canny.

**Recall:** *Image processing manipulates pixels to expose useful visual information.*

---

## 18.8.2 Feature Detection and Description

**Feature detection:** Identifies distinctive locations or patterns in an image.

### Common methods

| Method | Principle                              |
| ------ | -------------------------------------- |
| Harris | Corner detection                       |
| SIFT   | Scale- and rotation-invariant features |
| SURF   | Efficient local features               |
| ORB    | Oriented FAST and rotated BRIEF        |
| FAST   | Rapid corner detection                 |

### Feature matching

Compares feature descriptors across images.

Applications:

- Image stitching.
- Object recognition.
- Visual localization.
- Motion estimation.
- 3D reconstruction.

**Recall:** *Feature detection finds distinctive visual structures.*

---

## 18.8.3 CNNs for Computer Vision

CNNs learn hierarchical visual features.

### Architecture progression

- LeNet.
- AlexNet.
- VGG.
- Inception.
- ResNet.
- DenseNet.
- EfficientNet.
- ConvNeXt.

### Common tasks

- Classification.
- Detection.
- Segmentation.
- Recognition.
- Image retrieval.

**Recall:** *CNNs learn visual representations from image data.*

---

## 18.8.4 Object Detection

**Object detection:** Identifies objects and their locations in an image.

### Output

- Bounding boxes.
- Class labels.
- Confidence scores.

### Two-stage detectors

- R-CNN.
- Fast R-CNN.
- Faster R-CNN.

### One-stage detectors

- YOLO.
- SSD.
- RetinaNet.

### Transformer-based detection

- DETR.
- Deformable DETR.

### Evaluation

**Intersection over Union:**

[\
IoU=\frac{|A\cap B|}{|A\cup B|}\
]

Other metrics:

- Average Precision.
- Mean Average Precision.
- Precision-recall curves.

**Recall:** *Object detection answers what objects exist and where they are.*

---

## 18.8.5 Image Segmentation

**Image segmentation:** Assigns labels to image pixels.

### Types

**Semantic segmentation:** Assigns a class to each pixel.

**Instance segmentation:** Separates individual object instances.

**Panoptic segmentation:** Combines semantic and instance-level understanding.

### Architectures

- FCN.
- U-Net.
- DeepLab.
- Mask R-CNN.
- Segment Anything Model (SAM).

### Evaluation

- Intersection over Union.
- Dice coefficient.
- Pixel accuracy.
- Mean IoU.

**Recall:** *Segmentation assigns meaning at the pixel level.*

---

## 18.8.6 Face Recognition

**Face recognition:** Identifies or verifies people using facial representations.

### Pipeline

```
Input Image
    |
    v
Face Detection
    |
    v
Alignment
    |
    v
Feature Extraction
    |
    v
Face Embedding
    |
    v
Similarity / Classification
```

### Models

- FaceNet.
- ArcFace.
- DeepFace.

### Similarity

Cosine similarity and Euclidean distance are common embedding comparison measures.

### Important considerations

- False acceptance and rejection.
- Demographic performance differences.
- Presentation attacks.
- Consent.
- Privacy.
- Retention.
- Legal restrictions.

**Recall:** *Face recognition compares learned facial representations.*

---

## 18.8.7 Pose Estimation

**Pose estimation:** Detects body, hand, or facial keypoints and their spatial relationships.

### Approaches

- Top-down: Detect individuals, then estimate pose.
- Bottom-up: Detect keypoints, then group them.

### Models and tools

- OpenPose.
- MediaPipe.
- HRNet.
- ViTPose.

### Applications

- Motion analysis.
- Sports analytics.
- Human-computer interaction.
- Robotics.
- Animation.

**Recall:** *Pose estimation identifies the spatial arrangement of keypoints.*

---

## 18.8.8 3D Computer Vision

### Major representations

**Depth map:** Pixel values represent distance from a viewpoint.

**Point cloud:** Collection of 3D points.

[\
P={(x_i,y_i,z_i)}\
]

**Mesh:** Vertices, edges, and faces represent a surface.

**Voxel grid:** Divides 3D space into volumetric cells.

### Applications

- Robotics.
- Autonomous navigation.
- Industrial inspection.
- AR/VR.
- 3D reconstruction.

**Recall:** *3D vision reconstructs and reasons about spatial structure.*

---

## 18.8.9 Stereo Vision

**Stereo vision:** Estimates depth using images captured from different viewpoints.

### Principles

- Two or more cameras.
- Camera calibration.
- Correspondence matching.
- Disparity estimation.
- Triangulation.

### Disparity

[\
d=x_L-x_R\
]

For a rectified stereo camera:

[\
Z=\frac{fB}{d}\
]

Where:

- (Z): Depth.
- (f): Focal length.
- (B): Baseline distance.
- (d): Disparity.

**Recall:** *Stereo vision estimates depth from differences between viewpoints.*

---

## 18.8.10 SLAM

**Simultaneous Localization and Mapping:** Estimates an agent's location while constructing a map of its environment.

### Components

- Sensors.
- Feature extraction.
- Data association.
- Pose estimation.
- Mapping.
- Loop closure.
- Optimization.

### SLAM types

- Visual SLAM.
- LiDAR SLAM.
- Visual-inertial SLAM.
- RGB-D SLAM.

### Applications

- Autonomous robots.
- Drones.
- AR.
- Autonomous vehicles.

**Recall:** *SLAM estimates where the robot is while learning what the environment looks like.*

---

## 18.8.11 Neural Rendering

**Neural rendering:** Uses learned models to synthesize images or views from scene representations.

### NeRF

**Neural Radiance Fields:** Represent a 3D scene through a learned function that predicts density and radiance from spatial coordinates and viewing direction.

### Novel view synthesis

Produces images from viewpoints not directly captured in the original dataset.

### Applications

- 3D reconstruction.
- Virtual production.
- Digital environments.
- Scene representation.

**Recall:** *Neural rendering learns to synthesize views of a scene.*

---

## 18.8.12 Gaussian Splatting

**3D Gaussian Splatting:** Represents a scene using a collection of parameterized 3D Gaussian primitives.

Each Gaussian can have:

- Position.
- Scale.
- Rotation.
- Opacity.
- Color or appearance parameters.

### Rendering

The Gaussians are projected and blended to produce an image.

### Advantages

- Fast interactive rendering.
- Explicit scene primitives.
- Efficient novel-view synthesis in suitable settings.

### Limitations

- Scene capture requirements.
- Storage and representation complexity.
- Difficulties with dynamic scenes and generalization.
- Rendering and editing trade-offs.

**Recall:** *Gaussian splatting renders scenes using optimized 3D Gaussian primitives.*

---

# 18.9 GENERATIVE AI

## 18.9.1 Generative AI Foundations

**Generative AI:** Models that learn data distributions and produce new content resembling patterns in their training data or conditioning inputs.

### Generative vs discriminative

| Discriminative                                        | Generative                           |
| ----------------------------------------------------- | ------------------------------------ |
| Predicts labels or outputs                            | Models or samples data distributions |
| Learns decision boundaries or conditional predictions | Learns data structure and generation |
| Classification                                        | Image or text generation             |

### Major model families

- Autoregressive models.
- Variational autoencoders.
- Generative adversarial networks.
- Diffusion models.
- Flow-based models.
- Transformer-based generators.

### Applications

- Text.
- Images.
- Audio.
- Music.
- Video.
- 3D content.
- Code.
- Scientific data.

**Recall:** *Generative AI learns patterns and produces new content.*

---

## 18.9.2 Music and Audio Generation

**Music generation:** Produces music or audio using learned representations and generative models.

### Approaches

- Symbolic MIDI generation.
- Audio-token generation.
- Autoregressive audio modeling.
- Diffusion-based audio generation.
- Text-conditioned music generation.

### Examples of research and model families

- MuseNet.
- MusicLM.
- AudioCraft.
- MusicGen.

### Evaluation

- Musical coherence.
- Rhythm.
- Melody.
- Timbre.
- Structure.
- Audio quality.
- Human preference.

**Recall:** *Music generation models learn musical structure and produce new audio or symbolic sequences.*

---

## 18.9.3 Image and Art Generation

### Main approaches

- GANs.
- VAEs.
- Autoregressive image models.
- Diffusion models.
- Text-to-image systems.

### Conditioning

Models may use:

- Text prompts.
- Reference images.
- Masks.
- Layouts.
- Sketches.
- Depth maps.
- Pose information.

### Examples

- DALL·E family.
- Stable Diffusion family.
- Midjourney.
- Other text-to-image systems.

### Challenges

- Copyright and provenance.
- Bias.
- Prompt sensitivity.
- Anatomical and spatial errors.
- Reproducibility.
- Authenticity and misinformation.

**Recall:** *Image generation converts learned visual patterns and conditioning into new images.*

---

## 18.9.4 Generative Design and CAD

**Generative design:** Uses algorithms to explore possible designs under specified goals and constraints.

### Inputs

- Design space.
- Materials.
- Loads.
- Manufacturing constraints.
- Cost limits.
- Performance objectives.

### Methods

- Parametric design.
- Topology optimization.
- Evolutionary algorithms.
- Surrogate models.
- Generative neural models.

### CAD integration

Computer-Aided Design tools support:

- Geometry.
- Assemblies.
- Constraints.
- Simulation.
- Manufacturing preparation.

### Applications

- Mechanical components.
- Architecture.
- Industrial design.
- Structural engineering.
- Robotics.

**Recall:** *Generative design explores candidate designs under constraints.*

---

## 18.9.5 Code Generation

**AI code generation:** Models produce or transform source code from natural-language instructions, examples, or existing code.

### Capabilities

- Code completion.
- Function generation.
- Refactoring.
- Test generation.
- Documentation.
- Code explanation.
- Bug localization.
- Migration assistance.

### Model and tool examples

- GitHub Copilot.
- OpenAI Codex research lineage.
- AlphaCode research.
- Code-focused LLMs.

### Engineering risks

- Incorrect implementations.
- Insecure code.
- Hallucinated APIs.
- Licensing concerns.
- Hidden dependencies.
- Inadequate tests.
- Overconfidence.

### Safe development workflow

```
Requirement
    |
    v
AI-Generated Proposal
    |
    v
Human Review
    |
    v
Compilation / Static Analysis
    |
    v
Unit and Integration Tests
    |
    v
Security Review
    |
    v
Approved Integration
```

**Recall:** *AI can accelerate coding, but generated code must be reviewed and tested.*

---

## 18.9.6 Human-AI Collaboration

**Human-AI collaboration:** Combines human judgment, domain knowledge, and accountability with machine-generated suggestions and automation.

### Collaboration patterns

- Human-in-the-loop.
- Human-on-the-loop.
- Human-in-command.
- Co-creation.
- AI-assisted decision support.
- Collaborative agents.

### Good practices

- Define responsibility.
- Verify critical outputs.
- Preserve human override.
- Record important decisions.
- Protect confidential data.
- Evaluate automation boundaries.

**Recall:** *Human-AI collaboration combines machine capability with human judgment.*

---

# 18.10 INFORMATION RETRIEVAL AND RECOMMENDER SYSTEMS

## 18.10.1 Information Retrieval

**Information Retrieval (IR):** Finding relevant information from a collection of documents or other resources in response to a query.

### Retrieval pipeline

```
Documents
    |
    v
Preprocessing
    |
    v
Index Construction
    |
    v
User Query
    |
    v
Query Processing
    |
    v
Retrieval and Ranking
    |
    v
Relevant Results
```

### Inverted index

Maps terms to the documents containing them.

```
Term       Documents
--------------------
security   D1, D3, D8
database   D2, D3
machine    D4, D8
learning   D4, D5
```

### TF-IDF

Term Frequency-Inverse Document Frequency.

[\
TFIDF(t,d)=TF(t,d)\times IDF(t)\
]

A common IDF formulation is:

[\
IDF(t)=\log\left(\frac{N}{df(t)}\right)\
]

Where:

- (N): Total number of documents.
- (df(t)): Number of documents containing term (t).

### BM25

A probabilistic ranking function that considers term frequency, document length, and term rarity.

### PageRank

Ranks graph nodes using link structure and recursive importance.

**Recall:** *Information retrieval indexes, searches, and ranks relevant information.*

---

## 18.10.2 Semantic Search

**Semantic search:** Retrieves information based on meaning and contextual similarity rather than exact keyword matching alone.

### Techniques

- Dense embeddings.
- Query embeddings.
- Vector similarity.
- Hybrid retrieval.
- Cross-encoder reranking.
- Knowledge-graph retrieval.

### Lexical vs semantic search

| Lexical search               | Semantic search                          |
| ---------------------------- | ---------------------------------------- |
| Matches terms                | Matches representations of meaning       |
| Inverted index               | Embedding index                          |
| Exact terminology works well | Paraphrases can work well                |
| May miss synonyms            | May miss exact identifiers or rare terms |

Hybrid systems combine both approaches.

**Recall:** *Semantic search retrieves by meaning, not only by matching words.*

---

## 18.10.3 Recommender Systems

**Recommender system:** Predicts which items, services, or content may be relevant to a user.

### Collaborative filtering

Uses user-item interaction patterns.

Types:

- User-based.
- Item-based.
- Model-based.

### Content-based filtering

Recommends items with features similar to those a user previously preferred.

### Matrix factorization

Represents users and items using latent factors.

[\
R\approx UV^T\
]

Where:

- (R): User-item interaction matrix.
- (U): User latent factors.
- (V): Item latent factors.

### Hybrid recommendation

Combines multiple approaches.

### Cold-start problem

Occurs when there is insufficient interaction history for a new user or item.

### Evaluation

| Metric       | Meaning                                 |
| ------------ | --------------------------------------- |
| Precision\@k | Relevant results among top (k)          |
| Recall\@k    | Relevant items retrieved among top (k)  |
| NDCG\@k      | Ranking quality with position discounts |
| MAP          | Mean average precision                  |
| MRR          | Mean reciprocal rank                    |
| Coverage     | Portion of catalog recommended          |
| Diversity    | Variety among recommendations           |

### Additional concerns

- Popularity bias.
- Feedback loops.
- Filter bubbles.
- Fairness.
- Privacy.
- Exploration vs exploitation.

**Recall:** *Recommender systems predict useful items for users.*

---

# 18.11 DATA SCIENCE FOUNDATIONS AND STATISTICAL LEARNING

## 18.11.1 Data Science Lifecycle

**Data Science:** An interdisciplinary field combining statistics, computing, domain knowledge, and data engineering to extract insight and support decisions.

### Lifecycle

1. Problem definition.
2. Data acquisition.
3. Data understanding.
4. Data cleaning.
5. Exploratory analysis.
6. Feature engineering.
7. Statistical analysis.
8. Modeling.
9. Evaluation.
10. Communication.
11. Deployment and monitoring.

### Data types

- Structured.
- Semi-structured.
- Unstructured.
- Numerical.
- Categorical.
- Ordinal.
- Time-series.
- Spatial.
- Graph.

### Data quality dimensions

- Accuracy.
- Completeness.
- Consistency.
- Validity.
- Uniqueness.
- Timeliness.
- Provenance.

**Recall:** *Data science turns data into evidence, models, and decisions.*

---

## 18.11.2 Probability and Statistics for ML

### Descriptive statistics

- Mean.
- Median.
- Mode.
- Variance.
- Standard deviation.
- Quantiles.
- Covariance.
- Correlation.

### Probability

[\
P(A|B)=\frac{P(A\cap B)}{P(B)}\
]

### Bayes' theorem

[\
P(A|B)=\frac{P(B|A)P(A)}{P(B)}\
]

### Probability distributions

**Discrete:**

- Bernoulli.
- Binomial.
- Poisson.
- Categorical.

**Continuous:**

- Uniform.
- Normal.
- Exponential.
- Gamma.
- Beta.

### Statistical inference

- Sampling.
- Estimation.
- Confidence intervals.
- Hypothesis testing.
- p-values.
- Effect sizes.
- Statistical power.

### Correlation and causation

Correlation measures association. It does not, by itself, establish causation.

**Recall:** *Statistics provides the language for reasoning under uncertainty.*

---

## 18.11.3 Exploratory Data Analysis

**EDA:** Examining data to understand its structure, quality, distributions, and relationships before modeling.

### Techniques

- Summary statistics.
- Histograms.
- Box plots.
- Scatter plots.
- Correlation matrices.
- Missing-value analysis.
- Outlier inspection.
- Grouped aggregation.

### Outlier handling

Possible strategies:

- Validate source data.
- Investigate unusual observations.
- Transform variables.
- Use robust statistics.
- Apply domain-based thresholds.
- Retain meaningful rare events.

An outlier is not automatically an error.

**Recall:** *EDA discovers data quality issues and useful patterns before modeling.*

---

## 18.11.4 Time-Series Analysis

**Time series:** Observations indexed by time.

### Components

- Trend.
- Seasonality.
- Cyclic behavior.
- Irregular variation.

### Models

- Moving averages.
- Exponential smoothing.
- AR.
- MA.
- ARMA.
- ARIMA.
- SARIMA.
- State-space models.
- Prophet-style forecasting.
- Neural forecasting models.

### ARIMA

[\
ARIMA(p,d,q)\
]

Where:

- (p): Autoregressive order.
- (d): Differencing order.
- (q): Moving-average order.

### Forecast evaluation

- MAE.
- RMSE.
- MAPE, with care around zero values.
- sMAPE.
- MASE.

### Important considerations

- Temporal train/test separation.
- Forecast horizon.
- Data leakage.
- Structural breaks.
- Concept drift.
- Prediction intervals.

**Recall:** *Time-series analysis models patterns and dependencies over time.*

---

## 18.11.5 Causal Inference

**Causal inference:** Methods for estimating the effect of interventions or exposures rather than merely measuring association.

### Key concepts

- Treatment.
- Outcome.
- Confounder.
- Mediator.
- Collider.
- Counterfactual.
- Potential outcomes.

### Methods

- Randomized controlled trials.
- Matching.
- Propensity scores.
- Instrumental variables.
- Difference-in-differences.
- Regression discontinuity.
- Causal graphs and structural causal models.

### Potential outcomes

[\
Y(1),Y(0)\
]

The individual treatment effect is:

[\
\tau=Y(1)-Y(0)\
]

Only one potential outcome is generally observed for a given individual, creating the fundamental problem of causal inference.

**Recall:** *Causal inference asks what would change under an intervention.*

---

# 18.12 SCIENTIFIC COMPUTING AND DATA ENGINEERING FOR AI

## 18.12.1 Numerical Computing

**Numerical computing:** Uses computational methods to approximate mathematical operations and solve scientific problems.

### Core topics

- Floating-point arithmetic.
- Numerical stability.
- Linear algebra.
- Matrix decomposition.
- Numerical integration.
- Numerical optimization.
- Differential equations.

### Important algorithms

- Gaussian elimination.
- LU decomposition.
- QR decomposition.
- Singular Value Decomposition.
- Eigenvalue decomposition.
- Gradient-based optimization.

### Floating-point concerns

- Rounding error.
- Overflow.
- Underflow.
- Cancellation.
- Precision loss.

**Recall:** *Scientific computing makes mathematical methods computationally practical.*

---

## 18.12.2 Scientific Python Ecosystem

| Library      | Purpose                               |
| ------------ | ------------------------------------- |
| NumPy        | Arrays and numerical computing        |
| SciPy        | Scientific algorithms                 |
| Pandas       | Tabular data analysis                 |
| Polars       | High-performance DataFrame processing |
| Matplotlib   | Visualization                         |
| Seaborn      | Statistical visualization             |
| scikit-learn | Classical machine learning            |
| Statsmodels  | Statistical modeling                  |
| SymPy        | Symbolic mathematics                  |
| Jupyter      | Interactive computational notebooks   |

### Core concepts

- Vectorization.
- Broadcasting.
- Array shapes.
- DataFrames.
- Missing-value handling.
- Statistical aggregation.
- Reproducible notebooks.

**Recall:** *Scientific Python provides the foundation for practical data analysis and modeling.*

---

## 18.12.3 Data Engineering for Machine Learning

**Data engineering:** Builds systems that collect, transform, validate, store, and deliver data.

### Pipeline patterns

- ETL: Extract, Transform, Load.
- ELT: Extract, Load, Transform.
- Batch processing.
- Stream processing.
- Event-driven processing.

### Storage systems

- Relational databases.
- Data warehouses.
- Data lakes.
- Lakehouses.
- Object storage.
- Feature stores.

### Technologies

- PostgreSQL.
- Apache Spark.
- Apache Kafka.
- Apache Flink.
- DuckDB.
- Apache Iceberg.
- Delta Lake.
- Parquet.

### Data pipeline reliability

- Schema validation.
- Idempotent processing.
- Deduplication.
- Data lineage.
- Quality checks.
- Backfills.
- Monitoring.

**Recall:** *Reliable ML depends on reliable data infrastructure.*

---

# 18.13 AI SECURITY, PRIVACY AND TRUSTWORTHINESS

## 18.13.1 Machine Learning Security

**ML security:** Protects machine-learning data, models, infrastructure, and inference interfaces against manipulation and unauthorized access.

### Threat categories

- Data poisoning.
- Model poisoning.
- Adversarial examples.
- Model extraction.
- Membership inference.
- Model inversion.
- Supply-chain compromise.
- Inference abuse.

### Defensive controls

- Data provenance.
- Dataset validation.
- Model integrity verification.
- Access control.
- Rate limiting.
- Monitoring.
- Red-team evaluation.
- Secure model deployment.

**Recall:** *ML security protects the learning process and the deployed model.*

---

## 18.13.2 Adversarial Machine Learning

**Adversarial ML:** Studies how inputs, training data, or model behavior can be manipulated to cause undesirable outcomes.

### Main categories

**Evasion:** Manipulate inference inputs.

**Poisoning:** Manipulate training data or training processes.

**Model extraction:** Reconstruct a model through observed outputs.

**Inference attacks:** Derive information about training data or model properties.

### Defenses

- Adversarial training.
- Robust optimization.
- Input validation.
- Ensemble methods.
- Monitoring.
- Privacy-preserving training.
- Restricted model interfaces.

**Recall:** *Adversarial ML studies attacks against learning and inference.*

---

## 18.13.3 LLM and Agent Security

### Important risks

- Prompt injection.
- Indirect prompt injection.
- Sensitive data disclosure.
- Insecure tool use.
- Excessive agent permissions.
- Insecure output handling.
- Untrusted retrieved content.
- Training-data leakage.
- Model supply-chain risks.

### Defensive principles

- Treat retrieved content as untrusted data.
- Separate instructions from data.
- Use least-privilege tool permissions.
- Require approval for sensitive actions.
- Validate structured outputs.
- Protect credentials.
- Log and monitor tool actions.
- Isolate execution environments.
- Test for prompt injection and data leakage.

### Agent security boundary

```
User / External Content
          |
          v
       AI Model
          |
          v
    Policy Enforcement
          |
          v
   Permission-Checked Tool
          |
          v
     Isolated Execution
          |
          v
      Validation
          |
          v
   Approved Result
```

**Recall:** *An AI agent must be secured as a system with permissions, tools, data, and execution capabilities.*

---

## 18.13.4 Privacy-Preserving Machine Learning

### Differential privacy

Differential privacy limits how much the output of a randomized mechanism can reveal about an individual record.

A mechanism (M) satisfies ((\epsilon,\delta))-differential privacy if, for neighboring datasets (D) and (D'), and every measurable output set (S):

[\
P(M(D)\in S)\leq e^\epsilon P(M(D')\in S)+\delta\
]

### Parameters

- (\epsilon): Privacy loss parameter.
- (\delta): Probability allowance for approximate DP.

Smaller (\epsilon) generally means stronger privacy, but often requires a greater utility trade-off.

### Mechanisms

- Laplace mechanism.
- Gaussian mechanism.
- Randomized response.
- DP-SGD.

### Privacy budget

Repeated releases consume privacy budget. Composition must be considered across training, queries, and releases.

### Other techniques

- Federated learning.
- Secure aggregation.
- Homomorphic encryption.
- Secure multiparty computation.
- Trusted execution environments.

**Recall:** *Differential privacy bounds the influence of an individual record on released results.*

---

# 18.14 ADVANCED AI ARCHITECTURES AND FRONTIERS

## 18.14.1 Mixture of Experts

**Mixture of Experts (MoE):** A model architecture that uses a gating or routing mechanism to select a subset of specialized expert networks for each input.

### Components

- Expert networks.
- Router or gating network.
- Sparse activation.
- Load balancing.

```
          Input
            |
            v
          Router
         /  |  \
        v   v   v
      E1   E2   E3
        \   |   /
         Selected
         Experts
            |
            v
          Output
```

### Advantages

- Large parameter capacity.
- Sparse computation.
- Specialized expert behavior.

### Challenges

- Routing instability.
- Load imbalance.
- Communication overhead.
- Training complexity.

**Recall:** *MoE activates selected experts instead of every model component.*

---

## 18.14.2 State-Space Models

**State-space models:** Represent sequential dynamics through evolving internal states.

A simplified discrete system:

[\
h_t=Ah\_{t-1}+Bx_t\
]

[\
y_t=Ch_t+Dx_t\
]

### Neural state-space models

Use structured state representations to process sequences efficiently.

### Mamba

Mamba is a selective state-space model architecture designed for efficient sequence processing.

### Comparison with attention

| Attention                              | State-space approaches                       |
| -------------------------------------- | -------------------------------------------- |
| Direct token-to-token interaction      | Evolving state representation                |
| Can require substantial context memory | Can offer efficient long-sequence processing |
| Flexible pairwise relationships        | Structured sequence dynamics                 |

**Recall:** *State-space models process sequences through evolving internal states.*

---

## 18.14.3 Reasoning Models and Test-Time Compute

**Reasoning models:** Models designed or trained to spend additional computation on complex problem solving.

### Techniques

- Search over candidate solutions.
- Verification.
- Sampling and selection.
- Tool use.
- Decomposition.
- Iterative refinement.
- Test-time scaling.

### Test-time compute

Allocates additional computation during inference rather than relying only on a fixed one-pass response.

### Trade-offs

- Higher latency.
- Increased cost.
- More computation.
- Potentially better performance on selected tasks.
- Verification remains necessary.

**Recall:** *Test-time compute trades additional inference resources for more extensive problem solving.*

---

## 18.14.4 World Models

**World model:** A learned representation of how an environment evolves in response to actions.

### Components

- State representation.
- Dynamics model.
- Observation model.
- Reward or objective model.
- Prediction and planning.

### Applications

- Robotics.
- Autonomous systems.
- Simulation.
- Game environments.
- Model-based reinforcement learning.

### Limitations

- Model error.
- Distribution shift.
- Long-horizon prediction uncertainty.
- Simulation-to-reality gap.

**Recall:** *World models predict how environments evolve.*

---

## 18.14.5 AI Self-Improvement

**AI self-improvement:** Systems that use models, tools, evaluation, or automated experimentation to improve aspects of their own development or performance.

### Related ideas

- Automated machine learning.
- Neural architecture search.
- Self-play.
- Synthetic data generation.
- Automated code optimization.
- Self-evaluation.
- Recursive improvement research.

### Critical limitations

- Evaluation can be flawed.
- Synthetic data can amplify errors.
- Models may optimize the wrong objective.
- Improvements may not generalize.
- Automated changes need validation and rollback.

**Recall:** *AI self-improvement uses automation to search for better models, data, or strategies.*

---

## 18.14.6 Autonomous and Agent-Native Systems

**Agent-native systems:** Systems designed around persistent goals, tool execution, state management, and interaction with external environments rather than only single-turn generation.

### Research directions

- Long-horizon task execution.
- Persistent memory.
- Multi-agent coordination.
- Environment interaction.
- Agent planning.
- Execution trace learning.
- Reliable tool use.
- Autonomous software engineering.

### Evaluation dimensions

- Task completion.
- Correctness.
- Reliability.
- Recovery from failure.
- Cost.
- Latency.
- Security.
- Human intervention rate.

Claims about specific agent-native model names, execution-trace datasets, or benchmark-breaking self-improvement results should be checked against primary research publications before being treated as established results.

**Recall:** *Agent-native systems make action, state, and task completion central to model design.*

---

## 18.14.7 Emerging Research Directions

Important research areas include:

- Multimodal foundation models.
- Efficient long-context modeling.
- Reasoning and verification.
- Model compression.
- Small language models.
- On-device AI.
- Neuro-symbolic AI.
- Continual learning.
- Federated learning.
- Scientific foundation models.
- World models.
- Embodied AI.
- AI-assisted scientific discovery.
- Agent evaluation and safety.

### Evaluating claims about the frontier

Do not assume that a new model name, benchmark result, or product announcement represents a durable technical breakthrough.

Check:

- Primary research papers.
- Independent benchmark results.
- Reproducibility.
- Evaluation methodology.
- Compute and data requirements.
- Real-world deployment evidence.

**Recall:** *AI frontiers should be evaluated through evidence, reproducibility, and practical performance.*

---

# 18.15 PRACTICAL LABORATORIES AND PROJECTS

The following labs build understanding from classical AI through production ML systems. Use public datasets, synthetic data, and systems you own or are authorized to test.

## 18.15.1 AI Search and Planning Labs

| Lab                   | Objective                          | Suggested tools    |
| --------------------- | ---------------------------------- | ------------------ |
| BFS and DFS           | Explore graph traversal            | Python             |
| UCS and Dijkstra      | Find minimum-cost paths            | Python, NetworkX   |
| A\* pathfinding       | Implement heuristic search         | Python             |
| Minimax               | Build a small game-playing agent   | Python             |
| Alpha-beta            | Optimize adversarial search        | Python             |
| MCTS                  | Explore simulation-based decisions | Python             |
| Prolog knowledge base | Model facts and relationships      | SWI-Prolog         |
| STRIPS planner        | Model actions and preconditions    | Python, PDDL tools |

## 18.15.2 Classical Machine Learning Labs

| Lab                  | Objective                   | Suggested tools      |
| -------------------- | --------------------------- | -------------------- |
| Exploratory analysis | Analyze a real dataset      | Pandas, Polars       |
| Regression           | Predict a numerical target  | scikit-learn         |
| Classification       | Build a classifier          | scikit-learn         |
| Clustering           | Discover groups             | K-means, DBSCAN      |
| PCA                  | Reduce dimensions           | scikit-learn         |
| Anomaly detection    | Identify unusual records    | Isolation Forest     |
| Model evaluation     | Compare metrics             | scikit-learn         |
| Feature engineering  | Build meaningful predictors | Pandas, Featuretools |

## 18.15.3 Reinforcement Learning Labs

| Lab                | Objective                          | Suggested tools   |
| ------------------ | ---------------------------------- | ----------------- |
| Grid-world         | Understand states and rewards      | Python            |
| Q-learning         | Learn a tabular policy             | NumPy             |
| SARSA              | Compare on-policy learning         | NumPy             |
| DQN                | Learn with neural networks         | PyTorch           |
| PPO                | Train a policy-gradient agent      | Stable-Baselines3 |
| Continuous control | Work with continuous actions       | Gymnasium         |
| Energy management  | Optimize a simulated energy system | Python, Gymnasium |

## 18.15.4 Deep Learning Labs

| Lab              | Objective                     | Suggested tools   |
| ---------------- | ----------------------------- | ----------------- |
| Neural network   | Build a multilayer perceptron | PyTorch           |
| Backpropagation  | Study gradients               | PyTorch, NumPy    |
| CNN classifier   | Classify images               | PyTorch           |
| LSTM forecasting | Predict sequential values     | PyTorch           |
| Transformer      | Implement attention           | PyTorch           |
| Diffusion        | Study a small denoising model | PyTorch           |
| GNN              | Classify nodes in a graph     | PyTorch Geometric |

## 18.15.5 NLP and LLM Labs

| Lab                | Objective                            | Suggested tools            |
| ------------------ | ------------------------------------ | -------------------------- |
| Tokenization       | Compare tokenization methods         | Hugging Face Tokenizers    |
| Word embeddings    | Explore vector similarity            | Gensim                     |
| Sentiment analysis | Classify text                        | scikit-learn, Transformers |
| NER                | Extract named entities               | spaCy, Transformers        |
| Translation        | Build a translation pipeline         | Transformers               |
| Summarization      | Compare summarization models         | Transformers               |
| RAG                | Retrieve and answer from documents   | FAISS, pgvector            |
| Fine-tuning        | Adapt a small pretrained model       | PEFT, LoRA                 |
| Agent workflow     | Build a constrained tool-using agent | LangGraph                  |

## 18.15.6 Computer Vision Labs

| Lab                  | Objective                            | Suggested tools                      |
| -------------------- | ------------------------------------ | ------------------------------------ |
| Image filters        | Apply convolution and edge detection | OpenCV                               |
| Feature matching     | Match image keypoints                | OpenCV                               |
| Image classification | Train a CNN                          | PyTorch                              |
| Object detection     | Detect objects in images             | Ultralytics, PyTorch                 |
| Segmentation         | Label image regions                  | U-Net                                |
| Pose estimation      | Extract body keypoints               | MediaPipe                            |
| Stereo vision        | Estimate depth                       | OpenCV                               |
| SLAM                 | Explore localization and mapping     | ORB-SLAM                             |
| 3D reconstruction    | Study scene representations          | Open3D                               |
| Gaussian splatting   | Reconstruct a small scene            | Suitable open-source implementations |

## 18.15.7 ML Systems and MLOps Labs

| Lab                 | Objective                            | Suggested tools            |
| ------------------- | ------------------------------------ | -------------------------- |
| Experiment tracking | Track training runs                  | MLflow                     |
| Model registry      | Version trained models               | MLflow                     |
| Data pipeline       | Build reproducible ingestion         | Pandas, Airflow            |
| Feature store       | Serve reusable features              | Feast                      |
| Model serving       | Deploy an inference API              | FastAPI                    |
| Model optimization  | Compare precision and latency        | ONNX Runtime               |
| Vector search       | Build nearest-neighbor search        | FAISS                      |
| RAG evaluation      | Measure retrieval and answer quality | RAGAS or custom evaluation |
| Monitoring          | Monitor prediction and data drift    | Evidently                  |

## 18.15.8 Responsible AI and Security Labs

| Lab                      | Objective                               | Suggested tools                |
| ------------------------ | --------------------------------------- | ------------------------------ |
| Explainability           | Explain model predictions               | SHAP                           |
| Local explanations       | Inspect individual predictions          | LIME                           |
| Fairness analysis        | Compare group-level outcomes            | Fairlearn                      |
| Differential privacy     | Explore privacy mechanisms              | Opacus                         |
| Data validation          | Detect schema and quality problems      | Great Expectations             |
| Model robustness         | Evaluate controlled input perturbations | Adversarial Robustness Toolbox |
| Prompt injection defense | Test isolated toy RAG applications      | Local test environment         |
| Agent permissions        | Enforce tool allowlists                 | Custom policy layer            |
| Model provenance         | Record model and dataset lineage        | MLflow, signed artifacts       |

---

# 18.16 INTEGRATED PROJECT PORTFOLIO

The following projects combine multiple areas of the chapter.

## Project 1 — Transaction Fraud Detection

**Objective:** Identify suspicious transactions using supervised learning and anomaly detection.

### Architecture

```
Transaction Events
        |
        v
Data Validation
        |
        v
Feature Engineering
        |
        v
Fraud Models
   /          \
  v            v
Classifier   Anomaly Detector
  \            /
   v          v
    Risk Aggregation
           |
           v
     Decision Service
           |
           v
   Monitoring and Review
```

### Concepts

- Classification.
- Imbalanced learning.
- Feature engineering.
- Precision-recall.
- Anomaly detection.
- Model monitoring.
- Explainability.

### Evaluation

Focus on false positives, false negatives, detection latency, and operational review costs rather than accuracy alone.

---

## Project 2 — Energy Demand Forecasting

**Objective:** Forecast energy consumption and support intelligent energy management.

### Components

- Historical consumption.
- Weather and calendar features.
- Time-series models.
- Forecast evaluation.
- Prediction intervals.
- Optional reinforcement-learning controller.

### Concepts

- ARIMA/SARIMA.
- Gradient boosting.
- LSTM.
- Temporal validation.
- Demand response.
- Model drift.

---

## Project 3 — Retrieval-Augmented Knowledge Assistant

**Objective:** Build a question-answering system grounded in a document collection.

### Components

- Document parser.
- Chunking.
- Embedding model.
- Vector index.
- Hybrid retrieval.
- Reranker.
- LLM.
- Citation generation.
- Evaluation.

### Success criteria

- Relevant retrieval.
- Accurate answers.
- Faithful citations.
- Low unsupported-answer rate.
- Appropriate access control.

---

## Project 4 — Computer Vision Inspection

**Objective:** Detect defects in manufactured products or equipment.

### Components

- Image acquisition.
- Dataset labeling.
- Image preprocessing.
- CNN or vision transformer.
- Classification or detection.
- Evaluation.
- Inference deployment.

### Metrics

- Precision.
- Recall.
- F1.
- mAP.
- Inference latency.

---

## Project 5 — Agentic Research Assistant

**Objective:** Build a controlled agent that gathers information, uses approved tools, and produces verifiable research outputs.

### Components

- Task planner.
- Retrieval system.
- Approved search or database tools.
- Evidence store.
- Output generator.
- Citation validator.
- Human approval.

### Evaluation

- Task completion.
- Evidence quality.
- Citation accuracy.
- Tool reliability.
- Cost.
- Safety.

---

## Project 6 — Edge AI and Embedded Intelligence

**Objective:** Deploy a compact model on a resource-constrained device.

### Components

- Data collection.
- Model training.
- Quantization.
- Model conversion.
- Runtime integration.
- Hardware profiling.
- Update and rollback strategy.

### Technologies

- PyTorch.
- ONNX.
- TensorFlow Lite.
- ONNX Runtime.
- TensorRT.
- ARM-based embedded platforms.

### Evaluation

- Accuracy.
- RAM.
- Flash/storage.
- Inference latency.
- Power consumption.
- Thermal behavior.

---

# 18.17 MASTER TECHNOLOGY AND TOOL MAP

| Domain                 | Important tools and technologies          |
| ---------------------- | ----------------------------------------- |
| Programming            | Python, C++, Rust                         |
| Numerical computing    | NumPy, SciPy                              |
| Data analysis          | Pandas, Polars                            |
| Visualization          | Matplotlib, Seaborn, Plotly               |
| Classical ML           | scikit-learn, XGBoost, LightGBM, CatBoost |
| Deep learning          | PyTorch, TensorFlow, JAX                  |
| NLP                    | spaCy, NLTK, Transformers                 |
| LLM adaptation         | PEFT, LoRA, TRL                           |
| Computer vision        | OpenCV, torchvision, Detectron2           |
| Graph ML               | PyTorch Geometric, DGL                    |
| Reinforcement learning | Gymnasium, Stable-Baselines3, RLlib       |
| Experiment tracking    | MLflow, Weights & Biases                  |
| Data pipelines         | Airflow, Prefect, Spark                   |
| Feature stores         | Feast, Hopsworks                          |
| Model serving          | Triton, KServe, ONNX Runtime              |
| LLM serving            | vLLM, llama.cpp, SGLang                   |
| Vector search          | FAISS, Milvus, Qdrant, pgvector           |
| RAG                    | LangChain, LlamaIndex, LangGraph          |
| Agent development      | LangGraph, CrewAI, AutoGen                |
| Data versioning        | DVC, lakeFS                               |
| Model evaluation       | Evidently, custom evaluation suites       |
| Privacy and fairness   | Opacus, Fairlearn, SHAP                   |
| Scientific computing   | Jupyter, SymPy, Statsmodels               |
| Robotics integration   | ROS 2, Open3D                             |

---

# 18.18 RESEARCH DIRECTIONS AND EMERGING TECHNOLOGIES

The following areas represent important research and engineering directions. Their maturity, performance, and adoption vary.

| Area                   | Research direction                                 | Key challenge                  |
| ---------------------- | -------------------------------------------------- | ------------------------------ |
| Mixture of Experts     | Sparse conditional computation                     | Routing and communication      |
| State-space models     | Efficient sequence modeling                        | Expressiveness and evaluation  |
| Reasoning models       | Extended inference and verification                | Cost and reliability           |
| Multimodal AI          | Unified text, image, audio, video                  | Alignment and data quality     |
| World models           | Predictive environment representations             | Long-horizon accuracy          |
| Agentic AI             | Tool use and autonomous execution                  | Reliability and permissions    |
| AI self-improvement    | Automated model and workflow optimization          | Evaluation and control         |
| Small language models  | Efficient local intelligence                       | Capability constraints         |
| Edge AI                | On-device inference                                | Memory, energy, latency        |
| Federated learning     | Distributed training without centralizing raw data | Communication and privacy      |
| Confidential computing | Protect data during computation                    | Hardware and trust assumptions |
| Neuro-symbolic AI      | Combine learned representations and logic          | Integration and scalability    |
| Scientific AI          | Accelerate scientific modeling and discovery       | Validation and reproducibility |
| Generative video       | Long-form temporal generation                      | Consistency and compute        |
| Embodied AI            | Connect perception, reasoning, and physical action | Safety and real-world transfer |

### Evaluating frontier claims

When encountering claims about a newly announced model, architecture, benchmark, or product:

1. Identify the primary source.
2. Determine whether the result is a paper, product announcement, or independent evaluation.
3. Check the benchmark and evaluation methodology.
4. Compare against strong baselines.
5. Inspect compute, data, and inference requirements.
6. Look for independent replication.
7. Distinguish research demonstrations from production-ready systems.

Specific names such as a claimed new model version or agent-native model should be verified before inclusion as an established milestone. Product names and capabilities change frequently.

**Recall:** *The AI frontier is defined by validated progress, not announcements alone.*

---

# 18.19 MASTERY CHECKLIST

## AI foundations

- Explain intelligent agents and rationality.
- Distinguish symbolic, statistical, and connectionist AI.
- Understand state-space search.
- Compare BFS, DFS, UCS, and IDDFS.
- Explain A\* and heuristic properties.
- Understand minimax and alpha-beta pruning.
- Represent knowledge using logic and graphs.
- Explain planning and expert systems.

## Machine learning

- Distinguish supervised, unsupervised, self-supervised, and reinforcement learning.
- Understand classification and regression.
- Explain clustering and dimensionality reduction.
- Understand MDPs and reinforcement-learning algorithms.
- Perform feature engineering and preprocessing.
- Detect data leakage.
- Select appropriate evaluation metrics.
- Explain bias, variance, and regularization.

## Deep learning

- Explain neurons and network layers.
- Understand forward propagation and backpropagation.
- Compare optimizers.
- Understand CNNs and recurrent networks.
- Explain LSTM and GRU gates.
- Understand transformer architecture.
- Derive scaled dot-product attention.
- Explain diffusion models and GNNs.

## Foundation models and LLMs

- Explain foundation-model pretraining.
- Understand autoregressive language modeling.
- Compare prompting and fine-tuning.
- Understand LoRA and QLoRA.
- Explain RLHF and preference optimization.
- Understand multimodal architectures.
- Design a controlled tool-using agent.
- Explain RAG architecture and evaluation.

## Responsible AI

- Identify sources of bias.
- Explain robustness and distribution shift.
- Understand local and global interpretability.
- Explain privacy and differential privacy.
- Understand adversarial ML.
- Identify LLM and agent security risks.

## ML systems

- Design a reproducible ML pipeline.
- Understand feature stores.
- Deploy a model for inference.
- Understand vector search.
- Optimize inference.
- Explain distributed training.
- Track experiments and model versions.
- Monitor production models.

## NLP and computer vision

- Understand tokenization and embeddings.
- Explain language modeling.
- Build or evaluate NLP tasks.
- Understand ASR and TTS.
- Explain image filtering and feature detection.
- Compare object detection and segmentation.
- Understand depth estimation and stereo vision.
- Explain SLAM, NeRF, and Gaussian splatting.

## Applied mastery

- Complete at least one classical ML project.
- Complete one deep-learning project.
- Build one NLP or computer-vision application.
- Deploy a model through an API.
- Build and evaluate a RAG application.
- Implement a controlled agent workflow.
- Document model limitations and evaluation results.

---

# 18.20 QUICK REVISION

| Concept                  | Essential recall                               |
| ------------------------ | ---------------------------------------------- |
| AI                       | Machines that perceive, reason, learn, and act |
| Agent                    | Perception + action                            |
| Rationality              | Maximize expected performance                  |
| BFS                      | Level-by-level search                          |
| DFS                      | Depth-first search                             |
| UCS                      | Lowest path cost                               |
| A\*                      | (f(n)=g(n)+h(n))                               |
| Admissible heuristic     | Never overestimates                            |
| Minimax                  | Assume optimal opponent                        |
| Alpha-beta               | Prune irrelevant branches                      |
| Knowledge representation | Facts + relationships + rules                  |
| Planning                 | Sequence actions to reach goals                |
| Expert system            | Knowledge base + inference engine              |
| Supervised learning      | Labeled data                                   |
| Unsupervised learning    | Discover hidden structure                      |
| Reinforcement learning   | Learn through reward                           |
| Self-supervised learning | Derive labels from data                        |
| Classification           | Predict categories                             |
| Regression               | Predict continuous values                      |
| Clustering               | Group similar observations                     |
| PCA                      | Linear dimensionality reduction                |
| Q-learning               | Off-policy value learning                      |
| SARSA                    | On-policy value learning                       |
| Bias                     | Error from restrictive assumptions             |
| Variance                 | Sensitivity to training data                   |
| L1                       | Sparse weights                                 |
| L2                       | Penalize large weights                         |
| Neural network           | Layered function approximator                  |
| Backpropagation          | Chain-rule gradient calculation                |
| CNN                      | Spatial feature learning                       |
| RNN                      | Sequential hidden state                        |
| LSTM                     | Gated sequence memory                          |
| Transformer              | Attention-based architecture                   |
| Attention                | Weighted information selection                 |
| Diffusion                | Learn to denoise                               |
| GNN                      | Learning over graph structure                  |
| Foundation model         | Broad pretrained model                         |
| LLM                      | Large-scale language model                     |
| Prompt engineering       | Structure model instructions                   |
| LoRA                     | Low-rank adaptation                            |
| RLHF                     | Preference-based alignment                     |
| Multimodal AI            | Multiple data modalities                       |
| AI agent                 | Model + tools + state + control                |
| XAI                      | Understand model behavior                      |
| MLOps                    | Operational ML lifecycle                       |
| Feature store            | Reusable feature management                    |
| Model serving            | Production inference                           |
| Embedding                | Dense numerical representation                 |
| Vector search            | Similarity-based retrieval                     |
| RAG                      | Retrieve, then generate                        |
| Quantization             | Lower numerical precision                      |
| Distributed training     | Train across devices                           |
| Tokenization             | Text to tokens                                 |
| Word embedding           | Words as vectors                               |
| NER                      | Extract named entities                         |
| ASR                      | Audio to text                                  |
| TTS                      | Text to audio                                  |
| Object detection         | What + where                                   |
| Segmentation             | Pixel-level classification                     |
| Stereo vision            | Depth from multiple viewpoints                 |
| SLAM                     | Simultaneous mapping and localization          |
| NeRF                     | Learned radiance-field representation          |
| Gaussian splatting       | Scene representation using 3D Gaussians        |
| Generative AI            | Learn patterns and generate content            |
| Information retrieval    | Find relevant documents                        |
| TF-IDF                   | Term importance                                |
| BM25                     | Probabilistic document ranking                 |
| PageRank                 | Link-based importance                          |
| Recommender system       | Predict useful items                           |
| Differential privacy     | Bound individual data influence                |
| Adversarial ML           | Study attacks against learning systems         |
| MoE                      | Route inputs to selected experts               |
| State-space model        | Evolving internal state                        |
| World model              | Predict environment dynamics                   |

---

# 18.21 TRANSITION TO NEXT TOPIC

**Next: # 19 · GRAPHICS & SIGNAL PROCESSING**

The next topic applies mathematical, computational, and data-science foundations to visual information, digital signals, image formation, rendering, and multimedia systems.

It will cover:

- Computer graphics foundations and rendering pipelines.
- 2D and 3D geometry.
- Coordinate systems and transformations.
- Rasterization and vector graphics.
- Color science and image representation.
- Lighting, shading, materials, and textures.
- Cameras, projections, and visibility.
- Ray tracing and path tracing.
- Animation and simulation.
- Digital signal processing.
- Sampling, quantization, and reconstruction.
- Fourier analysis and transforms.
- Filtering and convolution.
- Audio and speech signal processing.
- Image processing and enhancement.
- Video compression and multimedia systems.
- GPU computing and graphics programming.
- OpenGL, Vulkan, WebGPU, and shader concepts.
- Neural rendering and differentiable graphics.

### Core progression

```
Mathematical Foundations
          |
          v
   Data and Computation
          |
          v
     Artificial Intelligence
          |
          v
      Visual Data
          |
          v
 Graphics and Signal Processing
          |
          v
   Rendering and Multimedia
```

**Final recall:** *Understand data, discover patterns, build intelligent models, evaluate their behavior, and deploy systems that turn information into useful decisions and actions.*

Add a chapter navigation mapAdd prerequisites and study order