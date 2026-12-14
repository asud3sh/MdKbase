# **Volume I — Data Science**

# **Chapter 10 — Exploratory Data Analysis and Visualization**

Exploratory Data Analysis (EDA) is the process of investigating datasets to understand their structure, distributions, relationships, irregularities, and underlying patterns before formal modeling.

It is not simply the creation of charts or calculation of summary statistics. EDA is an investigative process that combines statistical reasoning, visualization, domain knowledge, and computational techniques.

Its central purpose is to answer:

**What does the data contain, what patterns exist, what can be trusted, and what questions should we investigate next?**

EDA connects data management and statistical foundations with machine learning, scientific research, and decision-making.

## **10.01 — Foundations and Philosophy of Exploratory Data Analysis**

### **A. Origins of EDA**

Exploratory Data Analysis was strongly developed and popularized by statistician John Tukey.

Tukey emphasized that data analysis should involve more than confirming predefined hypotheses.

Traditional statistical analysis often begins with a hypothesis and tests whether observations support it.

EDA takes a complementary approach: investigate the observations to discover structures, anomalies, and potentially unexpected relationships.

### **B. Exploratory versus confirmatory analysis**

| Exploratory analysis       | Confirmatory analysis          |
| -------------------------- | ------------------------------ |
| Discovers patterns         | Tests specified hypotheses     |
| Generates questions        | Evaluates predefined questions |
| Flexible and iterative     | Uses defined procedures        |
| Often visualization-driven | Often inference-driven         |
| Helps formulate models     | Helps evaluate models          |

Both are essential.

An exploratory finding should not automatically be treated as statistically confirmed evidence. Patterns discovered through repeated examination may be affected by selection bias and multiple comparisons.

### **C. The EDA cycle**

Understand the research question

Inspect and profile data

Summarize and visualize

Identify patterns and anomalies

Form hypotheses and investigate

Prepare data and define modeling strategy

Iterative feedback

### **D. Principles of effective EDA**

1. Understand how data was generated.
2. Inspect before transforming.
3. Examine distributions, not only averages.
4. Investigate missing values.
5. Identify unusual observations.
6. Compare subgroups.
7. Examine relationships between variables.
8. Consider time, space, and collection conditions.
9. Avoid assuming correlation means causation.
10. Record discoveries and analytical decisions.

### **E. Exploratory questions**

For every dataset, investigate:

- What is one observation?
- What does each variable represent?
- What are the units and measurement scales?
- Are observations independent?
- Are there duplicates?
- Are distributions symmetric or skewed?
- Are there temporal or spatial dependencies?
- Are there subpopulations?
- Could the collection process introduce bias?

## **10.02 — Data Inspection, Profiling, and Descriptive Summaries**

Before visualization, understand the dataset's structure and computational characteristics.

### **A. Structural inspection**

Important properties:

| Property          | Meaning                              |
| ----------------- | ------------------------------------ |
| Number of rows    | Number of observations               |
| Number of columns | Number of variables                  |
| Data types        | Numeric, categorical, temporal, etc. |
| Unique values     | Number of distinct observations      |
| Missing values    | Unobserved or unavailable entries    |
| Duplicate records | Repeated observations                |
| Memory usage      | Computational storage requirement    |
| Schema            | Expected structure and constraints   |

### **B. Variable classification**

Variables should be classified by their meaning, not merely their programming-language data type.

**Numerical variables**

- Continuous: temperature, weight, voltage.
- Discrete: transaction count, number of failures.

**Categorical variables**

- Nominal: country, payment method.
- Ordinal: low, medium, high.
- Binary: success/failure.

**Temporal variables**

- Date.
- Timestamp.
- Duration.
- Time interval.

**Specialized variables**

- Geographic coordinates.
- Text.
- Images.
- Audio.
- Graph relationships.
- Encoded identifiers.

An integer-valued merchant ID is not necessarily a numerical measurement. Arithmetic on identifiers usually has no meaningful interpretation.

### **C. Descriptive statistics**

**Measures of central tendency**

Arithmetic mean:

\\[ \bar{x}=\frac{1}{n}\sum\_{i=1}^{n}x_i \\]

Median: The middle value after sorting observations.

Mode: The most frequently occurring value.

**Measures of dispersion**

Range:

\\[ R=x\_{\max}-x\_{\min} \\]

Variance:

\\[ s^2=\frac{1}{n-1}\sum\_{i=1}^{n}(x_i-\bar{x})^2 \\]

Standard deviation:

\\[ s=\sqrt{s^2} \\]

Interquartile range:

\\[ IQR=Q_3-Q_1 \\]

### **D. Measures of distribution shape**

**Skewness:** Measures distribution asymmetry.

- Positive skew: Longer right tail.
- Negative skew: Longer left tail.
- Near-zero skew: Approximately symmetric, though not necessarily normal.

**Kurtosis:** Characterizes tail behavior and concentration relative to a normal distribution, depending on the convention used.

Excess kurtosis is zero for a normal distribution.

### **E. Descriptive summaries for categorical data**

Useful measurements include:

- Frequency.
- Relative frequency.
- Proportion.
- Percentage.
- Cardinality.
- Most frequent category.
- Category imbalance.

### **F. Practical profiling workflow**

A reliable profiling process should generate:

1. Schema summary.
2. Data-type summary.
3. Missing-value report.
4. Unique-value report.
5. Numeric statistics.
6. Categorical frequencies.
7. Duplicate report.
8. Distribution summaries.
9. Potential anomaly indicators.

Tools include Python Pandas, Polars, NumPy, Great Expectations, and ydata-profiling.

## **10.03 — Univariate Analysis and Distribution Characterization**

Univariate analysis investigates one variable at a time.

Its purpose is to understand the distribution, range, central tendency, variability, and unusual observations of each variable.

### **A. Numerical distribution analysis**

Suppose we analyze transaction amounts:

\\[ X=\\{100,150,150,200,250,300,500,1000\\} \\]

We might investigate:

- Minimum and maximum.
- Mean and median.
- Standard deviation.
- Quantiles.
- Skewness.
- Outliers.
- Distribution shape.

The mean may be strongly affected by large transactions, while the median is more resistant.

### **B. Histogram**

Illustrative frequency distribution of transaction amounts, grouped into intervals.

012340–199200–399400–599600–799800–9991000–1199

A histogram divides numerical values into intervals called bins.

Its appearance depends on bin width and bin boundaries. Poor bin selection can hide structure or exaggerate noise.

### **C. Kernel Density Estimation**

Kernel Density Estimation (KDE) estimates a continuous probability density from observed samples.

\\[ \hat f_h(x)= \frac{1}{nh} \sum\_{i=1}^{n} K\left(\frac{x-x_i}{h}\right) \\]

Where:

- \\(n\\): Number of observations.
- \\(h\\): Bandwidth.
- \\(K\\): Kernel function.

Bandwidth controls smoothness.

A small bandwidth can create artificial peaks. A large bandwidth can hide meaningful structures.

### **D. Box plots**

[The Evolution of a ggplot (Ep. 1) - Cédric Scherer](https://images.openai.com/static-rsc-4/ZclQqWxOGXMMZ5Jat3nJ_xeI7fTJkgAIzgOHap_CiiRxDoD2HgXPio4clcqrxpXMatQp9KPhEVsGv_6T11OnCCkEz2QwLokj0wgYnhTAqyCvBghL4vVBvB4RLhPKZVb6fHqOOjgjtspVaJPS4vgaV8gxVun0lYwttz1hKe_neGY?purpose=inline)

[cedricscherer.com](https://www.cedricscherer.com/2019/05/17/the-evolution-of-a-ggplot-ep.-1/?utm_source=chatgpt.com)

A box plot summarizes:

- First quartile \\(Q_1\\).
- Median \\(Q_2\\).
- Third quartile \\(Q_3\\).
- Interquartile range.
- Whiskers.
- Potential outliers.

A common outlier rule identifies values outside:

\\[ [Q_1-1.5IQR,\\;Q_3+1.5IQR] \\]

This is a screening heuristic, not proof that an observation is erroneous.

### **E. Other univariate visualizations**

| Visualization | Suitable purpose              |
| ------------- | ----------------------------- |
| Histogram     | Frequency distribution        |
| KDE           | Smoothed density              |
| Box plot      | Spread and potential outliers |
| Violin plot   | Distribution and density      |
| ECDF          | Cumulative distribution       |
| Bar chart     | Categorical frequency         |
| Dot plot      | Individual observations       |
| Q-Q plot      | Distributional comparison     |

### **F. Empirical Cumulative Distribution Function**

The ECDF is:

\\[ F_n(x)=\frac{1}{n}\sum\_{i=1}^{n}I(X_i\leq x) \\]

It shows the proportion of observations less than or equal to a given value.

Unlike a histogram, it does not depend on bin selection.

### **G. Why univariate analysis matters**

It can reveal:

- Incorrect units.
- Unexpected category values.
- Extreme skewness.
- Data-entry errors.
- Sensor saturation.
- Zero inflation.
- Multiple populations.
- Unusual measurement ranges.

## **10.04 — Bivariate Analysis and Relationships Between Variables**

Bivariate analysis examines relationships between two variables.

It helps identify associations, differences, and potential explanatory relationships.

### **A. Numerical versus numerical**

Common techniques:

- Scatter plots.
- Correlation coefficients.
- Regression lines.
- Hexbin plots.
- Two-dimensional KDE.

Example:

Investigate the relationship between electricity consumption and temperature.

Illustrative relationship between outside temperature and electricity consumption.

12 kWh18 kWh24 kWh30 kWh36 kWh714212835

This example suggests a nonlinear relationship: consumption is relatively low around moderate temperatures and increases at both colder and hotter extremes.

### **B. Correlation**

Pearson correlation:

\\[ r= \frac{\operatorname{Cov}(X,Y)} {\sigma_X\sigma_Y} \\]

Its range is:

\\[ -1\leq r\leq 1 \\]

Interpretation:

- \\(r>0\\): Positive linear association.
- \\(r<0\\): Negative linear association.
- \\(r\approx0\\): Little linear association.

A zero Pearson correlation does not imply independence except under particular distributional conditions, such as joint normality.

### **C. Other association measures**

| Measure              | Suitable data or relationship    |
| -------------------- | -------------------------------- |
| Pearson              | Linear numerical association     |
| Spearman             | Monotonic rank association       |
| Kendall's tau        | Rank-based association           |
| Point-biserial       | Binary and continuous variables  |
| Cramér's V           | Categorical association          |
| Chi-square statistic | Categorical independence testing |
| Mutual information   | General statistical dependence   |

### **D. Numerical versus categorical**

Useful methods:

- Grouped box plots.
- Violin plots.
- Grouped density plots.
- Mean or median comparisons.
- Error bars.
- Strip plots.

Example: Compare payment processing latency across different payment channels.

### **E. Categorical versus categorical**

Use:

- Contingency tables.
- Grouped bar charts.
- Stacked bar charts.
- Mosaic plots.
- Heatmaps of proportions.

Example: Compare transaction success rates by payment method and issuer.

### **F. Association is not causation**

Suppose transaction volume and system latency increase together.

This does not prove transaction volume alone causes latency.

Possible additional factors include:

- Network congestion.
- Database contention.
- External processor delays.
- Infrastructure scaling behavior.
- Time-of-day effects.

Causal conclusions require stronger designs and assumptions, covered later in Chapter 17.

## **10.05 — Multivariate Analysis and High-Dimensional Data**

Multivariate analysis studies three or more variables simultaneously.

It is particularly important when relationships are influenced by several interacting factors.

### **A. Why multivariate analysis?**

A variable may appear unrelated to an outcome when examined alone but become strongly associated after accounting for other variables.

This can happen because of:

- Confounding.
- Interactions.
- Nonlinear relationships.
- Subgroup differences.
- Multicollinearity.

### **B. Multivariate techniques**

- Correlation matrices.
- Pair plots.
- Parallel coordinates.
- Scatterplot matrices.
- Heatmaps.
- Principal Component Analysis.
- Factor analysis.
- Cluster visualization.
- Multidimensional scaling.

### **C. Correlation matrix**

A correlation matrix summarizes pairwise numerical associations.

Illustrative pairwise correlation coefficients with energy demand.

-0.4500.450.9TemperatureHumidityOccupancyPV generationHour of day

These values are illustrative. Real analysis should examine the underlying distributions and potential nonlinear relationships.

### **D. Multicollinearity**

Multicollinearity occurs when explanatory variables are strongly linearly related.

It can cause:

- Unstable regression coefficients.
- Larger coefficient standard errors.
- Difficult interpretation.
- Sensitivity to small dataset changes.

Variance Inflation Factor:

\\[ VIF_j=\frac{1}{1-R_j^2} \\]

Where \\(R_j^2\\) is obtained by regressing predictor \\(j\\) on the other predictors.

High VIF values indicate potential multicollinearity, although thresholds should not be treated as universal laws.

### **E. Interaction effects**

An interaction occurs when the relationship between one variable and an outcome depends on another variable.

Example:

The effect of outside temperature on energy demand may depend on occupancy.

A basic model:

\\[ Y=\beta_0+\beta_1X_1+\beta_2X_2+ \beta_3X_1X_2+\epsilon \\]

Here, \\(\beta_3\\) represents the interaction contribution.

### **F. Dimensionality reduction**

High-dimensional datasets are difficult to visualize directly.

Dimensionality reduction maps observations into fewer dimensions while attempting to preserve useful structure.

Important techniques:

- PCA.
- t-SNE.
- UMAP.
- MDS.
- Factor analysis.

PCA focuses on preserving linear variance. t-SNE and UMAP are frequently used to explore nonlinear structures, but their visual clusters should not automatically be interpreted as objectively distinct groups.

## **10.06 — Missingness, Anomalies, and Outlier Exploration**

Unusual data observations require investigation before they are removed or transformed.

### **A. Missing data mechanisms**

Three classical missingness categories:

**MCAR — Missing Completely at Random**

Missingness is independent of observed and unobserved data.

**MAR — Missing at Random**

Missingness depends on observed variables but not on the missing value after conditioning on those variables.

**MNAR — Missing Not at Random**

Missingness depends on the missing value itself or other unobserved information.

These mechanisms influence statistical validity and imputation strategy.

### **B. Missing-value visualization**

Useful techniques:

- Missing-value heatmaps.
- Missingness bar charts.
- Missingness matrices.
- Missingness by subgroup.
- Missingness over time.

A missingness pattern may reveal an instrument failure, system outage, or biased data-collection procedure.

### **C. Outlier categories**

1. Data-entry errors.
2. Measurement errors.
3. Natural extreme observations.
4. Rare but valid events.
5. Fraudulent or adversarial observations.
6. Structural changes.
7. Sensor malfunctions.

### **D. Detection techniques**

| Method               | Principle                                       |
| -------------------- | ----------------------------------------------- |
| Z-score              | Standardized distance from mean                 |
| Modified Z-score     | Robust distance using median and MAD            |
| IQR                  | Quartile-based screening                        |
| Isolation Forest     | Isolates unusual observations                   |
| Local Outlier Factor | Local density comparison                        |
| DBSCAN               | Identifies density-based noise                  |
| Mahalanobis distance | Multivariate distance accounting for covariance |

### **E. Modified Z-score**

\\[ M_i=\frac{0.6745(x_i-\tilde{x})}{MAD} \\]

Where:

- \\(\tilde{x}\\): Median.
- \\(MAD\\): Median absolute deviation.

A commonly used screening threshold is \\(|M_i|>3.5\\), but its suitability depends on the data distribution and context.

### **F. Time-series anomalies**

For temporal datasets, investigate:

- Sudden spikes.
- Level shifts.
- Seasonal changes.
- Missing intervals.
- Repeated timestamps.
- Sensor drift.
- Delayed measurements.
- Communication failures.

An unusual measurement may be the most important event in the dataset rather than an error.

## **10.07 — Statistical Visualization Principles and Visual Perception**

Data visualization is the graphical representation of information to support understanding, comparison, and reasoning.

Effective visualization requires understanding human visual perception.

### **A. Visual encoding**

Data can be encoded through:

- Position.
- Length.
- Angle.
- Area.
- Volume.
- Color.
- Shape.
- Orientation.
- Texture.
- Motion.

Different visual channels have different perceptual accuracy.

### **B. Accuracy of visual encodings**

A useful general principle is that people tend to compare aligned positions and lengths more accurately than areas, volumes, or angles.

For quantitative comparison:

- Position on a common scale is highly effective.
- Length is effective.
- Angle is less precise.
- Area and volume are often difficult to compare.

This is one reason bar charts are generally more effective than 3D pie charts for precise comparison.

### **C. Gestalt principles**

Important perceptual principles include:

- Proximity.
- Similarity.
- Continuity.
- Closure.
- Figure-ground separation.
- Common region.
- Connectedness.

These principles influence how viewers group and interpret visual elements.

### **D. Color theory**

Color should encode meaning rather than merely decorate charts.

Common palettes:

| Palette     | Suitable use                               |
| ----------- | ------------------------------------------ |
| Sequential  | Ordered values from low to high            |
| Diverging   | Values around a meaningful midpoint        |
| Qualitative | Distinct categorical groups                |
| Cyclic      | Periodic values such as direction or phase |

Accessibility considerations:

- Color-vision deficiencies.
- Adequate contrast.
- Avoiding color-only distinctions.
- Readable labels.
- Consistent semantic meaning.

### **E. Scale and axis design**

Important considerations:

- Start bar-chart axes at zero when showing absolute magnitudes.
- Use logarithmic scales for wide dynamic ranges where appropriate.
- Label units.
- Avoid inconsistent axis ranges in comparisons.
- Explain normalization.
- Distinguish missing values from zero.

### **F. Visual integrity**

A visualization can be technically accurate yet misleading through:

- Truncated axes.
- Inconsistent bin widths.
- Selective time ranges.
- Misleading normalization.
- Overloaded charts.
- Unexplained smoothing.
- Inappropriate 3D effects.

## **10.08 — Univariate and Bivariate Visualization Techniques**

Choosing the correct chart is a fundamental analytical skill.

### **A. Chart selection guide**

| Analytical question                     | Visualization      |
| --------------------------------------- | ------------------ |
| How are values distributed?             | Histogram, KDE     |
| What are category frequencies?          | Bar chart          |
| How do groups differ?                   | Box or violin plot |
| How do two variables relate?            | Scatter plot       |
| How does one variable change over time? | Line chart         |
| How do proportions compare?             | Stacked bar chart  |
| What are cumulative proportions?        | ECDF               |
| How does a value rank?                  | Ordered bar chart  |

### **B. Bar charts**

Bar charts compare discrete categories.

Best practices:

- Use meaningful ordering.
- Label axes.
- Avoid excessive categories.
- Show uncertainty where relevant.
- Use a common baseline.

### **C. Line charts**

Line charts represent ordered or continuous progression.

They are particularly useful for temporal data.

Important considerations:

- Timestamp order.
- Sampling interval.
- Missing intervals.
- Aggregation frequency.
- Axis scaling.
- Multiple-series comparability.

### **D. Scatter plots**

Scatter plots display relationships between two numerical variables.

They can reveal:

- Correlation.
- Clusters.
- Nonlinearity.
- Heteroscedasticity.
- Outliers.

For dense datasets, use:

- Transparency.
- Hexbin plots.
- Density contours.
- Sampling.
- Aggregation.

### **E. Heatmaps**

Heatmaps encode values using color intensity.

Applications:

- Correlation matrices.
- Confusion matrices.
- Hourly transaction volume.
- Sensor measurements.
- Missingness patterns.

### **F. Error bars and uncertainty**

An error bar may represent:

- Standard deviation.
- Standard error.
- Confidence interval.
- Prediction interval.

These quantities are not interchangeable.

Always label what the interval represents.

## **10.09 — Multivariate Visualization and Dimensionality Reduction**

Visualizing many variables simultaneously is challenging because conventional plots usually display only two or three dimensions.

### **A. Scatterplot matrices**

A scatterplot matrix displays pairwise relationships between multiple variables.

It is useful for:

- Identifying correlations.
- Detecting nonlinear relationships.
- Spotting outliers.
- Understanding subgroup structures.

### **B. Parallel coordinates**

Each variable is represented as a parallel axis, and each observation is represented as a connected line.

Useful for examining high-dimensional observations and identifying patterns across multiple measurements.

However, overlapping lines can make large datasets difficult to interpret.

### **C. PCA visualization**

Principal Component Analysis transforms correlated variables into orthogonal components.

The first component captures the greatest possible variance, followed by subsequent components subject to orthogonality.

For centered data matrix \\(X\\):

\\[ X=U\Sigma V^T \\]

This is the Singular Value Decomposition.

Projected data can be represented as:

\\[ Z=XV_k \\]

Where \\(V_k\\) contains the selected principal directions.

### **D. PCA interpretation**

Important outputs:

- Explained variance.
- Principal component scores.
- Component loadings.
- Scree plot.
- Cumulative explained variance.

PCA is sensitive to variable scaling. Standardization is often appropriate when features have substantially different units or magnitudes.

### **E. t-SNE**

t-distributed Stochastic Neighbor Embedding emphasizes local neighborhood structure.

It is useful for exploring high-dimensional representations.

Limitations:

- Global distances may be misleading.
- Results depend on parameters and initialization.
- Cluster sizes may not reflect original data density.
- Repeated runs can differ.

### **F. UMAP**

Uniform Manifold Approximation and Projection is a nonlinear dimensionality-reduction method.

It is often used for exploratory visualization of high-dimensional data.

Its results also depend on parameters, metric choice, and preprocessing.

### **G. Visualization versus evidence**

A two-dimensional embedding is an exploratory representation, not proof that clusters represent distinct natural classes.

Always validate apparent structures using original variables, statistical analysis, and domain knowledge.

## **10.10 — Time-Series and Temporal Visualization**

Temporal visualization investigates how observations evolve over time.

It is fundamental in finance, energy systems, healthcare, industrial monitoring, and operational analytics.

### **A. Temporal data properties**

- Timestamp.
- Sampling frequency.
- Time zone.
- Duration.
- Event ordering.
- Missing intervals.
- Irregular sampling.
- Seasonal structure.

### **B. Common temporal patterns**

**Trend:** Long-term directional movement.

**Seasonality:** Repeating patterns at known intervals.

**Cyclic behavior:** Fluctuations without necessarily fixed periodicity.

**Noise:** Random variation.

**Structural break:** A change in the underlying data-generating process.

### **C. Time-series decomposition**

An additive model:

\\[ Y_t=T_t+S_t+R_t \\]

A multiplicative model:

\\[ Y_t=T_t\times S_t\times R_t \\]

Where:

- \\(T_t\\): Trend.
- \\(S_t\\): Seasonal component.
- \\(R_t\\): Residual component.

### **D. Useful temporal visualizations**

[Time Series for Humans: No Code, Just Explanation | by Kalle Georgiev | Data Science Collective | Medium](https://images.openai.com/static-rsc-4/XZ5X49tJe5KsT1Of-uYDnxvnZY0-1THjzSKyYUwEuBpstFSnwKI5T8_tXrEs65A00_MLl1gqXGct5jTIdaqyaFCTreT6yJ_UrO96HGekPO_fosehCBZOY0Mi8gpgllTuoFn7fgZ3E2lWD3RTaQB_vU4MiyrSO2dj3nPVbYdLEfg?purpose=inline)

[Sharing my odd collection of custom-built, self-quantification software - Apps & Tools - Quantified Self Forum](https://images.openai.com/static-rsc-4/0m7Z-WtSrq8WBHu2GBwJUUXFUEIXBKitK67H0QwP44v6osomYSRhtEBN7NfFrm9afHx9q-YSCJdYwongrnOSks9WfgSmsS4iNJbB92KioZkcJ1lunCFM2duUm_INL8e6nKi_xkvnXFINfF_2PwHUwlWT3Cd1VmSoSWD1cjszjqs?purpose=inline)

[Dynamic region of interest generation for maritime horizon line detection using time series analysis | The Visual Computer | Springer Nature Link](https://images.openai.com/static-rsc-4/-UD352l69H3lR2Ar81hdBXJaE_WiiWhIh9NmCl3vvPEeH9p7D8KEXm1VGn8lAJu3yp95vlXdmhles829rgqPG8h4pPeIdm36DB9m_pExNnR0Yi0ac-jtVrCPgTa3jruucyb3I0EzxlXFi7Oi3rEdhtJwwVRDv36ZYtHT5BXp36k?purpose=inline)

10

- Time-series line charts.
- Rolling mean and standard deviation.
- Seasonal plots.
- Calendar heatmaps.
- Lag plots.
- ACF and PACF.
- Event timelines.
- Change-point visualizations.

### **E. Rolling statistics**

Rolling mean over window \\(w\\):

\\[ \bar{x}\_t= \frac{1}{w} \sum\_{i=0}^{w-1}x\_{t-i} \\]

Rolling statistics help reveal changing trends and variability.

### **F. ACF and PACF**

Autocorrelation Function (ACF) measures correlation between a series and its lagged values.

Partial Autocorrelation Function (PACF) measures the relationship at a particular lag after accounting for intermediate lags.

These are useful in time-series identification, including ARMA and ARIMA modeling.

### **G. Practical applications**

For a home energy management system, visualize:

- PV generation.
- Household demand.
- Battery state of charge.
- Grid import/export.
- Electricity prices.
- Forecast error.
- RL agent actions.
- Peak demand.
- Self-consumption ratio.

Temporal visualization often reveals operational behavior that summary statistics hide.

## **10.11 — Spatial, Geospatial, and Network Visualization**

Some datasets are inherently connected to physical locations or relationships between entities.

These require specialized visualization techniques.

### **A. Geospatial data**

Two major types:

**Vector data**

- Points.
- Lines.
- Polygons.

**Raster data**

- Satellite imagery.
- Elevation grids.
- Temperature maps.
- Spatial sensor grids.

### **B. Coordinate reference systems**

A coordinate reference system defines how spatial positions are represented.

Important concepts:

- Latitude and longitude.
- Projected coordinates.
- Geodetic datums.
- Map projections.
- Coordinate transformations.

Incorrect coordinate reference systems can produce misleading maps and spatial calculations.

### **C. Spatial visualizations**

[Criar mapas profissionais de sig usando arcgis ou qgis](https://images.openai.com/static-rsc-4/GLlHN5bZPAQ7hDhYj_NAajM2feomlMgicjdQDSoc9Ukrv2ELghtl_wt9PzpSSbs9VFfkDai0vydFo8lNzy4MUcb_V_zzcrk2C64kxMtPxExGOVsWU4ib93o49xZdvqFUP-kCvwJ-pHd6D3WagsruRLIdqOx3JI8Y82GBGpd8eHA?purpose=inline)

[Heatmaps 101: Numbers To Insight In One Glance | Sigma](https://images.openai.com/static-rsc-4/MxyT-Zv-VmtSpt6fWVE-U0RVUhXB0tm6etXkyzXlCSwFmDWtDCyZ_H71anedJEXaJDOGU5eUswKm1yNmg7t7_Vmb3dP8bQMM0Y1Xu56pyYnBQk4qV3Lll_B49RMvc1B7cC2J8Zzk5R6RlU7EmhHR-uAX-yOKWFi45j98sLESDHo?purpose=inline)

[GitHub - ait-energy/qgis-edge-bundling · GitHub](https://images.openai.com/static-rsc-4/rTGLla7e4huCb0fgSjNcY_IayALSTqPCgs4ZsWNqcfmse9IC4l5qxGK0d-6meiT7g_uItVZIKwKYbEBDnGNUVqAUIty323xpjbsdkGJMB_yW6WG2W4C33-egdJpL9gBkBVDbP5nHMvuWRmKKvtSu2HUQWTqGLxqxuiDDcBVZlgI?purpose=inline)

15

Common techniques:

- Point maps.
- Choropleth maps.
- Heatmaps.
- Density maps.
- Contour maps.
- Flow maps.
- Spatial interpolation maps.

A choropleth map should generally use normalized rates or proportions when geographic regions have substantially different populations.

### **D. Spatial analysis**

Important concepts:

- Spatial autocorrelation.
- Distance matrices.
- Nearest-neighbor analysis.
- Spatial clustering.
- Interpolation.
- Geographic weighting.
- Spatial regression.

### **E. Network visualization**

A network is represented by:

\\[ G=(V,E) \\]

Where:

- \\(V\\): Nodes.
- \\(E\\): Edges.

Applications include:

- Social networks.
- Payment networks.
- Communication networks.
- Supply chains.
- Biological interactions.
- Knowledge graphs.

### **F. Graph visualization concepts**

- Node size.
- Node color.
- Edge direction.
- Edge weight.
- Community structure.
- Centrality.
- Network density.
- Connectivity.

For large networks, interactive exploration and aggregation are often more effective than rendering every edge simultaneously.

## **10.12 — Interactive Dashboards and Analytical Applications**

Dashboards combine data, visualizations, filters, and interaction to support operational and analytical decisions.

### **A. Dashboard categories**

| Category    | Main purpose                          |
| ----------- | ------------------------------------- |
| Strategic   | Long-term organizational performance  |
| Tactical    | Departmental and operational analysis |
| Operational | Near-real-time monitoring             |
| Exploratory | Interactive investigation             |
| Scientific  | Research and experimentation          |

### **B. Dashboard architecture**

A typical system contains:

1. Data source.
2. Data transformation.
3. Analytical storage.
4. Query layer.
5. Visualization layer.
6. User interaction.
7. Access control.

### **C. Dashboard design principles**

- Establish a clear purpose.
- Prioritize important metrics.
- Use consistent definitions.
- Avoid unnecessary visualizations.
- Provide meaningful filters.
- Display data freshness.
- Show uncertainty when relevant.
- Support drill-down.
- Make access permissions explicit.

### **D. Dashboard technologies**

[File:Grafana logo.svg - Wikimedia Commons](https://images.openai.com/static-rsc-4/wFlazXwUNtzBWhhYsfsO-iUHvVSX5psinU3cIyRBrPH-55jhN6vA1HJ-mF2Hp100x3Tof5pLNGXUx0-pTz7u8q_JpmVgKgCX44IZUc_4hgiVbRagjB30d5GhTLYc6_wu5rfBVxWTQQ0KKNKianfSW18M10GjLFTQJ_SxujesfgQ?purpose=inline)

**Grafana**

Operational metrics, monitoring, logs, and time-series dashboards.

[Official website](https://grafana.com/?utm_source=chatgpt.com)

[Supersetとは？機能や特徴・製品の概要まとめ](https://images.openai.com/static-rsc-4/8x74t_H7jYKDDJUlrY61GSnhj_mAaVngpUxm-OLtW2PqaWSSdtg8UqknOQULwioOg-KAXvHu1NxmR4E89MWgP3_OXUX_w7M96IeKL3YvQZEhUBK4BcpMm8RDJZYT9qSBpkRnLuRloHDn_0l8zK6PZZfWc-LRUgTovPJuLI_5W5E?purpose=inline)

**Apache Superset**

SQL-oriented dashboards and analytical exploration.

[Official website](https://superset.apache.org/?utm_source=chatgpt.com)

[Metabase Logo PNG Vector, Icon Free Download](https://images.openai.com/static-rsc-4/2RDZEffCy6ysoP9DPt6q1aKD3jmJlCiI4kb_cOg2IUHD-ITja4NSgERzD9TN_RMt4XANNrfAtegJY0rQMnIJlbYrzcSKet3yuzHPcBJPmH1qoTM7GGBb2EJYDpNbeanHbaZw1iFTFZuLjuK3BKydu1_ajHyXoDu5VS79ILfassI?purpose=inline)

**Metabase**

Accessible analytics, query building, and dashboard sharing.

[Official website](https://www.metabase.com/?utm_source=chatgpt.com)

[Streamlit Logo PNG Vectors Free Download](https://images.openai.com/static-rsc-4/92l-8O8zUnJWP9_iCD4eaTRd7AxgMAGlCatP2fC9XrPxHh5CweR4iEh9dshlL1Gtv5lAKg308t0Z5hUpeM_UMSTDTjumGiZoxlpgHU85nwvbF3pvmPMrdfykpdQ--v41EJQCVzmJn0kKilN-cjSRy9CPkXRvWjwrHn0j7Pk0G-c?purpose=inline)

**Streamlit**

Interactive Python applications for data science and machine learning.

[Official website](https://streamlit.io/?utm_source=chatgpt.com)

[🌟 Introducing Dash 🌟. Create Reactive Web Apps in pure Python | by Plotly | Plotly | Medium](https://images.openai.com/static-rsc-4/X-txRYo-E_bJeZyx0fy4LNK9dM45gLFVZ1II90glrXIXj_Y5OGvupg6tZdmolxnQSS1VDshsGT4vrvOR_a3tmmcMXK7oUi5NNqG_mMeZV6sUnuPLWM7Qk3h_dzbVbfN2jZ2hZX49OKyLm6qzrR45KbTRlT-ThwWJDVqSAThLc_c?purpose=inline)

**Dash**

Interactive analytical applications using Python and web technologies.

[Official website](https://dash.plotly.com/?utm_source=chatgpt.com)

### **E. Dashboard performance**

Important techniques:

- Query caching.
- Pre-aggregation.
- Materialized views.
- Pagination.
- Incremental loading.
- Asynchronous queries.
- Efficient filtering.
- Appropriate refresh intervals.

A dashboard should not execute expensive full-dataset queries whenever a user changes a filter.

## **10.13 — Visual Analytics and Human-Computer Interaction**

Visual analytics combines automated analytical methods with interactive visual exploration.

It allows humans and computational systems to investigate complex information collaboratively.

### **A. Visual analytics lifecycle**

1. Acquire data.
2. Apply analytical methods.
3. Visualize results.
4. Interact with representations.
5. Develop hypotheses.
6. Refine analysis.
7. Communicate conclusions.

### **B. Human-computer interaction principles**

Important concepts:

- Affordances.
- Feedback.
- Discoverability.
- Cognitive load.
- Visual hierarchy.
- Interaction consistency.
- Direct manipulation.
- Accessibility.

### **C. Cognitive limitations**

Humans have limited working memory and attention.

Visualizations should reduce unnecessary cognitive effort.

Common problems:

- Too many colors.
- Excessive annotations.
- Dense charts.
- Ambiguous labels.
- Poor hierarchy.
- Too many simultaneous variables.

### **D. Interaction techniques**

- Filtering.
- Brushing.
- Linking multiple charts.
- Zooming.
- Panning.
- Sorting.
- Drill-down.
- Selection.
- Annotation.
- Coordinated multiple views.

### **E. Coordinated views**

Multiple visualizations can display different aspects of the same dataset.

Selecting a time interval in one chart can highlight the corresponding observations in another.

This is particularly useful in scientific investigation and operational diagnostics.

### **F. Human-in-the-loop analytics**

Automated algorithms can detect patterns, but domain experts often need to validate whether those patterns are meaningful.

A useful system combines:

- Automated discovery.
- Human interpretation.
- Domain knowledge.
- Statistical validation.
- Reproducible analytical records.

## **10.14 — Statistical Graphics, Uncertainty, and Responsible Visualization**

Visualization is a form of communication. Incorrect presentation can lead to incorrect conclusions even when the underlying data is valid.

### **A. Representing uncertainty**

Data may contain uncertainty from:

- Sampling.
- Measurement.
- Model estimation.
- Prediction.
- Missing observations.
- Sensor precision.
- Data transformations.

Visual techniques include:

- Confidence bands.
- Prediction intervals.
- Error bars.
- Density distributions.
- Quantile bands.
- Ensemble plots.
- Probability distributions.

### **B. Confidence intervals versus prediction intervals**

A confidence interval represents uncertainty about a population parameter or estimated quantity.

A prediction interval represents uncertainty about a future or unobserved individual observation.

Prediction intervals are generally wider because they include additional observation-level variation.

### **C. Sampling uncertainty**

A sample statistic is not necessarily the population parameter.

A chart showing a group average without its sample size or uncertainty may create a misleading impression of precision.

### **D. Ethical visualization**

Avoid:

- Selectively excluding observations.
- Misrepresenting denominators.
- Hiding uncertainty.
- Manipulating axis ranges.
- Cherry-picking time periods.
- Using misleading color scales.
- Presenting correlation as causation.
- Treating estimates as exact values.

### **E. Accessibility**

Responsible visualization should consider:

- Color contrast.
- Color-vision differences.
- Screen-reader descriptions.
- Text alternatives.
- Readable typography.
- Keyboard navigation.
- Clear legends.
- Non-color encodings.

### **F. Reproducibility**

Preserve:

- Source dataset version.
- Transformation logic.
- Analysis code.
- Library versions.
- Visualization parameters.
- Random seeds where applicable.
- Filtering decisions.
- Data timestamps.

A chart without its analytical context may be difficult to reproduce or verify.

## **10.15 — Exploratory Analysis for Machine Learning and Scientific Discovery**

EDA is a critical stage in machine-learning development.

Poor understanding of a dataset can result in data leakage, invalid evaluation, poor generalization, and misleading model performance.

### **A. EDA before machine learning**

Investigate:

- Target distribution.
- Feature distributions.
- Feature-target relationships.
- Class imbalance.
- Missingness.
- Duplicates.
- Outliers.
- Feature correlation.
- Data leakage.
- Population differences.

### **B. Class imbalance**

Suppose a fraud-detection dataset contains:

- 99.5% legitimate transactions.
- 0.5% fraudulent transactions.

A classifier predicting every transaction as legitimate achieves 99.5% accuracy but has zero fraud recall.

EDA should reveal this imbalance before model selection.

### **C. Feature-target analysis**

Explore:

- Numerical feature distributions by target.
- Categorical feature frequencies by target.
- Feature interactions.
- Temporal differences.
- Group-specific patterns.
- Potentially predictive signals.

### **D. Data leakage**

Leakage occurs when information unavailable at prediction time enters model training or evaluation.

Examples:

- Using transaction settlement status to predict authorization outcome.
- Using future energy consumption to forecast past demand.
- Using a post-diagnosis variable to predict diagnosis.

EDA should examine feature meaning and temporal availability, not merely statistical correlation.

### **E. Train/test distribution comparison**

Compare:

- Feature distributions.
- Target distributions.
- Category frequencies.
- Temporal coverage.
- Geographic coverage.
- Population characteristics.

This helps identify distribution shifts and sampling problems.

### **F. Scientific discovery**

EDA can reveal:

- Previously unknown correlations.
- New experimental conditions.
- Unexpected physical behavior.
- Sensor failures.
- Hidden population groups.
- Potential mechanisms.
- New hypotheses.

However, discoveries generated through exploration need independent validation.

## **10.16 — Modern Research: AI-Assisted EDA, Automated Visualization, and Visual Analytics at Scale**

The increasing scale and complexity of datasets has created demand for automated analytical assistance.

Modern EDA combines statistical computing, natural-language interfaces, automated profiling, and AI-based pattern discovery.

### **A. Automated EDA**

Automated tools can generate:

- Dataset summaries.
- Missingness reports.
- Distribution charts.
- Correlation matrices.
- Outlier indicators.
- Feature relationships.
- Initial analytical recommendations.

Examples include:

- ydata-profiling.
- Sweetviz.
- DataPrep.
- Lux.
- AutoViz.

Automation accelerates inspection but cannot replace domain understanding.

### **B. Natural-language analytics**

Users can ask questions such as:

- Which merchants have the highest failure rates?
- How does electricity demand change by hour?
- Which features are most associated with processing latency?
- Are there unusual changes in transaction behavior?

Natural-language systems translate questions into analytical queries and visualizations.

Risks include:

- Incorrect query generation.
- Ambiguous metric definitions.
- Incorrect joins.
- Hidden filtering assumptions.
- Hallucinated interpretations.

Generated queries and calculations must be validated.

### **C. AI-assisted visual analytics**

AI can assist with:

- Chart recommendation.
- Automatic annotations.
- Pattern detection.
- Anomaly explanation.
- Natural-language summaries.
- Visualization generation.
- Interactive analytical exploration.

### **D. Large-scale visualization**

Massive datasets require approaches such as:

- Aggregation.
- Sampling.
- Density estimation.
- Progressive rendering.
- Multiresolution visualization.
- GPU-accelerated rendering.
- Distributed computation.

Rendering millions of individual observations directly is often less useful than constructing an appropriate analytical summary.

### **E. Emerging research directions**

| Research direction           | Focus                                              |
| ---------------------------- | -------------------------------------------------- |
| Automated EDA                | Automated dataset investigation                    |
| AI-generated visualization   | Natural-language-to-chart systems                  |
| Explainable visual analytics | Making analytical reasoning understandable         |
| Uncertainty visualization    | Communicating uncertain evidence                   |
| Human-AI collaboration       | Joint analytical exploration                       |
| Multimodal visualization     | Integrating text, image, audio, and numerical data |
| Streaming visualization      | Continuously updating analytical views             |
| Scientific visual analytics  | Exploring complex simulations and experiments      |
| Immersive analytics          | Spatial and interactive analytical environments    |
| Autonomous analytics         | AI systems that investigate and propose hypotheses |

# **Chapter 10 — Practical Technology Reference**

The following tools form a useful visualization and analytical ecosystem.

**Python numerical and statistical foundations**

NumPy

Pandas

Polars

SciPy

Statsmodels

**Static visualization**

Matplotlib

Seaborn

Plotnine

**Interactive visualization**

Plotly

Bokeh

Altair

HoloViews

**Geospatial and network visualization**

GeoPandas

Folium

PyDeck

NetworkX

PyVis

**Dashboards and analytical applications**

Grafana

Superset

Metabase

Streamlit

Dash

**Notebook environments**

JupyterLab

Jupyter Notebook

Google Colab

VS Code

# **Chapter 10 — Practical Analytical Workflow**

A disciplined EDA workflow can be organized into these stages:

| Stage | Main activity            | Expected output            |
| ----- | ------------------------ | -------------------------- |
| 1     | Understand the problem   | Analytical questions       |
| 2     | Inspect data             | Schema and profile         |
| 3     | Summarize                | Descriptive statistics     |
| 4     | Explore distributions    | Univariate analysis        |
| 5     | Examine relationships    | Bivariate analysis         |
| 6     | Investigate interactions | Multivariate analysis      |
| 7     | Inspect anomalies        | Data-quality findings      |
| 8     | Explore time and space   | Temporal/spatial findings  |
| 9     | Assess uncertainty       | Statistical interpretation |
| 10    | Document discoveries     | EDA report and hypotheses  |

## **Suggested applied studies**

1. **Payment systems:** Analyze authorization success rates, latency distributions, issuer performance, transaction amounts, and failure patterns.
2. **Energy systems:** Explore PV generation, demand, battery behavior, electricity prices, and seasonal consumption.
3. **Healthcare:** Investigate clinical measurements, patient subgroups, missingness, and outcome distributions.
4. **Networking:** Analyze packet latency, throughput, loss, jitter, and traffic distributions.
5. **Embedded systems:** Explore sensor measurements, power consumption, temperature, timing, and device failures.

## **Chapter 10 — Progress**

**Exploratory Data Analysis and Visualization**

# **16 / 16**

Chapter completed

All 16 sections completed.

## **Next — Chapter 11: Classical Machine Learning**

The next chapter moves from understanding data to learning patterns from data.

1. Foundations, philosophy, and evolution of machine learning.
2. Machine-learning paradigms and problem formulations.
3. Dataset preparation, feature engineering, and representation.
4. Supervised learning and regression.
5. Classification algorithms and decision boundaries.
6. Decision trees, random forests, and ensemble learning.
7. Support Vector Machines and kernel methods.
8. Instance-based learning and nearest-neighbor methods.
9. Unsupervised learning and clustering.
10. Dimensionality reduction and latent representations.
11. Association-rule learning and pattern mining.
12. Semi-supervised, self-supervised, and weakly supervised learning.
13. Model evaluation, validation, and selection.
14. Generalization, regularization, bias-variance, and learning theory.
15. Interpretability, feature importance, and error analysis.
16. Modern research: AutoML, online learning, continual learning, and hybrid machine-learning systems.