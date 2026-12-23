# **Volume I — Data Science**

## **Chapter 05 — Statistics and Statistical Inference**

Statistics is the science of collecting, organizing, analyzing, interpreting, and communicating data. Probability describes uncertainty in a theoretical or generative model; statistics uses observed data to learn about that model and the world it represents.

Statistics is a foundation for scientific research, machine learning, financial modeling, experimental engineering, and evidence-based decision-making.

### **05.01 — Foundations and Evolution of Statistical Science**

#### **A. What is statistics?**

Statistics can be divided into two major branches:

**1. Descriptive statistics**

Describes the characteristics of observed data.

Examples:

- Average transaction value.
- Median response time.
- Distribution of electricity consumption.
- Frequency of equipment failures.

**2. Inferential statistics**

Uses sample observations to draw conclusions about a larger population or an underlying process.

Examples:

- Estimating a country's average electricity consumption from sampled households.
- Estimating fraud prevalence from audited transactions.
- Testing whether a new payment system reduces transaction latency.

#### **B. Statistics versus probability**

| Probability                     | Statistics                       |
| ------------------------------- | -------------------------------- |
| Starts with a model             | Starts with observations         |
| Predicts possible outcomes      | Estimates model properties       |
| Deductive direction             | Primarily inferential direction  |
| Example: probability of failure | Example: estimating failure rate |

#### **C. Historical foundations**

Important contributors include:

- **John Graunt:** Early demographic statistics and mortality analysis.
- **Jacob Bernoulli:** Early mathematical foundations of probability and the law of large numbers.
- **Thomas Bayes:** Bayesian inference.
- **Pierre-Simon Laplace:** Probability and statistical reasoning.
- **Carl Friedrich Gauss:** Least squares and normal error theory.
- **Francis Galton:** Correlation and regression.
- **Karl Pearson:** Correlation, chi-square testing, and statistical methods.
- **William Sealy Gosset:** Student's t-distribution.
- **Ronald Fisher:** Experimental design, likelihood, ANOVA, and modern statistical inference.
- **Jerzy Neyman and Egon Pearson:** Hypothesis-testing framework and statistical decision theory.

Modern statistics combines mathematical theory, computational methods, scientific methodology, and domain knowledge.

#### **D. Major statistical disciplines**

1. Mathematical statistics.
2. Applied statistics.
3. Bayesian statistics.
4. Computational statistics.
5. Biostatistics.
6. Econometrics.
7. Time-series statistics.
8. Spatial statistics.
9. Robust statistics.
10. Non-parametric statistics.
11. Causal statistics.
12. Statistical learning.

### **05.02 — Population, Samples, and Sampling Theory**

Statistical inference depends on how observations are collected. A mathematically sophisticated analysis can still produce misleading results if the sample is systematically unrepresentative.

#### **A. Population**

A population is the complete set of entities or observations relevant to a research question.

Examples:

- All transactions processed by a payment network during a period.
- All households in a geographical region.
- All readings produced by a sensor system.
- All patients meeting a study's eligibility criteria.

#### **B. Sample**

A sample is a subset of the population selected for analysis.

If the population is \\(N\\) and the sample contains \\(n\\) observations:

\\[ n\leq N \\]

The objective is to use the sample to learn about population properties.

#### **C. Parameter and statistic**

A parameter describes a population, while a statistic describes a sample.

| Population parameter               | Sample statistic               |
| ---------------------------------- | ------------------------------ |
| Population mean \\(\mu\\)          | Sample mean \\(\bar{x}\\)      |
| Population variance \\(\sigma^2\\) | Sample variance \\(s^2\\)      |
| Population proportion \\(p\\)      | Sample proportion \\(\hat p\\) |
| Population correlation \\(\rho\\)  | Sample correlation \\(r\\)     |

The sample statistic is often used to estimate its corresponding population parameter.

#### **D. Sampling methods**

**Probability sampling**

Every population member has a known, nonzero selection probability under the design.

- Simple random sampling.
- Systematic sampling.
- Stratified sampling.
- Cluster sampling.
- Multistage sampling.

**Non-probability sampling**

Selection probabilities are unknown or not controlled through a probability design.

- Convenience sampling.
- Purposive sampling.
- Quota sampling.
- Snowball sampling.
- Volunteer sampling.

#### **E. Sampling bias**

Sampling bias occurs when the selection mechanism systematically favors certain population members.

Examples:

- Studying only urban households when estimating national energy consumption.
- Analyzing only successful payment transactions when evaluating system performance.
- Using only active users to estimate customer satisfaction.

Other important problems include:

- Non-response bias.
- Survivorship bias.
- Selection bias.
- Undercoverage.
- Measurement bias.
- Data leakage during model development.

#### **F. Sample size**

Sample size influences statistical precision, but the required number depends on several factors:

- Population variability.
- Desired confidence level.
- Acceptable margin of error.
- Effect size.
- Statistical power.
- Sampling design.
- Expected non-response.

For estimating a population mean with known standard deviation under a simple random sampling approximation:

\\[ n=\left(\frac{z\_{\alpha/2}\sigma}{E}\right)^2 \\]

Where:

- \\(z\_{\alpha/2}\\): Critical normal value.
- \\(\sigma\\): Population standard deviation.
- \\(E\\): Desired margin of error.

This is an initial approximation; finite population corrections, clustering, and other design effects may change the required sample size.

### **05.03 — Descriptive Statistics**

Descriptive statistics transform raw observations into interpretable summaries.

#### **A. Measures of central tendency**

**Arithmetic mean**

\\[ \bar{x}=\frac{1}{n}\sum\_{i=1}^{n}x_i \\]

The mean is sensitive to extreme observations.

**Median**

The middle observation after sorting the data. For an even number of observations, it is the average of the two middle values.

The median is more robust to extreme values.

**Mode**

The most frequently occurring value.

**Weighted mean**

\\[ \bar{x}\_w= \frac{\sum_iw_ix_i}{\sum_iw_i} \\]

Useful when observations have different importance or represent different population sizes.

#### **B. Measures of dispersion**

**Range**

\\[ Range=x\_{\max}-x\_{\min} \\]

**Variance**

Population:

\\[ \sigma^2=\frac{1}{N}\sum\_{i=1}^{N}(x_i-\mu)^2 \\]

Sample:

\\[ s^2=\frac{1}{n-1}\sum\_{i=1}^{n}(x_i-\bar{x})^2 \\]

The sample variance uses Bessel's correction (\\(n-1\\)) to make it unbiased under independent, identically distributed sampling with finite variance.

**Standard deviation**

\\[ s=\sqrt{s^2} \\]

**Interquartile range**

\\[ IQR=Q_3-Q_1 \\]

It measures the spread of the middle 50% of observations.

#### **C. Measures of position**

- Percentiles.
- Quartiles.
- Deciles.
- Z-scores.
- Rank statistics.

A z-score standardizes an observation relative to a distribution:

\\[ z=\frac{x-\mu}{\sigma} \\]

It expresses the observation's distance from the mean in standard deviation units.

#### **D. Robust descriptive statistics**

Traditional measures can be heavily influenced by outliers. Robust alternatives include:

- Median.
- Median absolute deviation (MAD).
- Trimmed mean.
- Winsorized mean.
- Interquartile range.

These are especially useful for transaction amounts, financial returns, network latency, and operational metrics with extreme values.

### **05.04 — Data Distributions and Exploratory Statistics**

Descriptive statistics summarize data, but distribution analysis reveals its underlying structure.

Two datasets can have identical means and standard deviations while having very different distributions.

#### **A. Distribution characteristics**

Important properties include:

- **Location:** Where observations are centered.
- **Spread:** How widely observations vary.
- **Shape:** Symmetry, skewness, and modality.
- **Tails:** Frequency and magnitude of extreme observations.
- **Outliers:** Observations unusually distant from the general pattern.

#### **B. Common distribution shapes**

| Shape        | Characteristics                                                 |
| ------------ | --------------------------------------------------------------- |
| Symmetric    | Similar behavior on both sides                                  |
| Right-skewed | Long right tail                                                 |
| Left-skewed  | Long left tail                                                  |
| Unimodal     | One prominent peak                                              |
| Bimodal      | Two prominent peaks                                             |
| Multimodal   | Multiple peaks                                                  |
| Heavy-tailed | Greater extreme-event probability than a reference distribution |

#### **C. Outlier detection**

Common statistical approaches include:

**IQR method**

An observation may be flagged if:

\\[ x\<Q_1-1.5(IQR) \\]

or

\\[ x>Q_3+1.5(IQR) \\]

These are exploratory thresholds, not proof that an observation is erroneous.

**Z-score method**

\\[ z_i=\frac{x_i-\mu}{\sigma} \\]

Large absolute z-scores can indicate unusual observations, particularly under approximately normal distributions.

**Robust methods**

- Modified z-score using MAD.
- Median-based anomaly detection.
- Robust covariance estimation.
- Isolation-based methods.

#### **D. Exploratory Data Analysis (EDA)**

EDA is the systematic examination of data before formal modeling.

Typical workflow:

1. Understand the data structure and schema.
2. Inspect missing values and duplicates.
3. Examine variable distributions.
4. Identify outliers and unusual patterns.
5. Analyze relationships between variables.
6. Investigate temporal and geographical patterns.
7. Form hypotheses for further testing.

Useful visualizations include histograms, box plots, density plots, scatter plots, ECDFs, violin plots, and correlation matrices.

**Practical example:** Payment latency should not be summarized only by its mean. Median, 95th percentile, 99th percentile, and tail behavior often reveal operational problems hidden by averages.

### **05.05 — Sampling Distributions**

A sampling distribution describes the probability distribution of a statistic across repeated samples drawn under the same sampling design.

It is not the distribution of individual observations. It is the distribution of a calculated statistic, such as the sample mean.

#### **A. Sampling distribution of the mean**

For independent, identically distributed observations:

\\[ E[\bar X]=\mu \\]

\\[ Var(\bar X)=\frac{\sigma^2}{n} \\]

Therefore, the standard error is:

\\[ SE(\bar X)=\frac{\sigma}{\sqrt n} \\]

The standard error measures the variability of the estimator across repeated samples.

#### **B. Sampling distribution of a proportion**

For a sample proportion:

\\[ \hat p=\frac{X}{n} \\]

Under independent Bernoulli sampling:

\\[ E[\hat p]=p \\]

\\[ SE(\hat p)=\sqrt{\frac{p(1-p)}{n}} \\]

A normal approximation may be appropriate when the sample contains sufficiently many expected successes and failures.

#### **C. Important sampling distributions**

**Student's t-distribution**

Used for inference about a mean when population variance is unknown, particularly under normal sampling assumptions for small samples.

**Chi-square distribution**

Used in variance inference under normality and in several categorical-data tests.

**F-distribution**

Used in variance comparisons and analysis of variance.

**Normal distribution**

Frequently appears as an approximation to sampling distributions under suitable conditions.

#### **D. Standard error versus standard deviation**

| Standard deviation                             | Standard error                           |
| ---------------------------------------------- | ---------------------------------------- |
| Describes data variability                     | Describes estimator variability          |
| Refers to observations                         | Refers to a statistic                    |
| Does not automatically shrink with sample size | Often decreases as sample size increases |

For the sample mean, standard error decreases proportionally to \\(1/\sqrt n\\).

### **05.06 — Point Estimation and Estimator Properties**

An estimator is a statistical procedure used to estimate an unknown population parameter.

For example, the sample mean estimates the population mean:

\\[ \hat\mu=\bar X \\]

A particular calculated value is called an estimate.

#### **A. Major estimator properties**

**1. Unbiasedness**

An estimator is unbiased when:

\\[ E[\hat\theta]=\theta \\]

Its expected value equals the true parameter.

**2. Consistency**

An estimator is consistent if it converges in probability to the true parameter as the sample size increases:

\\[ \hat\theta_n\xrightarrow{P}\theta \\]

**3. Efficiency**

An estimator is more efficient when it has lower variance than competing unbiased estimators under the relevant conditions.

**4. Sufficiency**

A sufficient statistic captures all sample information relevant to a parameter under a specified statistical model.

**5. Robustness**

An estimator is robust when its behavior is not excessively affected by violations of assumptions or extreme observations.

#### **B. Bias–variance decomposition**

For an estimator:

\\[ MSE(\hat\theta)= Var(\hat\theta)+Bias(\hat\theta)^2 \\]

This explains why an estimator with some bias may still have lower overall estimation error.

#### **C. Major estimation methods**

- Method of moments.
- Maximum likelihood estimation (MLE).
- Maximum a posteriori estimation (MAP).
- Least squares estimation.
- Bayesian estimation.
- Robust estimation.

**Maximum likelihood estimation**

Given observations \\(x_1,\ldots,x_n\\), the likelihood function is:

\\[ L(\theta)=\prod\_{i=1}^{n}f(x_i\mid\theta) \\]

The maximum likelihood estimator is:

\\[ \hat\theta\_{MLE}=\arg\max\_\theta L(\theta) \\]

In practice, log-likelihood is often easier to optimize:

\\[ \ell(\theta)=\sum\_{i=1}^{n}\log f(x_i\mid\theta) \\]

MLE is fundamental to regression, classification, probabilistic modeling, and many machine-learning algorithms.

### **05.07 — Confidence Intervals**

A confidence interval provides a range of parameter values produced by a statistical procedure designed to achieve a specified long-run coverage probability.

A general form is:

\\[ \text{Estimate}\pm \text{Critical value}\times SE \\]

#### **A. Confidence level**

A 95% confidence procedure produces intervals that contain the fixed true parameter in approximately 95% of repeated samples under its assumptions.

It does not mean there is a 95% probability that a particular frequentist interval contains the fixed parameter.

#### **B. Confidence interval for a mean**

When population standard deviation is known:

\\[ \bar{x}\pm z\_{\alpha/2} \frac{\sigma}{\sqrt n} \\]

When it is unknown, a t-based interval is commonly used:

\\[ \bar{x}\pm t\_{\alpha/2,n-1} \frac{s}{\sqrt n} \\]

#### **C. Confidence interval for a proportion**

A commonly used large-sample interval is the Wilson score interval, which generally behaves better than the simple Wald interval, especially for small samples or proportions near zero or one.

#### **D. Factors affecting interval width**

- Sample size.
- Data variability.
- Confidence level.
- Sampling design.
- Estimation method.

Increasing sample size generally narrows intervals, while increasing the confidence level generally widens them.

**Applications:** Estimating payment success rates, average network latency, manufacturing defect rates, clinical outcomes, and forecast errors.

### **05.08 — Hypothesis Testing**

Hypothesis testing provides a formal framework for evaluating claims about population parameters or statistical models.

It uses sample evidence to assess whether observations are sufficiently inconsistent with a specified null hypothesis.

#### **A. Hypotheses**

**Null hypothesis (**\\(H_0\\)**)**

Represents the reference claim being evaluated.

**Alternative hypothesis (**\\(H_1\\)**&#x20;or&#x20;**\\(H_a\\)**)**

Represents a competing claim.

Example:

A new payment-processing release is claimed to reduce average transaction latency.

\\[ H_0:\mu\_{\text{new}}=\mu\_{\text{old}} \\]

\\[ H_1:\mu\_{\text{new}}<\mu\_{\text{old}} \\]

The alternative is directional because the research question specifically predicts a reduction.

#### **B. Significance level**

The significance level \\(\alpha\\) is the preselected threshold for controlling the probability of a Type I error under the null hypothesis.

A common choice is:

\\[ \alpha=0.05 \\]

#### **C. Test statistic**

A test statistic measures how far the observed result is from what would typically be expected under the null model.

For a one-sample t-test:

\\[ t=\frac{\bar{x}-\mu_0}{s/\sqrt n} \\]

The reference t-distribution is used to evaluate the statistic under the null hypothesis and the test assumptions.

#### **D. P-value**

The p-value is the probability, assuming the null hypothesis and statistical model are correct, of obtaining a test statistic at least as extreme as the observed one, in the direction defined by the test.

A small p-value indicates that the observed data would be relatively unusual under the null model.

It does not represent:

- The probability that the null hypothesis is true.
- The probability that the result occurred by chance.
- The size or practical importance of an effect.

#### **E. Type I and Type II errors**

| Error   | Meaning                                   |
| ------- | ----------------------------------------- |
| Type I  | Rejecting a true null hypothesis          |
| Type II | Failing to reject a false null hypothesis |

Statistical power is:

\\[ Power=1-\beta \\]

where \\(\beta\\) is the probability of a Type II error under a specified alternative.

#### **F. Statistical versus practical significance**

A very small improvement can become statistically significant with a sufficiently large sample.

However, statistical significance does not guarantee that the improvement is operationally or economically meaningful.

For system-performance experiments, report effect sizes, confidence intervals, and practical consequences alongside p-values.

### **05.09 — Parametric and Non-Parametric Tests**

Statistical tests differ in their assumptions about data distributions, measurement scales, and population parameters.

#### **A. Parametric tests**

Parametric tests use a specified statistical model, often involving assumptions about population distributions.

Common examples:

| Test                     | Purpose                                             |
| ------------------------ | --------------------------------------------------- |
| One-sample t-test        | Compare a mean against a reference                  |
| Independent t-test       | Compare two independent means                       |
| Paired t-test            | Compare paired measurements                         |
| Z-test                   | Test means or proportions under suitable conditions |
| ANOVA                    | Compare multiple group means                        |
| Pearson correlation test | Test linear association                             |
| F-test                   | Compare variances or model components               |

#### **B. Non-parametric tests**

These methods often require fewer distributional assumptions, although they still have assumptions of their own.

| Test                 | Purpose                             |
| -------------------- | ----------------------------------- |
| Mann–Whitney U       | Compare two independent groups      |
| Wilcoxon signed-rank | Compare paired observations         |
| Kruskal–Wallis       | Compare multiple independent groups |
| Friedman test        | Compare repeated-measures groups    |
| Spearman correlation | Measure rank-based association      |
| Kendall's tau        | Measure rank association            |
| Chi-square test      | Analyze categorical frequencies     |

#### **C. Choosing a test**

Consider:

- Research question.
- Independent or paired observations.
- Continuous or categorical variables.
- Distributional assumptions.
- Sample size.
- Outliers.
- Variance homogeneity.
- Independence of observations.

Non-parametric tests are not automatically safer or more powerful. The correct method depends on the estimand and data-generating process.

### **05.10 — Correlation and Regression Analysis**

Correlation measures association, while regression models relationships between variables and estimates conditional outcomes.

#### **A. Pearson correlation**

\\[ r= \frac{\sum_i(x_i-\bar x)(y_i-\bar y)} {\sqrt{\sum_i(x_i-\bar x)^2 \sum_i(y_i-\bar y)^2}} \\]

It measures linear association.

#### **B. Spearman correlation**

Measures monotonic association using ranked observations.

It is useful when relationships are not linear or when extreme values make Pearson correlation less appropriate.

#### **C. Simple linear regression**

\\[ Y=\beta_0+\beta_1X+\epsilon \\]

Where:

- \\(Y\\): Dependent variable.
- \\(X\\): Independent variable.
- \\(\beta_0\\): Intercept.
- \\(\beta_1\\): Slope.
- \\(\epsilon\\): Error term.

The least-squares method minimizes:

\\[ SSE=\sum\_{i=1}^{n}(y_i-\hat y_i)^2 \\]

#### **D. Multiple linear regression**

\\[ Y=\beta_0+\beta_1X_1+\cdots+\beta_pX_p+\epsilon \\]

It models an outcome using multiple predictors.

#### **E. Other regression families**

- Logistic regression: Binary outcomes.
- Multinomial logistic regression: Multiple unordered classes.
- Ordinal regression: Ordered categories.
- Poisson regression: Count outcomes.
- Negative binomial regression: Overdispersed counts.
- Quantile regression: Conditional quantiles.
- Ridge regression: L2 regularization.
- Lasso regression: L1 regularization.
- Elastic Net: Combined L1 and L2 regularization.

#### **F. Regression diagnostics**

Important checks include:

- Linearity.
- Residual distribution.
- Heteroscedasticity.
- Multicollinearity.
- Influential observations.
- Model specification.
- Independence of errors where required.

**Critical distinction:** Regression association does not automatically establish causation. Confounding, selection bias, reverse causality, and measurement errors can produce misleading relationships.

### **05.11 — Analysis of Variance (ANOVA)**

ANOVA evaluates whether group means differ beyond what would be expected from within-group variation under a specified model.

#### **A. One-way ANOVA**

Used to compare the means of multiple groups based on one categorical factor.

Example: Comparing average transaction latency across three payment gateways.

\\[ H_0:\mu_1=\mu_2=\mu_3 \\]

The F-statistic is:

\\[ F=\frac{MS\_{\text{between}}} {MS\_{\text{within}}} \\]

A sufficiently large statistic provides evidence against the equal-means hypothesis.

#### **B. Two-way ANOVA**

Examines two factors and potentially their interaction.

Example:

- Factor A: Payment gateway.
- Factor B: Network environment.
- Outcome: Transaction latency.

It can reveal whether gateway performance depends on network conditions.

#### **C. Repeated-measures ANOVA**

Used when the same experimental subjects or systems are measured under multiple conditions.

#### **D. Important assumptions**

- Independent observations.
- Appropriate residual distribution.
- Homogeneity of variances for conventional ANOVA.

#### **E. Post-hoc analysis**

A significant overall ANOVA result does not identify which groups differ.

Methods such as Tukey's HSD can compare group pairs while controlling family-wise error under their applicable assumptions.

### **05.12 — Experimental Design and Statistical Power**

Experimental design determines how observations are generated and how confidently causal or comparative conclusions can be drawn.

#### **A. Core principles**

**Randomization:** Assign experimental units randomly to conditions to reduce systematic differences.

**Replication:** Collect repeated observations to estimate variability.

**Blocking:** Group similar experimental units to reduce unwanted variation.

**Control:** Maintain a reference condition for comparison.

#### **B. Common experimental designs**

- Completely randomized design.
- Randomized block design.
- Factorial design.
- Repeated-measures design.
- Crossover design.
- Split-plot design.
- Cluster-randomized design.

#### **C. Factorial experiments**

A factorial experiment evaluates multiple factors simultaneously.

For example, a payment-system performance experiment may examine:

- Gateway implementation.
- Database configuration.
- Network latency.
- Transaction volume.

It can identify both individual factor effects and interactions.

#### **D. A/B testing**

A/B testing compares two variants under a controlled experimental setup.

Typical applications:

- Payment checkout changes.
- API optimization.
- User-interface improvements.
- Fraud-detection thresholds.

A good experiment defines the primary metric, randomization unit, sample-size requirement, stopping rules, and guardrail metrics before data collection.

#### **E. Statistical power**

Power is the probability of detecting a specified effect when that effect truly exists under the assumed model.

It depends on:

- Effect size.
- Sample size.
- Significance level.
- Variability.
- Experimental design.

Avoid repeatedly checking results and stopping whenever significance appears; this can inflate false-positive rates unless the analysis uses appropriate sequential-testing methods.

### **05.13 — Bayesian Statistics and Statistical Inference**

Bayesian statistics treats unknown parameters as uncertain quantities represented by probability distributions.

It updates prior beliefs using observed data.

\\[ P(\theta\mid D)= \frac{P(D\mid\theta)P(\theta)} {P(D)} \\]

Where:

- \\(P(\theta)\\): Prior.
- \\(P(D\mid\theta)\\): Likelihood.
- \\(P(\theta\mid D)\\): Posterior.
- \\(P(D)\\): Evidence.

#### **A. Prior distributions**

Represent information about parameters before observing the current dataset.

Common choices include:

- Beta prior for proportions.
- Normal prior for means.
- Gamma prior for positive rates.
- Dirichlet prior for categorical probability vectors.

#### **B. Posterior distributions**

Represent updated uncertainty after observing data.

They can support parameter estimation, predictive modeling, and decision-making.

#### **C. Credible intervals**

A 95% Bayesian credible interval contains 95% of posterior probability under the specified model and prior.

This differs from the frequentist interpretation of a confidence interval.

#### **D. Bayesian computation**

Important approaches include:

- Conjugate analysis.
- Markov chain Monte Carlo.
- Hamiltonian Monte Carlo.
- Gibbs sampling.
- Variational inference.
- Sequential Monte Carlo.

**Applications:** Fraud detection, reliability modeling, clinical trials, low-data environments, and adaptive decision systems.

### **05.14 — Multivariate Statistics and Dimensionality Reduction**

Multivariate statistics analyzes multiple variables simultaneously.

It is essential when data contains interacting features, complex dependencies, and high-dimensional structure.

#### **A. Major methods**

- Multivariate normal modeling.
- MANOVA.
- Principal Component Analysis (PCA).
- Factor analysis.
- Canonical correlation analysis.
- Linear discriminant analysis.
- Cluster analysis.
- Multidimensional scaling.
- Partial least squares.

#### **B. Principal Component Analysis**

PCA transforms correlated variables into orthogonal components that capture decreasing amounts of total variance.

Given a centered data matrix \\(X\\):

\\[ C=\frac{1}{n-1}X^TX \\]

Eigenvectors of the covariance matrix define principal component directions.

The first principal component captures the greatest possible variance among linear projections; subsequent components capture the greatest remaining variance subject to orthogonality.

Applications:

- Dimensionality reduction.
- Noise reduction.
- Feature exploration.
- Visualization.
- Compression.

#### **C. Factor analysis**

Factor analysis models observed variables using a smaller number of latent factors.

Unlike PCA, which primarily summarizes total variance, factor analysis seeks to model shared covariance through latent constructs.

#### **D. High-dimensional challenges**

- Multicollinearity.
- Sparse observations.
- Overfitting.
- Distance concentration.
- Multiple testing.
- Computational complexity.

### **05.15 — Statistical Learning, Model Evaluation, and Practical Applications**

Statistical learning connects classical inference with predictive modeling.

It studies how models learn relationships from observations and how reliably those relationships generalize to unseen data.

#### **A. Predictive versus inferential objectives**

| Predictive modeling          | Statistical inference                               |
| ---------------------------- | --------------------------------------------------- |
| Predict unseen outcomes      | Understand population relationships                 |
| Emphasizes generalization    | Emphasizes parameter interpretation and uncertainty |
| Often accepts complex models | Often requires interpretable assumptions            |
| Evaluates predictive error   | Evaluates estimates and hypotheses                  |

These objectives overlap but are not identical.

#### **B. Model evaluation**

Common regression metrics:

\\[ MAE=\frac{1}{n}\sum_i|y_i-\hat y_i| \\]

\\[ MSE=\frac{1}{n}\sum_i(y_i-\hat y_i)^2 \\]

\\[ RMSE=\sqrt{MSE} \\]

Common classification metrics:

- Accuracy.
- Precision.
- Recall.
- Specificity.
- F1-score.
- ROC-AUC.
- Precision–Recall AUC.
- Log loss.
- Brier score.

#### **C. Validation strategies**

- Train/test split.
- K-fold cross-validation.
- Stratified cross-validation.
- Leave-one-out validation.
- Time-series validation.
- Nested cross-validation.

Time-dependent observations must be split chronologically when future information must not leak into training.

#### **D. Multiple comparisons**

Testing many hypotheses increases the probability of false discoveries.

Important corrections include:

- Bonferroni correction.
- Holm procedure.
- Benjamini–Hochberg false discovery rate control.

#### **E. Practical statistical workflow**

1. Define the research question.
2. Identify the target population.
3. Establish the sampling design.
4. Inspect and validate the data.
5. Conduct exploratory analysis.
6. Select an appropriate statistical model.
7. Estimate parameters.
8. Quantify uncertainty.
9. Test assumptions and robustness.
10. Interpret results in their domain context.
11. Report limitations and reproducibility details.

### **05.16 — Statistics Across Scientific and Engineering Domains**

Statistical reasoning is not limited to traditional research. It is used throughout modern software, infrastructure, finance, and engineering.

| Domain                | Statistical applications                                      |
| --------------------- | ------------------------------------------------------------- |
| Fintech               | Fraud rates, risk estimation, authorization performance       |
| Payment systems       | Latency distributions, failure rates, transaction reliability |
| Embedded systems      | Reliability, fault rates, sensor calibration                  |
| Energy systems        | Demand forecasting, PV uncertainty, load analysis             |
| Healthcare            | Clinical trials, survival analysis, diagnostic accuracy       |
| Networking            | Packet loss, throughput, latency, traffic distributions       |
| Cybersecurity         | Anomaly detection, false-positive rates, threat detection     |
| Machine learning      | Generalization, uncertainty, model evaluation                 |
| Environmental science | Climate trends, pollution, ecological sampling                |
| Robotics              | Sensor fusion, localization uncertainty, control evaluation   |

## **Chapter 05 — Progress**

**Statistics and Statistical Inference**

# **16 / 16**

Chapter completed

## **Next — Chapter 06: Information Theory and Uncertainty**

The next chapter covers:

1. Origins and foundations of information theory.
2. Information, uncertainty, and surprise.
3. Shannon entropy.
4. Joint and conditional entropy.
5. Mutual information.
6. KL divergence and cross-entropy.
7. Jensen–Shannon divergence.
8. Information gain and decision trees.
9. Coding theory and data compression.
10. Lossless and lossy compression.
11. Source coding and channel capacity.
12. Error detection and correction.
13. Information theory in machine learning.
14. Information bottleneck and representation learning.
15. Information theory in communications and cryptography.
16. Modern research: neural compression, information geometry, and information-theoretic learning.