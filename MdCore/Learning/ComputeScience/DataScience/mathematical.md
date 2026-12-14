# **Volume I — Data Science**

## **Chapter 03 — Mathematical Foundations**

**Central question:** What mathematical language and structures allow us to represent data, describe relationships, quantify uncertainty, build models, and optimize intelligent systems?

Mathematics is the formal foundation of data science. Probability, statistics, machine learning, deep learning, causal inference, and optimization all depend on mathematical structures.

This chapter develops those foundations from mathematical reasoning to computational mathematics.

### **03.01 — Mathematical Language, Notation, and Abstraction**

Mathematics provides a precise language for describing quantities, relationships, structures, and transformations.

**Core concepts**

| Concept    | Meaning                                 |
| ---------- | --------------------------------------- |
| Symbol     | Representation of a mathematical object |
| Constant   | Fixed value                             |
| Variable   | Quantity that can change                |
| Parameter  | Value defining a mathematical model     |
| Expression | Combination of mathematical symbols     |
| Equation   | Statement of equality                   |
| Inequality | Statement of ordered relationship       |
| Function   | Mapping between inputs and outputs      |
| Operator   | Rule acting on mathematical objects     |
| Proof      | Logical demonstration of a claim        |

**Common notation**

- \\(x,y,z\\): variables.
- \\(\theta,\beta,\lambda\\): parameters.
- \\(\sum\\): summation.
- \\(\prod\\): product.
- \\(\forall\\): for all.
- \\(\exists\\): there exists.
- \\(\in\\): belongs to a set.
- \\(\subseteq\\): subset.
- \\(\approx\\): approximately equal.
- \\(\propto\\): proportional to.
- \\(\mathbb{R}\\): real numbers.
- \\(\mathbb{N}\\): natural numbers.
- \\(\mathbb{Z}\\): integers.
- \\(\mathbb{Q}\\): rational numbers.
- \\(\mathbb{C}\\): complex numbers.

**Mathematical abstraction**

Abstraction removes irrelevant details to focus on essential structure.

For example, a battery energy system can be represented using:

- State: battery state of charge.
- Input: charging or discharging power.
- Parameters: capacity and efficiency.
- Constraints: minimum and maximum charge.
- Objective: minimize cost or maximize self-consumption.

The mathematical representation allows the system to be studied without reproducing every physical detail.

### **03.02 — Logic and Mathematical Reasoning**

Logic establishes the rules for valid mathematical arguments and formal reasoning.

**Propositional logic**

A proposition is a statement that is either true or false.

Important operators:

| Operator | Symbol                   | Meaning               |
| -------- | ------------------------ | --------------------- |
| NOT      | \\(\neg P\\)             | Negation              |
| AND      | \\(P\land Q\\)           | Both true             |
| OR       | \\(P\lor Q\\)            | At least one true     |
| XOR      | \\(P\oplus Q\\)          | Exactly one true      |
| IMPLIES  | \\(P\Rightarrow Q\\)     | If P, then Q          |
| IFF      | \\(P\Leftrightarrow Q\\) | Both imply each other |

**Predicate logic**

Extends propositions using variables and quantifiers.

- Universal quantifier: \\(\forall x\\), for every \\(x\\).
- Existential quantifier: \\(\exists x\\), there exists an \\(x\\).

**Example:**

\\[ \forall x\in\mathbb{R},\quad x^2\geq 0 \\]

Every real number has a nonnegative square.

**Proof techniques**

1. Direct proof.
2. Proof by contradiction.
3. Proof by contrapositive.
4. Mathematical induction.
5. Proof by construction.
6. Proof by cases.

**Importance in data science**

- Formal algorithm correctness.
- Statistical hypothesis formulation.
- Constraint verification.
- Database query logic.
- Type systems and program verification.
- Mathematical proofs of convergence and bounds.

### **03.03 — Set Theory and Relations**

Set theory describes collections of mathematical objects and their relationships.

**Basic concepts**

- Set: Collection of distinct elements.
- Element: Member of a set.
- Subset: Set contained within another set.
- Universal set: Entire domain under consideration.
- Empty set: Set containing no elements.
- Power set: Set of all subsets.

**Set operations**

| Operation         | Symbol             | Meaning                 |
| ----------------- | ------------------ | ----------------------- |
| Union             | \\(A\cup B\\)      | Elements in either set  |
| Intersection      | \\(A\cap B\\)      | Elements common to both |
| Difference        | \\(A\setminus B\\) | Elements in A but not B |
| Complement        | \\(A^c\\)          | Elements outside A      |
| Cartesian product | \\(A\times B\\)    | Ordered pairs           |

**Important laws**

\\[ A\cup B=B\cup A \\]

\\[ A\cap B=B\cap A \\]

\\[ A\cap(B\cup C) =(A\cap B)\cup(A\cap C) \\]

**Relations**

A relation describes connections between elements.

Important properties:

- Reflexive.
- Symmetric.
- Antisymmetric.
- Transitive.

Equivalence relations and partial orders are especially important.

**Applications**

- Dataset partitioning.
- Database relational models.
- Graph structures.
- Probability sample spaces.
- Feature and label spaces.
- Classification and clustering.

### **03.04 — Functions, Mappings, and Transformations**

A function maps inputs from a domain to outputs in a codomain.

\\[ f:X\rightarrow Y \\]

For every valid input \\(x\\), the function produces exactly one output \\(f(x)\\).

**Important concepts**

| Concept     | Meaning                                    |
| ----------- | ------------------------------------------ |
| Domain      | Valid input values                         |
| Codomain    | Declared output space                      |
| Range       | Outputs actually produced                  |
| Injective   | Different inputs produce different outputs |
| Surjective  | Every codomain element is reached          |
| Bijective   | Both injective and surjective              |
| Inverse     | Reverses a bijective mapping               |
| Composition | Applies one function after another         |

**Common function families**

- Linear and affine.
- Polynomial.
- Exponential.
- Logarithmic.
- Trigonometric.
- Piecewise.
- Rational.
- Sigmoid and other activation functions.

**Transformations in data science**

- Normalization.
- Standardization.
- Log transformation.
- Feature encoding.
- Dimensionality reduction.
- Nonlinear feature mapping.

**Example: Standardization**

\\[ z=\frac{x-\mu}{\sigma} \\]

This transforms observations into standardized units using the mean \\(\mu\\) and standard deviation \\(\sigma\\).

It is particularly useful when model features have different numerical scales.

### **03.05 — Algebra and Mathematical Structures**

Algebra studies mathematical operations and the relationships between quantities.

It provides the foundation for equations, optimization, matrix operations, and mathematical modeling.

**Major branches**

| Branch             | Main focus                |
| ------------------ | ------------------------- |
| Elementary algebra | Variables and equations   |
| Abstract algebra   | Groups, rings, fields     |
| Linear algebra     | Vectors and matrices      |
| Boolean algebra    | Binary logical operations |
| Polynomial algebra | Polynomial expressions    |
| Numerical algebra  | Computational solutions   |

**Fundamental operations**

- Addition and subtraction.
- Multiplication and division.
- Exponents and roots.
- Factorization.
- Equation solving.
- Inequalities.

**Algebraic structures**

An algebraic structure is a set equipped with one or more operations.

- Semigroup: Associative binary operation.
- Monoid: Semigroup with an identity element.
- Group: Monoid with inverses.
- Ring: Supports addition and multiplication with defined algebraic properties.
- Field: Supports addition, subtraction, multiplication, and division by nonzero elements.

These structures are important in cryptography, coding theory, linear algebra, and computational mathematics.

**Applications in data science**

- Deriving regression equations.
- Solving optimization problems.
- Manipulating probability expressions.
- Representing model parameters.
- Constructing mathematical algorithms.

### **03.06 — Geometry and Coordinate Systems**

Geometry studies shapes, distances, positions, dimensions, and spatial relationships.

In data science, geometric reasoning is especially important because datasets can be represented as points in multidimensional spaces.

**Important concepts**

- Points, lines, planes, and surfaces.
- Distance and displacement.
- Angles and orientation.
- Coordinate systems.
- Geometric transformations.
- Dimensions and spatial relationships.

**Common coordinate systems**

1. Cartesian coordinates.
2. Polar coordinates.
3. Cylindrical coordinates.
4. Spherical coordinates.
5. Geographic coordinates: latitude and longitude.

**Distance metrics**

Euclidean distance:

\\[ d(x,y)=\sqrt{\sum\_{i=1}^{n}(x_i-y_i)^2} \\]

Manhattan distance:

\\[ d(x,y)=\sum\_{i=1}^{n}|x_i-y_i| \\]

Minkowski distance:

\\[ d_p(x,y)= \left(\sum\_{i=1}^{n}|x_i-y_i|^p\right)^{1/p} \\]

Cosine similarity:

\\[ \operatorname{sim}(x,y)= \frac{x\cdot y}{\\|x\\|\\|y\\|} \\]

**Applications**

- K-nearest neighbors.
- Clustering.
- Computer vision.
- Spatial analytics.
- Recommendation systems.
- Embedding similarity.
- Geospatial modeling.

**Important limitation:** Distance measurements become less intuitive in high-dimensional spaces. This is related to the curse of dimensionality.

### **03.07 — Trigonometry and Periodic Phenomena**

Trigonometry studies relationships between angles and lengths, particularly through trigonometric functions.

It is essential for understanding waves, oscillations, rotations, periodic behavior, and signal processing.

**Fundamental functions**

\\[ \sin(\theta),\quad \cos(\theta),\quad \tan(\theta) \\]

**Important identities**

\\[ \sin^2(\theta)+\cos^2(\theta)=1 \\]

\\[ \tan(\theta)=\frac{\sin(\theta)}{\cos(\theta)} \\]

**Radians and degrees**

\\[ 180^\circ=\pi\text{ radians} \\]

Radians are particularly important in calculus and signal processing.

**Periodic functions**

A general sinusoidal signal can be represented as:

\\[ x(t)=A\sin(2\pi ft+\phi) \\]

Where:

- \\(A\\): Amplitude.
- \\(f\\): Frequency.
- \\(t\\): Time.
- \\(\phi\\): Phase.

**Applications**

- Fourier analysis.
- Audio and image processing.
- Electrical engineering.
- Solar generation modeling.
- Seasonal time-series analysis.
- Robotics and motion estimation.
- Communication systems.

For example, periodic daily or seasonal patterns in electricity consumption can be represented using sinusoidal features.

### **03.08 — Calculus: Limits, Continuity, and Differentiation**

Calculus studies change and accumulation.

It provides the mathematical foundation for gradient-based optimization, neural-network training, and continuous scientific modeling.

**Limits**

A limit describes the value a function approaches as its input approaches a particular point.

\\[ \lim\_{x\rightarrow a}f(x)=L \\]

**Continuity**

A function is continuous at \\(a\\) when:

1. \\(f(a)\\) exists.
2. The limit exists.
3. The limit equals the function value.

\\[ \lim\_{x\rightarrow a}f(x)=f(a) \\]

**Differentiation**

A derivative measures the instantaneous rate of change of a function.

\\[ f'(x)= \lim\_{h\rightarrow0} \frac{f(x+h)-f(x)}{h} \\]

**Important differentiation rules**

- Power rule.
- Product rule.
- Quotient rule.
- Chain rule.
- Sum rule.

**Common derivatives**

\\[ \frac{d}{dx}x^n=nx^{n-1} \\]

\\[ \frac{d}{dx}e^x=e^x \\]

\\[ \frac{d}{dx}\ln x=\frac{1}{x} \\]

**Applications**

- Gradient descent.
- Neural-network backpropagation.
- Sensitivity analysis.
- Continuous optimization.
- Physical system modeling.
- Economic marginal analysis.

**Key concept:** A derivative tells us how sensitive an output is to a small change in its input.

### **03.09 — Integral Calculus**

Integration studies accumulation, area, and continuous quantities.

It is closely related to differentiation through the fundamental theorem of calculus.

**Indefinite integral**

\\[ \int f(x)\\,dx=F(x)+C \\]

Where \\(F'(x)=f(x)\\).

**Definite integral**

\\[ \int_a^b f(x)\\,dx \\]

Represents accumulated signed area over an interval.

**Important concepts**

- Antiderivatives.
- Integration by substitution.
- Integration by parts.
- Definite and indefinite integrals.
- Numerical integration.
- Improper integrals.
- Multiple integrals.

**Applications in data science**

- Probability density functions.
- Expected values.
- Continuous probability distributions.
- Signal processing.
- Continuous-time system modeling.
- Physics-based simulation.
- Energy consumption calculations.

For example, if \\(P(t)\\) represents electrical power, energy consumed over a time interval is:

\\[ E=\int\_{t_0}^{t_1}P(t)\\,dt \\]

This is useful when analyzing continuous power and energy behavior in an energy management system.

### **03.10 — Multivariable Calculus and Vector Calculus**

Real-world systems often depend on multiple variables simultaneously.

Multivariable calculus extends differentiation and integration to functions with several inputs.

**Multivariable function**

\\[ f:\mathbb{R}^n\rightarrow\mathbb{R} \\]

Example:

\\[ f(x,y,z)=x^2+y^2+z^2 \\]

**Partial derivatives**

A partial derivative measures the rate of change with respect to one variable while holding other variables constant.

\\[ \frac{\partial f}{\partial x} \\]

**Gradient**

The gradient collects all first-order partial derivatives:

\\[ \nabla f= \begin{bmatrix} \frac{\partial f}{\partial x_1}\\\ \frac{\partial f}{\partial x_2}\\\ \vdots\\\ \frac{\partial f}{\partial x_n} \end{bmatrix} \\]

It points in the direction of steepest local increase for a differentiable scalar function.

**Other important concepts**

- Directional derivatives.
- Jacobian matrices.
- Hessian matrices.
- Divergence.
- Curl.
- Line integrals.
- Surface integrals.
- Volume integrals.
- Gradient fields.

**Jacobian**

Describes first-order derivatives of a vector-valued function.

\\[ J\_{ij}=\frac{\partial f_i}{\partial x_j} \\]

**Hessian**

Contains second-order partial derivatives of a scalar-valued function.

\\[ H\_{ij}= \frac{\partial^2 f}{\partial x_i\partial x_j} \\]

**Applications**

- Backpropagation.
- Multivariable optimization.
- Robotics and motion control.
- Fluid dynamics.
- Neural-network sensitivity.
- Physical simulation.
- Reinforcement learning.

### **03.11 — Linear Algebra and Vector Spaces**

Linear algebra is one of the most important mathematical foundations of modern data science.

It studies vectors, matrices, vector spaces, linear transformations, and systems of linear equations.

**Core concepts**

| Concept               | Meaning                                                  |
| --------------------- | -------------------------------------------------------- |
| Scalar                | Single numerical value                                   |
| Vector                | Ordered collection of values                             |
| Matrix                | Rectangular array of values                              |
| Tensor                | Generalized multidimensional array                       |
| Vector space          | Set supporting vector addition and scalar multiplication |
| Basis                 | Independent vectors spanning a space                     |
| Dimension             | Number of vectors in a basis                             |
| Linear transformation | Structure-preserving mapping                             |

**Important operations**

- Vector addition and subtraction.
- Scalar multiplication.
- Dot product.
- Matrix multiplication.
- Transpose.
- Inverse.
- Norms and distances.
- Linear transformations.

**Applications**

- Dataset representation.
- Linear regression.
- Neural networks.
- Computer vision.
- Principal component analysis.
- Embeddings.
- Scientific simulation.

### **03.12 — Matrices, Decompositions, and Eigenvalues**

Matrix mathematics enables efficient representation and transformation of large datasets.

**Important concepts**

- Matrix rank.
- Determinant.
- Trace.
- Inverse and pseudoinverse.
- Eigenvalues and eigenvectors.
- Singular value decomposition (SVD).
- QR decomposition.
- Cholesky decomposition.
- Positive-definite matrices.

**Eigenvalue relationship**

\\[ Av=\lambda v \\]

Here, \\(v\\) is an eigenvector and \\(\lambda\\) its corresponding eigenvalue.

**Singular value decomposition**

\\[ A=U\Sigma V^T \\]

SVD decomposes a matrix into components that reveal its underlying structure.

**Applications**

| Technique     | Application                                       |
| ------------- | ------------------------------------------------- |
| PCA           | Dimensionality reduction                          |
| SVD           | Matrix approximation                              |
| Eigenanalysis | Stability and system analysis                     |
| QR            | Numerical least squares                           |
| Cholesky      | Efficient numerical computation                   |
| Pseudoinverse | Solving underdetermined or overdetermined systems |

### **03.13 — Discrete Mathematics and Combinatorics**

Discrete mathematics studies countable structures rather than continuously varying quantities.

It is essential for algorithms, graph analytics, probability, computer science, and optimization.

**Major topics**

1. Logic and Boolean algebra.
2. Combinatorics.
3. Permutations and combinations.
4. Graph theory.
5. Trees and networks.
6. Recurrence relations.
7. Discrete probability.
8. Number theory.
9. Discrete structures and algorithms.

**Permutations**

Order matters:

\\[ P(n,r)=\frac{n!}{(n-r)!} \\]

**Combinations**

Order does not matter:

\\[ C(n,r)=\frac{n!}{r!(n-r)!} \\]

**Graph theory**

A graph is commonly represented as:

\\[ G=(V,E) \\]

Where \\(V\\) represents vertices and \\(E\\) represents edges.

Applications include:

- Social network analysis.
- Payment transaction networks.
- Fraud detection.
- Recommendation systems.
- Knowledge graphs.
- Routing and optimization.
- Dependency analysis.

### **03.14 — Numerical Mathematics and Computational Error**

Numerical mathematics studies approximate computational solutions to mathematical problems.

Computers have finite precision, limited memory, and finite computational resources. Therefore, mathematically correct expressions can produce numerical errors.

**Important concepts**

| Concept                   | Meaning                                             |
| ------------------------- | --------------------------------------------------- |
| Floating-point arithmetic | Finite-precision number representation              |
| Round-off error           | Error from finite precision                         |
| Truncation error          | Error from approximating a mathematical process     |
| Numerical stability       | Sensitivity of an algorithm to computational errors |
| Conditioning              | Sensitivity of a problem to input perturbations     |
| Convergence               | Approach toward a solution                          |
| Error propagation         | Accumulation or transmission of errors              |

**Important numerical methods**

- Root-finding: Bisection, Newton-Raphson.
- Numerical differentiation.
- Numerical integration.
- Interpolation.
- Approximation.
- Iterative solvers.
- Numerical optimization.
- Monte Carlo methods.

**Important distinction:**

- Conditioning describes the mathematical problem.
- Stability describes the numerical algorithm used to solve it.

This distinction matters when training models, solving differential equations, and processing scientific measurements.

### **03.15 — Optimization Mathematics and Mathematical Foundations of Learning**

Optimization seeks the best solution under an objective and a set of constraints.

It is fundamental to machine learning, operations research, control systems, and reinforcement learning.

**General optimization formulation**

\\[ \min_x f(x) \\]

Subject to:

\\[ g_i(x)\leq0 \\]

\\[ h_j(x)=0 \\]

Where:

- \\(f(x)\\): Objective function.
- \\(g_i(x)\\): Inequality constraints.
- \\(h_j(x)\\): Equality constraints.

**Major optimization branches**

| Branch                      | Focus                                 |
| --------------------------- | ------------------------------------- |
| Linear optimization         | Linear objectives and constraints     |
| Nonlinear optimization      | Nonlinear functions                   |
| Convex optimization         | Convex objective and feasible regions |
| Integer optimization        | Discrete decision variables           |
| Stochastic optimization     | Uncertainty in parameters or outcomes |
| Dynamic optimization        | Decisions across time                 |
| Multiobjective optimization | Multiple competing objectives         |

**Important concepts**

- Local and global optima.
- Convexity.
- Gradient descent.
- Stochastic gradient descent.
- Momentum.
- Learning rates.
- Regularization.
- Lagrange multipliers.
- Karush–Kuhn–Tucker conditions.
- Constrained optimization.

**Connection to machine learning**

Training a model generally involves minimizing a loss function:

\\[ \theta^\*= \arg\min\_\theta \frac{1}{N}\sum\_{i=1}^{N} L(f\_\theta(x_i),y_i) \\]

Here, \\(\theta\\) represents model parameters and \\(L\\) measures prediction error.

**Connection to reinforcement learning**

An agent seeks to maximize cumulative expected reward:

\\[ \max\_\pi \mathbb{E}\_\pi \left[ \sum\_{t=0}^{T}\gamma^t r_t \right] \\]

This connects optimization mathematics to sequential decision-making.

**Practical example — Energy management**

An energy controller may optimize:

- Electricity cost.
- Battery degradation.
- Solar self-consumption.
- Grid import.
- Peak demand.

These objectives may conflict, requiring multiobjective or constrained optimization.

## **Chapter 03 — Progress**

**Mathematical Foundations**

# **15 / 15**

Chapter completed

All 15 sections completed.

## **Next — Chapter 04: Probability Theory**

This chapter will cover:

- Probability spaces and axioms.
- Events and sample spaces.
- Conditional probability.
- Independence and dependence.
- Bayes' theorem.
- Random variables.
- Discrete and continuous distributions.
- Joint, marginal, and conditional distributions.
- Expectation, variance, covariance, and correlation.
- Moment-generating functions.
- Law of large numbers.
- Central limit theorem.
- Stochastic processes.
- Markov chains.
- Monte Carlo methods.
- Probability applications in machine learning and scientific modeling.