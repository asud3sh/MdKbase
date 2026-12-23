# **Volume I — Data Science**

## **Chapter 04 — Probability Theory**

**Central question:** How can we mathematically represent uncertainty, reason about incomplete information, model random phenomena, and make decisions when outcomes are not completely predictable?

Probability theory is one of the central mathematical foundations of data science. It provides the language for uncertainty in statistics, machine learning, artificial intelligence, forecasting, scientific research, financial systems, and reinforcement learning.

Unlike deterministic mathematics, which describes relationships with fixed outcomes, probability theory allows us to reason about possible outcomes and their likelihood.

### **04.01 — Foundations of Probability Theory**

Probability theory studies random phenomena and quantifies the likelihood of events.

Its foundations developed through the mathematical study of games of chance and eventually became essential to scientific inference.

**Three major interpretations of probability:**

| Interpretation | Meaning                                      |
| -------------- | -------------------------------------------- |
| Classical      | Probability based on equally likely outcomes |
| Frequentist    | Long-run relative frequency of an event      |
| Bayesian       | Degree of belief updated using evidence      |

These interpretations provide different philosophical perspectives, but they share a mathematical framework.

**Basic probability terminology**

- Random experiment: A process with an uncertain outcome.
- Outcome: A possible result of an experiment.
- Sample space: The collection of all possible outcomes.
- Event: A subset of the sample space.
- Probability: A numerical measure of an event's likelihood.
- Random variable: A numerical representation of an experiment's outcome.

**Example:**

When rolling a fair six-sided die:

\\[ \Omega=\\{1,2,3,4,5,6\\} \\]

For the event of obtaining an even number:

\\[ A=\\{2,4,6\\} \\]

Therefore:

\\[ P(A)=\frac{3}{6}=0.5 \\]

Probability is bounded:

\\[ 0\leq P(A)\leq1 \\]

A probability of zero represents an impossible event within the specified model, while one represents certainty within that model.

### **04.02 — Probability Spaces and Axioms**

A formal probability model is defined using a probability space:

\\[ (\Omega,\mathcal{F},P) \\]

Where:

- \\(\Omega\\): Sample space.
- \\(\mathcal{F}\\): Collection of measurable events.
- \\(P\\): Probability measure.

**Sample space**

The sample space defines every possible outcome of an experiment.

Examples:

- Coin toss: \\(\\{H,T\\}\\).
- Die roll: \\(\\{1,2,3,4,5,6\\}\\).
- Temperature measurement: A continuous numerical domain.
- Payment transaction: A space of possible transaction outcomes.

**Event space**

The event space \\(\mathcal{F}\\) is a sigma-algebra: a collection of subsets of \\(\Omega\\) that contains the sample space and is closed under complements and countable unions.

This formal structure is particularly important for continuous probability models.

**Kolmogorov's three axioms**

1\. Non-negativity:

\\[ P(A)\geq0 \\]

2\. Normalization:

\\[ P(\Omega)=1 \\]

3\. Countable additivity for pairwise disjoint events:

\\[ P\left(\bigcup\_{i=1}^{\infty}A_i\right) = \sum\_{i=1}^{\infty}P(A_i) \\]

These axioms form the mathematical foundation of modern probability theory.

**Important derived rules**

Complement:

\\[ P(A^c)=1-P(A) \\]

Addition rule:

\\[ P(A\cup B)=P(A)+P(B)-P(A\cap B) \\]

For mutually exclusive events:

\\[ P(A\cup B)=P(A)+P(B) \\]

### **04.03 — Conditional Probability**

Conditional probability measures the likelihood of an event when another event is already known to have occurred.

\\[ P(A\mid B)=\frac{P(A\cap B)}{P(B)} \\]

Provided \\(P(B)>0\\).

This is one of the most important concepts in statistical reasoning and machine learning.

**Example:**

Suppose a payment system has 1,000 transactions:

- 100 are fraudulent.
- 900 are legitimate.
- 80 fraudulent transactions are flagged by a detection system.
- 90 legitimate transactions are also flagged.

The probability of fraud given that a transaction was flagged is:

\\[ P(F\mid Flagged)=\frac{80}{80+90} \\]

\\[ P(F\mid Flagged)\approx0.4706 \\]

Although the detector identifies many fraudulent transactions, only about 47.06% of flagged transactions are fraudulent.

This illustrates why detection accuracy alone can be misleading.

**Important concepts**

- Conditional probability.
- Joint probability.
- Marginal probability.
- Conditional independence.
- Chain rule of probability.
- Probability trees.

**Chain rule**

\\[ P(A\cap B)=P(A\mid B)P(B) \\]

For multiple events:

\\[ P(A_1,\ldots,A_n) = P(A_1)\prod\_{i=2}^{n} P(A_i\mid A_1,\ldots,A\_{i-1}) \\]

Applications include sequential event modeling, Bayesian networks, language models, and transaction-risk analysis.

### **04.04 — Independence and Dependence**

Two events are independent when the occurrence of one does not change the probability of the other.

Mathematically:

\\[ P(A\cap B)=P(A)P(B) \\]

Equivalently, when \\(P(B)>0\\):

\\[ P(A\mid B)=P(A) \\]

**Important distinctions**

| Concept                   | Meaning                                              |
| ------------------------- | ---------------------------------------------------- |
| Independent events        | One event does not change the probability of another |
| Dependent events          | One event changes the probability of another         |
| Mutually exclusive events | Events cannot occur together                         |
| Conditional independence  | Events are independent given another variable        |

**Important warning:** Mutually exclusive events with positive probabilities are not independent.

**Example — Payment systems**

Consider repeated payment attempts:

- A network outage can affect multiple transactions.
- Repeated failures from one terminal may share a common cause.
- A compromised merchant account may influence many transactions.

Treating these events as independent can produce incorrect fraud-risk estimates.

**Example — Machine learning**

Features may be statistically dependent:

- Temperature and electricity consumption.
- Merchant category and transaction amount.
- Battery state of charge and charging power.

Understanding dependencies helps with feature engineering, probabilistic modeling, and causal analysis.

### **04.05 — Bayes' Theorem and Bayesian Reasoning**

Bayes' theorem provides a method for updating probability estimates when new evidence becomes available.

\\[ P(A\mid B)= \frac{P(B\mid A)P(A)}{P(B)} \\]

Its components:

| Component  | Meaning                                                   |
| ---------- | --------------------------------------------------------- |
| Prior      | Initial probability \\(P(A)\\)                            |
| Likelihood | Probability of evidence given hypothesis \\(P(B\mid A)\\) |
| Evidence   | Overall probability of observed data \\(P(B)\\)           |
| Posterior  | Updated probability \\(P(A\mid B)\\)                      |

**Example — Fraud detection**

Using the earlier payment example:

- Fraudulent transactions: 10%.
- Fraud detector sensitivity: 80%.
- False-positive rate: 10%.

Then:

\\[ P(F)=0.1 \\]

\\[ P(Flagged\mid F)=0.8 \\]

\\[ P(Flagged\mid F^c)=0.1 \\]

Using Bayes' theorem:

\\[ P(F\mid Flagged)= \frac{0.8(0.1)} {0.8(0.1)+0.1(0.9)} \\]

\\[ P(F\mid Flagged)\approx0.4706 \\]

This explains why a fraud alert should not automatically be interpreted as proof of fraud.

**Bayesian updating**

In general:

\\[ Posterior\propto Likelihood\times Prior \\]

Repeated evidence can update the posterior distribution, provided the likelihood model and assumptions are appropriate.

**Applications**

- Medical diagnosis.
- Fraud detection.
- Spam filtering.
- Fault detection.
- Bayesian machine learning.
- Scientific hypothesis evaluation.
- Sensor fusion.

### **04.06 — Random Variables**

A random variable assigns numerical values to outcomes of a random experiment.

\\[ X:\Omega\rightarrow\mathbb{R} \\]

Random variables allow probability theory to work with numerical quantities rather than only abstract events.

**Two principal types**

**Discrete random variable**

Takes values from a finite or countably infinite set.

Examples:

- Number of failed transactions.
- Number of customers arriving.
- Number of defects in a production batch.

\\[ P(X=x)=p(x) \\]

**Continuous random variable**

Takes values over a continuous domain.

Examples:

- Temperature.
- Transaction processing time.
- Battery voltage.
- Solar power output.

\\[ P(a\leq X\leq b)=\int_a^b f(x)\\,dx \\]

**Probability mass function (PMF)**

For a discrete random variable:

\\[ p(x)=P(X=x) \\]

Properties:

\\[ p(x)\geq0,\qquad \sum_xp(x)=1 \\]

**Probability density function (PDF)**

For a continuous random variable, the probability density describes how probability is distributed.

\\[ f(x)\geq0 \\]

\\[ \int\_{-\infty}^{\infty}f(x)\\,dx=1 \\]

For a continuous variable:

\\[ P(X=x)=0 \\]

for any individual point \\(x\\), even though values within intervals can have positive probability.

**Cumulative distribution function (CDF)**

The CDF gives the probability that a random variable is less than or equal to a particular value.

\\[ F(x)=P(X\leq x) \\]

It applies to both discrete and continuous variables.

**Applications**

- Modeling transaction amounts.
- Forecasting electricity demand.
- Estimating system latency.
- Modeling customer arrivals.
- Analyzing sensor measurements.
- Predicting uncertain outcomes.

## **Chapter 04 — Progress**

**Probability Theory**

# **6 / 16**

Sections 04.01–04.06 completed

**Next sections**

- 04.07 Probability Distributions
- 04.08 Joint, Marginal, and Conditional Distributions
- 04.09 Expectation and Mathematical Moments
- 04.10 Variance, Covariance, and Correlation
- 04.11 Moment-Generating and Characteristic Functions
- 04.12 Law of Large Numbers and Central Limit Theorem
- 04.13 Stochastic Processes
- 04.14 Markov Chains
- 04.15 Monte Carlo Methods
- 04.16 Probability in Machine Learning and Scientific Modeling

# **Volume I — Data Science**

## **Chapter 04 — Probability Theory (Continued)**

### **04.07 — Probability Distributions**

A probability distribution describes how probabilities are assigned to the possible values of a random variable.

Distributions are essential because real-world phenomena rarely produce identical outcomes. They provide mathematical models for variation, uncertainty, frequency, and risk.

There are two broad categories:

- Discrete probability distributions.
- Continuous probability distributions.

#### **A. Discrete distributions**

**1. Bernoulli distribution**

Models a single experiment with two possible outcomes: success or failure.

\\[ X\sim Bernoulli(p) \\]

\\[ P(X=x)=p^x(1-p)^{1-x} \\]

Mean:

\\[ E[X]=p \\]

Variance:

\\[ Var(X)=p(1-p) \\]

Applications: successful payment authorization, binary classification, equipment failure.

**2. Binomial distribution**

Models the number of successes in \\(n\\) independent Bernoulli trials with constant success probability \\(p\\).

\\[ X\sim Binomial(n,p) \\]

\\[ P(X=k)= \binom nk p^k(1-p)^{n-k} \\]

Mean:

\\[ E[X]=np \\]

Variance:

\\[ Var(X)=np(1-p) \\]

Applications: number of fraudulent transactions in a batch, successful network requests, quality-control defect counts.

**3. Geometric distribution**

Models the number of independent trials until the first success.

\\[ P(X=k)=(1-p)^{k-1}p \\]

Mean:

\\[ E[X]=\frac{1}{p} \\]

Applications: retries until successful connection, attempts before successful authorization.

**4. Poisson distribution**

Models event counts over a specified interval when events occur independently at a constant average rate.

\\[ X\sim Poisson(\lambda) \\]

\\[ P(X=k)=\frac{e^{-\lambda}\lambda^k}{k!} \\]

Mean and variance:

\\[ E[X]=Var(X)=\lambda \\]

Applications: customer arrivals, server requests, equipment failures, transaction arrivals.

**5. Hypergeometric distribution**

Models sampling without replacement from a finite population.

It is useful when the probability of success changes after each selection.

Applications: quality inspection, finite inventory sampling, auditing a batch of transactions.

#### **B. Continuous distributions**

**1. Uniform distribution**

Every value within a specified interval has equal probability density.

\\[ X\sim Uniform(a,b) \\]

\\[ f(x)=\frac{1}{b-a},\quad a\leq x\leq b \\]

Mean:

\\[ E[X]=\frac{a+b}{2} \\]

Variance:

\\[ Var(X)=\frac{(b-a)^2}{12} \\]

Applications: random initialization, simulation, sampling.

**2. Normal distribution**

The normal or Gaussian distribution is one of the most important distributions in statistics.

\\[ X\sim N(\mu,\sigma^2) \\]

Its density is:

\\[ f(x)= \frac{1}{\sigma\sqrt{2\pi}} e^{-\frac{(x-\mu)^2}{2\sigma^2}} \\]

Where:

- \\(\mu\\): Mean.
- \\(\sigma\\): Standard deviation.
- \\(\sigma^2\\): Variance.

The distribution is symmetric around its mean.

The empirical 68–95–99.7 rule states that approximately:

- 68% of observations fall within one standard deviation.
- 95% fall within two standard deviations.
- 99.7% fall within three standard deviations.

Applications: measurement errors, statistical inference, noise modeling, and many natural phenomena.

**3. Exponential distribution**

Models waiting times between events in a Poisson process.

\\[ f(x)=\lambda e^{-\lambda x},\quad x\geq0 \\]

Mean:

\\[ E[X]=\frac{1}{\lambda} \\]

Variance:

\\[ Var(X)=\frac{1}{\lambda^2} \\]

Its memoryless property makes it useful for certain waiting-time models.

Applications: service times, component lifetimes under constant hazard assumptions, and interarrival times.

**4. Gamma distribution**

Generalizes the exponential distribution and models positive continuous quantities.

Applications: waiting times, reliability analysis, Bayesian modeling, and insurance risk.

**5. Beta distribution**

Models continuous values between zero and one.

\\[ X\sim Beta(\alpha,\beta) \\]

Applications:

- Probabilities.
- Conversion rates.
- Model accuracy uncertainty.
- Bayesian prior distributions.

**6. Log-normal distribution**

A positive random variable is log-normally distributed when its logarithm follows a normal distribution.

Applications: income, transaction sizes, file sizes, and quantities resulting from multiplicative processes.

**7. Weibull distribution**

Commonly used in reliability engineering and survival analysis.

It can represent different failure-rate patterns depending on its shape parameter.

Applications: equipment lifetime, component reliability, and time-to-failure modeling.

#### **C. Distribution comparison**

| Distribution   | Typical use                      |
| -------------- | -------------------------------- |
| Bernoulli      | One binary outcome               |
| Binomial       | Number of successes              |
| Geometric      | Trials until first success       |
| Poisson        | Event counts                     |
| Hypergeometric | Sampling without replacement     |
| Uniform        | Equal density over an interval   |
| Normal         | Symmetric continuous variation   |
| Exponential    | Waiting time                     |
| Gamma          | Positive waiting-time quantities |
| Beta           | Probabilities and proportions    |
| Log-normal     | Positive skewed quantities       |
| Weibull        | Reliability and survival         |

**Important:** A distribution should be selected based on the data-generating process and assumptions, not merely because it fits a histogram visually.

### **04.08 — Joint, Marginal, and Conditional Distributions**

Real-world systems usually involve multiple random variables that may interact.

A joint distribution describes the probability behavior of two or more random variables simultaneously.

For two discrete variables:

\\[ P(X=x,Y=y) \\]

For continuous variables, the joint probability density is:

\\[ f\_{X,Y}(x,y) \\]

#### **A. Joint distribution**

Example:

Consider a payment system with two random variables:

- \\(X\\): Transaction amount.
- \\(Y\\): Whether the transaction is fraudulent.

The joint distribution describes how transaction amounts and fraud outcomes occur together.

#### **B. Marginal distribution**

A marginal distribution describes one variable independently of the other variables in a joint model.

For discrete variables:

\\[ P(X=x)=\sum_yP(X=x,Y=y) \\]

For continuous variables:

\\[ f_X(x)=\int\_{-\infty}^{\infty} f\_{X,Y}(x,y)\\,dy \\]

#### **C. Conditional distribution**

A conditional distribution describes one variable when another variable is known.

\\[ P(Y=y\mid X=x) = \frac{P(X=x,Y=y)}{P(X=x)} \\]

This is central to predictive modeling.

#### **D. Independence**

Two random variables are independent when:

\\[ f\_{X,Y}(x,y)=f_X(x)f_Y(y) \\]

for continuous variables, with the analogous product rule for discrete variables.

#### **E. Multivariate distributions**

For more than two variables, probability models can represent complex dependencies.

Important examples:

- Multivariate normal distribution.
- Multinomial distribution.
- Dirichlet distribution.
- Multivariate Student's t-distribution.

**Applications**

- Bayesian networks.
- Portfolio risk.
- Multivariate forecasting.
- Sensor fusion.
- Medical diagnosis.
- Fraud detection.
- Reinforcement learning state modeling.

### **04.09 — Expectation and Mathematical Moments**

Expectation represents the long-run average value of a random variable under its probability distribution.

It is also called the expected value or mathematical mean.

For a discrete random variable:

\\[ E[X]=\sum_x xP(X=x) \\]

For a continuous random variable:

\\[ E[X]=\int\_{-\infty}^{\infty}xf(x)\\,dx \\]

**Example**

Suppose a payment transaction has:

- 90% probability of successful processing.
- 10% probability of failure.

If success is represented by 1 and failure by 0:

\\[ E[X]=0.9(1)+0.1(0)=0.9 \\]

The expected outcome is 0.9, representing the long-run success proportion under the assumed model.

#### **A. Expectation properties**

Linearity:

\\[ E[aX+b]=aE[X]+b \\]

For multiple variables:

\\[ E[X+Y]=E[X]+E[Y] \\]

This holds regardless of whether \\(X\\) and \\(Y\\) are independent, provided their expectations exist.

#### **B. Higher-order moments**

The \\(n\\)-th raw moment is:

\\[ E[X^n] \\]

The \\(n\\)-th central moment is:

\\[ E[(X-\mu)^n] \\]

Important moments:

- First moment: Mean.
- Second central moment: Variance.
- Third standardized moment: Skewness.
- Fourth standardized moment: Kurtosis.

#### **C. Skewness**

Measures distribution asymmetry.

- Positive skew: Longer right tail.
- Negative skew: Longer left tail.
- Zero skew: Symmetric distribution, assuming the moment exists.

#### **D. Kurtosis**

Measures tail heaviness and concentration relative to a normal distribution.

Excess kurtosis is:

\\[ Kurtosis-3 \\]

These concepts help identify unusual distributions and potential outliers.

**Applications:** Financial returns, transaction amounts, energy demand, latency distributions, and scientific measurement.

### **04.10 — Variance, Covariance, and Correlation**

These concepts describe variability and relationships between random variables.

#### **A. Variance**

Variance measures the expected squared deviation from the mean.

\\[ Var(X)=E[(X-\mu)^2] \\]

Equivalent expression:

\\[ Var(X)=E[X^2]-E[X]^2 \\]

Standard deviation:

\\[ \sigma=\sqrt{Var(X)} \\]

A larger variance indicates greater dispersion around the mean.

#### **B. Covariance**

Covariance measures how two variables vary together.

\\[ Cov(X,Y)=E[(X-E[X])(Y-E[Y])] \\]

Interpretation:

- Positive covariance: Variables tend to move in the same direction.
- Negative covariance: Variables tend to move in opposite directions.
- Zero covariance: No linear co-variation, though nonlinear dependence may remain.

#### **C. Correlation**

Pearson correlation standardizes covariance:

\\[ \rho\_{XY}= \frac{Cov(X,Y)}{\sigma_X\sigma_Y} \\]

Its value lies between -1 and +1.

| Value | Interpretation                       |
| ----- | ------------------------------------ |
| +1    | Perfect positive linear relationship |
| 0     | No linear correlation                |
| -1    | Perfect negative linear relationship |

**Important distinction:** Zero correlation does not necessarily mean independence. Independence implies zero covariance when the relevant moments exist, but the reverse is generally false.

#### **D. Covariance matrix**

For a random vector \\(X\\), the covariance matrix summarizes variances and pairwise covariances.

\\[ \Sigma=E[(X-\mu)(X-\mu)^T] \\]

Applications:

- Portfolio risk.
- PCA.
- Multivariate statistics.
- Feature relationships.
- Sensor fusion.
- Forecasting.

### **04.11 — Moment-Generating and Characteristic Functions**

These functions provide alternative mathematical representations of probability distributions.

They are particularly useful in theoretical probability, distribution analysis, and deriving properties of random variables.

**A. Moment-generating function (MGF)**

\\[ M_X(t)=E[e^{tX}] \\]

When it exists around zero, its derivatives generate moments:

\\[ M_X^{(n)}(0)=E[X^n] \\]

**B. Characteristic function**

\\[ \phi_X(t)=E[e^{itX}] \\]

The characteristic function always exists for real-valued random variables.

It uniquely identifies a probability distribution.

**C. Important applications**

- Deriving moments.
- Identifying distributions.
- Studying sums of independent variables.
- Proving limit theorems.
- Analyzing probability convergence.
- Deriving statistical estimators.

**Why they matter:** They provide powerful tools for understanding distributions without directly manipulating their probability density or mass functions.

### **04.12 — Law of Large Numbers and Central Limit Theorem**

These are two fundamental results explaining how random observations behave as sample sizes increase.

#### **A. Law of Large Numbers (LLN)**

The law of large numbers states that the sample average approaches the expected value under suitable assumptions.

\\[ \bar X_n=\frac{1}{n}\sum\_{i=1}^{n}X_i \\]

For independent, identically distributed observations with a finite expected value:

\\[ \bar X_n\xrightarrow{P}E[X] \\]

This is the weak law of large numbers.

The strong law provides almost-sure convergence under suitable conditions.

**Practical meaning:** Repeated observations tend to stabilize around their theoretical average.

#### **B. Central Limit Theorem (CLT)**

For independent, identically distributed variables with finite mean \\(\mu\\) and finite variance \\(\sigma^2\\):

\\[ \frac{\sqrt n(\bar X_n-\mu)}{\sigma} \xrightarrow{d}N(0,1) \\]

This explains why sample averages often exhibit approximately normal behavior for sufficiently large samples under suitable conditions.

**Important distinctions**

| LLN                              | CLT                                          |
| -------------------------------- | -------------------------------------------- |
| Explains convergence of averages | Explains distribution of normalized averages |
| Approaches expected value        | Approaches normal distribution               |
| Focuses on stabilization         | Focuses on sampling variability              |

**Applications**

- Confidence intervals.
- Statistical hypothesis testing.
- Quality control.
- Monte Carlo estimation.
- Scientific experiments.
- Model evaluation.

**Caution:** Large sample size does not automatically guarantee a good approximation. Dependence, heavy tails, extreme skewness, and infinite variance can change the relevant assumptions or convergence behavior.

### **04.13 — Stochastic Processes**

A stochastic process is a collection of random variables indexed by time or another parameter.

\\[ \\{X_t:t\in T\\} \\]

It describes how a random system evolves.

Unlike an ordinary random variable, which describes a single uncertain quantity, a stochastic process models uncertainty across an evolving sequence.

**Major classifications**

| Classification   | Meaning                                                                                |
| ---------------- | -------------------------------------------------------------------------------------- |
| Discrete-time    | Indexed by discrete steps                                                              |
| Continuous-time  | Indexed continuously                                                                   |
| Discrete-state   | Takes countable states                                                                 |
| Continuous-state | Takes continuous values                                                                |
| Stationary       | Statistical properties remain invariant under time shifts, under the chosen definition |
| Non-stationary   | Statistical properties change over time                                                |

**Important stochastic processes**

- Bernoulli process.
- Random walk.
- Poisson process.
- Markov process.
- Brownian motion.
- Gaussian process.
- Autoregressive processes.
- Moving-average processes.

**Important concepts**

- Sample paths.
- Transition probabilities.
- Stationarity.
- Autocorrelation.
- Independent increments.
- Martingales.
- First-passage times.
- Hitting probabilities.

**Applications**

- Financial markets.
- Network traffic.
- Payment transaction arrivals.
- Electricity consumption.
- Weather modeling.
- Equipment reliability.
- Reinforcement learning.
- Queueing systems.

### **04.14 — Markov Chains**

A Markov chain is a stochastic process in which the next state depends on the current state rather than the entire preceding history.

This is called the Markov property:

\\[ P(X\_{t+1}=j\mid X_t=i,\ldots,X_0) = P(X\_{t+1}=j\mid X_t=i) \\]

#### **A. State space**

The collection of all possible states.

Example for a payment terminal:

- Idle.
- Processing.
- Approved.
- Declined.
- Reversed.

#### **B. Transition matrix**

A transition matrix describes the probabilities of moving between states.

\\[ P= \begin{bmatrix} p\_{11}&p\_{12}&\cdots\\\ p\_{21}&p\_{22}&\cdots\\\ \vdots&\vdots&\ddots \end{bmatrix} \\]

Each row sums to one for a row-stochastic transition matrix.

#### **C. Important concepts**

- Initial state distribution.
- Transition probability.
- Multi-step transition.
- Absorbing state.
- Transient state.
- Recurrent state.
- Stationary distribution.
- Ergodicity.

#### **D. Applications**

- Customer behavior modeling.
- Website navigation.
- Credit-risk transitions.
- Reliability engineering.
- Queueing systems.
- Natural-language processing.
- Reinforcement learning.

**Connection to reinforcement learning:** Markov Decision Processes extend Markov chains by introducing actions and rewards.

### **04.15 — Monte Carlo Methods**

Monte Carlo methods use repeated random sampling to estimate mathematical quantities that may be difficult to calculate analytically.

A basic Monte Carlo estimator is:

\\[ \hat\theta= \frac{1}{N}\sum\_{i=1}^{N}g(X_i) \\]

Where \\(X_i\\) are sampled values and \\(g\\) is the quantity being evaluated.

Under suitable assumptions:

\\[ \hat\theta\rightarrow E[g(X)] \\]

as the number of samples increases.

**Major techniques**

- Direct Monte Carlo simulation.
- Importance sampling.
- Rejection sampling.
- Markov chain Monte Carlo (MCMC).
- Gibbs sampling.
- Metropolis-Hastings.
- Sequential Monte Carlo.
- Quasi-Monte Carlo.

**Applications**

| Domain              | Example                            |
| ------------------- | ---------------------------------- |
| Finance             | Portfolio risk simulation          |
| Energy              | Uncertain PV generation and demand |
| Healthcare          | Probabilistic treatment modeling   |
| Engineering         | Reliability estimation             |
| Machine learning    | Bayesian inference                 |
| Operations research | Simulation-based optimization      |
| Physics             | Statistical mechanics              |

**Important limitation:** Monte Carlo accuracy depends on sample size, sampling strategy, variance, and whether the simulation correctly represents the real system.

### **04.16 — Probability in Machine Learning and Scientific Modeling**

Probability is deeply integrated into modern data science.

It allows models to represent uncertainty, estimate likelihoods, and make decisions using incomplete information.

**Major applications**

| Area                   | Probability application                         |
| ---------------------- | ----------------------------------------------- |
| Classification         | Predicting class probabilities                  |
| Regression             | Modeling uncertain outputs                      |
| Bayesian ML            | Posterior distributions over parameters         |
| NLP                    | Probability of token sequences                  |
| Computer vision        | Probabilistic detection                         |
| Time-series            | Forecast distributions                          |
| Reinforcement learning | Stochastic policies and transitions             |
| Causal inference       | Treatment and counterfactual uncertainty        |
| Fraud detection        | Transaction-risk estimation                     |
| Energy systems         | Probabilistic demand and generation forecasting |

**Important mathematical concepts**

- Maximum likelihood estimation (MLE).
- Maximum a posteriori estimation (MAP).
- Bayesian inference.
- Probabilistic graphical models.
- Variational inference.
- Predictive distributions.
- Calibration.
- Entropy and information gain.
- Uncertainty quantification.
- Monte Carlo dropout and ensemble uncertainty methods.

**Two important forms of model uncertainty**

1. Aleatoric uncertainty: Inherent randomness in the observations or system.
2. Epistemic uncertainty: Uncertainty arising from limited knowledge, data, or model specification.

For example, electricity demand may be inherently variable, while uncertainty about an unfamiliar operating condition may arise from insufficient training data.

## **Chapter 04 — Progress**

**Probability Theory**

# **16 / 16**

Chapter completed

All 16 sections completed.

## **Next — Chapter 05: Statistics and Statistical Inference**

This chapter will cover:

1. Foundations and evolution of statistical science.
2. Population, samples, and sampling theory.
3. Descriptive statistics.
4. Data distributions and exploratory statistics.
5. Sampling distributions.
6. Point estimation and estimator properties.
7. Confidence intervals.
8. Hypothesis testing.
9. Statistical significance and p-values.
10. Parametric and non-parametric tests.
11. Correlation and regression analysis.
12. Analysis of variance (ANOVA).
13. Experimental design and statistical power.
14. Bayesian statistics and statistical inference.
15. Multivariate statistics and dimensionality reduction.
16. Statistical learning, model evaluation, and practical applications.