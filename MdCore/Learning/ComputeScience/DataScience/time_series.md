# **Volume I — Data Science**

## **Chapter 16 — Time-Series Analysis and Forecasting**

16 / 24 CHAPTERS · TIME-DEPENDENT DATA · FORECASTING · TEMPORAL INTELLIGENCE

**Central question:** How can we understand, model, predict, and make decisions from data whose behavior evolves over time?

Time-series analysis studies observations indexed by time. Unlike ordinary datasets, temporal observations have an ordering, and their relationships often depend on what happened before.

Examples include:

- Financial markets: stock prices, exchange rates, volatility, and transaction volumes.
- Energy systems: electricity consumption, solar generation, and demand.
- Payment ecosystems: transaction volume, authorization latency, failure rates, and fraud patterns.
- Infrastructure: CPU utilization, memory consumption, network latency, and service availability.
- Environmental science: temperature, rainfall, air quality, and climate measurements.
- Healthcare: patient vital signs, disease progression, and epidemiological trends.

Time-series forecasting is particularly important because it connects statistical modeling with planning, resource allocation, anomaly detection, and sequential decision-making.

## **1. Foundations, History, and Mathematical Principles**

### **1.1 What is a time series?**

A time series is a sequence of observations collected or recorded over time:

\\[ X = \\{x_1,x_2,\ldots,x_t,\ldots,x_T\\} \\]

Where:

- \\(x_t\\) is the observation at time \\(t\\).
- \\(T\\) is the total number of observations.
- \\(t\\) represents the temporal index.

Examples:

| Time  | Electricity consumption |
| ----- | ----------------------- |
| 08:00 | 2.4 kWh                 |
| 09:00 | 2.8 kWh                 |
| 10:00 | 3.1 kWh                 |
| 11:00 | 3.6 kWh                 |

The sequence contains more than individual values. Its ordering, intervals, patterns, and dependencies provide additional information.

### **1.2 Temporal dependence**

In ordinary supervised learning, observations are often assumed to be independent and identically distributed (i.i.d.).

Time-series observations frequently violate this assumption.

For example:

\\[ P(X_t \mid X\_{t-1}) \neq P(X_t) \\]

The current observation may depend on previous observations.

Electricity consumption at 10:00 may depend on consumption at 09:00, the day of the week, temperature, and scheduled industrial activity.

### **1.3 Mathematical representation**

A general time-series model can be represented as:

\\[ X_t = f(X\_{t-1},X\_{t-2},\ldots,X\_{t-p},Z_t)+\epsilon_t \\]

Where:

- \\(p\\): number of historical observations considered.
- \\(Z_t\\): external explanatory variables.
- \\(\epsilon_t\\): unpredictable component.
- \\(f\\): underlying temporal relationship.

### **1.4 Historical development**

Time-series analysis developed through several major intellectual traditions:

- Astronomy and navigation: predicting planetary positions and celestial cycles.
- Demography and economics: studying population, prices, and economic activity.
- Statistical theory: formalizing stochastic processes and temporal dependence.
- Signal processing: extracting periodic components and frequencies.
- Econometrics: modeling economic relationships and financial volatility.
- Machine learning: learning nonlinear temporal dependencies.
- Deep learning: discovering complex patterns in long sequences.
- Foundation models: developing reusable forecasting systems across datasets.

### **1.5 Major categories**

| Category                   | Primary concern                                              |
| -------------------------- | ------------------------------------------------------------ |
| Time-series analysis       | Understanding temporal behavior                              |
| Forecasting                | Predicting future observations                               |
| Signal processing          | Analyzing temporal signals and frequencies                   |
| Econometrics               | Modeling economic and financial time-dependent relationships |
| Temporal machine learning  | Learning patterns from sequential data                       |
| Temporal anomaly detection | Identifying unusual events                                   |
| Sequential decision-making | Acting using historical and current information              |

**Key distinction:** Time-series analysis explains temporal structure; forecasting estimates future values; sequential decision-making uses temporal information to choose actions.

## **2. Temporal Data Structures, Sampling, Granularity, and Preprocessing**

### **2.1 Temporal indexing**

Time-series observations may be indexed using:

- Regular intervals: every second, minute, hour, or day.
- Irregular timestamps: transactions, sensor events, or user activities.
- Event time: when an event actually occurred.
- Processing time: when a system received or processed the event.

These distinctions matter in distributed systems. A transaction may occur at one time but arrive at a monitoring pipeline several seconds later.

### **2.2 Sampling frequency**

Sampling frequency determines how frequently observations are collected.

Examples:

| Frequency    | Example                         |
| ------------ | ------------------------------- |
| Milliseconds | High-frequency system telemetry |
| Seconds      | Network latency                 |
| Minutes      | Payment transaction volume      |
| Hours        | Electricity consumption         |
| Days         | Stock closing prices            |
| Months       | Inflation                       |
| Years        | Population growth               |

The sampling frequency should match the phenomenon being studied.

### **2.3 Temporal granularity**

Granularity describes the level of temporal detail.

For example, payment transaction volume can be aggregated into:

- Individual transaction events.
- One-minute totals.
- Hourly totals.
- Daily totals.
- Monthly totals.

Aggregation reduces data volume but may hide short-lived patterns.

### **2.4 Resampling**

Resampling converts data from one temporal frequency to another.

For example:

\\[ X\_{\text{hourly}} = \sum\_{i=1}^{60}X\_{\text{minute},i} \\]

For measurements such as temperature, an average may be more appropriate than a sum.

Common aggregation methods include:

- Sum
- Mean
- Median
- Minimum
- Maximum
- Count
- Last observed value

### **2.5 Missing observations**

Temporal data can contain missing timestamps or missing values.

Common approaches:

- Forward fill: use the previous observation.
- Backward fill: use the next observation.
- Linear interpolation: estimate between known observations.
- Seasonal interpolation: use comparable seasonal periods.
- Model-based imputation: estimate missing values using statistical models.

The appropriate method depends on why the observation is missing.

### **2.6 Temporal preprocessing**

Important operations include:

1. Timestamp parsing and timezone normalization.
2. Duplicate-event removal.
3. Ordering observations chronologically.
4. Handling missing timestamps.
5. Resampling and aggregation.
6. Outlier investigation.
7. Scaling and transformation.
8. Calendar and lag-feature generation.

**Important:** Never randomly shuffle temporal observations before creating training and evaluation datasets. Doing so can expose the model to information from the future.

## **3. Trend, Seasonality, Cycles, Decomposition, and Temporal Patterns**

A time series often contains several overlapping patterns.

### **3.1 Trend**

Trend represents the long-term direction of a series.

Examples:

- Increasing electricity demand.
- Growing payment transaction volume.
- Declining network response times after infrastructure optimization.

A simple linear trend is:

\\[ X_t = \beta_0+\beta_1t+\epsilon_t \\]

Where \\(\beta_1\\) represents the estimated rate of change.

### **3.2 Seasonality**

Seasonality refers to patterns that repeat at predictable intervals.

Examples:

- Electricity consumption increasing every evening.
- Payment activity increasing during business hours.
- Retail transactions increasing during holidays.
- Weekly differences between weekdays and weekends.

Seasonal periods may be hourly, daily, weekly, monthly, or yearly.

### **3.3 Cycles**

Cycles are recurring movements without necessarily having a fixed period.

For example, economic expansion and contraction may occur over irregular multi-year intervals.

**Difference:** Seasonality has relatively predictable repetition; cycles have less predictable duration.

### **3.4 Noise**

Noise represents unpredictable fluctuations that remain after explaining systematic temporal structure.

\\[ X_t = \text{Signal}\_t+\epsilon_t \\]

Noise does not necessarily mean measurement error. It may represent genuine randomness in the underlying system.

### **3.5 Classical decomposition**

An additive model represents a series as:

\\[ X_t=T_t+S_t+R_t \\]

Where:

- \\(T_t\\): trend.
- \\(S_t\\): seasonal component.
- \\(R_t\\): residual component.

A multiplicative model represents proportional seasonal effects:

\\[ X_t=T_t \times S_t \times R_t \\]

Multiplicative decomposition is useful when seasonal fluctuations increase as the overall series grows.

### **3.6 STL decomposition**

STL means Seasonal and Trend decomposition using Loess.

It separates a series into:

- Trend.
- Seasonal component.
- Remainder.

STL is useful because it can accommodate changing trends and seasonal patterns.

[さくっとトレンド抽出: Pythonのstatsmodelで時系列分析入門 - Gunosyデータ分析ブログ](https://images.openai.com/static-rsc-4/yhPY2LU73tCj5-fbeMcrmHZY1XLQZFEt17m6jHBE34vX_1WPj7xrF-DSZZRV1iEgveoRjSTXUrdw3e6Y4PZR3b6_Efr7T4Whm8r6dJ1WSn_Mrty90fK5n4LZoYSWSNth4ownqCZS024b4F6ovMP_eONQ4LIwCTn3dSKWBOTV4Ro?purpose=inline)

[data.gunosy.io](https://data.gunosy.io/entry/statsmodel_trend?utm_source=chatgpt.com)

### **3.7 When decomposition is useful**

Decomposition helps answer:

- Is the series growing?
- Are there recurring daily or weekly patterns?
- Is seasonality changing?
- Are there unexplained anomalies?
- Has the underlying system changed?

## **4. Stationarity, Autocorrelation, ACF, and PACF**

### **4.1 Stationarity**

Stationarity is an important property in classical time-series modeling.

A weakly stationary series has:

1. Constant expected value.
2. Constant variance.
3. Autocovariance dependent on the lag, not absolute time.

Mathematically:

\\[ E[X_t]=\mu \\]

\\[ Var(X_t)=\sigma^2 \\]

\\[ Cov(X_t,X\_{t-k})=\gamma(k) \\]

A non-stationary series may have trends, changing variance, or evolving seasonal behavior.

### **4.2 Why stationarity matters**

Many classical statistical models assume that temporal relationships remain reasonably stable.

A series with a strong trend may need differencing or another transformation before applying ARMA-based models.

### **4.3 Differencing**

First-order differencing:

\\[ \Delta X_t=X_t-X\_{t-1} \\]

Second-order differencing:

\\[ \Delta^2X_t=\Delta X_t-\Delta X\_{t-1} \\]

Seasonal differencing:

\\[ \Delta_sX_t=X_t-X\_{t-s} \\]

Where \\(s\\) is the seasonal period.

Differencing removes certain forms of trend and seasonality, but excessive differencing can introduce unnecessary noise.

### **4.4 Autocovariance**

Autocovariance measures the covariance between observations separated by a time lag:

\\[ \gamma(k)=Cov(X_t,X\_{t-k}) \\]

### **4.5 Autocorrelation function (ACF)**

ACF measures the correlation between a series and its lagged values:

\\[ \rho(k)= \frac{\gamma(k)}{\gamma(0)} \\]

It helps identify how strongly current observations relate to past observations.

### **4.6 Partial autocorrelation function (PACF)**

PACF measures the direct relationship between \\(X_t\\) and \\(X\_{t-k}\\), controlling for intermediate lags.

It is especially useful when identifying autoregressive model orders.

### **4.7 Interpreting ACF and PACF**

| Pattern                         | Possible interpretation           |
| ------------------------------- | --------------------------------- |
| ACF decays gradually            | Potential autoregressive behavior |
| ACF cuts off after lag \\(q\\)  | Potential MA(\\(q\\)) behavior    |
| PACF cuts off after lag \\(p\\) | Potential AR(\\(p\\)) behavior    |
| Repeated seasonal peaks         | Seasonal dependence               |
| Very slow ACF decay             | Possible non-stationarity         |

These are diagnostic patterns, not universal rules. Model identification should combine plots, statistical tests, domain knowledge, and validation.

### **4.8 Stationarity tests**

- ADF: Augmented Dickey–Fuller test.
- KPSS: Kwiatkowski–Phillips–Schmidt–Shin test.
- Phillips–Perron test.

ADF has a unit-root null hypothesis; KPSS has a stationarity null hypothesis. Using both can provide complementary evidence.

## **5. Classical Smoothing Methods and Moving Averages**

Smoothing methods reduce short-term fluctuations and reveal underlying patterns.

### **5.1 Simple moving average**

For a window of size \\(k\\):

\\[ MA_t=\frac{1}{k}\sum\_{i=0}^{k-1}X\_{t-i} \\]

For example, a 7-day moving average smooths daily fluctuations across a weekly window.

### **5.2 Weighted moving average**

Recent observations can receive greater weight:

\\[ WMA_t=\sum\_{i=0}^{k-1}w_iX\_{t-i} \\]

Where:

\\[ \sum_iw_i=1 \\]

### **5.3 Exponential smoothing**

Simple exponential smoothing gives exponentially decreasing weights to older observations.

\\[ \hat{X}\_{t+1} = \alpha X_t+(1-\alpha)\hat{X}\_t \\]

Where:

\\[ 0\leq\alpha\leq1 \\]

A higher \\(\alpha\\) gives more importance to recent observations.

### **5.4 Limitations**

Moving averages and basic smoothing methods are useful for exploratory analysis and simple forecasting, but they may struggle with:

- Complex seasonality.
- Strong nonlinear relationships.
- Sudden structural changes.
- Multiple external variables.
- Long-term temporal dependencies.

## **6. Autoregressive, Moving Average, ARMA, and ARIMA Models**

These models form the foundation of classical statistical forecasting.

### **6.1 Autoregressive model (AR)**

An AR model predicts the current value using previous values.

An AR(\\(p\\)) model is:

\\[ X_t=c+\sum\_{i=1}^{p}\phi_iX\_{t-i}+\epsilon_t \\]

Where:

- \\(p\\): autoregressive order.
- \\(\phi_i\\): autoregressive coefficients.
- \\(\epsilon_t\\): white-noise error.

### **6.2 Moving average model (MA)**

An MA(\\(q\\)) model uses current and previous error terms:

\\[ X_t=\mu+\epsilon_t+ \sum\_{i=1}^{q}\theta_i\epsilon\_{t-i} \\]

The term *moving average* here refers to past innovations or forecast errors, not a simple moving-average smoother.

### **6.3 ARMA**

ARMA combines autoregressive and moving-average components.

\\[ ARMA(p,q) \\]

It is generally used for stationary series.

### **6.4 ARIMA**

ARIMA adds differencing to handle certain non-stationary series.

\\[ ARIMA(p,d,q) \\]

Where:

- \\(p\\): AR order.
- \\(d\\): differencing order.
- \\(q\\): MA order.

The model operates on a differenced version of the original series when \\(d>0\\).

### **6.5 Box–Jenkins methodology**

A classical modeling workflow:

1. Identify the underlying temporal behavior.
2. Check stationarity.
3. Apply transformations or differencing if necessary.
4. Inspect ACF and PACF.
5. Select candidate model orders.
6. Fit candidate models.
7. Diagnose residuals.
8. Compare forecasting performance.
9. Validate on future observations.

### **6.6 Residual diagnostics**

A good model should leave residuals that do not contain substantial unexplained temporal structure.

Common diagnostics:

- Residual time plot.
- Residual ACF.
- Ljung–Box test.
- Residual distribution.
- Heteroscedasticity checks.

A model with a low training error can still produce poor forecasts.

## **7. Seasonal ARIMA, SARIMAX, and Calendar Effects**

### **7.1 Seasonal ARIMA**

SARIMA extends ARIMA to account for recurring seasonal patterns.

\\[ SARIMA(p,d,q)(P,D,Q)\_s \\]

Where:

- \\(p,d,q\\): non-seasonal orders.
- \\(P,D,Q\\): seasonal orders.
- \\(s\\): seasonal period.

For hourly energy consumption, a daily seasonal period may be:

\\[ s=24 \\]

For daily data with a weekly cycle:

\\[ s=7 \\]

### **7.2 SARIMAX**

SARIMAX extends seasonal ARIMA by including external explanatory variables.

\\[ X_t=f(X\_{t-1},\ldots,Z_t)+\epsilon_t \\]

Possible external variables:

- Temperature.
- Public holidays.
- Weather conditions.
- Promotions.
- Electricity prices.
- Business operating hours.
- Network maintenance schedules.

### **7.3 Calendar effects**

Calendar effects are important because many systems operate according to human schedules.

Examples:

- Weekends.
- Public holidays.
- Month-end.
- Salary dates.
- Festival periods.
- Seasonal business cycles.

A calendar feature can be represented as a binary indicator:

\\[ H_t= \begin{cases} 1 & \text{if }t\text{ is a holiday}\\\ 0 & \text{otherwise} \end{cases} \\]

### **7.4 Important forecasting constraint**

External variables must be available at forecast time.

For example, a model cannot use the actual future temperature unless that temperature is known. It must instead use a weather forecast, a scenario, or another legitimate estimate.

## **8. Exponential Smoothing, ETS, and State-Space Models**

### **8.1 Exponential smoothing family**

Exponential smoothing models use weighted historical observations, with weights that decrease exponentially over time.

The main forms are:

- Simple exponential smoothing: level only.
- Holt's linear method: level and trend.
- Holt–Winters: level, trend, and seasonality.

### **8.2 Holt's linear trend method**

The level component:

\\[ l_t=\alpha X_t+(1-\alpha)(l\_{t-1}+b\_{t-1}) \\]

The trend component:

\\[ b_t=\beta(l_t-l\_{t-1})+(1-\beta)b\_{t-1} \\]

The forecast:

\\[ \hat{X}\_{t+h}=l_t+hb_t \\]

### **8.3 Holt–Winters**

Holt–Winters adds seasonal behavior.

Two major variants:

- Additive seasonality: seasonal fluctuations remain approximately constant.
- Multiplicative seasonality: seasonal fluctuations change proportionally with the series level.

### **8.4 ETS models**

ETS stands for:

- Error.
- Trend.
- Seasonality.

It describes a family of exponential smoothing state-space models.

For example:

\\[ ETS(A,A,A) \\]

represents additive error, additive trend, and additive seasonality.

### **8.5 State-space modeling**

A state-space model separates hidden system state from observed measurements.

\\[ x_t=F_tx\_{t-1}+w_t \\]

\\[ y_t=H_tx_t+v_t \\]

Where:

- \\(x_t\\): latent state.
- \\(y_t\\): observed value.
- \\(F_t\\): state transition matrix.
- \\(H_t\\): observation matrix.
- \\(w_t,v_t\\): process and observation noise.

### **8.6 Kalman filtering**

The Kalman filter estimates hidden system states using sequential observations.

It is important in:

- Robotics.
- Navigation.
- Sensor fusion.
- Industrial monitoring.
- Dynamic system estimation.

The standard Kalman filter assumes linear dynamics and Gaussian noise. Extensions such as the Extended Kalman Filter and Unscented Kalman Filter address certain nonlinear systems.

## **9. Multivariate Time-Series Analysis and VAR Models**

Real-world systems often contain several interdependent temporal variables.

For an energy management system:

\\[ X_t= \begin{bmatrix} \text{PV generation}\\\ \text{Household consumption}\\\ \text{Battery state of charge}\\\ \text{Electricity price} \end{bmatrix} \\]

Forecasting one variable may benefit from understanding the others.

### **9.1 Univariate versus multivariate**

| Univariate                   | Multivariate                       |
| ---------------------------- | ---------------------------------- |
| One target series            | Multiple related variables         |
| Models its own history       | Models cross-variable dependencies |
| Simpler architecture         | More complex estimation            |
| Useful for isolated patterns | Useful for interacting systems     |

### **9.2 Vector autoregression (VAR)**

A VAR(\\(p\\)) model represents multiple time-dependent variables:

\\[ X_t=c+A_1X\_{t-1}+\cdots+A_pX\_{t-p}+\epsilon_t \\]

Where:

- \\(X_t\\): vector of variables.
- \\(A_i\\): coefficient matrices.
- \\(p\\): lag order.
- \\(\epsilon_t\\): vector of innovations.

### **9.3 Granger causality**

Granger causality investigates whether historical values of one variable improve the prediction of another variable.

For example, does historical temperature improve forecasts of electricity demand beyond historical electricity demand alone?

This is predictive causality, not proof of physical or intervention-based causation.

### **9.4 Cointegration**

Two or more non-stationary series may have a stationary linear combination.

This can indicate a long-run equilibrium relationship.

Example: certain economic variables or related financial prices may move together over time.

### **9.5 Advanced methods**

- VAR: vector autoregression.
- VECM: vector error correction model.
- Dynamic factor models.
- Multivariate state-space models.
- Bayesian VAR.
- Multivariate Gaussian processes.

## **10. Volatility Modeling, ARCH, GARCH, and Financial Time Series**

Financial series frequently exhibit changing volatility.

A stock return series may have periods of relatively stable movement followed by periods of large fluctuations.

### **10.1 Returns**

A simple return is:

\\[ r_t=\frac{P_t-P\_{t-1}}{P\_{t-1}} \\]

A logarithmic return is:

\\[ r_t=\ln\left(\frac{P_t}{P\_{t-1}}\right) \\]

Log returns are convenient for certain mathematical and statistical applications.

### **10.2 Volatility clustering**

Large changes in financial returns often occur near other large changes, while small changes tend to cluster together.

This is known as volatility clustering.

### **10.3 ARCH**

Autoregressive Conditional Heteroskedasticity models time-varying conditional variance.

\\[ r_t=\mu+\epsilon_t \\]

\\[ \epsilon_t=\sigma_tz_t \\]

\\[ \sigma_t^2=\alpha_0+ \sum\_{i=1}^{q}\alpha_i\epsilon\_{t-i}^2 \\]

### **10.4 GARCH**

GARCH extends ARCH by including previous conditional variances.

\\[ \sigma_t^2= \alpha_0+ \sum\_{i=1}^{q}\alpha_i\epsilon\_{t-i}^2+ \sum\_{j=1}^{p}\beta_j\sigma\_{t-j}^2 \\]

GARCH(1,1) is a widely used specification.

### **10.5 Financial applications**

- Volatility estimation.
- Risk management.
- Value at Risk (VaR).
- Expected Shortfall.
- Portfolio risk analysis.
- Market stress analysis.
- Conditional risk forecasting.

**Important:** Forecasting price direction, estimating volatility, and estimating financial risk are different tasks. A model that estimates volatility well does not necessarily predict returns accurately.

## **11. Statistical Forecasting, Uncertainty Intervals, and Probabilistic Forecasting**

A forecast is not necessarily a single number.

Real systems contain uncertainty, so responsible forecasting should communicate the range of plausible outcomes.

### **11.1 Point forecasting**

A point forecast estimates one future value:

\\[ \hat{X}\_{T+h} \\]

For example, tomorrow's estimated electricity demand may be 35 kWh.

### **11.2 Prediction intervals**

A prediction interval describes a range expected to contain a future observation with a specified probability under the model's assumptions.

For example:

\\[ P(L\_{T+h}\leq X\_{T+h}\leq U\_{T+h})=0.95 \\]

A 95% prediction interval is wider when uncertainty is greater.

### **11.3 Confidence interval versus prediction interval**

| Confidence interval                              | Prediction interval                     |
| ------------------------------------------------ | --------------------------------------- |
| Uncertainty about an estimated parameter or mean | Uncertainty about a future observation  |
| Often narrower                                   | Usually wider                           |
| Concerns the estimated quantity                  | Includes future observation variability |

### **11.4 Probabilistic forecasting**

Instead of predicting a single value, a model estimates a probability distribution:

\\[ P(X\_{T+h}\mid X\_{1:T}) \\]

This enables:

- Quantile forecasting.
- Prediction intervals.
- Scenario analysis.
- Risk-aware resource allocation.
- Probabilistic planning.

### **11.5 Quantile forecasting**

A quantile model may estimate:

\\[ Q\_{0.1},\quad Q\_{0.5},\quad Q\_{0.9} \\]

These represent the 10th, 50th, and 90th percentiles of the predicted distribution.

### **11.6 Why uncertainty matters in energy systems**

Suppose a home energy management system predicts solar generation of 5 kWh.

The point forecast alone may be insufficient for battery scheduling.

A probabilistic forecast could estimate:

- Low generation scenario: 2.5 kWh.
- Median scenario: 5 kWh.
- High generation scenario: 7 kWh.

The energy controller can then make decisions that account for uncertainty rather than assuming one exact future.

## **12. Machine Learning for Time-Series Prediction**

Classical statistical models are not always sufficient for complex temporal behavior.

Machine learning introduces nonlinear feature-based forecasting.

### **12.1 Supervised temporal learning**

A time series can be transformed into a supervised learning dataset.

Suppose the sequence is:

\\[ X=[10,12,13,15,14,17,18] \\]

Using three lagged values:

| Lag 3 | Lag 2 | Lag 1 | Target |
| ----- | ----- | ----- | ------ |
| 10    | 12    | 13    | 15     |
| 12    | 13    | 15    | 14     |
| 13    | 15    | 14    | 17     |
| 15    | 14    | 17    | 18     |

This is known as a sliding-window approach.

### **12.2 Feature engineering**

Important features include:

**Lag features**

- Previous observation.
- Previous hour.
- Previous day.
- Previous week.

**Rolling statistics**

- Rolling mean.
- Rolling standard deviation.
- Rolling minimum.
- Rolling maximum.

**Calendar features**

- Hour.
- Day.
- Week.
- Month.
- Weekend indicator.
- Holiday indicator.

**External features**

- Temperature.
- Electricity prices.
- Weather conditions.
- Business activity.
- System load.

### **12.3 Common algorithms**

| Algorithm                 | Strength                                         |
| ------------------------- | ------------------------------------------------ |
| Linear regression         | Interpretable baseline                           |
| Random forest             | Nonlinear feature interactions                   |
| Gradient boosting         | Strong structured-data performance               |
| XGBoost                   | Efficient boosted trees                          |
| LightGBM                  | Fast gradient boosting                           |
| CatBoost                  | Useful for categorical features                  |
| Support vector regression | Kernel-based nonlinear regression                |
| Gaussian processes        | Probabilistic prediction for suitable data sizes |

### **12.4 Direct versus recursive forecasting**

**Recursive forecasting:** Predict one step ahead and use the prediction to forecast the next step.

**Direct forecasting:** Train separate models or outputs for multiple forecast horizons.

Recursive forecasts can accumulate error. Direct forecasting can require more modeling resources.

### **12.5 Multi-output forecasting**

One model predicts multiple future observations:

\\[ [\hat{X}\_{t+1},\hat{X}\_{t+2},\ldots,\hat{X}\_{t+h}] \\]

This is useful when a planning system needs an entire future trajectory.

## **13. Deep Learning for Temporal Data: RNN, LSTM, GRU, CNN, and Transformers**

Deep learning can learn complex temporal representations from sequential data.

### **13.1 Recurrent neural networks**

RNNs process a sequence one observation at a time.

\\[ h_t=f(W_xX_t+W_hh\_{t-1}+b) \\]

Where \\(h_t\\) represents the hidden state.

The hidden state carries information from earlier observations.

### **13.2 Limitations of basic RNNs**

Basic RNNs can struggle with:

- Vanishing gradients.
- Exploding gradients.
- Long-term dependencies.
- Long sequence training efficiency.

### **13.3 LSTM**

Long Short-Term Memory networks introduce gates to control information flow.

Main components:

- Forget gate.
- Input gate.
- Candidate cell state.
- Output gate.
- Cell state.

LSTMs are useful for sequential patterns where information over longer periods matters.

### **13.4 GRU**

Gated Recurrent Units simplify LSTM architecture.

Main components:

- Update gate.
- Reset gate.

GRUs can be computationally lighter while providing competitive performance on many tasks.

### **13.5 Temporal CNNs**

Convolutional neural networks can process time-series data through temporal convolutions.

Temporal convolutional networks (TCNs) often use:

- Causal convolutions.
- Dilated convolutions.
- Residual connections.

They can model long receptive fields without recurrent processing.

### **13.6 Transformers**

Transformers use attention mechanisms to model relationships between sequence elements.

Scaled dot-product attention:

\\[ Attention(Q,K,V)= softmax\left(\frac{QK^T}{\sqrt{d_k}}\right)V \\]

In time-series forecasting, transformers can capture long-range temporal dependencies and relationships among multiple variables.

### **13.7 Representative architectures**

- Temporal Fusion Transformer (TFT).
- Informer.
- Autoformer.
- FEDformer.
- PatchTST.
- TimesNet.
- iTransformer.

Different architectures make different trade-offs involving computational cost, sequence length, interpretability, and forecast accuracy.

[RNN vs LSTM vs GRU vs Transformers: Sequence Modeling Architectures | Aparna Rajawat posted on the topic | LinkedIn](https://images.openai.com/static-rsc-4/45MPiPsIVU0uU0O5Fq8tjaCx1VWc1FEcxgtd4lKt1GJI3P8QUJxLO0LdD-eUcZn8i1jcbupCfQ09TZNqUuawgN6CP-3i-SwawgKEOe2zVxYSJp9kbs-VdTgs6txFILoY_lnhNZltDKGush6YLtru9Ok7PNwr_Kpb3M2LHUIM7tM?purpose=inline)

[linkedin.com](https://www.linkedin.com/posts/aparna-rajawat-1aaa354a_rnn-vs-lstm-vs-gru-vs-transformers-sequence-activity-7415265654800408576-t0kO?utm_source=chatgpt.com)

### **13.8 Deep learning limitations**

Deep models are not automatically superior to classical models.

They may require:

- Large datasets.
- More computational resources.
- Careful hyperparameter tuning.
- Strong temporal validation.
- Monitoring for distribution shifts.

A seasonal naïve model or gradient-boosted tree may outperform a complex neural architecture on a small dataset.

## **14. Anomaly Detection, Change-Point Detection, and Temporal Event Analysis**

Forecasting estimates expected behavior. Anomaly detection identifies unusual behavior.

### **14.1 Temporal anomalies**

Three major categories:

1. Point anomalies: an individual observation is unusual.
2. Contextual anomalies: an observation is unusual in its temporal context.
3. Collective anomalies: a sequence of observations forms an unusual pattern.

Example: A transaction volume of 500 per minute may be normal during peak hours but abnormal at 03:00.

### **14.2 Residual-based anomaly detection**

A forecasting model produces residuals:

\\[ e_t=X_t-\hat{X}\_t \\]

Large residuals may indicate anomalies.

A standardized residual is:

\\[ z_t=\frac{e_t-\mu_e}{\sigma_e} \\]

Thresholding can be used to flag unusual observations, but thresholds should account for seasonal variation and changing variance.

### **14.3 Change-point detection**

A change point represents a time at which the statistical behavior of a series changes.

Examples:

- A sudden increase in payment failure rates.
- A change in electricity consumption following installation of new equipment.
- A persistent increase in network latency after a deployment.

### **14.4 Methods**

- CUSUM.
- Bayesian change-point detection.
- PELT.
- Binary segmentation.
- Isolation Forest.
- One-Class SVM.
- Autoencoder-based anomaly detection.
- Forecast residual monitoring.

### **14.5 Applications in payment infrastructure**

Temporal anomaly detection can identify:

- Sudden authorization failure increases.
- Unusual transaction volume.
- Abnormal response latency.
- Acquirer-specific failure patterns.
- Unexpected terminal inactivity.
- Irregular reversal rates.

The detection system should distinguish genuine anomalies from scheduled maintenance, planned traffic changes, and known business events.

## **15. Forecast Evaluation, Backtesting, Leakage, and Production Monitoring**

A model is useful only when its forecasting performance remains reliable on genuinely unseen future data.

### **15.1 Forecasting metrics**

**Mean Absolute Error**

\\[ MAE=\frac{1}{n}\sum\_{i=1}^{n}|y_i-\hat y_i| \\]

**Mean Squared Error**

\\[ MSE=\frac{1}{n}\sum\_{i=1}^{n}(y_i-\hat y_i)^2 \\]

**Root Mean Squared Error**

\\[ RMSE=\sqrt{MSE} \\]

**Mean Absolute Percentage Error**

\\[ MAPE=\frac{100}{n}\sum\_{i=1}^{n} \left|\frac{y_i-\hat y_i}{y_i}\right| \\]

MAPE is problematic when actual values are zero or close to zero.

**Symmetric MAPE**

\\[ sMAPE=\frac{100}{n} \sum\_{i=1}^{n} \frac{2|y_i-\hat y_i|} {|y_i|+|\hat y_i|} \\]

Even sMAPE has limitations and should not be treated as universally reliable.

### **15.2 Baseline models**

Always compare complex models against simple baselines.

Common baselines:

- Last observation.
- Seasonal naïve forecasting.
- Historical average.
- Moving average.
- Drift method.

For strongly seasonal data, seasonal naïve forecasting is especially useful.

### **15.3 Time-based splitting**

A proper temporal split preserves chronological order.

**Example: Chronological dataset partition**

**Training**

Historical observations

**Validation**

**Test**

Illustrative 64% / 18% / 18% chronological split. Actual proportions depend on the dataset and forecasting task.

### **15.4 Rolling-origin evaluation**

Rolling-origin evaluation repeatedly moves the forecast origin forward.

At each step:

1. Train on observations available up to time \\(t\\).
2. Forecast future horizon \\(h\\).
3. Compare with actual future values.
4. Move the origin forward.
5. Repeat.

This provides a more realistic evaluation of future forecasting performance.

### **15.5 Data leakage**

Temporal leakage occurs when information unavailable at prediction time enters training or evaluation.

Examples:

- Randomly splitting time-series observations.
- Using future rolling statistics.
- Applying preprocessing using the entire dataset.
- Including actual future weather instead of available weather forecasts.
- Using future transaction status to predict transaction failure.

### **15.6 Production monitoring**

Monitor:

- Forecast error.
- Prediction interval coverage.
- Data quality.
- Missing observations.
- Input distribution drift.
- Prediction distribution drift.
- Seasonal changes.
- Model latency.
- Training and inference failures.

### **15.7 Forecast lifecycle**

**Data ingestion and validation**

**Temporal feature engineering**

**Training and model selection**

**Backtesting and validation**

**Forecast serving and decision support**

**Monitoring, retraining, and feedback**

## **16. Modern Research: Foundation Forecasting Models, Causal Temporal Learning, and Time-Series Intelligence**

Time-series research is moving beyond manually engineered statistical models toward general-purpose temporal representations and intelligent forecasting systems.

### **16.1 Time-series foundation models**

Foundation models are trained on large collections of time-series data to learn reusable temporal representations.

Their potential capabilities include:

- Zero-shot forecasting.
- Few-shot adaptation.
- Cross-domain forecasting.
- Multivariate sequence modeling.
- Anomaly detection.
- Transfer learning.

Representative systems and research include:

- Chronos.
- TimesFM.
- TimeGPT.
- Moirai.
- Lag-Llama.
- Toto.

These systems differ in architecture, training data, supported tasks, and licensing. Their performance should be evaluated against domain-specific baselines.

### **16.2 Self-supervised temporal learning**

Self-supervised learning extracts useful representations without requiring manually labeled targets for every observation.

Methods include:

- Masked time-series reconstruction.
- Contrastive temporal learning.
- Temporal ordering prediction.
- Predictive representation learning.
- Multi-scale sequence representation.

### **16.3 Causal time-series learning**

Traditional forecasting identifies predictive relationships. Causal temporal learning investigates how variables influence one another over time.

Important research areas:

- Dynamic causal graphs.
- Time-dependent interventions.
- Causal discovery.
- Counterfactual forecasting.
- Treatment-effect estimation.
- Causal anomaly detection.

This creates a bridge between forecasting and the next chapter on causal inference.

### **16.4 Physics-informed time-series modeling**

Physical laws and system constraints can improve forecasting in scientific and engineering domains.

Examples:

- Energy conservation.
- Battery state dynamics.
- Thermal models.
- Fluid dynamics.
- Mechanical system behavior.

Hybrid models combine physical equations with data-driven learning.

### **16.5 Temporal intelligence and autonomous systems**

Modern temporal intelligence combines:

- Historical observations.
- Real-time streaming data.
- Forecast distributions.
- Causal relationships.
- System constraints.
- Sequential decision-making.

A home energy management system, for example, can combine solar-generation forecasting, consumption forecasting, electricity prices, battery state, and reinforcement learning to optimize energy use.

### **16.6 Research challenges**

Major unresolved challenges include:

- Long-horizon forecasting.
- Distribution shifts.
- Irregular sampling.
- Missing and noisy observations.
- Multivariate scalability.
- Forecast calibration.
- Domain adaptation.
- Interpretability.
- Reliable evaluation of foundation models.
- Causal reasoning under temporal uncertainty.

# **Technology Ecosystem**

The following tools cover classical analysis, statistical forecasting, deep learning, temporal databases, and production deployment.

## **Python and statistical libraries**

| Library       | Primary use                                 |
| ------------- | ------------------------------------------- |
| NumPy         | Numerical computation                       |
| Pandas        | Temporal data manipulation                  |
| Polars        | High-performance data processing            |
| SciPy         | Scientific and signal-processing methods    |
| Statsmodels   | ARIMA, SARIMA, VAR, statistical diagnostics |
| SciPy Signal  | Signal filtering and spectral analysis      |
| scikit-learn  | Machine learning and preprocessing          |
| sktime        | Unified time-series ML framework            |
| Darts         | Statistical and deep-learning forecasting   |
| StatsForecast | Efficient statistical forecasting           |
| MLForecast    | Machine learning-based forecasting          |
| Prophet       | Trend and seasonality modeling              |
| Nixtla        | Modern forecasting ecosystem                |

## **Deep learning and foundation models**

| Framework                 | Primary use                        |
| ------------------------- | ---------------------------------- |
| PyTorch                   | Deep temporal learning             |
| TensorFlow / Keras        | Neural sequence models             |
| JAX                       | High-performance numerical ML      |
| PyTorch Forecasting       | Neural forecasting architectures   |
| NeuralForecast            | Neural time-series models          |
| GluonTS                   | Probabilistic forecasting          |
| Hugging Face Transformers | Transformer-based temporal models  |
| Chronos                   | Pretrained time-series forecasting |
| TimesFM                   | Time-series foundation modeling    |

## **Streaming and temporal infrastructure**

| Technology                 | Primary use                              |
| -------------------------- | ---------------------------------------- |
| Apache Kafka               | Event streaming                          |
| Apache Flink               | Stateful stream processing               |
| Spark Structured Streaming | Distributed streaming                    |
| MQTT                       | IoT telemetry                            |
| InfluxDB                   | Time-series database                     |
| TimescaleDB                | PostgreSQL-based time-series storage     |
| Prometheus                 | Metrics collection and monitoring        |
| Grafana                    | Visualization and dashboards             |
| ClickHouse                 | Analytical event and time-series queries |

## **Experimentation and production**

- MLflow: experiment tracking and model lifecycle.
- Weights & Biases: experiment monitoring.
- Optuna: hyperparameter optimization.
- Evidently: data and model quality monitoring.
- Feast: feature store.
- Airflow: workflow orchestration.
- Prefect: workflow orchestration.
- Docker: reproducible deployment.
- FastAPI: forecasting APIs.

# **Practical Engineering Projects**

These projects connect time-series theory with real engineering systems.

[How to Set Up Solar Monitoring Across Inverter and Battery](https://images.openai.com/static-rsc-4/SU5bx2o1VI4gYOvb-X6qyuQ2jHZHXJtjwv51C2wXfh1_UPIx2PXHZiOUSdyC1K4spZe8TVE0AxNkX_jEmffFehZO_FSb2lPW882VcPHil1Kgy82So1EtVoubRf7s7k_OwHNTgzDUTxJvvjoen6g0Nn7tgEPt-ZUksxfgyUzkHMQ?purpose=inline)

**1. Home Energy Consumption and PV Forecasting**

Forecast solar generation and household consumption using historical readings, weather, calendar features, and seasonal models.

Methods: SARIMAX, XGBoost, LSTM, TFT, probabilistic forecasting.

[Understanding Client Confidence During Market Volatility](https://images.openai.com/static-rsc-4/YEJsAJ7YGaxbbpuYp1AgI0MNj_rNm3nXQhk-l44lmDzp9-HGXrtdRbDXArIc18Ukzr7m3M2RFF30qVf2Asj315yuqDh-UwhxQXhTsmVHcoDUWPtyzl3l1l98n-jcV6ePmqvxqpbdPHId6BMgJaZlmdJAIeG6wD_ifdZ9r68HQiU?purpose=inline)

**2. Financial Time-Series Research**

Analyze returns, volatility, regime changes, and risk estimates using historical financial data.

Methods: ARIMA, GARCH, regime detection, Bayesian forecasting.

[FinTech Payment & Transaction Platform  | Case Study | Xelentor](https://images.openai.com/static-rsc-4/oCgZNrf1MgLZgiNBIjrteoiskq6v6KC-2rehWbGyqHo6NCUsgsrijRfFtwa5CdOeMKpCmgu4qvyVz0p0971L6B3gnfEEAML_CUGcv0aHXz9yGG_4nQCOzSuZRl-c6I-AdgwScauf894jmfzYpKzMssvYScAWGQh0700uAG6vaUI?purpose=inline)

**3. Payment Switch Traffic Forecasting**

Forecast transaction volume, authorization latency, timeout rates, and acquirer-specific traffic.

Methods: Seasonal forecasting, multivariate models, anomaly detection.

[Extravis | Enterprise Network Observability Platform](https://images.openai.com/static-rsc-4/EsfNgF30fXiSxC7bYCsNTNUmCRZnUsH-HOW1hVcofk5JyO3tOZ_HzSWsYoUcOrjtgPI58kGPKEiaaKLG7Ub8Prb6oTge1c5IEPMQCsrAX2gOrAFPjUxmAPJupcgIocXafCFeJqyoaygTMTrrbJ7sBfyBAg3192DokvnD88nor3E?purpose=inline)

**4. Infrastructure Anomaly Detection**

Detect abnormal resource consumption, network degradation, service failures, and sudden workload changes.

Methods: Forecast residuals, Isolation Forest, CUSUM, autoencoders.

[Machine Vibration Monitoring: A Comprehensive Guide to Protecting Industrial Equipment](https://images.openai.com/static-rsc-4/qUh67LrUfF-7nzvFODqVZufVnmwmIw8j3vu_EJ8zDfqssIZ7ks8Ebkj29XTOpiy06hQ8usp9PLKPKglcwPr52tphcquHGowMMVBs2PBEmgNNbUU4zTgBj1vIIZ_BosCALsq6VtJ1YClApn3SiH1ZrFxShXOLK3nJ7FbF_FgcfbE?purpose=inline)

**5. Predictive Maintenance**

Predict equipment degradation and identify early indicators of mechanical failure.

Methods: Signal processing, survival analysis, temporal CNNs, LSTMs.

[Industrial Air Monitor Featuring Community Optimized Deployment and Aesthetic Design for Monitoring Air in Residential Areas for sale - Buy Industrial Air Quality Monitor from China](https://images.openai.com/static-rsc-4/JxWDoH6uE-2g6FiSAFO0ICyRkSoD195bLY7u4Kui73ijZAcFcccau_eJRzScsc-5Q1C6bY5kinKztGH7BrMBubeFrfB1I3ShGbvmHx4nndZVoGXXvG_q9cpCjyywHi3QYYLpONgoAzCyXAYplfMxSJXJBp_F9Moeb2ftwCC6pqw?purpose=inline)

**6. Environmental Forecasting**

Predict temperature, rainfall, air quality, and environmental changes.

Methods: SARIMA, spatial-temporal models, transformers, physical hybrid models.

# **Conceptual Relationships**

Time-series analysis connects several major branches of data science.

| Related field          | Relationship                                   |
| ---------------------- | ---------------------------------------------- |
| Probability            | Stochastic processes and uncertainty           |
| Statistics             | Estimation, inference, and hypothesis testing  |
| Information theory     | Temporal information and uncertainty           |
| Signal processing      | Filtering, frequencies, and spectral analysis  |
| Machine learning       | Nonlinear temporal prediction                  |
| Deep learning          | Sequence representations and attention         |
| Causal inference       | Temporal causal relationships                  |
| Reinforcement learning | Forecasting for sequential decisions           |
| Optimization           | Resource allocation under forecast uncertainty |
| Control theory         | Dynamic system estimation and control          |

A particularly important distinction is:

- Forecasting asks: **What is likely to happen?**
- Causal inference asks: **What would happen if we changed something?**
- Optimization asks: **What should we do?**
- Reinforcement learning asks: **How should we act over time while learning from outcomes?**

These disciplines become especially powerful when integrated.

# **Chapter 16 — Progress**

**Time-Series Analysis and Forecasting**

Completed

# **16 / 16**

All 16 sections covered.

- Temporal foundations and mathematical principles.
- Sampling, preprocessing, and decomposition.
- Stationarity, ACF, PACF, ARIMA, and SARIMA.
- ETS, state-space, and multivariate modeling.
- Volatility, uncertainty, and probabilistic forecasting.
- Machine learning and deep learning.
- Anomaly detection and change-point analysis.
- Evaluation, backtesting, and production monitoring.
- Foundation models and modern temporal intelligence.

# **Next — Chapter 17: Causal Inference and Causal Machine Learning**

The next chapter moves from predicting what happens to understanding why it happens, what causes it, and what would happen under alternative interventions.

1. Philosophical foundations of causality.
2. Correlation, association, and causal relationships.
3. Structural causal models and causal graphs.
4. Directed acyclic graphs (DAGs).
5. Confounding, mediation, and selection bias.
6. Potential outcomes and counterfactual reasoning.
7. Randomized controlled trials and experimental inference.
8. Observational causal inference.
9. Propensity scores and matching methods.
10. Instrumental variables and regression discontinuity.
11. Difference-in-differences and synthetic controls.
12. Causal discovery and temporal causal relationships.
13. Heterogeneous treatment effects and uplift modeling.
14. Causal machine learning and double/debiased ML.
15. Causal evaluation, sensitivity analysis, and robustness.
16. Modern research: causal representation learning, causal foundation models, and autonomous causal discovery.

**Next chapter: Chapter 17 — Causal Inference and Causal Machine Learning.**