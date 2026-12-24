# **Volume I — Data Science**

## **Chapter 17 — Causal Inference and Causal Machine Learning**

17 / 24 CHAPTERS · CAUSAL REASONING · COUNTERFACTUALS · INTERVENTIONS

**Central question:** How can we determine whether one variable actually causes a change in another, distinguish genuine causal effects from misleading correlations, and estimate what would happen if we deliberately changed something?

Causal inference is one of the most important branches of modern data science because prediction and explanation are fundamentally different tasks.

A machine learning model may predict that electricity consumption increases when temperature rises. Causal inference asks whether changing the temperature would actually change consumption, and by how much.

Similarly:

- Does a software deployment cause increased transaction failures?
- Does a payment-routing change reduce authorization latency?
- Does a security control reduce successful compromise?
- Does a battery optimization policy increase solar self-consumption?
- Does a medical treatment improve patient outcomes?

These questions require causal reasoning rather than correlation alone.

## **1. Philosophical Foundations of Causality**

### **1.1 What is causality?**

Causality describes a relationship in which a change in one variable produces or contributes to a change in another variable.

A simplified representation is:

\\[ X \rightarrow Y \\]

Where:

- \\(X\\): cause or exposure.
- \\(Y\\): outcome.

For example:

\\[ \text{Software deployment} \rightarrow \text{System latency} \\]

However, observing that deployments and latency increases occur together does not prove that deployment caused the increase.

Other variables may explain the relationship.

### **1.2 Historical foundations**

Causal reasoning has developed through several intellectual traditions:

- Aristotle: material, formal, efficient, and final causes.
- David Hume: regularity, temporal succession, and skepticism about necessary causal connections.
- John Stuart Mill: methods of agreement, difference, and concomitant variation.
- Francis Galton and Karl Pearson: statistical association and correlation.
- Ronald Fisher: randomized experiments and experimental design.
- Jerzy Neyman: potential outcomes and statistical treatment comparisons.
- Donald Rubin: potential-outcomes framework.
- Judea Pearl: structural causal models and causal graphical reasoning.
- Guido Imbens and Joshua Angrist: modern econometric causal identification and treatment-effect estimation.

### **1.3 Hume's problem of induction and causality**

Hume emphasized that observing one event followed by another does not establish a necessary causal connection.

For example:

- A system is deployed.
- Latency increases.
- The two events are temporally related.

But the increase might have resulted from increased traffic, an unrelated infrastructure failure, or a database change.

Causal inference therefore requires assumptions and evidence beyond temporal ordering.

### **1.4 Three levels of reasoning**

A useful conceptual distinction is:

| Level          | Question                             | Example                                               |
| -------------- | ------------------------------------ | ----------------------------------------------------- |
| Association    | What variables are related?          | Deployment and latency increase together              |
| Intervention   | What happens if we change something? | Deploying a new version changes latency               |
| Counterfactual | What would have happened otherwise?  | What would latency have been without that deployment? |

These levels distinguish descriptive analytics, predictive modeling, and causal reasoning.

### **1.5 Causal reasoning in engineering**

In engineering, causality is important for:

- Root-cause analysis.
- Performance optimization.
- Reliability engineering.
- Security control evaluation.
- Operational experimentation.
- Resource allocation.
- Policy evaluation.

A correlation-based model can identify suspicious relationships. A causal model helps determine which interventions are likely to improve the system.

## **2. Correlation, Association, and Causal Relationships**

### **2.1 Correlation**

Correlation measures the strength and direction of statistical association between variables.

Pearson correlation:

\\[ r\_{XY}= \frac{Cov(X,Y)} {\sigma_X\sigma_Y} \\]

Its value lies between:

\\[ -1\leq r\_{XY}\leq1 \\]

- \\(+1\\): perfect positive linear association.
- \\(-1\\): perfect negative linear association.
- \\(0\\): no linear correlation.

A zero Pearson correlation does not imply statistical independence in general.

### **2.2 Why correlation does not establish causality**

Consider a hypothetical example:

- Ice cream sales increase.
- Swimming-related accidents increase.

A correlation may exist, but ice cream consumption does not necessarily cause swimming accidents.

A common influencing variable is temperature.

\\[ \text{Temperature} \rightarrow \begin{cases} \text{Ice cream sales}\\\ \text{Swimming activity} \end{cases} \\]

Temperature acts as a confounder.

### **2.3 Major sources of misleading association**

**Confounding:** A third variable influences both the suspected cause and outcome.

**Reverse causality:** The supposed outcome may actually influence the supposed cause.

**Selection bias:** The observed sample is selected in a way that creates or distorts an association.

**Measurement bias:** Variables are measured inaccurately or inconsistently.

**Survivorship bias:** Analysis excludes entities that failed or disappeared.

**Simpson's paradox:** A relationship observed within separate groups can reverse after the groups are combined.

### **2.4 Simpson's paradox**

Suppose a treatment appears more successful in two separate patient groups but less successful when all patients are combined.

This can happen when treatment assignment differs across groups with different baseline risks.

The lesson is that aggregate relationships can hide important subgroup structure.

### **2.5 Predictive association versus causal effect**

A predictive model estimates:

\\[ P(Y\mid X) \\]

A causal question concerns:

\\[ P(Y\mid do(X=x)) \\]

These expressions are not generally equal.

The first describes observations where \\(X=x\\). The second describes the distribution of outcomes under an intervention that sets \\(X\\) to \\(x\\).

## **3. Structural Causal Models and Causal Graphs**

Structural causal models (SCMs) represent how variables are generated and how they influence one another.

### **3.1 Structural equations**

Consider:

\\[ X=f_X(U_X) \\]

\\[ Y=f_Y(X,U_Y) \\]

Where:

- \\(X,Y\\): observed variables.
- \\(U_X,U_Y\\): external or unobserved factors.
- \\(f_X,f_Y\\): structural functions.

The equations represent the mechanisms generating the variables.

### **3.2 Structural causal model components**

An SCM generally contains:

1. Endogenous variables: variables determined within the model.
2. Exogenous variables: external factors.
3. Structural equations: mechanisms connecting variables.
4. A causal graph: graphical representation of dependencies.

### **3.3 Causal graphs**

A directed graph represents variables as nodes and causal relationships as directed edges.

For example:

**Deployment and system performance**

The graph illustrates a simplified causal hypothesis: traffic load influences deployment conditions and latency, while deployment may also influence latency. Real systems may require additional variables and edges.

### **3.4 Directed acyclic graphs**

A directed acyclic graph (DAG) contains directed edges but no directed cycles.

DAGs help identify:

- Confounders.
- Mediators.
- Colliders.
- Backdoor paths.
- Appropriate adjustment variables.

### **3.5 Structural assumptions**

Causal graphs encode assumptions about the data-generating process.

They are not automatically discovered truths.

A graph should be supported by:

- Domain expertise.
- Scientific theory.
- Temporal knowledge.
- Experimental evidence.
- Prior research.

### **3.6 Why graphs matter**

Causal graphs help prevent the common mistake of controlling for every available variable.

Some variables should be adjusted for; others should not.

Choosing the wrong adjustment set can introduce bias rather than remove it.

## **4. Confounding, Mediation, and Selection Bias**

These are three fundamental concepts in causal graph analysis.

### **4.1 Confounding**

A confounder is a variable that influences both the treatment or exposure and the outcome.

Consider:

\\[ Z\rightarrow X \\]

\\[ Z\rightarrow Y \\]

Where \\(Z\\) is a common cause of \\(X\\) and \\(Y\\).

Example:

- Traffic volume influences deployment timing.
- Traffic volume also influences latency.
- A naïve analysis may incorrectly attribute latency changes to deployment.

### **4.2 Confounding control**

Common approaches include:

- Randomization.
- Stratification.
- Regression adjustment.
- Matching.
- Inverse probability weighting.
- Instrumental variables.
- Difference-in-differences.

These methods rely on different assumptions and are not interchangeable.

### **4.3 Mediation**

A mediator lies on a causal pathway between treatment and outcome.

\\[ X\rightarrow M\rightarrow Y \\]

Example:

\\[ \text{New caching policy} \rightarrow \text{Database load reduction} \rightarrow \text{Lower response latency} \\]

The mediator explains part of the mechanism through which an intervention affects the outcome.

### **4.4 Direct and indirect effects**

A total treatment effect may be decomposed into:

- Direct effect: effect not operating through the specified mediator.
- Indirect effect: effect transmitted through the mediator.

The decomposition requires additional assumptions and a clearly defined causal model.

### **4.5 Collider bias**

A collider is a variable influenced by two other variables.

\\[ X\rightarrow C\leftarrow Y \\]

Conditioning on a collider can create an artificial association between \\(X\\) and \\(Y\\).

For example, analyzing only systems that triggered an incident investigation may create misleading relationships between otherwise independent risk factors.

### **4.6 Selection bias**

Selection bias occurs when inclusion in the analyzed sample depends on variables related to treatment or outcome.

Examples:

- Analyzing only successful payment transactions.
- Studying only customers who remain active.
- Excluding devices that failed before telemetry collection.

### **4.7 Practical rule**

Before controlling for a variable, ask:

1. Is it a cause of the treatment?
2. Is it a cause of the outcome?
3. Is it a mediator?
4. Is it a collider?
5. Was it measured before or after the intervention?

The timing and causal role of a variable matter more than its statistical correlation with the outcome.

## **5. Potential Outcomes and Counterfactual Reasoning**

The potential-outcomes framework provides a formal foundation for estimating treatment effects.

### **5.1 Potential outcomes**

For an individual unit \\(i\\), define:

\\[ Y_i(1) \\]

as the outcome under treatment, and:

\\[ Y_i(0) \\]

as the outcome without treatment.

The individual treatment effect is:

\\[ \tau_i=Y_i(1)-Y_i(0) \\]

### **5.2 The fundamental problem of causal inference**

For a given individual, we cannot simultaneously observe both potential outcomes.

If a payment transaction is routed through a new acquirer, we cannot observe what would have happened to that exact transaction under the old routing policy.

One outcome is observed; the other is counterfactual.

This is the fundamental problem of causal inference.

### **5.3 Average treatment effect**

The average treatment effect (ATE) is:

\\[ ATE=E[Y(1)-Y(0)] \\]

It estimates the average difference between treatment and control outcomes in a target population.

### **5.4 Average treatment effect on the treated**

\\[ ATT=E[Y(1)-Y(0)\mid T=1] \\]

ATT estimates the average effect among units that actually received treatment.

ATE and ATT can differ when treatment effects vary across individuals.

### **5.5 Conditional average treatment effect**

\\[ CATE(x)=E[Y(1)-Y(0)\mid X=x] \\]

CATE estimates treatment effects for a subgroup with characteristics \\(X=x\\).

### **5.6 Counterfactual reasoning**

Suppose a new routing policy reduces average latency from 450 ms to 380 ms.

A simple before-and-after comparison does not prove that the policy caused the improvement.

Traffic volume, acquirer availability, or network conditions may also have changed.

Causal inference attempts to estimate the outcome under the alternative policy while accounting for these differences.

### **5.7 Potential-outcome assumptions**

Important assumptions include:

- Consistency: observed outcomes correspond to the treatment actually received.
- Exchangeability: treatment assignment is independent of potential outcomes, possibly conditional on observed covariates.
- Positivity: every relevant subgroup has a nonzero probability of receiving each treatment.
- No interference: one unit's treatment does not affect another unit's outcome, unless explicitly modeled.

These assumptions define what can be identified from the data.

## **6. Randomized Controlled Trials and Experimental Inference**

Randomized experiments are among the strongest designs for estimating causal effects.

### **6.1 Basic experiment**

A population is divided into:

- Treatment group.
- Control group.

Treatment is assigned randomly.

**Randomized controlled experiment**

**Eligible population**

**Random assignment**

**Treatment group**

Receives intervention

**Control group**

Receives baseline condition

Outcome measurement

Outcome measurement

**Estimate treatment effect**

### **6.2 Why randomization works**

Random assignment helps balance both observed and unobserved confounding factors in expectation.

Therefore, differences in outcomes can be attributed to treatment more credibly.

### **6.3 Types of experimental designs**

- Completely randomized trials.
- Stratified randomized trials.
- Cluster randomized trials.
- Factorial experiments.
- Crossover trials.
- Blocked experiments.
- Adaptive trials.

### **6.4 A/B testing**

A/B testing compares two alternatives.

Examples:

- Two payment checkout flows.
- Two merchant dashboard designs.
- Two retry strategies.
- Two notification systems.

Important evaluation metrics may include:

- Conversion rate.
- Authorization success rate.
- Average latency.
- Error rate.
- User retention.
- Cost per transaction.

### **6.5 Statistical power**

Power is the probability that a test detects an effect of a specified magnitude when that effect truly exists.

\\[ Power=1-\beta \\]

Where \\(\beta\\) is the Type II error probability.

Sample-size planning should consider:

- Expected treatment effect.
- Outcome variability.
- Significance level.
- Desired statistical power.
- Assignment structure.
- Multiple comparisons.

### **6.6 Practical experimental risks**

- Sample-ratio mismatch.
- Contamination between groups.
- Novelty effects.
- Repeated significance testing.
- Multiple-comparison problems.
- Noncompliance.
- Attrition.
- Network interference.

Randomization is powerful, but poor experimental execution can still produce misleading results.

## **7. Observational Causal Inference**

Randomized experiments are not always practical, ethical, or possible.

Observational studies use naturally occurring data to estimate causal effects.

### **7.1 The challenge**

Treatment assignment is not random.

For example, high-risk transactions may be routed through a more expensive processor.

Comparing the outcomes of different processors without accounting for transaction risk may produce biased estimates.

### **7.2 Conditional exchangeability**

A common assumption is:

\\[ (Y(1),Y(0))\perp T\mid X \\]

Where:

- \\(T\\): treatment assignment.
- \\(X\\): observed confounders.
- \\(Y(1),Y(0)\\): potential outcomes.

This states that after conditioning on relevant observed variables, treatment assignment is independent of potential outcomes.

It cannot be guaranteed by statistical modeling alone.

### **7.3 Regression adjustment**

A regression model can estimate the relationship between treatment, covariates, and outcomes.

\\[ Y_i=\beta_0+\beta_1T_i+\beta_2X_i+\epsilon_i \\]

Here, \\(\beta_1\\) may estimate a treatment effect under appropriate model specification and identification assumptions.

### **7.4 Stratification**

Stratification divides observations into groups with similar confounding characteristics.

Treatment and control outcomes are compared within each group.

### **7.5 Standardization**

An adjusted treatment effect can be estimated by predicting outcomes under both treatment conditions for the same covariate distribution.

\\[ ATE= E_X[ E(Y\mid T=1,X)-E(Y\mid T=0,X) ] \\]

This is sometimes called the g-formula or outcome standardization under suitable assumptions.

### **7.6 Important limitations**

Observational inference is vulnerable to:

- Unmeasured confounding.
- Incorrect model specification.
- Poor overlap.
- Measurement error.
- Selection bias.
- Treatment misclassification.

A sophisticated model cannot automatically repair an invalid causal design.

## **8. Propensity Scores and Matching Methods**

### **8.1 Propensity score**

The propensity score is the probability of receiving treatment given observed covariates.

\\[ e(X)=P(T=1\mid X) \\]

It summarizes treatment assignment using measured characteristics.

### **8.2 Propensity score matching**

Matching pairs treated and untreated units with similar propensity scores.

Example:

- Two terminals with similar transaction volume.
- Similar geographic location.
- Similar hardware generation.
- Similar network conditions.

One uses a new firmware version; the other uses the old version.

Their outcomes can be compared after suitable matching.

### **8.3 Common matching methods**

- Nearest-neighbor matching.
- Caliper matching.
- Radius matching.
- Mahalanobis matching.
- Exact matching.
- Full matching.

### **8.4 Inverse probability of treatment weighting**

IPTW uses inverse propensity weights to create a pseudo-population with improved treatment balance.

For a binary treatment:

\\[ w_i= \begin{cases} 1/e(X_i),&T_i=1\\\ 1/(1-e(X_i)),&T_i=0 \end{cases} \\]

Extreme weights can create instability.

Stabilized weights and appropriate diagnostics may be needed.

### **8.5 Balance diagnostics**

After matching or weighting, assess whether covariate distributions are balanced.

A common diagnostic is the standardized mean difference (SMD).

\\[ SMD= \frac{\bar X_T-\bar X_C}{S\_{\text{pooled}}} \\]

The absolute SMD is more informative than relying solely on statistical significance tests.

### **8.6 Limitations**

Propensity-score methods only address measured confounders.

They do not eliminate bias from important unobserved variables.

## **9. Instrumental Variables and Regression Discontinuity**

These methods can support causal inference in settings where ordinary adjustment is insufficient, provided their identification assumptions are credible.

### **9.1 Instrumental variables**

An instrumental variable (IV) is a variable that helps explain treatment assignment but influences the outcome only through that treatment, under the required assumptions.

An instrument \\(Z\\) must satisfy:

1. Relevance: \\(Z\\) affects treatment \\(T\\).
2. Independence: \\(Z\\) is independent of relevant unobserved potential outcomes.
3. Exclusion restriction: \\(Z\\) affects outcome \\(Y\\) only through treatment.

These assumptions are demanding and cannot usually be verified directly from data alone.

### **9.2 Two-stage least squares**

First stage:

\\[ T_i=\pi_0+\pi_1Z_i+\pi_2X_i+u_i \\]

Second stage:

\\[ Y_i=\beta_0+\beta_1\hat T_i+\beta_2X_i+\epsilon_i \\]

The method estimates a treatment effect using variation in treatment induced by the instrument.

### **9.3 Example**

Suppose access to an optional training program is influenced by an external scheduling rule.

If the rule changes participation without directly affecting the outcome, it may provide an instrument.

However, whether the exclusion restriction and independence assumptions hold must be justified carefully.

### **9.4 Regression discontinuity design**

Regression discontinuity design (RDD) exploits a treatment assignment threshold.

Example:

- Merchants above a defined risk score receive an additional security review.
- Merchants below the threshold do not.

The outcome is compared around the threshold.

### **9.5 Sharp and fuzzy RDD**

**Sharp RDD:** Treatment assignment changes deterministically at the threshold.

**Fuzzy RDD:** Crossing the threshold changes the probability of receiving treatment but does not determine it perfectly.

### **9.6 Key assumptions**

- No precise manipulation of the assignment variable around the cutoff.
- Potential outcomes vary smoothly around the threshold.
- Other factors do not change discontinuously at the same threshold.
- Sufficient observations exist near the cutoff.

RDD generally estimates a local effect near the threshold rather than a universal population effect.

## **10. Difference-in-Differences and Synthetic Controls**

### **10.1 Difference-in-differences**

Difference-in-differences (DiD) estimates treatment effects by comparing changes over time between treatment and control groups.

Consider:

- Treatment group: payment terminals receiving a new firmware release.
- Control group: comparable terminals retaining the previous version.

The estimator is:

\\[ DiD= (Y\_{T,after}-Y\_{T,before}) - (Y\_{C,after}-Y\_{C,before}) \\]

### **10.2 Example**

Suppose:

| Group     | Before | After  |
| --------- | ------ | ------ |
| Treatment | 500 ms | 400 ms |
| Control   | 480 ms | 450 ms |

Then:

\\[ DiD=(400-500)-(450-480) \\]

\\[ DiD=-100-(-30)=-70\text{ ms} \\]

The estimated treatment-associated improvement is 70 ms, subject to the design assumptions.

### **10.3 Parallel trends assumption**

The central DiD assumption is that, without treatment, treatment and control groups would have experienced parallel outcome trends.

This assumption cannot be fully proven, but historical trends and placebo tests can provide supporting evidence.

### **10.4 Modern DiD considerations**

With staggered treatment timing and heterogeneous treatment effects, simple two-way fixed-effects estimators can produce misleading estimates.

Modern approaches explicitly account for treatment timing and group-specific effects.

### **10.5 Synthetic control**

Synthetic control constructs a weighted combination of untreated comparison units to approximate the treated unit's pre-intervention behavior.

Example:

A payment service operating in one market introduces a new routing architecture. A synthetic comparison market is constructed using other markets with similar historical transaction patterns.

The post-intervention difference is used to estimate the intervention effect.

### **10.6 When useful**

- Policy evaluation.
- Infrastructure modernization.
- Regional deployments.
- Large-scale software releases.
- Business process changes.
- Regulatory interventions.

## **11. Causal Discovery and Temporal Causal Relationships**

Causal discovery attempts to infer causal structures from observational data under specific assumptions.

### **11.1 Causal discovery versus causal inference**

| Causal discovery                        | Causal inference                                     |
| --------------------------------------- | ---------------------------------------------------- |
| Searches for possible causal structures | Estimates effects using a specified causal structure |
| Often produces candidate graphs         | Evaluates interventions and treatment effects        |
| Relies on structural assumptions        | Relies on identification assumptions                 |
| May return multiple compatible graphs   | May identify a particular causal estimand            |

### **11.2 Constraint-based methods**

These methods use conditional independence tests to infer graph structures.

Examples:

- PC algorithm.
- FCI algorithm.

### **11.3 Score-based methods**

These methods search for graph structures that optimize a scoring function.

Examples:

- Greedy Equivalence Search (GES).
- Bayesian network structure learning.

### **11.4 Functional causal models**

Some methods infer causal direction from assumptions about how variables are generated.

Examples:

- Additive noise models.
- LiNGAM.
- Nonlinear causal discovery.

### **11.5 Temporal causal discovery**

Time-series data provide additional information because temporal ordering can constrain possible causal directions.

Examples:

- Does CPU utilization precede increased service latency?
- Does network packet loss precede transaction timeouts?
- Does temperature change precede electricity consumption change?

Methods include:

- Granger causality.
- VAR-based causal analysis.
- PCMCI and PCMCI+.
- Dynamic Bayesian networks.
- Time-series structural causal models.

### **11.6 Important distinction**

Granger causality is based on predictive improvement from historical variables. It does not, by itself, establish intervention-based causality.

Unobserved common causes, measurement frequency, and model misspecification can all produce misleading results.

## **12. Heterogeneous Treatment Effects and Uplift Modeling**

An intervention may affect different individuals or systems differently.

### **12.1 Treatment effect heterogeneity**

Suppose a new fraud-detection control reduces fraud overall.

Its effect may be stronger for:

- High-risk merchants.
- Specific transaction categories.
- Certain geographical regions.
- Particular device types.

The average treatment effect can hide these differences.

### **12.2 Conditional average treatment effect**

\\[ CATE(x)=E[Y(1)-Y(0)\mid X=x] \\]

CATE estimates how the treatment effect changes with characteristics \\(x\\).

### **12.3 Uplift modeling**

Uplift modeling predicts the incremental impact of an intervention on an individual or subgroup.

Applications:

- Marketing campaigns.
- Customer retention.
- Fraud-prevention interventions.
- Credit-risk strategies.
- Personalized recommendations.
- Merchant support interventions.

### **12.4 Meta-learners**

Meta-learners adapt supervised learning algorithms to estimate heterogeneous treatment effects.

Common examples:

- S-Learner.
- T-Learner.
- X-Learner.
- R-Learner.

### **12.5 Causal forests**

Causal forests use tree-based methods to estimate heterogeneous treatment effects.

They partition the feature space into groups with potentially different treatment effects.

### **12.6 Evaluation challenges**

CATE cannot generally be evaluated using ordinary prediction metrics because individual treatment effects are not directly observable.

Methods include:

- Policy evaluation.
- Out-of-sample treatment-effect evaluation.
- Calibration by subgroup.
- Experimental validation.
- Specialized causal evaluation metrics.

## **13. Causal Machine Learning and Double/Debiased Machine Learning**

Causal machine learning combines modern prediction algorithms with statistical identification methods.

### **13.1 Why combine causal inference and ML?**

Traditional causal models may require restrictive functional forms.

Machine learning can model complex relationships between:

- Treatment assignment.
- Confounders.
- Outcomes.
- Treatment-effect heterogeneity.

However, simply inserting a black-box model into a causal analysis does not guarantee valid causal inference.

### **13.2 Double machine learning**

Double/debiased machine learning (DML) uses machine learning to estimate nuisance functions while constructing an estimator designed to reduce certain forms of regularization bias.

For example, estimate:

\\[ m(X)=E[Y\mid X] \\]

and:

\\[ e(X)=E[T\mid X] \\]

Then construct residuals:

\\[ \tilde Y=Y-\hat m(X) \\]

\\[ \tilde T=T-\hat e(X) \\]

A simplified partially linear estimator uses:

\\[ \hat{\theta}= \frac{\sum_i\tilde T_i\tilde Y_i} {\sum_i\tilde T_i^2} \\]

### **13.3 Cross-fitting**

Cross-fitting divides data into folds.

Nuisance models are trained on other folds and used to produce predictions for held-out observations.

This reduces overfitting-related bias in the final estimator under suitable conditions.

### **13.4 Orthogonalization**

Orthogonal estimating equations are designed so that small errors in nuisance-function estimates have reduced first-order impact on the target parameter.

This is an important theoretical foundation of DML.

### **13.5 Common algorithms**

- Double machine learning.
- Causal forests.
- Generalized random forests.
- Meta-learners.
- Bayesian causal forests.
- Orthogonal random forests.
- Targeted maximum likelihood estimation (TMLE).

### **13.6 Applications**

Causal ML is especially useful when treatment effects depend on many variables and relationships are nonlinear.

It can support:

- Personalized interventions.
- Operational policy evaluation.
- Financial risk strategies.
- Healthcare treatment decisions.
- Energy optimization.
- Security-control assessment.

## **14. Causal Evaluation, Sensitivity Analysis, and Robustness**

A causal estimate is only as credible as its assumptions and supporting evidence.

### **14.1 Identification versus estimation**

These are different concepts.

**Identification:** Whether the desired causal effect can theoretically be recovered from the observed data under specified assumptions.

**Estimation:** The statistical procedure used to calculate the effect.

A model can estimate a number precisely even when the causal effect is not identified.

### **14.2 Sensitivity analysis**

Sensitivity analysis investigates how results change when assumptions are weakened or violated.

Questions include:

- How strong would an unmeasured confounder need to be to explain the estimated effect?
- How sensitive is the result to model specification?
- What happens when different adjustment sets are used?
- How do results change when observations are excluded?

### **14.3 Robustness checks**

Common checks include:

- Alternative model specifications.
- Alternative control groups.
- Placebo treatments.
- Negative-control outcomes.
- Negative-control exposures.
- Pre-trend analysis.
- Subgroup analysis.
- Alternative matching calipers.
- Weight truncation sensitivity.

### **14.4 Negative controls**

A negative-control exposure or outcome is selected because the hypothesized causal relationship should not exist.

If a strong association appears, it may indicate residual confounding, selection bias, or measurement problems.

### **14.5 External validity**

External validity asks whether an estimated effect generalizes beyond the population, environment, or time period studied.

An intervention that works in one payment network may not produce the same effect in another network with different infrastructure and transaction characteristics.

### **14.6 Reproducibility**

A professional causal analysis should document:

- Research question.
- Target population.
- Treatment definition.
- Outcome definition.
- Estimand.
- Causal graph.
- Identification assumptions.
- Data provenance.
- Statistical method.
- Sensitivity analysis.
- Limitations.

## **15. Modern Research: Causal Representation Learning, Causal Foundation Models, and Autonomous Causal Discovery**

Causal inference is evolving toward models that can learn representations, discover mechanisms, and support increasingly complex interventions.

### **15.1 Causal representation learning**

Traditional ML representations are optimized for predictive performance.

Causal representation learning aims to discover latent variables corresponding to underlying causal factors.

Potential benefits:

- Better transfer across environments.
- Improved robustness to distribution shifts.
- More meaningful representations.
- Better support for counterfactual reasoning.

### **15.2 Invariant prediction**

Invariant prediction searches for relationships that remain stable across environments.

A relationship that holds across multiple environments may be more robust than one that appears only in a single dataset.

This is relevant when systems operate under different:

- Traffic conditions.
- Markets.
- Weather conditions.
- Hardware configurations.
- Operating policies.

### **15.3 Causal domain adaptation**

Domain adaptation attempts to transfer models across environments.

Causal approaches seek mechanisms that remain stable when the distribution of certain variables changes.

### **15.4 Causal foundation models**

Emerging research investigates whether large models can support:

- Causal graph reasoning.
- Intervention prediction.
- Counterfactual analysis.
- Scientific hypothesis generation.
- Structured causal discovery.

However, language-model explanations should not be mistaken for verified causal evidence. They need formal validation against data and scientific assumptions.

### **15.5 Causal AI for scientific discovery**

Causal AI can help scientists move from pattern identification toward mechanism discovery.

Potential domains:

- Drug discovery.
- Climate science.
- Materials science.
- Biomedical research.
- Industrial engineering.
- Energy systems.
- Autonomous scientific experimentation.

### **15.6 Open research problems**

- Discovery under hidden confounding.
- Causal reasoning with high-dimensional data.
- Causal inference from multimodal observations.
- Dynamic causal models.
- Causal reasoning with foundation models.
- Reliable counterfactual generation.
- Causal explanations for deep neural networks.
- Interventions in networked systems with interference.

# **Technology Ecosystem**

## **Python causal inference libraries**

| Library      | Main application                                        |
| ------------ | ------------------------------------------------------- |
| DoWhy        | Causal modeling, identification, estimation, refutation |
| EconML       | Heterogeneous treatment effects and causal ML           |
| CausalML     | Uplift modeling and treatment effects                   |
| DoubleML     | Double/debiased machine learning                        |
| CausalPy     | Bayesian causal analysis and quasi-experiments          |
| PyWhy        | Causal inference ecosystem                              |
| Tigramite    | Time-series causal discovery                            |
| CausalNex    | Bayesian networks and causal discovery                  |
| pgmpy        | Probabilistic graphical models                          |
| NetworkX     | Graph analysis and manipulation                         |
| statsmodels  | Econometric and statistical estimation                  |
| linearmodels | Panel data and instrumental-variable estimation         |
| dowhy-gcm    | Causal graph models and attribution                     |

## **Statistical and experimental tools**

- R: mature statistical and econometric ecosystem.
- R `MatchIt`: matching methods.
- R `fixest`: econometric estimation.
- R `grf`: generalized random forests.
- R `did`: difference-in-differences.
- R `Synth`: synthetic control methods.
- R `lavaan`: structural equation modeling.
- Stan: Bayesian modeling.
- PyMC: probabilistic programming.
- NumPyro: probabilistic modeling using JAX.

## **Research and experimentation infrastructure**

- JupyterLab: interactive research.
- MLflow: experiment tracking.
- Optuna: hyperparameter optimization.
- DuckDB: analytical data exploration.
- PostgreSQL: structured experimental data.
- Pandas and Polars: data preparation.
- Matplotlib and Plotly: causal diagnostic visualization.

# **Practical Engineering Projects**

[Best practices for monitoring dark launches | Datadog](https://images.openai.com/static-rsc-4/ZiXHr8DJObbAAey5lAwT4rb6bF6KZ01u0UNNXvw9OlEsbpHTmXJyN0CUwiZwuY05gUlR3cGjB0dpQ9eV-9oFsaz6EchKkQrseVS4TgWu6A-Zp1gQ325t8CRg714--3AmfO8Tu_RQ59Qw1rXRwqeXOnWc7h6v2oiAWx8ywMlxnr4?purpose=inline)

**1. Software Deployment Impact Analysis**

Estimate whether a deployment caused changes in latency, error rates, or availability using control groups and difference-in-differences.

Methods: DiD, causal graphs, regression adjustment, synthetic controls.

[Briqpay](https://images.openai.com/static-rsc-4/iRrwdZt2Q8C_BNYhdtJj1MzXSqPTp3z8fG-X0opIIgutFhrcsY3EwF3CLYBzkerS8qsKwG3u5lwz9f0a7MZTVE8ZLxzmQhir0LYt-jk9-a2b4tkOo2XjQKC7dDIrYr0IIjg54YAo10f-MrNJUaQ3agWjARkq__qni-zbSsUQWHk?purpose=inline)

**2. Payment Routing Policy Evaluation**

Estimate the causal impact of a new routing policy on authorization success, latency, transaction costs, and reversal rates.

Methods: A/B testing, propensity scores, heterogeneous treatment effects.

[flow: Smartes Energiemanagement für Ihr Zuhause](https://images.openai.com/static-rsc-4/X45MqlHGhhaog1Q0ny6W4MZG8em_Qlu_PxK0FS5UiXFdKteardWzFfDe3BYne-QPjIIJOhFbIjjNUu-GmB253QNZZDEVsLZR6hmtnM8Xy1iR_OW_RVvnHOOuYwF--aiqVAw9dcbGAZMFyx0fB1qVi1DLCEh1Mm6Ril5cNBJ3w2Q?purpose=inline)

**3. HEMS Energy Optimization Evaluation**

Estimate whether a new battery-control strategy improves self-consumption and reduces electricity costs compared with a baseline controller.

Methods: Randomized simulation, counterfactual evaluation, causal RL.

[Cybersecurity Risk Assessment Guide | ABSO Technologies](https://images.openai.com/static-rsc-4/IqKtY1wVpQPuBHfwOIg5IiB9798cGYZY-HXZEEYc1wU5ebeJrL0PH6gDCRWOTcQ7Re3TsxJjWuAA8u-OwPJTns_0Bc-FRwxNBWdUoZByRNUuomyE9-__-o_AIOfgIZMqoI8XfHQ-NcBIjvyFq7KH4UbxeZRt2G0pBApn056Jz5I?purpose=inline)

**4. Security Control Effectiveness**

Estimate whether a security control reduces incident frequency or impact while accounting for changes in system exposure and traffic.

Methods: Matching, DiD, negative controls, sensitivity analysis.

[IoT Condition Monitoring System | Predictive Maintenance & Equipment Health Monitoring](https://images.openai.com/static-rsc-4/aZBYH5e8d5aj8tF4zQjpUobnGOGCqEONcQh78yVqIOVq9EdtK-2AZ__mOt4Rajd1pMbFum3KLPrtfLYiCnFIIF3BnwpUpFYOGj4lhO4nIzucb7xQEKr54jqSgyIafqOA7RggLCKLMjiDTRjUmvSXMr7abax81vPw5uct36gCXDc?purpose=inline)

**5. Industrial Intervention Analysis**

Estimate whether maintenance interventions reduce equipment failures and operational downtime.

Methods: Survival analysis, treatment-effect estimation, causal forests.

# **Conceptual Relationships**

Causal inference is a bridge between statistical understanding, prediction, and decision-making.

| Field                  | Connection                                |
| ---------------------- | ----------------------------------------- |
| Probability theory     | Conditional distributions and uncertainty |
| Statistics             | Estimation and hypothesis testing         |
| Experimental design    | Randomized causal identification          |
| Graph theory           | DAGs and causal structures                |
| Econometrics           | Treatment effects and policy evaluation   |
| Machine learning       | Nonlinear nuisance estimation and CATE    |
| Time-series analysis   | Temporal causal dependencies              |
| Reinforcement learning | Interventions and sequential policies     |
| Optimization           | Selecting interventions under constraints |
| Scientific research    | Mechanism discovery and explanation       |

A useful progression is:

**Descriptive analytics**

What happened?

**Predictive analytics**

What is likely to happen?

**Causal analytics**

What caused it, and what would change under intervention?

**Decision intelligence**

Which intervention should we choose?

# **Chapter 17 — Progress**

**Causal Inference and Causal Machine Learning**

Completed

# **16 / 16**

All 16 sections covered.

- Philosophical foundations and causal graphs.
- Confounding, mediation, and selection bias.
- Potential outcomes and counterfactual reasoning.
- Randomized and observational causal inference.
- Propensity scores and instrumental variables.
- Difference-in-differences and synthetic controls.
- Causal discovery and temporal causal relationships.
- Treatment-effect heterogeneity and causal ML.
- Robustness, sensitivity analysis, and modern research.

# **Next — Chapter 18: Reinforcement Learning and Sequential Decision-Making**

This chapter moves from estimating what an intervention causes to learning how to select actions over time, observe their consequences, and improve decisions through experience.

The next chapter covers:

1. Foundations, philosophy, and history of reinforcement learning.
2. Agents, environments, states, actions, and rewards.
3. Markov decision processes (MDPs).
4. Markov reward processes and Bellman equations.
5. Dynamic programming and optimality.
6. Monte Carlo methods and temporal-difference learning.
7. Q-learning, SARSA, and value-based methods.
8. Deep Q-networks and modern value learning.
9. Policy gradients and policy optimization.
10. Actor–critic architectures and advantage estimation.
11. Exploration, exploitation, and uncertainty.
12. Continuous control and advanced policy learning.
13. Model-based, offline, and batch reinforcement learning.
14. Multi-agent, hierarchical, and distributed RL.
15. Safe RL, constrained optimization, and real-world deployment.
16. Modern research: world models, decision transformers, RLHF, and autonomous decision intelligence.