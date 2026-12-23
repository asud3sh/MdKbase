# **Volume I — Data Science**

# **Chapter 07 — Scientific Method and Research Design**

Scientific research is the systematic process of developing, testing, refining, and communicating knowledge about the world.

Data science is deeply connected to scientific research because both involve observation, measurement, hypothesis formation, modeling, experimentation, uncertainty, and evidence-based conclusions.

However, data science is not limited to traditional scientific research. It also supports engineering, business decisions, financial systems, healthcare, environmental monitoring, and autonomous systems.

The central question of this chapter is:

**How do we design investigations that produce reliable, reproducible, valid, and scientifically defensible knowledge from data?**

## **07.01 — Philosophy of Scientific Inquiry and Research Paradigms**

Scientific inquiry is a structured approach to understanding phenomena through observation, reasoning, evidence, and critical evaluation.

Its philosophical foundations determine what researchers consider knowledge, evidence, truth, and acceptable methods of investigation.

### **A. Foundations of scientific inquiry**

Important principles include:

- Empiricism: Knowledge developed through observation and experience.
- Rationalism: Knowledge developed through reasoning and logical deduction.
- Skepticism: Claims should be critically examined rather than accepted without evidence.
- Falsifiability: Scientific claims should be testable in ways that could demonstrate them to be false.
- Objectivity: Conclusions should be supported by evidence rather than personal preference.
- Reproducibility: Research methods and results should be sufficiently documented for independent verification.

### **B. Major research paradigms**

| Paradigm         | Main perspective                                         | Typical application      |
| ---------------- | -------------------------------------------------------- | ------------------------ |
| Positivism       | Observable and measurable phenomena                      | Statistical experiments  |
| Post-positivism  | Knowledge is provisional and fallible                    | Empirical science        |
| Interpretivism   | Meaning and human interpretation matter                  | Social research          |
| Constructivism   | Knowledge is shaped through interaction and context      | Behavioral research      |
| Pragmatism       | Methods are selected according to the research problem   | Applied research         |
| Critical realism | Reality exists independently, but knowledge is imperfect | Complex systems research |

### **C. Quantitative and qualitative inquiry**

**Quantitative research** focuses on numerical measurements, statistical relationships, and mathematical modeling.

**Qualitative research** investigates experiences, meanings, interpretations, and contextual explanations.

**Mixed-methods research** combines quantitative and qualitative approaches.

Example: Investigating why merchants experience payment failures.

- Quantitative: Analyze transaction response codes, latency, failure rates, and network availability.
- Qualitative: Interview merchants and operations teams.
- Mixed methods: Combine transaction analytics with operational interviews.

### **D. Scientific reasoning**

Three major reasoning approaches:

1. Deduction: General principles lead to specific predictions.
2. Induction: Repeated observations support broader generalizations.
3. Abduction: Observations lead to plausible explanatory hypotheses.

Scientific research frequently combines all three.

## **07.02 — Research Questions, Objectives, and Problem Formulation**

A research project begins with a clearly defined problem.

Poorly formulated problems produce vague objectives, inappropriate data collection, and misleading conclusions.

### **A. Research problem**

A research problem identifies a gap between existing knowledge and what needs to be understood.

Example:

"Residential energy-management systems frequently experience mismatches between photovoltaic generation and household consumption."

This is a starting observation, not yet a complete research question.

### **B. Research questions**

A research question defines exactly what the investigation seeks to answer.

Examples:

- How accurately can household electricity demand be forecast?
- Can reinforcement learning improve photovoltaic self-consumption?
- How does transaction latency vary with network load?
- Which operational factors contribute most to payment failure rates?

### **C. Research objectives**

Objectives translate research questions into achievable tasks.

Common objective categories:

- Explore: Investigate an unfamiliar phenomenon.
- Describe: Characterize a system or population.
- Explain: Identify mechanisms and relationships.
- Predict: Estimate future or unknown outcomes.
- Evaluate: Assess the effectiveness of a method.
- Optimize: Find an improved solution under constraints.

### **D. Research scope**

A research scope establishes boundaries.

It should specify:

- Population or system under study.
- Geographic or operational context.
- Time period.
- Variables.
- Assumptions.
- Constraints.
- Intended outcomes.

### **E. Research framework**

**Research Problem**

Identify the knowledge gap

**Research Questions**

Define what must be investigated

**Objectives and Hypotheses**

Establish measurable targets and predictions

**Research Design**

Select methods, data, and measurements

**Evidence and Conclusions**

Evaluate results and limitations

## **07.03 — Hypothesis Development and Theoretical Frameworks**

A hypothesis is a testable proposition about a phenomenon, relationship, or expected outcome.

It provides a direction for empirical investigation.

### **A. Types of hypotheses**

**Null hypothesis (**\\(H_0\\)**)**

Usually represents the absence of an effect, difference, or relationship.

**Alternative hypothesis (**\\(H_1\\)**&#x20;or&#x20;**\\(H_a\\)**)**

Represents the effect or relationship being investigated.

Example:

Research question: Does an optimization algorithm reduce household electricity costs?

\\[ H_0:\mu_A=\mu_B \\]

\\[ H_1:\mu_A<\mu_B \\]

Where \\(\mu_A\\) and \\(\mu_B\\) represent mean costs under two defined strategies.

### **B. Directional and non-directional hypotheses**

- Directional: Predicts the direction of an effect.
- Non-directional: Predicts a difference without specifying its direction.

### **C. Research hypothesis versus statistical hypothesis**

A research hypothesis expresses a scientific expectation.

A statistical hypothesis translates that expectation into a mathematical statement that can be evaluated using statistical methods.

### **D. Theoretical framework**

A theoretical framework explains the mechanisms and relationships underlying a research problem.

Examples:

| Domain              | Relevant theory                |
| ------------------- | ------------------------------ |
| Machine learning    | Statistical learning theory    |
| Economics           | Utility theory                 |
| Energy systems      | Optimal control theory         |
| Finance             | Portfolio theory               |
| Networking          | Queueing theory                |
| Distributed systems | Consistency and failure models |
| Healthcare          | Epidemiological models         |

### **E. Hypothesis quality**

A useful hypothesis should be:

- Clear.
- Specific.
- Testable.
- Connected to existing theory or evidence.
- Falsifiable where applicable.
- Operationally measurable.

A hypothesis should not be constructed merely to justify an already preferred result.

## **07.04 — Deductive, Inductive, and Abductive Research**

Research uses different reasoning approaches to move between observations, theories, and explanations.

### **A. Deductive research**

Starts with an existing theory and derives predictions.

\\[ Theory\rightarrow Hypothesis\rightarrow Observation \\]

Example:

1. Queueing theory predicts increasing waiting times as utilization approaches capacity.
2. A payment switch operates under varying transaction loads.
3. Researchers predict increasing response latency at high utilization.
4. The prediction is evaluated using measured traffic and latency.

### **B. Inductive research**

Starts with observations and develops broader explanations.

\\[ Observation\rightarrow Pattern\rightarrow Generalization \\]

Example:

Repeated observations reveal that certain combinations of merchant type, transaction time, and network conditions are associated with increased failure rates.

Researchers develop a hypothesis about the underlying mechanism.

### **C. Abductive research**

Starts with an unexpected observation and seeks the most plausible explanation.

\\[ Observation\rightarrow Candidate\ explanations\rightarrow Evaluation \\]

Example:

A payment terminal experiences intermittent communication failures despite stable application-level metrics.

Possible explanations include:

- Network instability.
- DNS failures.
- Connection-pool exhaustion.
- Backend overload.
- Device-specific firmware problems.

Researchers investigate competing explanations.

### **D. Comparison**

| Approach  | Starting point      | Main purpose                |
| --------- | ------------------- | --------------------------- |
| Deductive | Theory              | Test predictions            |
| Inductive | Observations        | Develop theory              |
| Abductive | Unexpected evidence | Find plausible explanations |

Strong research often uses a cycle of all three approaches.

## **07.05 — Research Methodologies: Quantitative, Qualitative, and Mixed Methods**

Research methodology describes the overall strategy used to investigate a problem.

It is broader than an individual technique or algorithm.

### **A. Quantitative methodology**

Uses numerical data and mathematical or statistical analysis.

Common methods:

- Descriptive statistics.
- Statistical inference.
- Regression.
- Experimental analysis.
- Time-series analysis.
- Machine learning.
- Simulation.

Applications:

- Electricity demand forecasting.
- Fraud detection.
- Network performance evaluation.
- Clinical outcome analysis.

### **B. Qualitative methodology**

Uses non-numerical information to understand meaning, context, and human experience.

Methods include:

- Interviews.
- Focus groups.
- Ethnography.
- Case studies.
- Document analysis.
- Thematic analysis.
- Grounded theory.

Applications:

- Understanding merchant experiences.
- Studying user adoption of digital payments.
- Investigating organizational security practices.

### **C. Mixed-methods methodology**

Combines quantitative and qualitative evidence.

Three common designs:

1. Convergent: Both types of data are collected and analyzed, then compared.
2. Explanatory sequential: Quantitative analysis is followed by qualitative investigation to explain findings.
3. Exploratory sequential: Qualitative exploration informs subsequent quantitative research.

### **D. Choosing a methodology**

Selection should depend on:

- Research question.
- Nature of the phenomenon.
- Available evidence.
- Ethical constraints.
- Required precision.
- Research resources.
- Intended contribution.

A complex problem may require several complementary methodologies.

## **07.06 — Experimental, Observational, and Computational Research**

These are three major approaches to generating scientific evidence.

### **A. Experimental research**

Researchers deliberately manipulate one or more variables and observe the resulting outcomes.

Example: Comparing two demand-response algorithms under controlled energy-system conditions.

Important components:

- Treatment.
- Control group.
- Independent variables.
- Dependent variables.
- Random assignment.
- Controlled conditions.
- Outcome measurements.

### **B. Observational research**

Researchers observe naturally occurring conditions without assigning the treatment or exposure.

Examples:

- Studying real-world electricity consumption.
- Analyzing historical transaction records.
- Measuring network reliability.
- Investigating clinical outcomes using existing records.

Observational research can identify associations but requires careful consideration of confounding and selection bias before making causal claims.

### **C. Computational research**

Uses computational models, algorithms, and simulations to investigate complex phenomena.

Examples:

- Agent-based simulations.
- Numerical weather prediction.
- Reinforcement-learning environments.
- Computational fluid dynamics.
- Financial market simulations.
- Digital twins.

### **D. Simulation versus experiment**

A simulation is an experiment on a computational representation of a system, not automatically an experiment on the real-world system.

Its validity depends on:

- Model assumptions.
- Parameter estimation.
- Numerical accuracy.
- Validation against observations.
- Representation of uncertainty.

### **E. Comparative view**

| Approach      | Main evidence            | Major strength                                     |
| ------------- | ------------------------ | -------------------------------------------------- |
| Experimental  | Controlled intervention  | Strong causal identification under suitable design |
| Observational | Naturally occurring data | Real-world relevance                               |
| Computational | Simulated behavior       | Controlled investigation of complex systems        |

These approaches are often combined.

## **07.07 — Variables, Constructs, Operationalization, and Measurement**

Scientific research depends on translating abstract concepts into measurable variables.

This process is called operationalization.

### **A. Constructs**

A construct is an abstract concept that cannot necessarily be observed directly.

Examples:

- Intelligence.
- Trust.
- Security.
- Reliability.
- Customer satisfaction.
- System performance.

### **B. Variables**

A variable represents a measurable characteristic that can take different values.

Common classifications:

| Variable type | Meaning                                             |
| ------------- | --------------------------------------------------- |
| Independent   | Predictor or manipulated variable                   |
| Dependent     | Outcome variable                                    |
| Control       | Held constant or adjusted for                       |
| Confounding   | Influences both exposure and outcome                |
| Mediator      | Represents an intermediate mechanism                |
| Moderator     | Changes the strength or direction of a relationship |

### **C. Measurement scales**

Four classical measurement levels:

**1. Nominal**

Categories without inherent ordering.

Examples: Payment network, device model, transaction type.

**2. Ordinal**

Ordered categories without guaranteed equal intervals.

Examples: Low, medium, high risk.

**3. Interval**

Equal intervals but no meaningful absolute zero.

Example: Temperature in Celsius.

**4. Ratio**

Equal intervals with a meaningful zero.

Examples: Transaction amount, response time, energy consumption.

### **D. Operationalization example**

Construct: Payment-system performance.

Possible operational measures:

- Authorization latency.
- Throughput.
- Error rate.
- Availability.
- Reversal rate.
- Processing success rate.

A construct may require several measurements to represent it adequately.

### **E. Measurement quality**

Important dimensions:

- Accuracy.
- Precision.
- Reliability.
- Validity.
- Sensitivity.
- Resolution.
- Calibration.
- Measurement uncertainty.

A highly precise instrument can still produce inaccurate measurements if it is systematically miscalibrated.

## **07.08 — Sampling Methods and Sample-Size Determination**

Sampling is the process of selecting observations from a population to learn about that population.

It is often impractical or impossible to measure every member of a population.

### **A. Population and sample**

- Population: Complete group of interest.
- Sample: Selected observations from the population.
- Sampling frame: Operational list or mechanism used to select units.
- Sampling unit: Individual entity selected.
- Sampling distribution: Probability distribution of a statistic over repeated samples.

### **B. Probability sampling**

Each population unit has a known, non-zero selection probability.

Methods:

1. Simple random sampling.
2. Stratified sampling.
3. Systematic sampling.
4. Cluster sampling.
5. Multistage sampling.

### **C. Non-probability sampling**

Selection probabilities are unknown or not defined through a probability mechanism.

Methods:

- Convenience sampling.
- Purposive sampling.
- Snowball sampling.
- Quota sampling.
- Volunteer sampling.

These methods may be appropriate in exploratory or specialized research, but they limit some forms of population-level statistical inference.

### **D. Sample-size determination**

For estimating a population mean under simple random sampling with known or appropriately estimated standard deviation:

\\[ n\approx\left(\frac{Z\_{\alpha/2}\sigma}{E}\right)^2 \\]

Where:

- \\(n\\): Required sample size.
- \\(Z\_{\alpha/2}\\): Critical normal value.
- \\(\sigma\\): Population standard deviation.
- \\(E\\): Desired margin of error.

For estimating a population proportion:

\\[ n\approx\frac{Z\_{\alpha/2}^2p(1-p)}{E^2} \\]

When \\(p\\) is unknown, 0.5 is often used for conservative planning.

### **E. Other sample-size considerations**

- Statistical power.
- Effect size.
- Significance level.
- Population variability.
- Expected missing data.
- Cluster design effects.
- Finite population corrections.
- Multiple comparisons.
- Model complexity.

**Important:** A large sample does not automatically eliminate bias. A systematically unrepresentative sample can produce highly precise but misleading estimates.

## **07.09 — Experimental Design and Control Groups**

Experimental design determines how an investigation is structured to evaluate the effect of an intervention.

A well-designed experiment reduces alternative explanations for observed outcomes.

### **A. Core experimental concepts**

- Experimental unit: The entity receiving the treatment.
- Treatment: The intervention being studied.
- Control: Comparison condition.
- Outcome: Measured response.
- Replication: Repeated observations or experimental units.
- Blocking: Grouping similar experimental units to reduce variability.
- Randomization: Random assignment of treatments.

### **B. Common experimental designs**

**1. Completely randomized design**

Experimental units are assigned randomly to treatment groups.

**2. Randomized block design**

Units are grouped by an important characteristic before random treatment assignment.

**3. Factorial design**

Multiple factors are investigated simultaneously.

For example, testing two algorithms under different network-load and transaction-volume conditions.

**4. Repeated-measures design**

The same units are measured under multiple conditions or over time.

**5. Crossover design**

Participants or units receive different treatments in different periods, subject to appropriate washout and carryover considerations.

### **C. Factorial experiments**

Suppose two factors are studied:

- Algorithm: A or B.
- Network condition: Normal or congested.

A factorial experiment examines all combinations.

It can estimate:

- Main effect of algorithm.
- Main effect of network condition.
- Interaction between algorithm and network condition.

### **D. Control groups**

A control group provides a reference condition against which treatment effects can be evaluated.

Control conditions may include:

- No intervention.
- Existing system.
- Standard treatment.
- Placebo.
- Baseline algorithm.

The appropriate control depends on the research question.

## **07.10 — Randomization, Confounding, and Bias**

These concepts are central to valid scientific conclusions.

### **A. Randomization**

Randomization assigns experimental units to conditions using a random mechanism.

Benefits:

- Reduces systematic allocation bias.
- Helps balance known and unknown confounders on average.
- Supports valid statistical inference under the design assumptions.

Randomization does not guarantee perfect balance in every experiment.

### **B. Confounding**

A confounder is a variable associated with both the exposure and outcome that can distort the observed relationship.

Example:

Researchers investigate whether a new payment-processing algorithm reduces transaction latency.

However, the new algorithm is tested primarily during low-traffic periods while the existing algorithm operates during peak hours.

Network load is a potential confounder.

### **C. Major types of bias**

| Bias              | Description                                                         |
| ----------------- | ------------------------------------------------------------------- |
| Selection bias    | Systematic differences in selected observations                     |
| Measurement bias  | Systematic measurement errors                                       |
| Confirmation bias | Favoring evidence supporting existing beliefs                       |
| Publication bias  | Preferential publication of positive findings                       |
| Survivorship bias | Excluding failed or missing cases                                   |
| Recall bias       | Inaccurate retrospective reporting                                  |
| Observer bias     | Researcher expectations influence observation                       |
| Attrition bias    | Systematic loss of participants                                     |
| Data leakage      | Information unavailable at prediction time enters model development |

### **D. Controlling confounding**

Methods include:

- Randomization.
- Stratification.
- Matching.
- Regression adjustment.
- Propensity-score methods.
- Instrumental-variable methods.
- Difference-in-differences.
- Sensitivity analysis.

Each method has assumptions and limitations.

### **E. Data science-specific bias**

Machine-learning datasets may contain:

- Historical discrimination.
- Underrepresented populations.
- Incorrect labels.
- Selection artifacts.
- Temporal leakage.
- Duplicate records.
- Proxy variables.
- Distribution shifts.

Good model performance on biased data does not establish scientific validity or fairness.

## **07.11 — Reproducibility and Replicability**

Scientific results should be independently verifiable.

Reproducibility and replicability are related but distinguishable concepts. Terminology varies across disciplines, so research reports should state exactly what was repeated.

### **A. Reproducibility**

In computational research, reproducibility commonly means obtaining consistent results using the same data, code, computational procedures, and environment.

### **B. Replicability**

Replicability generally means obtaining consistent findings through an independent study or new data collection using a sufficiently similar methodology.

### **C. Computational reproducibility**

Important requirements include:

- Version-controlled source code.
- Documented dependencies.
- Dataset versioning.
- Fixed random seeds where relevant.
- Experiment configuration.
- Model checkpoints.
- Data preprocessing records.
- Environment specifications.
- Hardware and software documentation.

### **D. Common tools**

| Purpose                      | Examples                 |
| ---------------------------- | ------------------------ |
| Version control              | Git                      |
| Data and experiment tracking | MLflow, DVC              |
| Environment management       | Conda, uv, Docker        |
| Workflow orchestration       | Airflow, Prefect         |
| Notebook execution           | Jupyter                  |
| Experiment configuration     | YAML, JSON               |
| Model tracking               | Weights & Biases, MLflow |
| Research documentation       | Markdown, LaTeX          |

### **E. Reproducibility limitations**

Exact reproducibility can be difficult due to:

- Floating-point differences.
- Nondeterministic GPU operations.
- Parallel execution.
- Hardware differences.
- Dependency updates.
- External data changes.
- Randomized algorithms.

A reproducibility report should distinguish exact numerical replication from scientifically consistent results.

## **07.12 — Research Validity and Reliability**

Validity and reliability determine whether research measurements and conclusions are trustworthy.

### **A. Reliability**

Reliability concerns consistency of measurement.

A reliable measurement process produces sufficiently consistent results under comparable conditions.

Examples:

- Test-retest reliability.
- Inter-rater reliability.
- Internal consistency.
- Instrument reliability.

### **B. Validity**

Validity concerns whether the research method measures or supports what it claims to measure.

Major types include:

**1. Construct validity**

Does the measurement adequately represent the intended theoretical construct?

**2. Internal validity**

Can the observed outcome reasonably be attributed to the intervention rather than alternative explanations?

**3. External validity**

Can the findings generalize to other populations, environments, or conditions?

**4. Statistical conclusion validity**

Are the statistical analyses and conclusions justified by the data and assumptions?

### **C. Reliability versus validity**

| Reliability                                 | Validity                                          |
| ------------------------------------------- | ------------------------------------------------- |
| Consistency                                 | Correctness of interpretation                     |
| Repeatability                               | Whether the intended construct is measured        |
| Necessary for many measurement applications | Requires appropriate measurement and study design |

A measurement can be reliable but invalid.

For example, a faulty sensor may consistently report a value that is systematically too high.

### **D. Machine-learning validity**

Model evaluation should distinguish:

- Training performance.
- Validation performance.
- Test performance.
- External validation.
- Temporal validation.
- Domain generalization.

A model that performs well on a random test split may fail when deployed in a different operational environment.

## **07.13 — Data Provenance, Documentation, and Research Integrity**

Research integrity requires knowing where data originated, how it was collected, how it was transformed, and how results were produced.

This is particularly important in data science because datasets often pass through many processing stages.

### **A. Data provenance**

Data provenance describes the origin, history, and transformations of data.

Important metadata:

- Source.
- Collection date.
- Collection method.
- Owner or responsible organization.
- License and permitted use.
- Schema.
- Version.
- Transformations.
- Quality checks.
- Access restrictions.

### **B. Data lineage**

Data lineage tracks how data moves through systems.

Example:

**1. Raw data**

Stage

Transaction records, meter readings, sensor observations

**2. Ingestion**

Stage

Collection, validation, schema enforcement

**3. Transformation**

Stage

Cleaning, normalization, feature engineering

**4. Analytical dataset**

Stage

Versioned and documented research inputs

**5. Model and analysis**

Stage

Experiments, statistical evaluation, predictions

**6. Research results**

Output

Reports, figures, conclusions and limitations

### **C. Research documentation**

A strong research record includes:

- Research protocol.
- Hypotheses.
- Data dictionary.
- Collection procedures.
- Experiment configurations.
- Statistical methods.
- Model assumptions.
- Results.
- Deviations from the original plan.
- Limitations.

### **D. Research integrity**

Important ethical practices:

- Do not fabricate data.
- Do not falsify results.
- Do not plagiarize.
- Report negative and inconclusive findings.
- Disclose conflicts of interest.
- Document exclusions and missing data.
- Distinguish exploratory from confirmatory analysis.
- Preserve appropriate audit trails.

### **E. Data governance**

Research datasets may contain sensitive or proprietary information.

Appropriate governance includes:

- Data minimization.
- Access controls.
- Encryption.
- Retention policies.
- De-identification where appropriate.
- Consent and lawful processing.
- Secure sharing.
- Controlled access to restricted datasets.

## **07.14 — Literature Reviews and Systematic Evidence Synthesis**

A literature review evaluates existing knowledge to establish the scientific context for new research.

It helps identify established findings, methodological weaknesses, disagreements, and research gaps.

### **A. Types of literature reviews**

| Review type       | Purpose                                         |
| ----------------- | ----------------------------------------------- |
| Narrative review  | Broad conceptual overview                       |
| Systematic review | Structured search and evidence synthesis        |
| Scoping review    | Maps the extent and nature of research          |
| Meta-analysis     | Statistically combines compatible study results |
| Rapid review      | Streamlined evidence synthesis                  |
| Umbrella review   | Synthesizes existing systematic reviews         |

### **B. Systematic literature review**

A typical workflow:

1. Define the research question.
2. Establish inclusion and exclusion criteria.
3. Identify relevant databases.
4. Develop search strategies.
5. Remove duplicate records.
6. Screen titles and abstracts.
7. Review full texts.
8. Assess study quality and bias.
9. Extract relevant evidence.
10. Synthesize findings.
11. Report the methodology.

### **C. PICO framework**

A common structure for clinical and intervention research:

- P — Population.
- I — Intervention.
- C — Comparison.
- O — Outcome.

For broader engineering and computer-science questions, adapted frameworks may be more appropriate.

### **D. Evidence evaluation**

Important considerations:

- Study design.
- Sample size.
- Measurement validity.
- Risk of bias.
- Statistical power.
- External validity.
- Confounding.
- Publication bias.
- Relevance to the research question.

### **E. Meta-analysis**

Meta-analysis combines quantitative findings from multiple studies.

For a simple weighted-mean framework:

\\[ \hat\theta= \frac{\sum_iw_i\hat\theta_i}{\sum_iw_i} \\]

Where:

- \\(\hat\theta_i\\): Estimated effect from study \\(i\\).
- \\(w_i\\): Study weight.

Common approaches include:

- Fixed-effect models.
- Random-effects models.

The choice depends on the assumptions about the underlying study effects.

### **F. Important research resources**

- Google Scholar.
- PubMed.
- IEEE Xplore.
- ACM Digital Library.
- Scopus.
- Web of Science.
- arXiv.
- OpenAlex.
- Crossref.
- Semantic Scholar.
- Cochrane Library.

Preprints are valuable for discovering emerging work, but they should not automatically be treated as peer-reviewed evidence.

## **07.15 — Scientific Computing, Simulation, and Computational Experiments**

Scientific computing uses computational methods to solve mathematical problems, simulate systems, analyze observations, and investigate scientific hypotheses.

It is a major component of modern computational science.

### **A. Core disciplines**

- Numerical analysis.
- Scientific programming.
- Computational statistics.
- Simulation.
- Optimization.
- High-performance computing.
- Parallel computing.
- Distributed computing.
- Uncertainty quantification.

### **B. Computational experiment lifecycle**

1. Define the scientific problem.
2. Construct a mathematical model.
3. Establish assumptions.
4. Select numerical methods.
5. Implement the computational model.
6. Validate the implementation.
7. Run simulations or experiments.
8. Analyze uncertainty.
9. Compare against observations.
10. Document and communicate results.

### **C. Model verification and validation**

These are related but different.

**Verification:** Are we solving the mathematical model correctly?

**Validation:** Is the mathematical model an adequate representation of the real-world system for the intended purpose?

A simulation can be correctly implemented but still represent reality poorly.

### **D. Numerical considerations**

Important issues include:

- Floating-point error.
- Numerical stability.
- Convergence.
- Discretization error.
- Boundary conditions.
- Solver accuracy.
- Sensitivity to initial conditions.
- Computational complexity.

### **E. Uncertainty quantification**

Scientific models contain uncertainty from:

- Measurement.
- Model parameters.
- Initial conditions.
- Numerical approximation.
- Structural assumptions.
- Environmental variability.

Methods include:

- Monte Carlo simulation.
- Sensitivity analysis.
- Bayesian inference.
- Interval analysis.
- Polynomial chaos expansion.
- Ensemble modeling.

### **F. Practical scientific-computing ecosystem**

| Technology | Application                        |
| ---------- | ---------------------------------- |
| Python     | Scientific programming             |
| NumPy      | Numerical arrays                   |
| SciPy      | Scientific algorithms              |
| Pandas     | Data manipulation                  |
| SymPy      | Symbolic mathematics               |
| Matplotlib | Visualization                      |
| JAX        | Differentiable numerical computing |
| PyTorch    | Machine learning                   |
| Julia      | Scientific computing               |
| R          | Statistical analysis               |
| MATLAB     | Numerical engineering              |
| PETSc      | Large-scale numerical solvers      |
| MPI        | Distributed parallel computing     |

### **G. Digital twins**

A digital twin is a computational representation of a physical or operational system that may be connected to real-world observations.

Examples:

- Energy-management systems.
- Manufacturing plants.
- Transportation networks.
- Payment infrastructure.
- Industrial equipment.
- Smart buildings.

A digital twin may combine physics-based models, statistical models, real-time telemetry, and machine learning.

Its quality depends on data fidelity, model validity, synchronization, and operational assumptions.

## **07.16 — Modern Research Practices: Open Science, AI-Assisted Research, and Autonomous Scientific Discovery**

Scientific research is increasingly supported by open data, reproducible software, automated experimentation, AI systems, and computational infrastructure.

### **A. Open science**

Open science seeks to make research processes and outputs more accessible and verifiable.

Important practices:

- Open-access publications.
- Open datasets.
- Open-source research software.
- Preregistration.
- Transparent methodology.
- Reproducible notebooks.
- Public research protocols.
- Open peer review where appropriate.

Open science does not mean every dataset should be publicly released. Privacy, consent, security, intellectual property, and legal restrictions remain important.

### **B. Preregistration**

Preregistration records research questions, hypotheses, methods, and analysis plans before examining the relevant outcome data.

Benefits:

- Reduces undisclosed analytical flexibility.
- Distinguishes confirmatory from exploratory analysis.
- Improves transparency.
- Helps identify deviations from the original protocol.

### **C. AI-assisted research**

AI can support:

- Literature discovery.
- Research question exploration.
- Code generation.
- Statistical analysis.
- Data cleaning.
- Mathematical modeling.
- Hypothesis generation.
- Scientific visualization.
- Experimental planning.
- Scientific writing.

However, AI-generated claims, citations, code, and interpretations require independent verification.

AI assistance does not transfer scientific responsibility away from researchers.

### **D. Autonomous scientific discovery**

Autonomous science combines computational models, AI systems, automated experiments, and feedback loops.

**AI-assisted scientific discovery loop**

**Scientific question**

**AI hypothesis generation and model selection**

**Experiment design and simulation**

**Automated or human-supervised experimentation**

**Data collection and analysis**

**Validation and scientific interpretation**

Findings can generate new questions and restart the cycle.

### **E. Self-driving laboratories**

Self-driving laboratories integrate:

- Robotic experimentation.
- Automated measurement.
- Machine-learning models.
- Active learning.
- Bayesian optimization.
- Experimental planning.
- Automated feedback.

They can accelerate research in materials science, chemistry, drug discovery, and engineering.

### **F. Active learning**

Active learning selects the next data point or experiment based on expected information or learning value.

Instead of collecting observations randomly, a model chooses informative observations.

Common strategies:

- Uncertainty sampling.
- Query-by-committee.
- Expected model change.
- Expected improvement.
- Information gain.

### **G. Emerging research challenges**

- Scientific hallucinations generated by AI.
- Reproducibility of AI-generated findings.
- Automated experiment safety.
- Research data provenance.
- Scientific model interpretability.
- Bias in automated literature synthesis.
- Verification of machine-generated proofs.
- Human accountability in autonomous research.

**Fundamental principle:** AI can accelerate scientific investigation, but scientific knowledge still requires evidence, validation, reproducibility, and critical evaluation.

# **Chapter 07 — Integrated Research Framework**

The following framework connects the 16 sections into a practical research workflow.

| Phase                  | Main activities                      | Expected output       |
| ---------------------- | ------------------------------------ | --------------------- |
| 1. Foundations         | Scientific reasoning and paradigms   | Research perspective  |
| 2. Problem definition  | Questions, objectives, scope         | Research proposal     |
| 3. Theory              | Hypotheses and theoretical framework | Conceptual model      |
| 4. Methodology         | Quantitative, qualitative, mixed     | Research strategy     |
| 5. Design              | Experiment, observation, simulation  | Research protocol     |
| 6. Measurement         | Variables and operationalization     | Measurement framework |
| 7. Sampling            | Population and sample design         | Sampling plan         |
| 8. Experimentation     | Control, randomization, intervention | Evidence              |
| 9. Bias control        | Confounding and validity             | Defensible inference  |
| 10. Reproducibility    | Code, data, environment              | Reproducible workflow |
| 11. Evaluation         | Reliability and validity             | Quality assessment    |
| 12. Provenance         | Lineage and research integrity       | Audit trail           |
| 13. Evidence synthesis | Literature review and meta-analysis  | Research context      |
| 14. Computing          | Simulation and numerical methods     | Computational results |
| 15. Modern methods     | Open science and AI assistance       | Transparent research  |
| 16. Communication      | Interpretation and reporting         | Research publication  |

## **Practical research example: Reinforcement Learning for Home Energy Management**

Consider a research project investigating whether reinforcement learning can improve household energy self-consumption.

**Research problem:** Household photovoltaic generation and electricity demand do not always align, resulting in unnecessary grid imports or energy export.

**Research question:** Can a reinforcement-learning controller improve self-consumption while maintaining household energy requirements?

**Hypothesis:**

\\[ H_0:\mu\_{RL}=\mu\_{baseline} \\]

\\[ H_1:\mu\_{RL}>\mu\_{baseline} \\]

Where \\(\mu\\) represents the mean self-consumption ratio under comparable operating conditions.

**Variables:**

- PV generation.
- Household consumption.
- Battery state of charge.
- Electricity price.
- Grid import/export.
- Control actions.
- Self-consumption ratio.
- Operating cost.

**Research methodology:**

- Quantitative.
- Computational.
- Experimental simulation.

**Experimental design:**

Compare:

1. No-storage or baseline operation.
2. Rule-based energy management.
3. Optimization-based control.
4. Reinforcement-learning control.

**Evaluation metrics:**

\\[ SelfConsumption= \frac{PV\_{direct}+PV\_{battery-used}}{PV\_{generated}} \\]

The exact accounting convention must be defined to avoid double-counting battery energy and losses.

Additional metrics:

- Electricity cost.
- Grid dependency.
- Peak demand.
- Battery degradation.
- Renewable energy utilization.
- Constraint violations.
- Policy stability.

**Validation:**

- Separate training and evaluation periods.
- Test different weather and demand conditions.
- Evaluate unseen operating scenarios.
- Perform sensitivity analysis.
- Compare results across multiple random seeds.
- Report uncertainty and limitations.

This example demonstrates how scientific research design connects mathematical foundations, probability, statistics, information theory, simulation, and reinforcement learning.

## **Chapter 07 — Progress**

**Scientific Method and Research Design**

# **16 / 16**

Chapter completed

All 16 sections completed.

## **Next — Chapter 08: Data Acquisition, Modeling, and Management**

The next chapter moves from research methodology to the practical foundations of working with data throughout its lifecycle.

It will cover:

1. Nature, classification, and representation of data.
2. Structured, semi-structured, and unstructured data.
3. Data types, scales, schemas, and data models.
4. Data sources and acquisition strategies.
5. Data collection methods and instrumentation.
6. APIs, web data, sensors, logs, and streaming acquisition.
7. Data ingestion architectures and pipelines.
8. Data quality dimensions and assessment.
9. Data cleaning, preprocessing, and transformation.
10. Missing data, outliers, and measurement errors.
11. Data integration and entity resolution.
12. Data modeling: conceptual, logical, and physical.
13. Metadata, data catalogs, and data dictionaries.
14. Data provenance, lineage, and lifecycle management.
15. Data governance, privacy, security, and stewardship.
16. Modern data architectures: lakehouses, data mesh, data fabric, and intelligent data management.