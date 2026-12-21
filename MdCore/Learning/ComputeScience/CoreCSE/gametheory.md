

# 24 · GAME THEORY & OPERATIONS RESEARCH

## 24.1 Introduction to Game Theory and Operations Research

### What Is Game Theory?

**Game theory** is the mathematical study of strategic decision-making among multiple decision-makers whose outcomes depend on the actions of others.

A decision-maker is called a **player**. Players may represent:

- Individuals
- Companies
- Governments
- Financial institutions
- Software agents
- Autonomous systems
- Competing service providers

Game theory studies situations where each participant chooses strategies while considering the decisions of other participants.

Examples:

- Two companies competing on pricing.
- Banks competing for merchants.
- Multiple agents negotiating resource allocation.
- Network operators sharing bandwidth.
- Buyers and sellers participating in auctions.
- Attackers and defenders adapting their cybersecurity strategies.

### What Is Operations Research?

**Operations Research (OR)** is the application of mathematical modelling, optimization, statistics, and computational methods to improve decision-making and resource allocation.

It focuses on finding good or optimal decisions under constraints.

Applications include:

- Production planning
- Supply-chain optimization
- Transportation and logistics
- Workforce scheduling
- Financial portfolio optimization
- Network routing
- Inventory management
- Energy management
- Cloud resource allocation
- Manufacturing systems

### Game Theory vs Operations Research

| Dimension | Game Theory | Operations Research |
|---|---|---|
| Main concern | Strategic interaction | Optimization and decision-making |
| Decision-makers | Usually multiple interacting players | One or more decision-makers |
| Core question | What should each player do given others' actions? | What is the best feasible decision? |
| Mathematical tools | Equilibrium, payoff matrices, strategic models | Linear programming, simulation, optimization |
| Uncertainty | Strategic uncertainty and incomplete information | Stochasticity, uncertainty, constraints |
| Typical applications | Competition, negotiation, auctions | Scheduling, logistics, resource allocation |

The fields overlap. Game theory can model competition between decision-makers, while operations research can optimize the decisions of an individual organization or system.

### Relationship to Computer Science

These subjects are important in:

- Artificial intelligence
- Multi-agent systems
- Reinforcement learning
- Distributed systems
- Network engineering
- Cloud resource scheduling
- Cybersecurity
- Financial technology
- Robotics
- Autonomous systems

---

## 24.2 Mathematical Foundations

### 24.2.1 Sets and Relations

A set is a collection of distinct elements.

Example:

\[
A=\{1,2,3\}
\]

Game theory uses sets to represent:

- Players
- Strategies
- Outcomes
- Possible states

A relation describes how elements are associated.

For example, a preference relation can represent whether a player prefers one outcome over another.

### 24.2.2 Functions

A function maps elements from one set to another.

\[
f:X\rightarrow Y
\]

In optimization, objective functions map decisions to measurable values.

Example:

\[
f(x)=3x+5
\]

In game theory, a payoff function maps strategy combinations to utility values.

### 24.2.3 Vectors and Matrices

A decision vector may represent several decision variables:

\[
x=
\begin{bmatrix}
x_1\\
x_2\\
x_3
\end{bmatrix}
\]

Matrices represent relationships among variables and constraints.

A linear system can be written as:

\[
Ax=b
\]

Where:

- \(A\): coefficient matrix
- \(x\): decision-variable vector
- \(b\): constraint vector

### 24.2.4 Probability

Probability models uncertainty.

For an event \(A\):

\[
0\leq P(A)\leq1
\]

The probability of an event's complement is:

\[
P(A^c)=1-P(A)
\]

Conditional probability:

\[
P(A|B)=\frac{P(A\cap B)}{P(B)}
\]

For independent events:

\[
P(A\cap B)=P(A)P(B)
\]

Probability is essential for:

- Mixed strategies
- Bayesian games
- Stochastic optimization
- Reliability analysis
- Simulation
- Decision-making under uncertainty

### 24.2.5 Expected Value

Expected value represents the probability-weighted average of possible outcomes.

For a discrete random variable:

\[
E[X]=\sum_i x_iP(X=x_i)
\]

Example:

| Outcome | Probability | Value |
|---|---:|---:|
| A | 0.5 | 100 |
| B | 0.3 | 50 |
| C | 0.2 | -20 |

\[
E[X]=0.5(100)+0.3(50)+0.2(-20)
\]

\[
E[X]=61
\]

Expected value is useful but does not capture all aspects of risk. Two decisions with equal expected values may have very different variance and downside exposure.

### 24.2.6 Statistics

Important statistical concepts include:

- Mean
- Median
- Variance
- Standard deviation
- Covariance
- Correlation
- Regression
- Probability distributions
- Sampling
- Hypothesis testing

Variance:

\[
Var(X)=E[(X-E[X])^2]
\]

Standard deviation:

\[
\sigma=\sqrt{Var(X)}
\]

These measures help quantify variability and uncertainty.

### 24.2.7 Calculus and Optimization

Differentiation helps identify local extrema.

For a differentiable objective:

\[
f'(x)=0
\]

may identify candidate stationary points.

For multivariable functions, the gradient is:

\[
\nabla f(x)=
\begin{bmatrix}
\frac{\partial f}{\partial x_1}\\
\vdots\\
\frac{\partial f}{\partial x_n}
\end{bmatrix}
\]

The Hessian matrix contains second-order partial derivatives and helps analyze curvature.

These concepts are foundational for continuous optimization.

### 24.2.8 Convexity

A set \(C\) is convex if the line segment between any two points in the set remains inside the set.

A function \(f\) is convex if:

\[
f(\lambda x+(1-\lambda)y)
\leq
\lambda f(x)+(1-\lambda)f(y)
\]

for:

\[
0\leq\lambda\leq1
\]

Convex optimization is especially important because, under appropriate conditions, local minima are also global minima.

**Recall:** Linear algebra represents constraints, probability models uncertainty, statistics measures variation, and calculus and convexity support optimization.

---

## 24.3 Optimization Fundamentals

### 24.3.1 What Is Optimization?

Optimization is the process of finding the best feasible solution according to a defined objective.

A general optimization problem is:

\[
\text{Optimize } f(x)
\]

Subject to:

\[
g_i(x)\leq0
\]

\[
h_j(x)=0
\]

Where:

- \(x\): decision variables
- \(f(x)\): objective function
- \(g_i(x)\): inequality constraints
- \(h_j(x)\): equality constraints

Optimization may involve:

- Maximizing profit
- Minimizing cost
- Minimizing latency
- Maximizing throughput
- Minimizing energy consumption
- Maximizing service reliability

### 24.3.2 Decision Variables

Decision variables represent choices that can be controlled.

Examples:

- Number of workers assigned to a task
- Quantity of products to manufacture
- Number of servers to deploy
- Amount of inventory to maintain
- Route selected for delivery
- Energy allocated to a device

Variables may be:

| Type | Description | Example |
|---|---|---|
| Continuous | Any value in a range | Temperature, power |
| Integer | Whole-number values | Number of servers |
| Binary | 0 or 1 | Facility open/closed |
| Categorical | One of several alternatives | Selected supplier |

### 24.3.3 Objective Functions

An objective function measures the quality of a decision.

Example: minimize total operating cost.

\[
\min C(x)=c_1x_1+c_2x_2
\]

Example: maximize revenue.

\[
\max R(x)=p_1x_1+p_2x_2
\]

Multi-objective optimization may consider several objectives simultaneously:

\[
\min \left(f_1(x),f_2(x),\ldots,f_k(x)\right)
\]

Objectives can conflict. For example, reducing latency may increase cost.

### 24.3.4 Constraints

Constraints represent limits or requirements.

Examples:

- Budget constraints
- Capacity constraints
- Time constraints
- Labor availability
- Technical compatibility
- Regulatory requirements
- Energy limits

A solution that satisfies every constraint is called a **feasible solution**.

### 24.3.5 Feasible and Optimal Solutions

**Feasible solution:** Satisfies all constraints.

**Optimal solution:** A feasible solution that achieves the best objective value under the model.

A problem may have:

- One optimal solution
- Multiple optimal solutions
- No feasible solution
- An unbounded objective
- A feasible region with a supremum or infimum that is not attained

### 24.3.6 Local vs Global Optimum

A local optimum is better than nearby feasible alternatives.

A global optimum is best across the entire feasible region.

Non-convex optimization may contain multiple local optima.

This distinction matters when selecting optimization algorithms.

---

## 24.4 Linear Programming

### 24.4.1 Definition

**Linear Programming (LP)** is an optimization method where both the objective function and constraints are linear.

General form:

\[
\max c^Tx
\]

Subject to:

\[
Ax\leq b
\]

\[
x\geq0
\]

### 24.4.2 Example: Production Planning

A company manufactures products A and B.

Let:

- \(x_1\): units of product A
- \(x_2\): units of product B

Profit per unit:

- A: 40
- B: 30

Resource constraints:

\[
2x_1+x_2\leq100
\]

\[
x_1+2x_2\leq80
\]

Non-negativity:

\[
x_1,x_2\geq0
\]

Objective:

\[
\max Z=40x_1+30x_2
\]

The task is to find the production quantities that maximize profit without exceeding resource limits.

### 24.4.3 Graphical Method

For two-variable linear programming:

1. Draw each constraint boundary.
2. Identify the feasible region.
3. Identify the corner points.
4. Evaluate the objective function at each candidate point.
5. Select the best feasible result.

The optimal solution of a bounded linear program occurs at an extreme point of its feasible polyhedron, when an optimum exists.

### 24.4.4 Simplex Method

The Simplex method moves between vertices of the feasible region to improve the objective value.

Important concepts:

- Basic variables
- Non-basic variables
- Basis
- Reduced costs
- Pivot operations
- Optimality conditions

The method is widely used in practical LP solvers.

### 24.4.5 Interior-Point Methods

Interior-point methods approach an optimum through the interior of the feasible region.

They are important for large-scale linear and convex optimization.

### 24.4.6 Duality

Every linear programming problem has an associated dual problem under standard formulations.

The original problem is called the primal.

Duality provides:

- Alternative mathematical formulations
- Bounds on objective values
- Sensitivity information
- Economic interpretation of constraints

**Shadow price:** The marginal change in the optimal objective value associated with relaxing a constraint, within the relevant sensitivity range.

### 24.4.7 Sensitivity Analysis

Sensitivity analysis examines how changes in model parameters affect the solution.

Questions include:

- What happens if resource availability increases?
- What if product prices change?
- Which constraint is most restrictive?
- How sensitive is the solution to costs?
- How much can coefficients change before the optimal basis changes?

### 24.4.8 Applications

- Production planning
- Transportation
- Network flow
- Workforce allocation
- Cloud resource allocation
- Financial planning
- Energy distribution

**Recall:** LP has linear objectives and constraints; the Simplex and interior-point methods are major solution approaches.

---

## 24.5 Integer and Combinatorial Optimization

### 24.5.1 Integer Programming

Integer Programming (IP) requires some or all decision variables to take integer values.

Example:

\[
x_i\in\mathbb{Z}
\]

This is necessary when decisions involve indivisible quantities.

Examples:

- Number of servers
- Number of vehicles
- Number of employees
- Number of production batches

### 24.5.2 Binary Integer Programming

Binary variables take values:

\[
x_i\in\{0,1\}
\]

They model yes/no decisions.

Examples:

- Open or close a warehouse
- Select or reject a project
- Enable or disable a service
- Assign or do not assign a worker

### 24.5.3 Mixed-Integer Programming

Mixed-Integer Linear Programming (MILP) combines:

- Continuous variables
- Integer variables
- Binary variables
- Linear constraints
- Linear objective functions

MILP is useful for many real-world planning problems.

### 24.5.4 Knapsack Problem

The knapsack problem selects items to maximize value subject to a capacity constraint.

\[
\max \sum_i v_ix_i
\]

Subject to:

\[
\sum_i w_ix_i\leq W
\]

\[
x_i\in\{0,1\}
\]

Where:

- \(v_i\): item value
- \(w_i\): item weight
- \(W\): capacity

Applications:

- Project selection
- Budget allocation
- Resource selection
- Portfolio constraints

### 24.5.5 Set Covering

Set covering selects a collection of sets whose union covers all required elements while minimizing cost.

Applications:

- Sensor placement
- Facility coverage
- Test-case selection
- Network monitoring
- Emergency service planning

### 24.5.6 Travelling Salesperson Problem

The Travelling Salesperson Problem (TSP) seeks a minimum-cost tour that visits each required city exactly once and returns to the starting point.

Applications:

- Delivery routing
- Circuit-board manufacturing
- Robotics
- Logistics
- Route planning

TSP is computationally difficult in its general form.

### 24.5.7 Vehicle Routing Problem

The Vehicle Routing Problem (VRP) generalizes routing to multiple vehicles.

Common variants include:

- Capacity-constrained VRP
- Vehicle routing with time windows
- Pickup and delivery
- Multi-depot routing
- Electric vehicle routing

### 24.5.8 Scheduling Problems

Scheduling allocates tasks to resources over time.

Examples:

- CPU scheduling
- Manufacturing scheduling
- Hospital staff scheduling
- Cloud job scheduling
- Examination timetables
- Project scheduling

Important constraints:

- Precedence
- Resource capacity
- Deadlines
- Release times
- Setup times
- Availability windows

### 24.5.9 Solution Methods

Integer and combinatorial optimization may use:

- Branch and bound
- Cutting planes
- Branch and cut
- Dynamic programming
- Constraint programming
- Local search
- Simulated annealing
- Genetic algorithms
- Tabu search
- Approximation algorithms

Exact methods may guarantee optimality but can be expensive for large problems. Heuristics and metaheuristics often trade optimality guarantees for practical runtime.

---

## 24.6 Nonlinear and Convex Optimization

### 24.6.1 Nonlinear Programming

Nonlinear Programming (NLP) includes problems where the objective or constraints are nonlinear.

General form:

\[
\min f(x)
\]

Subject to:

\[
g_i(x)\leq0
\]

\[
h_j(x)=0
\]

Applications:

- Portfolio optimization
- Machine learning
- Energy systems
- Engineering design
- Chemical process optimization

### 24.6.2 Convex Optimization

Convex optimization is a particularly important subset of nonlinear optimization.

A convex optimization problem has:

- A convex objective function for minimization
- A convex feasible region

Under standard assumptions, a local minimum is also a global minimum.

### 24.6.3 Gradient Descent

Gradient descent iteratively updates parameters in the direction opposite the gradient.

\[
x_{t+1}=x_t-\eta\nabla f(x_t)
\]

Where:

- \(x_t\): current parameter vector
- \(\eta\): learning rate
- \(\nabla f(x_t)\): gradient

It is widely used in machine learning and numerical optimization.

### 24.6.4 Newton's Method

Newton's method uses second-order information.

\[
x_{t+1}=x_t-H^{-1}\nabla f(x_t)
\]

Where \(H\) is the Hessian matrix.

Practical implementations may use approximations because explicitly computing and inverting the Hessian can be expensive.

### 24.6.5 Lagrange Multipliers

Lagrange multipliers help solve constrained optimization problems.

For an equality-constrained problem:

\[
\min f(x)
\]

Subject to:

\[
g(x)=0
\]

Construct the Lagrangian:

\[
\mathcal{L}(x,\lambda)=f(x)+\lambda g(x)
\]

Stationary conditions are:

\[
\nabla_x\mathcal{L}=0
\]

\[
g(x)=0
\]

### 24.6.6 Karush-Kuhn-Tucker Conditions

The Karush-Kuhn-Tucker (KKT) conditions generalize Lagrange multiplier methods to inequality constraints.

They include:

- Stationarity
- Primal feasibility
- Dual feasibility
- Complementary slackness

KKT conditions are necessary under suitable regularity conditions and sufficient for global optimality in convex problems.

**Recall:** Nonlinear optimization handles nonlinear models; convexity provides valuable guarantees; gradient, Newton, Lagrange, and KKT methods are fundamental tools.

---

## 24.7 Game Theory Fundamentals

### 24.7.1 Components of a Game

A strategic game generally contains:

1. Players
2. Strategy sets
3. Payoff functions

A game can be represented as:

\[
G=(N,S,u)
\]

Where:

- \(N\): set of players
- \(S\): strategy space
- \(u\): payoff functions

Each player's payoff depends on the strategy combination selected by all players.

### 24.7.2 Strategies

A strategy describes a player's decision or complete contingent plan.

Types include:

- Pure strategy
- Mixed strategy
- Dominant strategy
- Randomized strategy
- Conditional strategy

### 24.7.3 Payoffs

A payoff measures the outcome a player receives.

It may represent:

- Profit
- Utility
- Cost
- Reward
- Performance
- Strategic value

A payoff need not be monetary.

### 24.7.4 Strategic-Form Games

A strategic-form game represents players, available strategies, and resulting payoffs.

For two players with two strategies each:

| | Player B: Left | Player B: Right |
|---|---:|---:|
| Player A: Up | (3, 3) | (0, 5) |
| Player A: Down | (5, 0) | (1, 1) |

Each cell contains:

\[
(\text{Player A payoff},\text{Player B payoff})
\]

### 24.7.5 Dominant Strategy

A strategy is strictly dominant if it gives a player a higher payoff than every alternative strategy for every possible strategy choice by the other players.

A weakly dominant strategy is never worse and is sometimes better.

Not every game has a dominant strategy.

### 24.7.6 Dominated Strategy

A strategy is strictly dominated if another strategy produces a higher payoff in every possible situation.

Strictly dominated strategies can be eliminated in rationalizable strategy analysis.

Repeated elimination of dominated strategies may simplify a game, although the order of elimination can matter for weak dominance.

### 24.7.7 Best Response

A best response is a strategy that maximizes a player's payoff given the strategies chosen by other players.

\[
BR_i(s_{-i})
=
\arg\max_{s_i\in S_i}
u_i(s_i,s_{-i})
\]

Where \(s_{-i}\) represents the strategies of all other players.

### 24.7.8 Nash Equilibrium

A Nash equilibrium is a strategy profile in which no player can improve their payoff by unilaterally changing their strategy.

For every player \(i\):

\[
u_i(s_i^*,s_{-i}^*)
\geq
u_i(s_i,s_{-i}^*)
\]

for every alternative strategy \(s_i\).

A Nash equilibrium does not necessarily maximize total social welfare.

### 24.7.9 Pure and Mixed Equilibria

**Pure-strategy equilibrium:** Players select definite strategies.

**Mixed-strategy equilibrium:** Players randomize over available strategies according to probability distributions.

A finite strategic game always has at least one Nash equilibrium when mixed strategies are allowed.

### 24.7.10 Pareto Efficiency

An outcome is Pareto efficient if no alternative feasible outcome can make at least one player better off without making another player worse off.

Nash equilibrium and Pareto efficiency are different concepts.

An equilibrium can be inefficient.

**Recall:** A Nash equilibrium is stable against unilateral deviations, but it is not necessarily fair or socially optimal.

---

## 24.8 Classical Game-Theory Models

### 24.8.1 Prisoner's Dilemma

The Prisoner's Dilemma illustrates how individually rational decisions can produce a collectively worse outcome.

Two players choose:

- Cooperate
- Defect

Example payoff matrix:

| | B: Cooperate | B: Defect |
|---|---:|---:|
| A: Cooperate | (3, 3) | (0, 5) |
| A: Defect | (5, 0) | (1, 1) |

Defection is the dominant strategy for both players.

The Nash equilibrium is:

\[
(\text{Defect},\text{Defect})
\]

But mutual cooperation produces a higher payoff for both.

Applications:

- Price competition
- Cybersecurity investment
- Environmental agreements
- Shared infrastructure
- Collective security

### 24.8.2 Coordination Games

Coordination games model situations where players benefit from choosing compatible strategies.

Examples:

- Communication protocol selection
- Software standards
- Interoperability
- Shared technology adoption

Coordination games may have multiple equilibria.

### 24.8.3 Battle of the Sexes

This game represents a coordination problem where players prefer different outcomes but benefit from choosing the same one.

It demonstrates how conflicting preferences can coexist with a shared interest in coordination.

### 24.8.4 Chicken Game

The Chicken game models situations where two players prefer not to yield but strongly wish to avoid mutual escalation.

Applications:

- Negotiation
- Competitive escalation
- Conflict modelling
- Strategic deterrence

### 24.8.5 Zero-Sum Games

In a zero-sum game, one player's gain is exactly balanced by another player's loss.

For two players:

\[
u_1(s)+u_2(s)=0
\]

Examples:

- Certain competitive games
- Adversarial security models
- Some resource competition problems

### 24.8.6 Non-Zero-Sum Games

In non-zero-sum games, total payoff is not necessarily constant.

Players may:

- Cooperate
- Compete
- Negotiate
- Create mutual value
- Produce mutually harmful outcomes

Most business and economic interactions are better represented as non-zero-sum games.

### 24.8.7 Repeated Games

Repeated games model interactions that occur over multiple rounds.

Future consequences can influence current decisions.

Important concepts:

- Reputation
- Cooperation
- Punishment
- Discount factors
- Long-term incentives
- Trigger strategies

A strategy that is irrational in a one-shot game may become rational in a repeated setting.

### 24.8.8 Extensive-Form Games

Extensive-form games represent decisions over time using game trees.

They model:

- Sequential decisions
- Information available at each decision point
- Chance events
- Strategic responses

Important concepts:

- Decision nodes
- Actions
- Terminal nodes
- Information sets
- Subgames

### 24.8.9 Subgame-Perfect Equilibrium

Subgame-perfect equilibrium refines Nash equilibrium for dynamic games.

A strategy profile must constitute a Nash equilibrium in every subgame.

This eliminates certain non-credible threats.

**Recall:** Game models describe strategic interaction; repeated and extensive-form games introduce time, information, and sequential decisions.

---

## 24.9 Bayesian and Incomplete-Information Games

### 24.9.1 Complete vs Incomplete Information

In a complete-information game, players know the relevant payoff functions and strategy sets.

In an incomplete-information game, some information about players or the environment is private or unknown.

Examples:

- A buyer does not know a seller's true cost.
- A bank does not know a merchant's exact risk profile.
- A competitor does not know another company's production capacity.
- A security defender does not know an attacker's resources.

### 24.9.2 Types

A player's type represents private information relevant to their preferences or available actions.

A type may encode:

- Cost
- Valuation
- Risk tolerance
- Capability
- Resource availability

### 24.9.3 Bayesian Games

A Bayesian game extends strategic games to incomplete information.

Players form beliefs about unknown types and select strategies based on those beliefs.

A Bayesian game includes:

- Players
- Type spaces
- Strategy spaces
- Payoff functions
- Beliefs or probability distributions over types

### 24.9.4 Bayesian Nash Equilibrium

A Bayesian Nash equilibrium is a strategy profile in which each player's strategy is optimal given their beliefs about other players' types and the strategies those types use.

### 24.9.5 Bayesian Updating

Bayes' theorem updates beliefs after observing evidence.

\[
P(H|E)=
\frac{P(E|H)P(H)}{P(E)}
\]

Where:

- \(H\): hypothesis
- \(E\): observed evidence
- \(P(H)\): prior probability
- \(P(H|E)\): posterior probability

Applications:

- Fraud detection
- Risk assessment
- Auctions
- Security threat assessment
- Credit modelling

### 24.9.6 Signalling Games

Signalling games model how an informed player communicates information to a less-informed player.

Examples:

- A company signals product quality.
- A job applicant signals ability.
- A seller signals product reliability.
- A security service communicates its defensive posture.

Signals may be:

- Credible
- Costly
- Cheap
- Separating
- Pooling

### 24.9.7 Screening

Screening occurs when a less-informed party designs choices or tests to reveal information about another party.

Examples:

- Insurance contract selection
- Credit assessment
- Merchant onboarding
- Employment testing
- Risk-based authentication

**Recall:** Bayesian games model strategic decisions under private information; beliefs influence strategy selection.

---

## 24.10 Cooperative Game Theory and Mechanism Design

### 24.10.1 Cooperative Games

Cooperative game theory studies how groups can coordinate and distribute the value generated by cooperation.

A coalition is a subset of players who cooperate.

A characteristic function:

\[
v(S)
\]

represents the value a coalition \(S\) can achieve.

Questions include:

- Which coalitions should form?
- How should benefits be shared?
- Is a coalition stable?
- Can participants improve their allocations?

### 24.10.2 Shapley Value

The Shapley value assigns each player a share based on their average marginal contribution across all possible coalition orders.

For player \(i\):

\[
\phi_i(v)=
\sum_{S\subseteq N\setminus\{i\}}
\frac{|S|!(n-|S|-1)!}{n!}
\left[v(S\cup\{i\})-v(S)\right]
\]

It is used in:

- Cost allocation
- Profit sharing
- Cooperative resource management
- Contribution-based attribution

### 24.10.3 Core of a Cooperative Game

The core is the set of allocations that are:

- Efficient: the total value is distributed.
- Individually rational: players receive at least their standalone value.
- Coalition rational: no coalition can obtain more by leaving and acting independently.

The core may be empty.

### 24.10.4 Mechanism Design

Mechanism design studies how to construct rules and incentives so that participants' strategic behavior produces desired outcomes.

It is sometimes described as reverse game theory.

Instead of asking:

"What will players do under these rules?"

Mechanism design asks:

"What rules should be designed to encourage desirable behavior?"

### 24.10.5 Auctions

An auction is a mechanism for allocating goods, services, or resources based on bids.

Common types:

| Auction | Description |
|---|---|
| English | Open ascending bids |
| Dutch | Open descending price |
| First-price sealed-bid | Highest bidder pays their bid |
| Second-price sealed-bid | Highest bidder pays the second-highest bid |

Auction design considers:

- Revenue
- Efficiency
- Incentive compatibility
- Information revelation
- Strategic bidding
- Collusion resistance

### 24.10.6 Vickrey Auction

A Vickrey auction is a second-price sealed-bid auction.

Under standard assumptions for a single indivisible item, truthful bidding is a weakly dominant strategy.

The highest bidder wins but pays the second-highest bid.

### 24.10.7 Incentive Compatibility

A mechanism is incentive-compatible when participants are encouraged to reveal their private information truthfully according to the mechanism's rules.

This is important for:

- Auctions
- Public procurement
- Resource allocation
- Contract design
- Distributed systems

### 24.10.8 Applications

- Cloud resource markets
- Spectrum allocation
- Payment network pricing
- Procurement
- Energy markets
- Distributed computing
- Multi-agent coordination

---

## 24.11 Decision Theory and Multi-Criteria Decision Analysis

### 24.11.1 Decision Theory

Decision theory studies how an individual or organization should choose among alternatives under certainty, risk, or uncertainty.

A decision model includes:

- Alternatives
- States of nature
- Outcomes
- Probabilities or beliefs
- Preferences or utility
- Decision criteria

### 24.11.2 Decision Under Certainty

The outcomes of each decision are known.

Example:

A company selects the lowest-cost supplier when quality and delivery conditions are fixed and known.

### 24.11.3 Decision Under Risk

Possible outcomes are known and their probabilities can be estimated.

Expected value is a common decision criterion.

### 24.11.4 Decision Under Uncertainty

Possible outcomes may be known, but reliable probabilities are unavailable.

Common criteria include:

- Maximax
- Maximin
- Minimax regret
- Laplace criterion
- Hurwicz criterion

These represent different attitudes toward uncertainty and risk.

### 24.11.5 Utility Theory

Utility represents preference or satisfaction.

A decision-maker may not value outcomes linearly with monetary amount.

For example, the utility gained from an additional unit of money may decrease as wealth increases.

Expected utility:

\[
EU(a)=\sum_i P(s_i)U(a,s_i)
\]

Where:

- \(a\): action
- \(s_i\): possible state
- \(U(a,s_i)\): utility of the outcome

### 24.11.6 Risk Aversion

A risk-averse decision-maker prefers a certain outcome over a risky alternative with the same expected monetary value, under the standard expected-utility model.

Risk preferences influence:

- Investment
- Insurance
- Portfolio construction
- Capacity planning
- Security investment

### 24.11.7 Multi-Criteria Decision Analysis

Multi-Criteria Decision Analysis (MCDA) supports decisions involving several criteria.

Example: Selecting a cloud provider based on:

- Cost
- Reliability
- Security
- Performance
- Compliance
- Geographic availability
- Vendor lock-in risk

### 24.11.8 Weighted Sum Model

A simple scoring model is:

\[
Score(a)=\sum_i w_is_i(a)
\]

Where:

- \(w_i\): criterion weight
- \(s_i(a)\): score of alternative \(a\) on criterion \(i\)

Weights should be justified and sensitivity-tested because rankings can change with different weights or normalization methods.

### 24.11.9 Analytic Hierarchy Process

The Analytic Hierarchy Process (AHP) structures decisions into:

- Goal
- Criteria
- Subcriteria
- Alternatives

It uses pairwise comparisons to estimate relative priorities.

AHP can help structure complex decisions but depends on subjective judgments and consistency checks.

### 24.11.10 TOPSIS

TOPSIS ranks alternatives based on their distance from:

- An ideal solution
- A negative ideal solution

It is useful for multi-criteria ranking but requires careful normalization and criterion weighting.

**Recall:** Decision theory selects among alternatives; MCDA compares alternatives across multiple criteria.

---

## 24.12 Dynamic Programming

### 24.12.1 Definition

Dynamic Programming (DP) solves problems by breaking them into overlapping subproblems and storing intermediate results.

It is useful when a problem has:

1. Optimal substructure
2. Overlapping subproblems

### 24.12.2 Optimal Substructure

A problem has optimal substructure if an optimal solution can be constructed from optimal solutions to its subproblems.

### 24.12.3 Overlapping Subproblems

Subproblems overlap when the same smaller problems are solved repeatedly.

Dynamic programming avoids redundant work by storing results.

### 24.12.4 Memoization

Memoization is a top-down approach.

It recursively solves subproblems and caches results.

### 24.12.5 Tabulation

Tabulation is a bottom-up approach.

It solves smaller subproblems first and builds toward the final solution.

### 24.12.6 Bellman Equation

The Bellman equation expresses the relationship between the value of a state and the value of future states.

A general discounted form is:

\[
V(s)=
\max_a
\left[
R(s,a)+
\gamma\sum_{s'}P(s'|s,a)V(s')
\right]
\]

Where:

- \(s\): current state
- \(a\): action
- \(R(s,a)\): immediate reward
- \(\gamma\): discount factor
- \(P(s'|s,a)\): transition probability
- \(V(s')\): future value

### 24.12.7 Dynamic Programming Applications

- Shortest paths
- Knapsack
- Sequence alignment
- Resource allocation
- Inventory control
- Scheduling
- Reinforcement learning
- Optimal control

### 24.12.8 Shortest-Path Algorithms

Dynamic programming ideas appear in shortest-path algorithms such as:

- Bellman-Ford
- Floyd-Warshall

Dijkstra's algorithm is a greedy algorithm rather than a general dynamic-programming method, though it solves a related shortest-path problem.

### 24.12.9 Dynamic Programming vs Greedy Algorithms

| Dynamic Programming | Greedy |
|---|---|
| Considers subproblem structure | Makes locally optimal choices |
| Stores intermediate results | Often does not need a full table |
| Can explore multiple alternatives | Commits to a local choice |
| Useful with overlapping subproblems | Requires a greedy-choice property |
| Often more computationally expensive | Often simpler and faster |

**Recall:** Dynamic programming uses optimal substructure and stored subproblem results; the Bellman equation is central to sequential decision-making.

---

## 24.13 Stochastic Optimization and Simulation

### 24.13.1 Deterministic vs Stochastic Models

A deterministic model assumes known inputs.

A stochastic model includes random variables or uncertain outcomes.

Examples of uncertainty:

- Demand
- Arrival rates
- Network latency
- Failure rates
- Energy production
- Market prices

### 24.13.2 Stochastic Programming

Stochastic programming optimizes decisions under uncertainty.

A two-stage model may include:

1. First-stage decisions before uncertainty is observed.
2. Second-stage recourse decisions after uncertainty is realized.

Example:

A data center chooses initial capacity, then adjusts resources after actual demand becomes known.

### 24.13.3 Chance-Constrained Optimization

Chance constraints require a constraint to hold with a specified probability.

\[
P(g(x,\xi)\leq0)\geq1-\epsilon
\]

Where:

- \(\xi\): uncertain input
- \(\epsilon\): tolerated violation probability

### 24.13.4 Robust Optimization

Robust optimization seeks decisions that remain feasible or perform acceptably under a defined uncertainty set.

It is useful when reliable probability distributions are unavailable.

### 24.13.5 Monte Carlo Simulation

Monte Carlo simulation estimates outcomes by repeated random sampling.

General workflow:

```text
Define model
     |
     v
Define input distributions
     |
     v
Generate random samples
     |
     v
Execute simulation
     |
     v
Collect outcomes
     |
     v
Analyze distributions
     |
     v
Estimate risk and performance
```

Applications:

- Financial risk
- Reliability engineering
- Project planning
- Queueing systems
- Energy forecasting
- Supply chains

### 24.13.6 Discrete-Event Simulation

Discrete-event simulation models systems whose state changes at specific events.

Examples:

- Payment transaction processing
- Customer service queues
- Packet networks
- Manufacturing systems
- Cloud request processing

### 24.13.7 Agent-Based Simulation

Agent-based simulation models systems through autonomous entities that interact.

Agents may represent:

- Customers
- Vehicles
- Merchants
- Banks
- Network nodes
- Autonomous robots
- Security attackers and defenders

It is useful for studying emergent behavior in complex systems.

**Recall:** Stochastic optimization handles uncertainty mathematically; simulation explores system behavior through repeated or event-driven experiments.

---

## 24.14 Queueing Theory

### 24.14.1 Definition

Queueing theory studies waiting lines and service systems.

It is important in:

- Computer networks
- Web services
- Payment gateways
- Databases
- Cloud infrastructure
- Customer service
- Manufacturing

### 24.14.2 Components of a Queueing System

A queueing system contains:

- Arrival process
- Queue discipline
- Waiting capacity
- Service mechanism
- Number of servers
- Departure process

Conceptual model:

```text
Arrivals
   |
   v
+--------+
| Queue  |
+--------+
   |
   v
+----------+
| Service  |
|  Server  |
+----------+
   |
   v
Departures
```

### 24.14.3 Arrival Rate

The arrival rate is commonly represented by:

\[
\lambda
\]

It measures average arrivals per unit time.

### 24.14.4 Service Rate

The service rate is represented by:

\[
\mu
\]

It measures average services completed per unit time by a server.

### 24.14.5 Utilization

For a simple single-server system:

\[
\rho=\frac{\lambda}{\mu}
\]

For a stable M/M/1 queue:

\[
\lambda<\mu
\]

As utilization approaches 1, waiting time increases rapidly.

### 24.14.6 Little's Law

Little's Law states:

\[
L=\lambda W
\]

Where:

- \(L\): average number of items in the system
- \(\lambda\): average throughput or arrival rate in a stable system
- \(W\): average time spent in the system

This law applies under broad stable-system conditions.

### 24.14.7 M/M/1 Queue

An M/M/1 queue assumes:

- Poisson arrivals
- Exponential service times
- One server
- Infinite queue capacity
- First-come, first-served service
- Stability condition \(\lambda<\mu\)

Important formulas:

\[
L=\frac{\rho}{1-\rho}
\]

\[
W=\frac{1}{\mu-\lambda}
\]

\[
L_q=\frac{\rho^2}{1-\rho}
\]

\[
W_q=\frac{\rho}{\mu-\lambda}
\]

Where:

- \(L_q\): average number waiting in queue
- \(W_q\): average waiting time before service

### 24.14.8 M/M/c Queue

An M/M/c queue models multiple parallel servers.

Applications:

- API server pools
- Payment processing workers
- Call centers
- Database connection pools
- Distributed service systems

### 24.14.9 Queueing in Computer Systems

Consider a payment processing service:

```text
Terminal Requests
       |
       v
 API Gateway
       |
       v
 Message Queue
       |
       v
 Worker Pool
       |
       v
 Payment Switch
       |
       v
 Response / Result
```

Queueing analysis helps determine:

- Required worker count
- Queue capacity
- Maximum sustainable throughput
- Expected response time
- Backpressure requirements
- Overload behavior

### 24.14.10 Tail Latency

Average latency can hide slow requests.

Important percentiles include:

- p50: median
- p90: 90th percentile
- p95: 95th percentile
- p99: 99th percentile
- p99.9: 99.9th percentile

Tail latency is particularly important in distributed systems where one slow component may delay an entire request.

**Recall:** Queueing theory relates arrivals, service capacity, utilization, and waiting time; Little's Law is one of its most useful results.

---

## 24.15 Network Optimization and Graph Theory

### 24.15.1 Graph Representation

A graph consists of:

\[
G=(V,E)
\]

Where:

- \(V\): vertices or nodes
- \(E\): edges or connections

Graphs can represent:

- Computer networks
- Transportation networks
- Supply chains
- Social networks
- Payment routing networks
- Dependency structures

### 24.15.2 Weighted Graphs

Edges may have weights representing:

- Distance
- Cost
- Latency
- Bandwidth
- Risk
- Capacity

### 24.15.3 Shortest-Path Problem

The shortest-path problem finds a minimum-cost path between nodes.

Algorithms include:

- Dijkstra
- Bellman-Ford
- Floyd-Warshall
- A* search

### 24.15.4 Minimum Spanning Tree

A minimum spanning tree connects all vertices with minimum total edge weight, without cycles.

Algorithms include:

- Kruskal
- Prim

Applications:

- Network design
- Infrastructure planning
- Cable layout
- Connectivity optimization

### 24.15.5 Maximum Flow

Maximum flow finds the maximum amount of flow that can pass from a source to a destination subject to edge capacities.

Applications:

- Network bandwidth
- Transportation
- Production systems
- Supply-chain movement

### 24.15.6 Minimum-Cost Flow

Minimum-cost flow determines how to route a specified amount of flow through a network at minimum total cost.

Applications:

- Freight distribution
- Payment routing
- Energy distribution
- Data transfer planning

### 24.15.7 Network Design

Network design optimization considers:

- Connectivity
- Capacity
- Cost
- Reliability
- Latency
- Redundancy
- Security

It can involve integer programming, graph algorithms, and stochastic optimization.

---

## 24.16 Inventory, Supply Chain, and Logistics Optimization

### 24.16.1 Inventory Management

Inventory management determines how much stock to maintain and when to replenish it.

Objectives:

- Minimize total inventory cost
- Avoid stockouts
- Reduce excess stock
- Maintain service levels
- Optimize working capital

### 24.16.2 Economic Order Quantity

The Economic Order Quantity (EOQ) model identifies an order quantity that balances ordering and holding costs under simplifying assumptions.

\[
EOQ=\sqrt{\frac{2DS}{H}}
\]

Where:

- \(D\): annual demand
- \(S\): ordering cost per order
- \(H\): annual holding cost per unit

The classical model assumes stable demand, constant lead time, and simplified cost structures.

### 24.16.3 Reorder Point

The reorder point indicates when new inventory should be ordered.

A simple model:

\[
ROP=dL
\]

Where:

- \(d\): average demand per time unit
- \(L\): lead time

With safety stock:

\[
ROP=dL+SS
\]

### 24.16.4 Safety Stock

Safety stock protects against uncertainty in demand and lead time.

It is used to reduce the risk of stockouts.

### 24.16.5 Supply-Chain Optimization

Supply chains connect:

- Suppliers
- Manufacturers
- Warehouses
- Distributors
- Retailers
- Customers

Optimization decisions include:

- Supplier selection
- Production quantity
- Warehouse placement
- Inventory allocation
- Transport mode
- Delivery routing

### 24.16.6 Facility Location

Facility location problems determine where to place warehouses, data centers, distribution hubs, or service centers.

Factors include:

- Construction cost
- Transport cost
- Customer distance
- Capacity
- Reliability
- Geographic coverage
- Regulatory constraints

### 24.16.7 Sustainable Logistics

Modern logistics optimization may include environmental objectives:

- Fuel consumption
- Carbon emissions
- Vehicle utilization
- Renewable energy use
- Packaging waste
- Reverse logistics

These objectives can be integrated into multi-objective optimization models.

---

## 24.17 Scheduling and Project Management

### 24.17.1 Scheduling Fundamentals

Scheduling assigns tasks to resources over time.

Important elements:

- Tasks
- Resources
- Durations
- Dependencies
- Deadlines
- Release times
- Precedence constraints

### 24.17.2 Job-Shop Scheduling

Job-shop scheduling assigns jobs to machines while respecting operation sequences and machine availability.

Applications:

- Manufacturing
- Data processing
- CPU scheduling
- Industrial automation

### 24.17.3 Flow-Shop Scheduling

Flow-shop scheduling assumes jobs pass through machines in a common processing order.

It is useful for production lines and sequential processing systems.

### 24.17.4 Critical Path Method

The Critical Path Method (CPM) identifies the longest-duration path through a project dependency network.

The critical path determines the minimum possible project duration under the model's assumptions.

Important concepts:

- Earliest start
- Earliest finish
- Latest start
- Latest finish
- Slack
- Critical activities

### 24.17.5 Program Evaluation and Review Technique

PERT models activity durations as uncertain.

A common expected-time approximation is:

\[
t_e=\frac{a+4m+b}{6}
\]

Where:

- \(a\): optimistic estimate
- \(m\): most likely estimate
- \(b\): pessimistic estimate

This formula assumes a particular approximation to the activity-time distribution and should not be treated as a universal probability model.

### 24.17.6 Resource-Constrained Project Scheduling

This problem schedules activities while respecting limited resources.

Examples:

- Limited engineering staff
- Limited computing capacity
- Restricted machinery
- Budget constraints
- Shared laboratory equipment

### 24.17.7 Cloud Job Scheduling

Cloud scheduling allocates workloads to computing resources.

Objectives include:

- Minimize execution time
- Minimize cost
- Maximize utilization
- Meet service-level objectives
- Reduce energy consumption
- Maintain fault tolerance

---

## 24.18 Multi-Agent Systems and Reinforcement Learning

### 24.18.1 Multi-Agent Systems

A multi-agent system consists of multiple autonomous agents interacting in a shared environment.

Agents may have:

- Individual objectives
- Partial information
- Different capabilities
- Shared resources
- Competing or cooperating goals

Examples:

- Autonomous vehicles
- Smart-grid controllers
- Trading agents
- Distributed robots
- Cybersecurity agents
- Cloud schedulers

### 24.18.2 Cooperative and Competitive Agents

**Cooperative agents** coordinate to achieve shared goals.

**Competitive agents** pursue conflicting objectives.

**Mixed environments** contain both cooperation and competition.

### 24.18.3 Markov Decision Processes

A Markov Decision Process (MDP) models sequential decision-making under uncertainty.

An MDP is commonly defined by:

\[
(S,A,P,R,\gamma)
\]

Where:

- \(S\): states
- \(A\): actions
- \(P\): transition probabilities
- \(R\): reward function
- \(\gamma\): discount factor

The Markov property means the next-state distribution depends on the current state and action, rather than the full history, under the chosen state representation.

### 24.18.4 Reinforcement Learning

Reinforcement Learning (RL) trains an agent to select actions that maximize expected cumulative reward.

Core components:

- Agent
- Environment
- State
- Action
- Reward
- Policy
- Value function
- Transition model

### 24.18.5 Q-Learning

Q-learning estimates action values.

\[
Q(s,a)\leftarrow Q(s,a)+
\alpha
\left[
r+\gamma\max_{a'}Q(s',a')-Q(s,a)
\right]
\]

Where:

- \(\alpha\): learning rate
- \(r\): reward
- \(\gamma\): discount factor
- \(s'\): next state

### 24.18.6 Multi-Agent Reinforcement Learning

Multi-Agent Reinforcement Learning (MARL) studies learning when multiple agents interact.

Challenges:

- Non-stationary environments
- Coordination
- Competition
- Credit assignment
- Partial observability
- Communication
- Scalability

### 24.18.7 Game Theory and Reinforcement Learning

Game theory provides mathematical models of strategic interaction.

Reinforcement learning provides methods for agents to learn behavior through experience.

Their combination supports:

- Self-play
- Strategic planning
- Multi-agent control
- Market simulation
- Distributed resource allocation
- Autonomous negotiation

### 24.18.8 HEMS and Energy Optimization Example

A Home Energy Management System (HEMS) can use optimization and reinforcement learning to coordinate:

- Solar photovoltaic generation
- Battery storage
- Household consumption
- Grid import and export
- Flexible appliances
- Electricity prices

Conceptual architecture:

```text
PV Generation ----+
                  |
Battery ---------+
                  |
Household Load ---+----> HEMS Controller
                  |             |
Grid Connection --+             v
                         Optimization / RL
                                  |
                    +-------------+-------------+
                    |             |             |
                    v             v             v
                Battery       Appliance      Grid
                Control       Scheduling    Exchange
```

Possible objectives:

- Minimize electricity cost
- Reduce peak demand
- Increase self-consumption
- Reduce carbon emissions
- Maintain comfort and service constraints

**Recall:** Multi-agent systems model interacting autonomous entities; MDPs and reinforcement learning model sequential decisions under uncertainty.

---

## 24.19 Operations Research in Computing and Engineering

### 24.19.1 CPU and Task Scheduling

Optimization can improve:

- Processor utilization
- Task completion time
- Deadline satisfaction
- Energy efficiency
- Fairness

### 24.19.2 Cloud Resource Allocation

Cloud platforms allocate:

- CPU
- Memory
- Storage
- Network bandwidth
- Accelerators
- Virtual machines
- Containers

Optimization objectives may include cost, utilization, latency, and availability.

### 24.19.3 Distributed Systems

OR methods support:

- Replica placement
- Load balancing
- Service placement
- Data-center capacity planning
- Network topology design
- Failure recovery

### 24.19.4 Database Optimization

Decision and optimization methods can support:

- Query-plan selection
- Index selection
- Workload scheduling
- Storage tiering
- Data partitioning
- Cache allocation

Database query optimization is a particularly important example of cost-based optimization.

### 24.19.5 Cybersecurity

Game theory models interactions between attackers and defenders.

Potential applications:

- Security investment
- Honeypot placement
- Threat-response planning
- Attack-surface prioritization
- Resource allocation
- Security monitoring
- Defensive strategy selection

An attacker-defender model may be represented as:

```text
Attacker
   |
   | Selects attack strategy
   v
Target / System
   ^
   | Defensive controls
   |
Defender
```

This is a modelling framework, not an assumption that real attacks or defenses always follow perfectly rational strategies.

### 24.19.6 Robotics

Robotics uses optimization for:

- Path planning
- Motion planning
- Trajectory optimization
- Multi-robot coordination
- Task allocation
- Energy management

### 24.19.7 Fintech and Payment Systems

Optimization can improve:

- Transaction routing
- Fraud investigation allocation
- Merchant onboarding
- Settlement liquidity
- Terminal fleet maintenance
- Risk-based monitoring
- Reconciliation workflows

For example, a payment router may choose among eligible acquirers based on a weighted objective:

\[
Cost=
w_1(\text{Fees})+
w_2(\text{Latency})+
w_3(\text{Failure Risk})
\]

The router must also satisfy hard constraints such as:

- Merchant eligibility
- Card-scheme rules
- Geographic restrictions
- Acquirer availability
- Regulatory requirements
- Risk policies

A lower-cost route is not necessarily acceptable if it violates a compliance or routing constraint.

---

## 24.20 Practical Tools and Software

### 24.20.1 Python Optimization Libraries

| Library | Purpose |
|---|---|
| NumPy | Numerical computing |
| SciPy | Scientific and numerical optimization |
| pandas | Data analysis |
| CVXPY | Convex optimization modelling |
| PuLP | Linear and mixed-integer programming |
| Pyomo | Optimization modelling |
| OR-Tools | Routing, scheduling, and optimization |
| HiGHS | LP and MIP solver |
| NetworkX | Graph algorithms |
| SimPy | Discrete-event simulation |
| Mesa | Agent-based modelling |
| SALib | Sensitivity analysis |

### 24.20.2 Commercial and Open-Source Solvers

| Solver | Category |
|---|---|
| HiGHS | Open-source LP, MIP, and QP solver |
| CBC | Open-source mixed-integer solver |
| GLPK | Open-source LP and MIP solver |
| SCIP | Optimization solver framework |
| Gurobi | Commercial optimization solver |
| IBM ILOG CPLEX | Commercial optimization solver |
| Mosek | Commercial mathematical optimization solver |

Licensing and academic-use terms differ. Verify the current license before using a solver in a commercial system.

### 24.20.3 Game-Theory and Simulation Tools

- Gambit — game-theory modelling and analysis
- Nashpy — two-player game analysis
- Mesa — agent-based modelling
- SimPy — discrete-event simulation
- PettingZoo — multi-agent reinforcement-learning environments
- Gymnasium — reinforcement-learning environments
- Stable-Baselines3 — reinforcement-learning algorithms
- Ray RLlib — scalable reinforcement learning

### 24.20.4 Visualization Tools

- Matplotlib
- Plotly
- NetworkX visualization
- Graphviz
- Jupyter Notebook
- Streamlit

### 24.20.5 Recommended Learning Stack

A practical learning environment:

```text
Python
  |
  +-- NumPy / SciPy
  |
  +-- pandas
  |
  +-- CVXPY / Pyomo / PuLP
  |
  +-- OR-Tools / HiGHS
  |
  +-- NetworkX
  |
  +-- SimPy / Mesa
  |
  +-- Gymnasium / PettingZoo
  |
  +-- Matplotlib / Plotly
  |
  +-- Jupyter / Git
```

---

## 24.21 Practical Labs and Projects

The following projects progress from mathematical modelling to applied optimization and multi-agent decision systems.

### Lab 1 — Mathematical Optimization Fundamentals

**Objectives:**

- Define decision variables.
- Build objective functions.
- Express constraints.
- Identify feasible regions.
- Compare feasible and optimal solutions.

**Deliverables:**

- Mathematical model
- Constraint analysis
- Solution report

### Lab 2 — Linear Programming Production Planner

**Objectives:**

- Model a production planning problem.
- Define resource constraints.
- Maximize profit.
- Solve using SciPy or PuLP.
- Perform sensitivity analysis.

**Deliverables:**

- LP model
- Solver output
- Resource utilization report

### Lab 3 — Transportation Optimization

**Objectives:**

- Model multiple suppliers and destinations.
- Minimize transportation costs.
- Respect supply and demand constraints.
- Compare alternative routes.

**Tools:** PuLP, OR-Tools, or Pyomo.

**Deliverables:**

- Transportation matrix
- Optimal allocation
- Cost comparison

### Lab 4 — Knapsack and Integer Programming

**Objectives:**

- Select projects under a budget.
- Use binary variables.
- Compare integer and relaxed solutions.
- Explore branch-and-bound behavior.

**Deliverables:**

- Integer optimization model
- Project selection
- Optimality report

### Lab 5 — Vehicle Routing Simulation

**Objectives:**

- Define delivery locations.
- Create distance matrices.
- Assign vehicles.
- Respect capacity constraints.
- Compare route plans.

**Tools:** OR-Tools, NetworkX.

**Deliverables:**

- Route visualization
- Vehicle assignments
- Total distance and cost

### Lab 6 — Game Theory and Nash Equilibrium

**Objectives:**

- Define players and strategies.
- Build payoff matrices.
- Identify best responses.
- Find pure-strategy equilibria.
- Explore mixed strategies.

**Tools:** Python, Nashpy.

**Deliverables:**

- Payoff matrix
- Equilibrium analysis
- Strategic interpretation

### Lab 7 — Repeated Prisoner's Dilemma

**Objectives:**

- Implement several strategies.
- Simulate repeated interactions.
- Compare cooperation and defection.
- Study reputation and retaliation.

**Deliverables:**

- Strategy implementations
- Tournament results
- Cooperation analysis

### Lab 8 — Auction Simulation

**Objectives:**

- Simulate first-price auctions.
- Simulate second-price auctions.
- Compare bidding strategies.
- Examine revenue and allocation efficiency.

**Deliverables:**

- Auction simulator
- Bid distributions
- Revenue analysis

### Lab 9 — Queueing Theory for an API Service

**Objectives:**

- Model request arrivals.
- Define service rates.
- Calculate utilization.
- Estimate queue length and waiting time.
- Simulate multiple workers.

**Tools:** SimPy.

**Deliverables:**

- Queue simulation
- Throughput and latency metrics
- Capacity recommendations

### Lab 10 — Cloud Resource Allocation

**Objectives:**

- Model CPU and memory demand.
- Allocate workloads to virtual machines or containers.
- Minimize cost.
- Respect resource and availability constraints.

**Deliverables:**

- Resource allocation model
- Utilization dashboard
- Cost comparison

### Lab 11 — Inventory Optimization

**Objectives:**

- Implement EOQ.
- Calculate reorder points.
- Model safety stock.
- Simulate uncertain demand.
- Compare stockout and holding costs.

**Deliverables:**

- Inventory model
- Demand simulation
- Replenishment policy

### Lab 12 — HEMS Energy Optimization

**Objectives:**

- Simulate PV generation.
- Model household demand.
- Model battery capacity and efficiency.
- Optimize charging and discharging.
- Minimize energy cost while respecting operational constraints.

**Tools:** Python, NumPy, SciPy, CVXPY.

**Deliverables:**

- Energy simulation
- Optimization model
- Battery schedule
- Cost and grid-import comparison

### Lab 13 — Multi-Agent Resource Allocation

**Objectives:**

- Create several autonomous agents.
- Define shared resources.
- Implement cooperative or competitive strategies.
- Evaluate fairness and efficiency.
- Compare centralized and distributed decisions.

**Tools:** Mesa or PettingZoo.

**Deliverables:**

- Multi-agent simulation
- Resource allocation results
- Strategy comparison

### Lab 14 — Cybersecurity Attacker-Defender Game

**Objectives:**

- Model an abstract system with several assets.
- Define defender security investments.
- Define attacker target choices.
- Assign costs and impact values.
- Analyze equilibrium and defensive resource allocation.

**Deliverables:**

- Payoff model
- Strategy matrix
- Defensive investment analysis

Keep the project simulation-based or use a controlled, authorized environment.

### Lab 15 — Payment Routing Optimization

**Objectives:**

- Model several eligible acquirers.
- Define fees, latency, and reliability.
- Add routing eligibility constraints.
- Optimize routing decisions.
- Compare static and dynamic routing.

**Deliverables:**

- Routing model
- Cost and latency comparison
- Constraint validation
- Simulation report

### Lab 16 — End-to-End Operations Research Project

Select one domain:

- Supply-chain optimization
- Smart-grid energy management
- Cloud workload scheduling
- Payment routing
- Autonomous fleet coordination
- Multi-agent cybersecurity
- Financial portfolio optimization

**Deliverables:**

1. Problem statement
2. System assumptions
3. Mathematical model
4. Decision variables
5. Objective functions
6. Constraints
7. Solver or simulation implementation
8. Baseline comparison
9. Sensitivity analysis
10. Results and limitations
11. Reproducible project documentation

### Practical Project Guidelines

- Start with small datasets and synthetic scenarios.
- Define assumptions explicitly.
- Validate the model against simple hand-calculated examples.
- Compare optimization results with reasonable baselines.
- Measure runtime and solution quality.
- Distinguish exact solutions from heuristic results.
- Test sensitivity to uncertain inputs.
- Avoid treating model outputs as unquestionable real-world decisions.
- Include operational, ethical, regulatory, and safety constraints where relevant.

---

## 24.22 Mastery Checklist

### Mathematical Foundations

- [ ] Understand sets, functions, vectors, and matrices.
- [ ] Work with probability and conditional probability.
- [ ] Calculate expected values and variance.
- [ ] Understand derivatives, gradients, and Hessians.
- [ ] Explain convexity and feasible regions.

### Optimization

- [ ] Define decision variables and objective functions.
- [ ] Formulate constraints.
- [ ] Distinguish feasible and optimal solutions.
- [ ] Understand linear programming.
- [ ] Explain Simplex and interior-point methods.
- [ ] Understand duality and sensitivity analysis.
- [ ] Model integer and binary decisions.
- [ ] Understand nonlinear and convex optimization.
- [ ] Explain Lagrange multipliers and KKT conditions.

### Game Theory

- [ ] Identify players, strategies, and payoffs.
- [ ] Construct strategic-form games.
- [ ] Identify dominant and dominated strategies.
- [ ] Calculate best responses.
- [ ] Find Nash equilibria.
- [ ] Distinguish pure and mixed strategies.
- [ ] Understand Prisoner's Dilemma and coordination games.
- [ ] Explain zero-sum and non-zero-sum games.
- [ ] Understand repeated and extensive-form games.
- [ ] Explain Bayesian games and incomplete information.
- [ ] Understand cooperative games and Shapley value.
- [ ] Explain mechanism design and auctions.

### Decision Theory and Simulation

- [ ] Understand decision-making under certainty, risk, and uncertainty.
- [ ] Explain expected utility.
- [ ] Understand MCDA and AHP.
- [ ] Implement dynamic programming.
- [ ] Explain Bellman equations.
- [ ] Understand stochastic programming.
- [ ] Distinguish robust and chance-constrained optimization.
- [ ] Implement Monte Carlo simulation.
- [ ] Understand discrete-event and agent-based simulation.

### Applied Operations Research

- [ ] Apply queueing theory.
- [ ] Use Little's Law.
- [ ] Understand M/M/1 and M/M/c queues.
- [ ] Model shortest-path and flow problems.
- [ ] Understand inventory and supply-chain optimization.
- [ ] Apply scheduling and project planning.
- [ ] Understand multi-agent systems and reinforcement learning.
- [ ] Apply optimization to computing and engineering problems.

### Tools and Projects

- [ ] Use NumPy and SciPy.
- [ ] Build models using PuLP, Pyomo, or CVXPY.
- [ ] Use OR-Tools or another optimization solver.
- [ ] Work with NetworkX.
- [ ] Simulate queues with SimPy.
- [ ] Explore game theory with Gambit or Nashpy.
- [ ] Build agent-based models.
- [ ] Perform sensitivity and scenario analysis.
- [ ] Complete at least one end-to-end optimization project.

---

## 24.23 Quick Revision

| Concept | Core Meaning |
|---|---|
| Game theory | Mathematical study of strategic interactions |
| Operations research | Mathematical optimization and decision science |
| Decision variable | A controllable model variable |
| Objective function | Measure to minimize or maximize |
| Constraint | Restriction on feasible decisions |
| Feasible solution | Solution satisfying all constraints |
| Optimal solution | Best feasible solution under the objective |
| Linear programming | Optimization with linear objectives and constraints |
| Integer programming | Optimization with integer decision variables |
| Binary programming | Optimization with 0/1 decisions |
| MILP | Mixed-integer linear programming |
| Convex optimization | Optimization over convex objectives and feasible sets |
| Gradient descent | Iterative first-order optimization method |
| KKT conditions | Conditions for constrained optimization |
| Nash equilibrium | Stability against unilateral deviations |
| Dominant strategy | Strategy at least as good as alternatives for every opponent choice |
| Mixed strategy | Probability distribution over strategies |
| Prisoner's Dilemma | Individual incentives can produce collectively inferior outcomes |
| Bayesian game | Strategic game with incomplete information |
| Shapley value | Average marginal-contribution allocation |
| Mechanism design | Designing rules to shape strategic behavior |
| Auction | Mechanism for allocating goods or resources through bids |
| Dynamic programming | Solving overlapping subproblems using stored results |
| Bellman equation | Recursive relationship between current and future value |
| Stochastic optimization | Optimization under uncertainty |
| Robust optimization | Decisions designed to withstand defined uncertainty |
| Monte Carlo | Repeated random sampling for estimation |
| Queueing theory | Mathematical study of waiting and service systems |
| Little's Law | \(L=\lambda W\) |
| Critical path | Longest-duration dependency path in a project |
| MDP | Model of sequential decisions under uncertainty |
| Reinforcement learning | Learning actions through rewards and interaction |
| Multi-agent system | Multiple interacting autonomous agents |

---

## 24.24 Essential Equations

**General optimization**

\[
\min/\max\ f(x)
\]

Subject to:

\[
g_i(x)\leq0,\qquad h_j(x)=0
\]

**Linear programming**

\[
\max c^Tx
\]

Subject to:

\[
Ax\leq b,\qquad x\geq0
\]

**Expected value**

\[
E[X]=\sum_i x_iP(X=x_i)
\]

**Variance**

\[
Var(X)=E[(X-E[X])^2]
\]

**Gradient descent**

\[
x_{t+1}=x_t-\eta\nabla f(x_t)
\]

**Lagrangian**

\[
\mathcal{L}(x,\lambda)=f(x)+\lambda g(x)
\]

**Nash equilibrium condition**

\[
u_i(s_i^*,s_{-i}^*)\geq
u_i(s_i,s_{-i}^*)
\]

**Shapley value**

\[
\phi_i(v)=
\sum_{S\subseteq N\setminus\{i\}}
\frac{|S|!(n-|S|-1)!}{n!}
[v(S\cup\{i\})-v(S)]
\]

**Bellman equation**

\[
V(s)=\max_a
\left[
R(s,a)+\gamma\sum_{s'}P(s'|s,a)V(s')
\right]
\]

**Q-learning update**

\[
Q(s,a)\leftarrow Q(s,a)+
\alpha[r+\gamma\max_{a'}Q(s',a')-Q(s,a)]
\]

**Little's Law**

\[
L=\lambda W
\]

**M/M/1 utilization**

\[
\rho=\frac{\lambda}{\mu}
\]

**M/M/1 average time in system**

\[
W=\frac{1}{\mu-\lambda}
\]

**Economic Order Quantity**

\[
EOQ=\sqrt{\frac{2DS}{H}}
\]

**PERT expected duration**

\[
t_e=\frac{a+4m+b}{6}
\]

---

## 24.25 Final Conceptual Model

Game theory and operations research provide mathematical foundations for making decisions in complex systems.

```text
          GAME THEORY & OPERATIONS RESEARCH
                         |
          +--------------+---------------+
          |              |               |
          v              v               v
      Mathematics    Decision Science   Modelling
          |              |               |
          v              v               v
      Probability    Decision Theory   Constraints
      Linear Algebra  Utility          Variables
      Calculus        Risk             Objectives
          |              |               |
          +--------------+---------------+
                         |
             +-----------+-----------+
             |                       |
             v                       v
        Game Theory            Optimization
             |                       |
       +-----+-----+           +-----+------+
       |           |           |            |
       v           v           v            v
   Equilibria   Mechanisms     Linear     Nonlinear
   Strategies   Auctions       Integer    Stochastic
   Cooperation  Negotiation    Dynamic    Robust
       |           |           |            |
       +-----------+-----------+------------+
                         |
                         v
               Simulation & Algorithms
                         |
                         v
              Computing / Engineering
                         |
                         v
               Practical Decisions
```

The central lesson is that good decision-making requires more than selecting the largest payoff or smallest cost. A useful model must represent the actual constraints, incentives, uncertainty, competing objectives, and behavior of the system.

Game theory helps understand how decision-makers interact. Operations research helps determine how resources and actions should be allocated. Together, they form a powerful foundation for intelligent, efficient, and strategic systems.

---

## 24.26 Transition to the Next Topic

# 25 · BIOINFORMATICS & COMPUTATIONAL BIOLOGY

The next topic applies computer science, mathematics, statistics, and algorithms to biological systems.

It will cover:

- Biological foundations for computing
- DNA, RNA, and proteins
- Genomics and transcriptomics
- Sequence alignment
- Genome assembly
- Phylogenetics
- Biological databases
- Structural bioinformatics
- Protein structure and function
- Systems biology
- Computational drug discovery
- Machine learning in biology
- Single-cell analysis
- Biological networks
- Medical and clinical data analysis
- Reproducible computational biology workflows

**Connection:** Operations research optimizes decisions in complex systems; computational biology applies algorithms, statistical models, and optimization to understand complex biological systems.

