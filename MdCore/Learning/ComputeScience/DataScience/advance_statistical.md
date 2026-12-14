# **Volume I — Data Science**

# **Chapter 12 — Advanced Statistical and Bayesian Learning**

Advanced Statistical and Bayesian Learning extends classical machine learning by focusing on probabilistic reasoning, statistical inference, latent-variable modeling, uncertainty quantification, and principled decision-making.

Classical machine learning often emphasizes finding a function that predicts accurately. Advanced statistical learning asks additional questions:

- How uncertain is a prediction?
- What is the probability that a hypothesis is correct, given the evidence?
- How should prior knowledge influence learning?
- How can hidden variables and latent structures be modeled?
- How can predictions be calibrated?
- How can we make decisions when observations are incomplete or uncertain?
- How can statistical models distinguish signal from noise?

This chapter connects probability theory, mathematical statistics, classical ML, Bayesian inference, and modern probabilistic AI.

## **12.01 — Foundations of Advanced Statistical Learning**

### **A. What is statistical learning?**

Statistical learning studies methods for discovering relationships between variables using statistical principles.

A general formulation is:

\\[ Y=f(X)+\epsilon \\]

Where:

- \\(X\\): Predictor variables.
- \\(Y\\): Response variable.
- \\(f\\): Unknown underlying relationship.
- \\(\epsilon\\): Random error.

The objective is to estimate \\(f\\), quantify uncertainty, and understand how the relationship behaves beyond observed data.

### **B. Prediction versus inference**

| Dimension         | Predictive learning         | Statistical inference                        |
| ----------------- | --------------------------- | -------------------------------------------- |
| Primary objective | Predict unseen outcomes     | Understand relationships                     |
| Main concern      | Generalization              | Estimation and uncertainty                   |
| Evaluation        | Predictive error            | Confidence, posterior, hypothesis tests      |
| Interpretability  | Sometimes secondary         | Often important                              |
| Example           | Forecast electricity demand | Estimate the effect of temperature on demand |

A model can predict accurately without providing reliable causal or scientific explanations.

### **C. Parametric and nonparametric models**

**Parametric models** assume a specific functional form characterized by a finite number of parameters.

Example:

\\[ Y=\beta_0+\beta_1X+\epsilon \\]

**Nonparametric models** make fewer assumptions about the functional form and allow more flexible relationships.

Examples:

- Kernel regression.
- Splines.
- Gaussian Processes.
- Local regression.
- Nonparametric density estimation.

Semiparametric models combine both approaches.

### **D. Statistical model components**

A statistical model commonly contains:

1. Likelihood: How observations arise under the model.
2. Parameters: Unknown quantities to estimate.
3. Prior assumptions: Knowledge or constraints before observing data, when Bayesian modeling is used.
4. Estimation procedure: How parameters are inferred.
5. Predictive distribution: Uncertainty about future observations.
6. Model checking: Whether assumptions are consistent with observed data.

### **E. Likelihood function**

For observations \\(D=\\{x_1,\ldots,x_n\\}\\), a likelihood is:

\\[ L(\theta\mid D)=p(D\mid\theta) \\]

It describes how compatible the observed data are with a particular parameter value.

For independent observations:

\\[ L(\theta\mid D)= \prod\_{i=1}^{n}p(x_i\mid\theta) \\]

The log-likelihood is often easier to optimize:

\\[ \ell(\theta)= \sum\_{i=1}^{n}\log p(x_i\mid\theta) \\]

### **F. Maximum Likelihood Estimation**

MLE estimates parameters by maximizing the likelihood:

\\[ \hat\theta\_{MLE} = \arg\max\_\theta L(\theta\mid D) \\]

Equivalently, it maximizes the log-likelihood.

MLE is foundational to regression, classification, statistical modeling, and many machine-learning algorithms.

### **G. Maximum A Posteriori estimation**

MAP estimation maximizes the posterior distribution:

\\[ \hat\theta\_{MAP} = \arg\max\_\theta p(\theta\mid D) \\]

Using Bayes' theorem:

\\[ \hat\theta\_{MAP} = \arg\max\_\theta p(D\mid\theta)p(\theta) \\]

MAP resembles regularized optimization because the prior acts as a parameter penalty.

## **12.02 — Frequentist and Bayesian Statistical Perspectives**

The frequentist and Bayesian approaches provide different interpretations of probability and statistical inference.

### **A. Frequentist interpretation**

In frequentist statistics, model parameters are treated as fixed but unknown quantities.

Probability describes the long-run behavior of random experiments.

For example, a 95% confidence interval means that the interval-generating procedure would contain the true parameter in approximately 95% of repeated samples under its assumptions.

It does not mean there is a 95% probability that a particular fixed parameter lies inside an already computed interval.

### **B. Bayesian interpretation**

Bayesian statistics treats unknown parameters probabilistically.

The posterior distribution represents uncertainty about parameters after observing data.

\\[ p(\theta\mid D)= \frac{p(D\mid\theta)p(\theta)}{p(D)} \\]

Where:

- \\(p(\theta)\\): Prior.
- \\(p(D\mid\theta)\\): Likelihood.
- \\(p(D)\\): Marginal likelihood or evidence.
- \\(p(\theta\mid D)\\): Posterior.

### **C. Fundamental comparison**

| Concept             | Frequentist                            | Bayesian                                     |
| ------------------- | -------------------------------------- | -------------------------------------------- |
| Parameter           | Fixed unknown                          | Random variable representing uncertainty     |
| Probability         | Long-run frequency                     | Degree of uncertainty or belief              |
| Prior               | Not required                           | Explicitly modeled                           |
| Confidence interval | Repeated-sampling coverage             | Not the same concept                         |
| Credible interval   | Not standard                           | Posterior probability statement              |
| Model comparison    | Likelihood tests, information criteria | Posterior model probabilities, Bayes factors |
| Computation         | Often optimization-based               | Integration, sampling, approximation         |

### **D. Bayesian credible intervals**

A 95% credible interval contains 95% of the posterior probability under the specified model and prior.

This interpretation is often more directly useful for communicating uncertainty about parameters.

### **E. When to use each approach**

Frequentist methods are useful when:

- Long-run operating characteristics matter.
- Large-sample statistical procedures are appropriate.
- Standardized hypothesis-testing frameworks are required.
- Prior specification is difficult or contentious.

Bayesian methods are useful when:

- Prior scientific knowledge is available.
- Uncertainty must be propagated through a model.
- Data is limited.
- Hierarchical structures exist.
- Sequential updating is important.
- Decisions depend on posterior probabilities.

Neither approach is universally superior. Both depend on assumptions and careful model specification.

## **12.03 — Bayesian Inference and Posterior Computation**

Bayesian inference updates prior knowledge using observed evidence.

### **A. Bayes' theorem**

\\[ p(\theta\mid D)= \frac{p(D\mid\theta)p(\theta)} {p(D)} \\]

The denominator is:

\\[ p(D)=\int p(D\mid\theta)p(\theta)d\theta \\]

It normalizes the posterior distribution.

### **B. A simple coin example**

Suppose an unknown coin has probability \\(\theta\\) of producing heads.

We observe 8 heads in 10 tosses.

Choose a uniform prior:

\\[ \theta\sim Beta(1,1) \\]

For a Bernoulli likelihood and Beta prior, the posterior is:

\\[ \theta\mid D\sim Beta(9,3) \\]

The posterior mean is:

\\[ E[\theta\mid D]=\frac{9}{12}=0.75 \\]

The observed proportion is 0.8, while the posterior estimate is 0.75 because the prior contributes information.

### **C. Conjugate priors**

A prior is conjugate when the posterior belongs to the same distribution family.

| Likelihood                                 | Conjugate prior | Posterior     |
| ------------------------------------------ | --------------- | ------------- |
| Bernoulli                                  | Beta            | Beta          |
| Binomial                                   | Beta            | Beta          |
| Categorical                                | Dirichlet       | Dirichlet     |
| Multinomial                                | Dirichlet       | Dirichlet     |
| Poisson                                    | Gamma           | Gamma         |
| Normal mean, known variance                | Normal          | Normal        |
| Normal variance, suitable parameterization | Inverse-Gamma   | Inverse-Gamma |

Conjugacy provides convenient analytical updates.

### **D. Posterior predictive distribution**

The objective is often to predict a future observation rather than estimate parameters alone.

\\[ p(y^\*\mid x^\*,D)= \int p(y^\*\mid x^\*,\theta) p(\theta\mid D)d\theta \\]

This integrates over parameter uncertainty.

It is a central distinction between Bayesian point estimation and full probabilistic prediction.

### **E. Sequential Bayesian updating**

For new evidence \\(D_2\\):

\\[ p(\theta\mid D_1,D_2) \propto p(D_2\mid\theta)p(\theta\mid D_1) \\]

The previous posterior becomes the next prior, provided the model and data assumptions are appropriate.

Applications include:

- Sequential experimentation.
- Adaptive systems.
- Sensor estimation.
- Reliability monitoring.
- Transaction risk estimation.

### **F. Posterior summaries**

Common summaries include:

- Posterior mean.
- Posterior median.
- Posterior mode.
- Credible intervals.
- Posterior quantiles.
- Probability of exceeding a threshold.

A point estimate should not replace the posterior distribution when uncertainty matters.

## **12.04 — Prior Distributions and Hierarchical Bayesian Modeling**

A prior represents assumptions or knowledge about parameters before incorporating the current observations.

Prior selection is one of the most important modeling decisions in Bayesian statistics.

### **A. Types of priors**

**Informative prior:** Encodes substantial prior knowledge.

**Weakly informative prior:** Constrains implausible values without dominating the likelihood.

**Diffuse prior:** Spreads probability broadly over parameter space.

**Improper prior:** Does not integrate to one but may produce a proper posterior under suitable conditions.

**Conjugate prior:** Produces a posterior in the same family.

### **B. Prior sensitivity**

Different priors can produce different posterior results, particularly with small datasets or weakly informative likelihoods.

Sensitivity analysis should examine how conclusions change under reasonable alternative priors.

### **C. Hierarchical models**

Hierarchical Bayesian models represent multiple levels of variation.

For example, electricity demand may vary across households, while households share broader population-level characteristics.

A simplified structure:

\\[ y\_{ij}\sim \mathcal N(\mu_j,\sigma^2) \\]

\\[ \mu_j\sim \mathcal N(\mu_0,\tau^2) \\]

\\[ \mu_0\sim p(\mu_0) \\]

Where:

- \\(i\\): Observation within group.
- \\(j\\): Household or group.
- \\(\mu_j\\): Group-specific mean.
- \\(\mu_0\\): Population-level mean.
- \\(\tau\\): Between-group variation.

### **D. Partial pooling**

Hierarchical models allow information to be shared across groups.

Three approaches:

| Approach         | Behavior                                             |
| ---------------- | ---------------------------------------------------- |
| No pooling       | Estimate each group independently                    |
| Complete pooling | Treat all groups as identical                        |
| Partial pooling  | Estimate group differences while sharing information |

Partial pooling is useful when some groups have limited observations.

### **E. Applications**

- Hospitals and patient outcomes.
- Merchant transaction behavior.
- Regional energy consumption.
- Machine reliability across production sites.
- Schools and student performance.
- Multiple sensor installations.

### **F. Empirical Bayes**

Empirical Bayes estimates prior parameters from observed data, then uses the estimated prior to calculate posterior distributions.

It can simplify large-scale hierarchical estimation, but uncertainty from estimating the prior should be considered.

## **12.05 — Bayesian Regression and Classification**

Bayesian regression extends conventional regression by treating model parameters as uncertain quantities.

### **A. Bayesian linear regression**

Conventional regression:

\\[ y=X\beta+\epsilon \\]

Bayesian regression places a prior on coefficients:

\\[ \beta\sim\mathcal N(\mu_0,\Sigma_0) \\]

Assume Gaussian observation noise:

\\[ y\mid X,\beta \sim \mathcal N(X\beta,\sigma^2I) \\]

The posterior over coefficients is also Gaussian under this conjugate setup.

### **B. Bayesian prediction**

For a new feature vector \\(x^\*\\):

\\[ p(y^\*\mid x^\*,D) = \int p(y^\*\mid x^\*,\beta) p(\beta\mid D)d\beta \\]

This produces a predictive distribution rather than just one numerical prediction.

### **C. Bayesian logistic regression**

For binary classification:

\\[ P(y=1\mid x,\beta)= \sigma(x^T\beta) \\]

A prior is placed on the coefficients:

\\[ \beta\sim\mathcal N(0,\Sigma) \\]

The posterior generally has no simple closed-form solution and requires numerical approximation.

### **D. Bayesian classification**

For classes \\(C_k\\):

\\[ P(C_k\mid x,D) \\]

can incorporate uncertainty in model parameters and predictive probabilities.

### **E. Advantages**

- Explicit parameter uncertainty.
- Prior knowledge integration.
- Posterior predictive distributions.
- Natural hierarchical modeling.
- Sequential updating.
- Better uncertainty-aware decisions in appropriate models.

### **F. Limitations**

- Computational expense.
- Prior sensitivity.
- Approximation error.
- Model misspecification.
- More demanding diagnostics.
- Potential difficulty scaling to very large datasets.

## **12.06 — Generalized Linear Models and Advanced Regression**

Generalized Linear Models (GLMs) extend linear regression to response variables with distributions beyond the Gaussian family.

### **A. Three components of a GLM**

1. Random component: Distribution of the response.
2. Systematic component: Linear predictor.
3. Link function: Connects the expected response to the linear predictor.

\\[ g(E[Y\mid X])=X\beta \\]

### **B. Common GLM families**

| Model               | Response            | Typical link             |
| ------------------- | ------------------- | ------------------------ |
| Linear regression   | Continuous          | Identity                 |
| Logistic regression | Binary              | Logit                    |
| Poisson regression  | Counts              | Log                      |
| Gamma regression    | Positive continuous | Log or inverse           |
| Inverse Gaussian    | Positive continuous | Depends on specification |

### **C. Poisson regression**

Useful for count outcomes.

\\[ Y_i\sim Poisson(\lambda_i) \\]

\\[ \log(\lambda_i)=X_i^T\beta \\]

Examples:

- Daily transaction counts.
- Equipment fault frequency.
- Customer arrivals.
- Network incident counts.

### **D. Overdispersion**

Poisson regression assumes:

\\[ Var(Y)=E[Y] \\]

Real-world count data may have variance greater than the mean.

Possible alternatives:

- Negative Binomial regression.
- Quasi-Poisson models.
- Zero-inflated models.
- Hurdle models.

### **E. Survival analysis**

Survival analysis models time until an event occurs.

Important concepts:

- Survival function.
- Hazard function.
- Censoring.
- Kaplan–Meier estimation.
- Cox proportional hazards model.
- Parametric survival models.

The Cox model expresses:

\\[ h(t\mid X)=h_0(t)e^{X^T\beta} \\]

It is useful for equipment lifetime, customer churn timing, and clinical event analysis.

### **F. Count and duration models**

Advanced regression also includes:

- Negative Binomial models.
- Zero-inflated Poisson models.
- Hurdle models.
- Tobit models.
- Censored regression.
- Truncated regression.
- Multinomial regression.
- Ordinal regression.

## **12.07 — Generalized Additive Models and Nonparametric Regression**

Many real-world relationships are nonlinear but still benefit from interpretable statistical structure.

Generalized Additive Models (GAMs) model nonlinear relationships using smooth functions.

### **A. GAM formulation**

\\[ g(E[Y\mid X])= \beta_0+f_1(x_1)+f_2(x_2)+\cdots+f_p(x_p) \\]

Where \\(f_j\\) are smooth functions.

### **B. Splines**

Splines represent smooth functions using piecewise polynomial basis functions.

Types include:

- Linear splines.
- Cubic splines.
- Natural cubic splines.
- B-splines.
- P-splines.

### **C. Smoothing splines**

A smoothing spline balances fit against roughness:

\\[ \min_f \left[ \sum_i(y_i-f(x_i))^2+ \lambda\int(f''(x))^2dx \right] \\]

The parameter \\(\lambda\\) controls smoothness.

### **D. Local regression**

LOESS and LOWESS fit local models around observations.

They are useful for exploratory analysis and flexible regression.

### **E. Kernel regression**

Nadaraya–Watson estimation:

\\[ \hat f(x)= \frac{\sum_iK_h(x-x_i)y_i} {\sum_iK_h(x-x_i)} \\]

Where \\(K_h\\) is a kernel function with bandwidth \\(h\\).

### **F. Bias-variance trade-off**

Too little smoothing can overfit.

Too much smoothing can hide important structure.

Bandwidth and smoothing parameters should be selected through validation or appropriate statistical criteria.

### **G. Applications**

- Temperature versus electricity demand.
- Age versus risk probability.
- Traffic volume versus travel time.
- Nonlinear sensor calibration.
- Environmental concentration modeling.

## **12.08 — Gaussian Processes and Probabilistic Function Modeling**

Gaussian Processes (GPs) provide a Bayesian approach to modeling unknown functions.

Instead of assuming that a function has a fixed parametric form, a GP defines a probability distribution over possible functions.

This makes GPs particularly useful when predictions must include uncertainty.

### **A. What is a Gaussian Process?**

A Gaussian Process is a collection of random variables such that every finite subset follows a joint Gaussian distribution.

It is written as:

\\[ f(x)\sim GP(m(x),k(x,x')) \\]

Where:

- \\(m(x)\\): Mean function.
- \\(k(x,x')\\): Covariance or kernel function.
- \\(x,x'\\): Input locations.

The kernel describes how function values at different input locations relate to one another.

### **B. Gaussian Process regression**

Assume:

\\[ y=f(x)+\epsilon \\]

With Gaussian observation noise:

\\[ \epsilon\sim\mathcal N(0,\sigma_n^2) \\]

For training inputs \\(X\\) and observations \\(y\\), define the kernel matrix:

\\[ K(X,X)\_{ij}=k(x_i,x_j) \\]

For a new input \\(X\_\*\\), the predictive distribution is Gaussian.

Its mean is:

\\[ \mu\_\*= K(X\_\*,X) [K(X,X)+\sigma_n^2I]^{-1}y \\]

Its covariance is:

\\[ \Sigma\_\*= K(X\_\*,X\_\*)- K(X\_\*,X) [K(X,X)+\sigma_n^2I]^{-1} K(X,X\_\*) \\]

This provides both a prediction and an uncertainty estimate.

### **C. Common kernels**

| Kernel                    | Typical behavior              |
| ------------------------- | ----------------------------- |
| RBF / Squared Exponential | Very smooth functions         |
| Matérn                    | Adjustable smoothness         |
| Linear                    | Linear relationships          |
| Periodic                  | Repeating patterns            |
| Rational Quadratic        | Mixture of length scales      |
| White Noise               | Independent observation noise |

Kernel composition allows more complex assumptions.

For example:

\\[ k=k\_{\text{trend}}+k\_{\text{periodic}}+k\_{\text{noise}} \\]

This can represent a trend combined with seasonality and random variation.

### **D. Kernel hyperparameters**

Important parameters include:

- Length scale.
- Signal variance.
- Noise variance.
- Periodicity.
- Smoothness.

They are commonly estimated using marginal likelihood optimization.

### **E. Gaussian Processes versus conventional regression**

| Property              | Linear regression                          | Gaussian Process                        |
| --------------------- | ------------------------------------------ | --------------------------------------- |
| Functional assumption | Parametric linear form                     | Kernel-defined function distribution    |
| Uncertainty           | Often modeled through residual assumptions | Posterior function uncertainty          |
| Nonlinearity          | Requires feature transformations           | Naturally supported through kernels     |
| Scalability           | Generally efficient                        | Standard exact inference is expensive   |
| Interpretability      | Coefficients are interpretable             | Kernel behavior requires interpretation |

### **F. Computational limitations**

Exact GP regression typically requires:

\\[ O(n^3) \\]

time and:

\\[ O(n^2) \\]

memory due to covariance matrix operations.

Approximation methods include:

- Sparse Gaussian Processes.
- Inducing points.
- Variational Gaussian Processes.
- Structured kernel interpolation.
- Random Fourier features.

### **G. Applications**

- Sensor calibration.
- Environmental modeling.
- Bayesian optimization.
- Energy-demand forecasting.
- Robotics and localization.
- Scientific experiments with expensive observations.

## **12.09 — Probabilistic Graphical Models and Bayesian Networks**

Probabilistic Graphical Models (PGMs) represent complex probability distributions through graphs.

They provide a structured way to model dependencies among random variables.

### **A. Why graphical models?**

A joint distribution involving many variables can become difficult to represent and calculate directly.

Graphical models exploit conditional independence to factorize the joint distribution.

### **B. Bayesian Networks**

A Bayesian Network is a directed acyclic graph (DAG).

- Nodes represent random variables.
- Directed edges represent dependency relationships.
- Conditional probability distributions describe each node.

For variables \\(X_1,\ldots,X_n\\):

\\[ P(X_1,\ldots,X_n)= \prod\_{i=1}^{n} P(X_i\mid Parents(X_i)) \\]

### **C. Example: Equipment failure**

Consider:

- Temperature.
- Operating load.
- Cooling performance.
- Equipment failure.

A possible structure:

Operating load

Temperature

Cooling performance

Temperature

Equipment failure

Conceptual dependency structure; a real graph requires domain validation.

The graph can represent uncertainty about failure given operating conditions.

### **D. Conditional independence**

A key property is:

\\[ X\perp Y\mid Z \\]

This means \\(X\\) and \\(Y\\) are conditionally independent given \\(Z\\).

Graphical models use such relationships to simplify inference.

### **E. Inference tasks**

- Marginal probability computation.
- Conditional probability estimation.
- Most probable explanation.
- Posterior inference.
- Evidence propagation.
- Diagnosis.

### **F. Markov Random Fields**

Markov Random Fields use undirected graphs.

Their joint distribution is often represented through clique potentials:

\\[ P(X)=\frac{1}{Z} \prod\_{c\in C}\psi_c(X_c) \\]

Where:

- \\(C\\): Cliques.
- \\(\psi_c\\): Potential functions.
- \\(Z\\): Partition function.

They are useful for modeling symmetric relationships and spatial dependencies.

### **G. Factor graphs**

Factor graphs explicitly represent factorization of a probability distribution using variable nodes and factor nodes.

They are useful in:

- Error-correcting codes.
- Robotics.
- Probabilistic inference.
- Sensor fusion.
- Localization and mapping.

### **H. Inference algorithms**

Exact inference:

- Variable elimination.
- Junction tree algorithm.
- Belief propagation on suitable graph structures.

Approximate inference:

- Loopy belief propagation.
- Gibbs sampling.
- Variational inference.
- Importance sampling.

### **I. Applications**

- Medical diagnosis.
- Fault diagnosis.
- Financial risk.
- Reliability engineering.
- Sensor networks.
- Decision support.
- Autonomous systems.

A Bayesian Network represents probabilistic dependencies, but its edges do not automatically establish causal relationships. Causal interpretation requires additional assumptions and a suitable causal model.

## **12.10 — Hidden Markov Models and Latent-Variable Models**

Many datasets contain hidden states that cannot be observed directly.

Examples:

- A machine's internal operating condition.
- A customer's behavioral state.
- A speaker's underlying phonetic sequence.
- A system's health condition.
- A market's latent regime.

Latent-variable models infer hidden structures from observable evidence.

### **A. Hidden Markov Models**

A Hidden Markov Model (HMM) consists of:

1. Hidden states.
2. Observable outputs.
3. Initial state probabilities.
4. State transition probabilities.
5. Emission probabilities.

The hidden state follows a Markov process:

\\[ P(Z_t\mid Z\_{1:t-1}) = P(Z_t\mid Z\_{t-1}) \\]

The observation depends on the current hidden state:

\\[ P(X_t\mid Z\_{1:t},X\_{1:t-1}) = P(X_t\mid Z_t) \\]

### **B. HMM parameters**

An HMM is commonly represented by:

\\[ \lambda=(A,B,\pi) \\]

Where:

- \\(A\\): State transition matrix.
- \\(B\\): Observation or emission model.
- \\(\pi\\): Initial state distribution.

### **C. Three fundamental HMM problems**

**Evaluation**

Calculate the likelihood of an observation sequence:

\\[ P(X\mid\lambda) \\]

Solved efficiently using the Forward algorithm.

**Decoding**

Find the most likely hidden-state sequence.

Solved using the Viterbi algorithm.

**Learning**

Estimate the HMM parameters from observations.

Often solved using Baum–Welch, an EM-based procedure.

### **D. Example: Energy-system operating states**

An energy system may have hidden operating modes:

- Normal.
- High demand.
- Battery charging.
- Battery discharging.
- Fault condition.

Observable measurements might include:

- Voltage.
- Current.
- PV generation.
- Battery state of charge.
- Consumption.

An HMM can estimate the likely hidden operating state from these measurements.

### **E. Other latent-variable models**

| Model                 | Main purpose                                        |
| --------------------- | --------------------------------------------------- |
| Factor Analysis       | Discover latent factors behind correlated variables |
| Probabilistic PCA     | Probabilistic low-dimensional representation        |
| Latent Class Analysis | Identify unobserved categorical groups              |
| Mixture Models        | Model multiple underlying distributions             |
| Hidden Markov Models  | Model hidden temporal states                        |
| State-Space Models    | Represent hidden dynamic processes                  |

### **F. HMM limitations**

- Standard HMMs assume Markovian state transitions.
- Emissions are conditionally independent given states.
- The number of states may be difficult to determine.
- Long-term dependencies may not be captured adequately.

Alternatives include Hidden Semi-Markov Models, switching state-space models, and neural sequence models.

## **12.11 — Expectation-Maximization and Latent-Variable Estimation**

The Expectation-Maximization algorithm estimates model parameters when data contains hidden or missing variables.

It is particularly useful when direct maximum-likelihood optimization is difficult.

### **A. The central problem**

Suppose we observe data \\(X\\) and have hidden variables \\(Z\\).

We want to estimate parameters \\(\theta\\):

\\[ \hat\theta= \arg\max\_\theta P(X\mid\theta) \\]

But evaluating or optimizing the marginal likelihood may be difficult:

\\[ P(X\mid\theta)= \sum_Z P(X,Z\mid\theta) \\]

For continuous hidden variables, the summation becomes integration.

### **B. Expectation step**

Calculate the expected complete-data log-likelihood using the current parameter estimate:

\\[ Q(\theta\mid\theta^{old}) = E\_{Z\mid X,\theta^{old}} [ \log P(X,Z\mid\theta) ] \\]

### **C. Maximization step**

Update parameters:

\\[ \theta^{new} = \arg\max\_\theta Q(\theta\mid\theta^{old}) \\]

### **D. EM workflow**

**Initialize parameters**

**E-step**

Estimate hidden-variable distributions

**M-step**

Optimize parameters using expected complete-data likelihood

**Check convergence**

Repeat if stopping criteria are not satisfied

### **E. Example: Gaussian Mixture Models**

A GMM assumes observations originate from multiple Gaussian distributions.

The hidden variable identifies which component generated each observation.

The E-step estimates component responsibilities:

\\[ \gamma\_{ik} = P(Z_i=k\mid x_i,\theta) \\]

The M-step updates:

- Mixture weights.
- Component means.
- Covariance matrices.

### **F. EM characteristics**

Advantages:

- Conceptually systematic.
- Works with latent-variable models.
- Often increases observed-data likelihood at each iteration.
- Useful for incomplete-data problems.

Limitations:

- Can converge to local optima.
- Sensitive to initialization.
- May converge slowly.
- Does not automatically identify the globally optimal model.

### **G. Variants**

- Generalized EM.
- Stochastic EM.
- Monte Carlo EM.
- Online EM.
- Expectation Conditional Maximization.

## **12.12 — Approximate Bayesian Inference and Variational Methods**

Bayesian inference often requires evaluating difficult posterior distributions.

For complex models, the posterior may not have a closed-form expression.

Approximate inference methods provide computational alternatives.

### **A. The inference problem**

We want:

\\[ p(\theta\mid D) \\]

But computing this distribution may require an intractable integral:

\\[ p(D)=\int p(D\mid\theta)p(\theta)d\theta \\]

Approximate inference attempts to construct a tractable representation of the posterior.

### **B. Variational Inference**

Variational Inference (VI) approximates a difficult posterior \\(p(\theta\mid D)\\) using a simpler distribution \\(q\_\phi(\theta)\\).

It solves:

\\[ q\_\phi^\*= \arg\min\_{q\_\phi} KL(q\_\phi(\theta)\\|p(\theta\mid D)) \\]

### **C. Evidence Lower Bound**

A central objective is the ELBO:

\\[ ELBO= E_q[\log p(D,\theta)] - E_q[\log q(\theta)] \\]

Equivalently:

\\[ \log p(D)=ELBO+ KL(q(\theta)\\|p(\theta\mid D)) \\]

Maximizing the ELBO reduces the divergence between the approximate posterior and the true posterior.

### **D. Mean-field approximation**

A common assumption factorizes the approximate posterior:

\\[ q(\theta)=\prod_iq_i(\theta_i) \\]

This makes inference easier but can underestimate posterior dependencies.

### **E. Amortized inference**

Instead of optimizing a separate variational distribution for each observation, an inference network learns to generate approximate posterior parameters.

This is central to Variational Autoencoders.

### **F. Variational Autoencoders**

A VAE combines:

- Encoder: Approximate posterior.
- Latent representation: Hidden variables.
- Decoder: Data-generation distribution.
- ELBO: Training objective.

A simplified objective:

\\[ \mathcal L= E\_{q\_\phi(z\mid x)} [\log p\_\theta(x\mid z)] - KL(q\_\phi(z\mid x)\\|p(z)) \\]

VAEs connect Bayesian inference with deep generative modeling, which will be explored further in Chapter 21.

### **G. Applications**

- Large-scale probabilistic models.
- Topic modeling.
- Latent-variable learning.
- Bayesian neural networks.
- Probabilistic time-series models.
- Scientific inverse problems.

## **12.13 — Markov Chain Monte Carlo and Sampling Algorithms**

Markov Chain Monte Carlo (MCMC) methods generate samples from complex probability distributions.

They are particularly important when posterior distributions cannot be calculated analytically.

### **A. Monte Carlo integration**

Suppose we want to estimate:

\\[ E[f(X)] \\]

If samples \\(x_1,\ldots,x_N\\) come from the target distribution:

\\[ E[f(X)] \approx \frac{1}{N}\sum\_{i=1}^{N}f(x_i) \\]

MCMC provides samples when direct sampling is difficult.

### **B. Markov chains**

A Markov chain satisfies:

\\[ P(X\_{t+1}\mid X_t,\ldots,X_0) = P(X\_{t+1}\mid X_t) \\]

The chain is designed so that its stationary distribution corresponds to the target distribution.

### **C. Metropolis-Hastings algorithm**

The algorithm:

1. Starts from an initial state.
2. Proposes a new state.
3. Calculates an acceptance probability.
4. Accepts or rejects the proposal.
5. Repeats.

Acceptance probability:

\\[ \alpha(x,x')= \min\left( 1, \frac{\pi(x')q(x\mid x')} {\pi(x)q(x'\mid x)} \right) \\]

Where:

- \\(\pi\\): Target density.
- \\(q\\): Proposal distribution.

### **D. Gibbs sampling**

Gibbs sampling updates one variable at a time by sampling from its conditional distribution given the remaining variables.

It is useful when conditional distributions are easier to sample than the joint distribution.

### **E. Hamiltonian Monte Carlo**

Hamiltonian Monte Carlo uses gradient information and simulated Hamiltonian dynamics to explore parameter spaces efficiently.

It can outperform simple random-walk methods in high-dimensional continuous models.

### **F. No-U-Turn Sampler**

NUTS is an adaptive extension of Hamiltonian Monte Carlo that removes the need to manually specify a trajectory length.

It is widely used in modern Bayesian probabilistic programming.

### **G. Sampling diagnostics**

Important diagnostics include:

- Trace plots.
- Effective sample size.
- Autocorrelation.
- Potential scale reduction factor, commonly \\(\hat R\\).
- Divergent transitions.
- Monte Carlo standard error.
- Chain mixing.

### **H. Burn-in and warm-up**

Initial iterations may be discarded while the chain adapts or approaches its stationary distribution.

However, discarding a fixed number of samples does not guarantee convergence.

Proper diagnostics remain essential.

### **I. Computational considerations**

MCMC can be computationally expensive because samples are often correlated and may require many likelihood evaluations.

It is especially useful when accurate posterior uncertainty is more important than raw inference speed.

## **12.14 — Uncertainty Quantification, Calibration, and Decision Theory**

A prediction is incomplete when it ignores uncertainty that materially affects the decision.

Uncertainty quantification (UQ) attempts to measure and communicate the uncertainty associated with model outputs.

### **A. Types of uncertainty**

**Aleatoric uncertainty**

Uncertainty arising from inherent randomness in the process.

Examples:

- Random transaction behavior.
- Measurement noise.
- Irregular demand.

**Epistemic uncertainty**

Uncertainty caused by limited knowledge or insufficient data.

Examples:

- Few training observations.
- Unseen operating conditions.
- Poorly understood relationships.

More data may reduce epistemic uncertainty, but not necessarily aleatoric uncertainty.

### **B. Predictive uncertainty**

A predictive distribution provides more information than a point prediction.

For regression:

\\[ Y^\*\mid x^\*,D \sim p(y^\*\mid x^\*,D) \\]

Useful summaries include:

- Predictive mean.
- Predictive variance.
- Prediction intervals.
- Quantiles.
- Tail probabilities.

### **C. Confidence versus prediction intervals**

A confidence interval estimates uncertainty about a population parameter or conditional mean.

A prediction interval represents uncertainty about a future individual observation.

Prediction intervals are generally wider because they include observation-level variation.

### **D. Probability calibration**

A classifier is calibrated when predictions assigned probability \\(p\\) correspond approximately to an event frequency of \\(p\\).

For example, among predictions near 0.8, approximately 80% should be positive if calibration is good.

Calibration methods:

- Platt scaling.
- Isotonic regression.
- Temperature scaling.
- Beta calibration.

### **E. Calibration metrics**

Brier score:

\\[ BS=\frac{1}{N} \sum\_{i=1}^{N}(p_i-y_i)^2 \\]

Log loss:

\\[ LL=-\frac{1}{N} \sum_i [y_i\log p_i+(1-y_i)\log(1-p_i)] \\]

Reliability diagrams compare predicted probabilities with observed event frequencies.

### **F. Decision theory**

A prediction becomes useful when connected to a decision.

Expected loss:

\\[ E[L(a,Y)\mid X=x] = \sum_y L(a,y)P(y\mid x) \\]

The optimal action is:

\\[ a^\*(x)= \arg\min_a E[L(a,Y)\mid X=x] \\]

Where \\(L(a,y)\\) is the cost of taking action \\(a\\) when the true outcome is \\(y\\).

### **G. Example: Payment fraud decision**

A system may estimate the probability of fraud.

Possible actions:

- Approve.
- Decline.
- Send for additional verification.

The best action depends on:

- Fraud probability.
- Financial loss.
- False-decline cost.
- Customer friction.
- Verification expense.
- Regulatory requirements.

The highest-probability class does not necessarily correspond to the lowest-cost action.

### **H. Conformal prediction**

Conformal prediction constructs prediction sets or intervals with a formal marginal coverage guarantee under exchangeability assumptions.

It can be used to:

- Produce classification sets.
- Generate regression intervals.
- Identify uncertain predictions.
- Support human review.

Coverage guarantees can be affected by distribution shift and non-exchangeable data.

## **12.15 — Statistical Learning Theory and Advanced Generalization**

Statistical learning theory investigates why models generalize and under what conditions learning from finite samples is reliable.

It provides theoretical foundations for model complexity, regularization, sample size, and generalization error.

### **A. Empirical versus true risk**

True risk:

\\[ R(f)=E\_{(X,Y)}[L(f(X),Y)] \\]

Empirical risk:

\\[ \hat R(f)= \frac{1}{n}\sum\_{i=1}^{n}L(f(x_i),y_i) \\]

The difference between these quantities is central to generalization.

### **B. Generalization gap**

\\[ Gap=R(f)-\hat R(f) \\]

A model may achieve low training loss but still have a large generalization gap.

### **C. PAC learning**

Probably Approximately Correct (PAC) learning studies whether a learner can find a model with sufficiently low error using a finite number of samples, with a specified probability.

A typical objective is:

\\[ P(R(f)\leq\epsilon)\geq1-\delta \\]

Where:

- \\(\epsilon\\): Acceptable error.
- \\(\delta\\): Failure probability.

### **D. VC dimension**

The Vapnik–Chervonenkis dimension measures the capacity of a hypothesis class through its ability to shatter finite sets of points.

Higher VC dimension generally indicates greater expressive capacity.

It is a theoretical complexity measure, not a direct measure of practical model quality.

### **E. Rademacher complexity**

Rademacher complexity measures how well a function class can fit random noise.

It provides a framework for deriving generalization bounds.

### **F. Stability**

Algorithmic stability studies how much a trained model changes when a training observation is replaced or removed.

Stable learning algorithms can have favorable generalization properties.

### **G. Minimum Description Length**

Minimum Description Length (MDL) views model selection as a trade-off between:

- The complexity of describing a model.
- The cost of describing data given that model.

A simplified objective:

\\[ L(Model)+L(Data\mid Model) \\]

This connects statistical learning to information theory and model compression.

### **H. Distribution shift**

Traditional generalization often assumes training and test data are drawn from the same distribution.

Real systems may violate this assumption.

Types:

- Covariate shift.
- Label shift.
- Concept drift.
- Domain shift.
- Selection bias.

Possible responses include:

- Importance weighting.
- Domain adaptation.
- Robust optimization.
- Recalibration.
- Retraining.
- Monitoring.

### **I. Modern generalization research**

Important research topics include:

- Double descent.
- Implicit regularization.
- Benign overfitting.
- Algorithmic stability.
- Distributionally robust learning.
- PAC-Bayesian bounds.
- Generalization in overparameterized models.

These areas are especially relevant to understanding why some modern models generalize despite having very large numbers of parameters.

## **12.16 — Modern Research: Probabilistic Programming, Bayesian Deep Learning, and Uncertainty-Aware AI**

Modern probabilistic systems combine statistical modeling with automated computation.

The objective is not merely to produce predictions, but to represent uncertainty throughout the modeling and decision process.

### **A. Probabilistic programming**

Probabilistic programming languages allow developers to express generative models and let inference algorithms estimate unknown quantities.

A model describes:

- Random variables.
- Probability distributions.
- Dependencies.
- Observed evidence.
- Latent parameters.

The inference engine handles posterior estimation.

### **B. Important frameworks**

[PyMC developers (@pymc@bayes.club) - Bayes Club](https://images.openai.com/static-rsc-4/6tETfXhdMXt_Yb6HISkivwNw0vBxfgP4qXCuFGsAtdK4Jn3NZr-H5HB6Z4eaEahq0GBfjGWbg_t8VUjDWH-6Jq-CTv96CO5Q8oiqvo95GmXBA_s1fr4ulaEKtLBsqjhVDSZYX8SMJa1def5oyqdIhiiL0YmxjNy2cDbYVwQTb-c?purpose=inline)

**PyMC**

Bayesian statistical modeling using Python, with MCMC and variational inference.

[Official documentation](https://www.pymc.io/?utm_source=chatgpt.com)

[Bayesian generalized linear models via Stan — stan_glm • rstanarm](https://images.openai.com/static-rsc-4/iji03odja4E8iEPoFEqY5qjCNEMPiHuADg5NxqCbIAoYEIYTd-ckcfk4bWD-oryVcWtqxUXuVKREciLpQ7-fh7gpx464FKlrd29bNa564TZQFv8nUtIVhyhzTuBxmF6UeneUxEs5aMBfIW1azs6h_JpGWq_gs-Hk8BWCSJOpmDs?purpose=inline)

**Stan**

A probabilistic programming language with advanced Hamiltonian Monte Carlo and related inference methods.

[Official website](https://mc-stan.org/?utm_source=chatgpt.com)

[Tensorflow 标志图标](https://images.openai.com/static-rsc-4/D7nfNPPTaOaZnGYsS7Jne-WAJZXCsAfxQt5ysqLlxpYe7Jsy88BpDH1tKGhLtUH5uGqxIkMOvz33pal9rF2agzcYGz4MzOW7eUhCijxYgZhRms3qdrVtd4MXS-tLxzmGrVoloRzOgvUlt0QkwegdAyXDJWPZEe8NI9lxPgSj9so?purpose=inline)

**TensorFlow Probability**

Probability distributions, probabilistic layers, inference, and statistical computation.

[Official documentation](https://www.tensorflow.org/probability?utm_source=chatgpt.com)

[GitHub - pyro-ppl/numpyro: Probabilistic programming with NumPy powered by JAX for autograd and JIT compilation to GPU/TPU/CPU. · GitHub](https://images.openai.com/static-rsc-4/LA-Q-0fOAPrGi5yn3-kh8-ZS3UVzVps7U9CZpNS-GzW6KB4JY5wnlMGBNaNcLcgetabI9v_OhbdWKXqgoyOIzKej7OpZfQoJmwTvFnS6LWF_LPBU2QfJp61rZCoqBNJfOZ4XryZ1-2iD6sphpTrTrFYG0S7p04jYm8tgaOYBCdM?purpose=inline)

**NumPyro**

Probabilistic programming built around JAX and scalable numerical computation.

[Official documentation](https://num.pyro.ai/?utm_source=chatgpt.com)

**Pyro**

Combines probabilistic modeling with deep-learning-based computation.

[Official website](https://pyro.ai/?utm_source=chatgpt.com)

### **C. Bayesian deep learning**

Bayesian deep learning introduces uncertainty into neural-network parameters or predictions.

Instead of learning a single parameter vector:

\\[ \theta^\* \\]

It models a distribution:

\\[ p(\theta\mid D) \\]

Predictions integrate over parameter uncertainty:

\\[ p(y^\*\mid x^\*,D)= \int p(y^\*\mid x^\*,\theta) p(\theta\mid D)d\theta \\]

### **D. Bayesian neural-network approaches**

- Variational Bayesian neural networks.
- Laplace approximation.
- Monte Carlo Dropout.
- Deep ensembles.
- Stochastic gradient MCMC.
- Bayesian last-layer approximations.

These methods have different computational costs and uncertainty characteristics. Deep ensembles, for example, are not strictly Bayesian posterior inference, although they can provide useful uncertainty estimates.

### **E. Uncertainty-aware deep learning**

Important research problems include:

- Out-of-distribution detection.
- Predictive uncertainty.
- Selective prediction.
- Abstention mechanisms.
- Risk-sensitive classification.
- Uncertainty-aware active learning.

A system may be designed to decline to make a prediction when uncertainty is too high.

### **F. Bayesian optimization**

Bayesian optimization is useful when evaluating an objective is expensive.

Examples:

- Hyperparameter tuning.
- Experimental design.
- Material discovery.
- Industrial process optimization.
- Expensive scientific simulations.

It commonly uses:

1. A probabilistic surrogate model.
2. An acquisition function.
3. An expensive objective evaluation.
4. A posterior update.

Acquisition functions include:

- Expected Improvement.
- Probability of Improvement.
- Upper Confidence Bound.
- Thompson Sampling.

### **G. Scientific machine learning**

Probabilistic models can be combined with physical and scientific knowledge.

Examples:

- Bayesian calibration of physical simulations.
- Parameter estimation in differential equations.
- Uncertainty propagation in climate models.
- Sensor fusion in robotics.
- Reliability estimation in embedded systems.
- Probabilistic energy-system optimization.

### **H. Future research directions**

| Research direction                    | Main objective                                       |
| ------------------------------------- | ---------------------------------------------------- |
| Probabilistic foundation models       | Better uncertainty-aware general-purpose models      |
| Bayesian neural operators             | Probabilistic learning of complex physical systems   |
| Scalable posterior inference          | More efficient inference for large models            |
| Causal Bayesian learning              | Combining causal reasoning and posterior uncertainty |
| Federated Bayesian learning           | Distributed probabilistic inference                  |
| Decision-focused learning             | Optimizing predictions for downstream decisions      |
| Scientific uncertainty quantification | Reliable computational scientific conclusions        |
| Human-AI decision systems             | Combining human judgment with probabilistic evidence |

# **Chapter 12 — Practical Technology and Method Reference**

| Area                           | Methods / tools                    |
| ------------------------------ | ---------------------------------- |
| Bayesian statistics            | PyMC, Stan                         |
| Probabilistic programming      | Pyro, NumPyro                      |
| Statistical modeling           | Statsmodels, SciPy                 |
| Gaussian Processes             | GPyTorch, scikit-learn             |
| Bayesian optimization          | Optuna, BoTorch, Ax                |
| Probabilistic deep learning    | TensorFlow Probability, Pyro       |
| Visualization                  | ArviZ, Matplotlib, Plotly          |
| Model diagnostics              | ArviZ, posterior predictive checks |
| Survival analysis              | lifelines, scikit-survival         |
| Time-series probability models | Statsmodels, PyMC                  |

## **Applied Reference Projects**

| Project                            | Methods                                 | Learning objective                            |
| ---------------------------------- | --------------------------------------- | --------------------------------------------- |
| Bayesian energy-demand forecasting | Bayesian regression, Gaussian Processes | Predictive uncertainty                        |
| Payment fraud risk estimation      | Bayesian logistic regression            | Posterior probability and decision thresholds |
| Merchant risk modeling             | Hierarchical Bayesian models            | Partial pooling                               |
| Equipment reliability              | Survival analysis, Weibull models       | Time-to-failure estimation                    |
| Energy-system operating states     | HMM, Bayesian filtering                 | Latent-state inference                        |
| Sensor fusion                      | Bayesian Networks, state-space models   | Combining uncertain observations              |
| Scientific parameter estimation    | MCMC, variational inference             | Parameter uncertainty                         |
| ML hyperparameter optimization     | Bayesian optimization                   | Efficient experimentation                     |

# **Chapter 12 — Progress**

**Advanced Statistical and Bayesian Learning**

# **16 / 16**

Chapter completed

All 16 sections completed.

# **Next — Chapter 13: Deep Learning and Neural Computation**

This chapter moves from statistical learning into neural computation: how interconnected computational units learn hierarchical representations, optimize complex functions, and extract patterns from large datasets.

The 16-section roadmap:

1. Foundations, history, and mathematical principles of neural computation.
2. Biological inspiration, artificial neurons, and neural-network architectures.
3. Perceptrons, multilayer perceptrons, and feedforward networks.
4. Activation functions, loss functions, and computational graphs.
5. Forward propagation, backpropagation, and automatic differentiation.
6. Gradient-based optimization and advanced optimizers.
7. Initialization, normalization, regularization, and training stability.
8. Training strategies, batch learning, mini-batches, and learning-rate scheduling.
9. Convolutional neural networks and spatial representation learning.
10. Recurrent neural networks, LSTM, GRU, and sequential computation.
11. Attention mechanisms, transformers, and modern neural architectures.
12. Representation learning, embeddings, and metric learning.
13. Self-supervised learning, contrastive learning, and pretraining.
14. Distributed deep learning, GPU acceleration, and computational optimization.
15. Neural-network evaluation, interpretability, robustness, and failure analysis.
16. Modern research: foundation architectures, neural operators, neuromorphic computing, and emerging neural systems.