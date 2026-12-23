# **Part 12 — AI, Scientific Computing, and Data Tools**

This chapter covers the tools used to store, process, analyze, visualize, and learn from structured data, scientific measurements, images, and other real-world information.

The technologies form a connected ecosystem:

| Technology   | Primary role                                    |
| ------------ | ----------------------------------------------- |
| SQLite       | Embedded relational database                    |
| NumPy        | Numerical computing and multidimensional arrays |
| SciPy        | Scientific algorithms and numerical methods     |
| Pandas       | Data manipulation and analysis                  |
| Matplotlib   | Data visualization                              |
| scikit-learn | Classical machine learning                      |
| PyTorch      | Deep learning and tensor computation            |
| OpenCV       | Computer vision and image/video processing      |

The objective is to understand not only each library individually, but also how they fit into a complete engineering workflow—from data acquisition to analysis, model development, and production inference.

## **12.1 The scientific computing and AI ecosystem**

### **12.1.1 Typical data and machine-learning pipeline**

A common workflow looks like this:

```md
[Data Sources: Sensors, APIs, Files, Transactions]
   │
   ▼
[Data Storage: SQLite, PostgreSQL, Files]
   │
   ▼
[Data Cleaning: Pandas]
   │
   ▼
[Numerical Processing: NumPy, SciPy]
   │
   ▼
[Exploration and Visualization: Matplotlib]
   │
   ▼
[Feature Engineering]
   │
   ▼
[Model Development: scikit-learn / PyTorch]
   │
   ▼
[Evaluation and Validation]
   │
   ▼
[Model Deployment]
   │
   ▼
[Inference and Monitoring]
```

For computer vision, the pipeline is slightly different:

```md
[Image / Video / Camera]
   │
   ▼
[OpenCV Acquisition]
   │
   ▼
[Image Processing]
   │
   ▼
[NumPy Arrays]
   │
   ▼
[Preprocessing]
   │
   ▼
[PyTorch Model]
   │
   ▼
[Prediction]
   │
   ▼
[Application / Robotics / Analytics]
```

### **12.1.2 Important distinctions**

- **Data engineering:** collecting, validating, transforming, and storing data.
- **Scientific computing:** applying numerical algorithms to mathematical and physical problems.
- **Data analysis:** identifying patterns, trends, relationships, and anomalies.
- **Machine learning:** learning predictive or descriptive patterns from data.
- **Deep learning:** using neural networks with multiple computational layers.
- **Computer vision:** extracting information from images and video.
- **MLOps:** managing the lifecycle of machine-learning systems in production.

These disciplines overlap, but they solve different problems. A reliable ML system requires much more than selecting a model architecture.

## **12.2 SQLite — Embedded Relational Database**

### **12.2.1 What is SQLite?**

[Free Download SQLite Logo in Vector Formats](https://images.openai.com/static-rsc-4/4xTVn01t1WPxD08-pKJLia1IP4Eg27txL8vqYML4j7hKw2D3oT7c_-pyHXrtJPFliXkMD5H44EGTY8hwILOMR7btgsWrcwdGnmNQUuhlfNLAs4_ujaKWtnUJKdymevunuvjz7kto60B5tNh8kr9s34pMZsPEAlwZ43A_ChinDr4?purpose=inline)

**SQLite**

A lightweight, serverless relational database engine. It stores an entire database in a local file and provides SQL, transactions, indexes, and relational constraints without requiring a separate database server.

Official documentation: [SQLite documentation](https://www.sqlite.org/docs.html)

SQLite is especially useful when an application needs a reliable local database without the operational overhead of a database server.

### **12.2.2 Architecture**

Unlike PostgreSQL, SQLite does not use a client-server database architecture.

```

Application
    |
    v
SQLite Library
    |
    +-- SQL Parser
    +-- Query Planner
    +-- Virtual Machine
    +-- B-Tree Storage
    +-- Transaction Manager
    |
    v
Database File (.db / .sqlite)

```

Key characteristics:

- Serverless: no separate database process is required.
- Zero configuration: no database server setup.
- Self-contained: database, schema, and data are stored in a file.
- Transactional: supports ACID transactions.
- Portable: database files can be moved between compatible systems.
- Embedded: applications can link to or use SQLite through language bindings.

### **12.2.3 When to use SQLite**

Good use cases:

- Desktop applications.
- Mobile applications.
- Embedded Linux devices.
- IoT gateways and edge devices.
- Local application configuration and state.
- Offline-first applications.
- Automated tests and development environments.
- Local data collection and buffering.

Avoid using SQLite as the primary shared database when the application requires:

- Many simultaneous writers.
- High write throughput across multiple application servers.
- Distributed database replication and failover.
- Centralized database administration and advanced access control.
- A large, highly concurrent transactional workload.

SQLite permits multiple readers but serializes writes: only one writer can hold the write transaction at a time.

### **12.2.4 SQL fundamentals**

```sql
CREATE TABLE transactions (
    id INTEGER PRIMARY KEY,
    transaction_ref TEXT NOT NULL UNIQUE,
    merchant_id TEXT NOT NULL,
    amount NUMERIC NOT NULL,
    currency TEXT NOT NULL,
    status TEXT NOT NULL,
    created_at TEXT NOT NULL
);

CREATE INDEX idx_transactions_merchant
ON transactions(merchant_id);

CREATE INDEX idx_transactions_created_at
ON transactions(created_at);
```

Insert a record:

```sql
INSERT INTO transactions (
    transaction_ref,
    merchant_id,
    amount,
    currency,
    status,
    created_at
)
VALUES (
    'TXN-10001',
    'MERCHANT-001',
    2500.00,
    'NPR',
    'SUCCESS',
    '2026-11-30T09:30:00Z'
);
```

Query:

```sql
SELECT
    merchant_id,
    COUNT(*) AS transaction_count,
    SUM(amount) AS total_amount
FROM transactions
WHERE status = 'SUCCESS'
GROUP BY merchant_id;
```

### **12.2.5 Python integration**

Python provides the built-in `sqlite3` module.

```python
import sqlite3

connection = sqlite3.connect("application.db")

connection.execute(
    """
    CREATE TABLE IF NOT EXISTS users (
        id INTEGER PRIMARY KEY,
        username TEXT NOT NULL UNIQUE,
        email TEXT NOT NULL
    )
    """
)

connection.execute(
    """
    INSERT INTO users (username, email)
    VALUES (?, ?)
    """,
    ("sudesh", "user@example.com"),
)

connection.commit()

rows = connection.execute("SELECT id, username, email FROM users").fetchall()
for row in rows:
    print(row)

connection.close()
```

**Important:** Use parameterized queries (`?`) instead of constructing SQL through string interpolation. This prevents user-controlled values from becoming executable SQL.

### **12.2.6 Transactions and error handling**

```python
import sqlite3

try:
    with sqlite3.connect("application.db") as connection:
        connection.execute(
            """
            INSERT INTO users (username, email)
            VALUES (?, ?)
            """,
            ("alice", "alice@example.com"),
        )
except sqlite3.IntegrityError:
    print("Constraint violation")
except sqlite3.Error as error:
    print(f"Database error: {error}")
```

The connection context manager commits a successful transaction and rolls back when an exception occurs.

### **12.2.7 Write-Ahead Logging (WAL)**

SQLite supports different journal modes. WAL is useful for many applications because readers can continue reading while a writer appends changes to the write-ahead log.

```
PRAGMA journal_mode = WAL;
```

Considerations:

- WAL improves reader/writer concurrency.
- It does not allow multiple concurrent writers.
- The `-wal` and `-shm` files are part of the active database state.
- Backups should use SQLite's backup API or another SQLite-aware mechanism.
- WAL has filesystem and deployment constraints, especially for network filesystems.

### **12.2.8 SQLite security and reliability**

- Restrict filesystem permissions on database files.
- Do not expose database files through public web directories.
- Use parameterized SQL.
- Validate and constrain data at application boundaries.
- Back up databases and test restoration.
- Enable foreign key enforcement where needed:

```
PRAGMA foreign_keys = ON;
```

- Do not assume that SQLite database files are encrypted. Encryption requires an appropriate extension or application-level solution.
- Keep SQLite and its bindings updated.
- Treat database files received from untrusted sources as untrusted input.

## **12.3 NumPy — Numerical Computing**

### **12.3.1 What is NumPy?**

**NumPy**

NumPy is the foundational Python library for numerical computing. Its central data structure is the multidimensional homogeneous array, `ndarray`.

Official documentation: [NumPy documentation](https://numpy.org/doc/stable/)

NumPy is used extensively in:

- Scientific computing.
- Engineering simulations.
- Signal processing.
- Statistics.
- Machine learning.
- Image processing.
- Financial analysis.
- Energy and environmental modelling.

### **12.3.2 Python lists vs NumPy arrays**

A normal Python list can hold heterogeneous objects:

```python
values = [10, 20, 30, 40]
```

A NumPy array generally stores elements of a common data type in a compact memory representation.

```python
import numpy as np
values = np.array([10, 20, 30, 40])
print(values)print(values.dtype)
print(values.shape)
print(values.ndim)
```

Output:

```
[10 20 30 40]
int64
(4,)
1
```

The exact integer dtype depends on how the array is constructed and the platform.

### **12.3.3 ndarray fundamentals**

Important attributes:

| Attribute  | Meaning                                          |
| ---------- | ------------------------------------------------ |
| `ndim`     | Number of dimensions                             |
| `shape`    | Size of each dimension                           |
| `size`     | Total number of elements                         |
| `dtype`    | Element data type                                |
| `itemsize` | Bytes per element                                |
| `nbytes`   | Total element storage size                       |
| `strides`  | Byte steps between elements along each dimension |

Example:

```python
matrix = np.array(
    [
        [1, 2, 3],
        [4, 5, 6],
    ],
    dtype=np.float32,
)

print(matrix.ndim)    # 2
print(matrix.shape)   # (2, 3)
print(matrix.size)    # 6
print(matrix.dtype)   # float32
print(matrix.nbytes)  # 24
```

### **12.3.4 Array creation**

```python
import numpy as np

zeros = np.zeros((3, 3))
ones = np.ones((2, 4))
identity = np.eye(3)
sequence = np.arange(0, 10, 2)
linear = np.linspace(0, 1, 5)
random_values = np.random.default_rng(42).random((3, 3))
```

Prefer `np.random.default_rng()` for modern random-number generation rather than relying on global random state.

### **12.3.5 Vectorization**

Vectorization allows operations to be applied to whole arrays without explicitly writing Python loops.

```python
import numpy as np
temperatures = np.array([22, 25, 28, 31, 35])
fahrenheit = temperatures * 9 / 5 + 32
print(fahrenheit)
```

This is generally more efficient and concise than manually iterating through the array.

A key distinction: `np.vectorize()` is primarily a convenience wrapper and does not automatically compile a Python function into fast machine code. Genuine NumPy vectorization relies on array operations implemented in optimized native code.

### **12.3.6 Broadcasting**

Broadcasting allows compatible arrays of different shapes to participate in arithmetic operations without manually copying data.

```python
import numpy as np
measurements = np.array([[20, 22, 24],[25, 27, 29],[30, 32, 34]])
offset = np.array([1, 2, 3])
corrected = measurements + offset
print(corrected)
```

The one-dimensional offset is broadcast across the rows.

Broadcasting rules generally compare dimensions from right to left. Two dimensions are compatible when they are equal or one of them is 1.

### **12.3.7 Indexing and slicing**

```python
matrix = np.array(
    [
        [10, 20, 30],
        [40, 50, 60],
        [70, 80, 90],
    ]
)

print(matrix[0, 1])      # 20
print(matrix[1])         # second row
print(matrix[:, 0])      # first column
print(matrix[0:2, 1:3])
```

Boolean indexing:

```python
values = np.array([10, 15, 20, 25, 30])
high_values = values[values >= 20]
print(high_values)
```

Be aware that basic slicing often returns a view, while advanced indexing often returns a copy. Modifying a view can affect the original array.

### **12.3.8 Mathematical operations**

```python
import numpy as np

a = np.array([1, 2, 3])
b = np.array([4, 5, 6])

print(np.add(a, b))
print(np.multiply(a, b))
print(np.mean(a))
print(np.std(a))
print(np.min(a))
print(np.max(a))
print(np.sum(a))
```

Matrix operations:

```python
A = np.array(
    [
        [1, 2],
        [3, 4],
    ]
)

B = np.array(
    [
        [5, 6],
        [7, 8],
    ]
)

product = A @ B
transpose = A.T
inverse = np.linalg.inv(A)
```

Use `@` or `np.matmul()` for matrix multiplication. `*` performs element-wise multiplication.

### **12.3.9 Missing and invalid numerical values**

```python
values = np.array([10.0, 20.0, np.nan, 40.0])
print(np.isnan(values))
print(np.nanmean(values))
print(np.nanmedian(values))
```

Also distinguish:

- `NaN`: not-a-number, commonly used for missing floating-point values.
- `inf`: positive infinity.
- `-inf`: negative infinity.

Use `np.isfinite()` when checking for finite values.

### **12.3.10 Performance and memory practices**

- Select an appropriate dtype; do not default to `float64` for every workload.
- Prefer vectorized operations.
- Avoid unnecessary copies of large arrays.
- Understand views, copies, and memory layout.
- Use chunking when datasets do not fit comfortably in memory.
- Profile before optimizing.
- Be aware of numerical precision and floating-point rounding.
- Avoid assuming that mathematically equivalent expressions always produce identical floating-point results.

**Practical example:** In an energy-management system, a NumPy array can represent a sequence of power measurements, PV generation, battery state-of-charge values, and control actions. Vectorized calculations make it straightforward to calculate energy balances and derived metrics across many time steps.

## **12.4 SciPy — Scientific Algorithms and Numerical Methods**

### **12.4.1 What is SciPy?**

**SciPy**

SciPy builds on NumPy and provides higher-level scientific algorithms for optimization, integration, interpolation, statistics, signal processing, sparse matrices, and more.

Official documentation: [SciPy documentation](https://docs.scipy.org/doc/scipy/)

### **12.4.2 Important SciPy modules**

| Module              | Purpose                                          |
| ------------------- | ------------------------------------------------ |
| `scipy.optimize`    | Optimization and root finding                    |
| `scipy.integrate`   | Numerical integration and differential equations |
| `scipy.interpolate` | Interpolation                                    |
| `scipy.stats`       | Probability distributions and statistical tests  |
| `scipy.signal`      | Signal processing                                |
| `scipy.sparse`      | Sparse matrices                                  |
| `scipy.linalg`      | Linear algebra                                   |
| `scipy.spatial`     | Spatial algorithms and distance calculations     |
| `scipy.ndimage`     | Multidimensional image processing                |

### **12.4.3 Optimization**

Optimization finds values that minimize or maximize an objective function under specified constraints.

Example: minimize a quadratic function.

```python
from scipy.optimize import minimize


def objective(x):
    return (x[0] - 3) ** 2 + (x[1] - 5) ** 2


result = minimize(
    objective,
    x0=[0, 0],
    method="BFGS",
)

print(result.x)
print(result.fun)
print(result.success)
```

This can be useful in:

- Parameter estimation.
- Resource allocation.
- Energy scheduling.
- Engineering design.
- Model fitting.
- Portfolio optimization research.

Optimization results depend on the objective function, constraints, initial conditions, and algorithm. Always inspect convergence and feasibility rather than assuming the returned result is valid.

### **12.4.4 Numerical integration**

Integration approximates the area under a function.

```
from scipy.integrate import quaddef function(x):    return x ** 2result, error = quad(function, 0, 3)print(result)print(error)
```

The mathematical result is:

$[ \int_0^3 x^2 ,dx = 9 ]$

For physical systems, integration can be used to calculate energy from power over time:

$[ E = \int_{t_0}^{t_1} P(t),dt ]$

### **12.4.5 Differential equations**

SciPy provides `solve_ivp` for solving initial-value problems.

```python
from scipy.integrate import solve_ivp
def system(t, y):
    return -0.5 * y

result = solve_ivp(system,t_span=(0, 10), y0=[10], dense_output=True)
print(result.y)
```

This example models exponential decay:

$[ \frac{dy}{dt}=-0.5y ]$

Differential equation solvers are useful for physical modelling, control systems, and simulation.

### **12.4.6 Statistics**

```
from scipy import statsmeasurements = [10, 12, 11, 13, 12, 14, 15, 12]print(stats.describe(measurements))print(stats.zscore(measurements))
```

Hypothesis testing example:

```python
from scipy.stats import ttest_ind

group_a = [10, 12, 11, 13, 12]
group_b = [15, 17, 16, 14, 18]

result = ttest_ind(group_a, group_b)

print(result.statistic)
print(result.pvalue)
```

A p-value does not measure the probability that a hypothesis is true. Interpret statistical tests alongside effect sizes, assumptions, confidence intervals, and study design.

### **12.4.7 Signal processing**

SciPy's signal-processing functionality is useful for time-series and sensor data.

```python
import numpy as np
from scipy import signal

sampling_rate = 1000
time = np.linspace(0, 1, sampling_rate, endpoint=False)
signal_data = (
    np.sin(2 * np.pi * 50 * time)
    + 0.5 * np.sin(2 * np.pi * 200 * time)
)

filtered = signal.sosfilt(
    signal.butter(
        4,
        100,
        fs=sampling_rate,
        output="sos",
    ),
    signal_data,
)
```

This example applies a low-pass Butterworth filter to reduce the higher-frequency component.

Common signal-processing tasks include:

- Filtering.
- Spectral analysis.
- Fourier transforms.
- Peak detection.
- Convolution.
- Resampling.
- Windowing.

### **12.4.8 Time-series clarification**

SciPy provides important numerical and signal-processing building blocks, but it is not the primary library for every time-series forecasting method.

For example:

- AR, MA, ARMA, ARIMA and SARIMA model implementations are commonly found in `statsmodels`.
- Pandas is useful for time-indexed data manipulation and resampling.
- SciPy provides filtering, statistical distributions, and signal-processing algorithms.
- scikit-learn provides general-purpose predictive modelling tools, but does not automatically handle time-series ordering or temporal leakage.

For time-series forecasting, preserve chronological ordering and use time-aware validation.

## **12.5 Pandas — Data Manipulation and Analysis**

### **12.5.1 What is Pandas?**

**Pandas**

Pandas provides high-level data structures and tools for working with structured and time-indexed data. Its primary structures are `Series` and `DataFrame`.

Official documentation: [Pandas documentation](https://pandas.pydata.org/docs/)

Pandas is especially useful for:

- Data cleaning and preprocessing.
- Exploratory data analysis.
- CSV, Excel, JSON and SQL data processing.
- Financial and transaction analysis.
- Time-series analysis.
- Data transformation and ETL.
- Preparing datasets for machine learning.

### **12.5.2 Core data structures**

**Series:** A one-dimensional labelled array.

```python
import pandas as pd

temperatures = pd.Series(
    [22.5, 24.0, 23.5, 26.0],
    index=["Monday", "Tuesday", "Wednesday", "Thursday"],
)

print(temperatures)
```

**DataFrame:** A two-dimensional labelled table consisting of rows and columns.

```python
data = {
    "merchant": ["M001", "M002", "M003"],
    "amount": [1500, 2500, 3200],
    "status": ["SUCCESS", "FAILED", "SUCCESS"],
}

df = pd.DataFrame(data)
print(df)
```

A DataFrame resembles a database table or spreadsheet, but it also provides powerful programmatic operations.

### **12.5.3 Reading and writing data**

```python
import pandas as pd

# CSV
df = pd.read_csv("transactions.csv")

# JSON
json_df = pd.read_json("transactions.json")

# Excel
excel_df = pd.read_excel("transactions.xlsx")

# SQL
sql_df = pd.read_sql_query(
    "SELECT * FROM transactions",
    connection,
)

# Export
df.to_csv("output.csv", index=False)
df.to_json("output.json", orient="records")
df.to_excel("output.xlsx", index=False)
```

For analytical workloads, consider columnar formats such as Parquet:

```python
df.to_parquet("transactions.parquet", index=False)
loaded = pd.read_parquet("transactions.parquet")
```

Parquet can provide efficient storage and selective column reading when working with large analytical datasets.

### **12.5.4 Inspecting data**

```python
print(df.head())
print(df.tail())
print(df.shape)
print(df.columns)
print(df.dtypes)
df.info()
print(df.describe())
print(df.isna().sum())
print(df.nunique())
```

These operations help identify:

- Dataset dimensions.
- Data types.
- Missing values.
- Duplicate values.
- Statistical distributions.
- Unexpected columns and values.

### **12.5.5 Filtering and selecting**

```python
successful = df[df["status"] == "SUCCESS"]
large_transactions = df[df["amount"] > 2000]
selected = df[["merchant", "amount", "status"]]
```

Multiple conditions:

```python
filtered = df[(df["status"] == "SUCCESS") & (df["amount"] >= 2000)]
```

Use `.loc[]` for label-based selection and `.iloc[]` for positional selection.

```python
print(df.loc[0, "amount"])
print(df.iloc[0, 1])
```

### **12.5.6 Cleaning data**

Missing values:

```python
df.isna().sum()
df["amount"] = df["amount"].fillna(0)
df = df.dropna(subset=["merchant"])
```

Duplicate rows:

```python
df = df.drop_duplicates()
df = df.drop_duplicates(subset=["transaction_ref"],keep="last")
```

Type conversion:

```python
df["amount"] = pd.to_numeric(df["amount"],errors="coerce")
df["created_at"] = pd.to_datetime(df["created_at"], utc=True, errors="coerce")
```

String normalization:

```python
df["status"] = ( df["status"].astype("string").str.strip().str.upper())
```

Do not blindly replace missing financial values with zero. A missing transaction amount is not necessarily equivalent to a zero-value transaction. Decide how missing values should be handled according to the business meaning.

### **12.5.7 Grouping and aggregation**

Suppose a transaction dataset contains:

| Merchant | Amount | Status  |
| -------- | ------ | ------- |
| M001     | 1500   | SUCCESS |
| M001     | 2500   | SUCCESS |
| M002     | 3000   | FAILED  |
| M002     | 1000   | SUCCESS |

Calculate merchant-level statistics:

```python
summary = (
    df.groupby("merchant")
    .agg(
        transaction_count=("amount", "count"),
        total_amount=("amount", "sum"),
        average_amount=("amount", "mean"),
    )
    .reset_index()
)

print(summary)
```

Multiple-level grouping:

```python
summary = (
    df.groupby(["merchant", "status"])["amount"]
    .sum()
    .reset_index()
)
```

This is useful for settlement analysis, merchant reporting, operational dashboards, and financial reconciliation.

### **12.5.8 Joining and merging datasets**

```python
transactions = pd.DataFrame(
    {
        "merchant_id": ["M001", "M002"],
        "amount": [1000, 2000],
    }
)

merchants = pd.DataFrame(
    {
        "merchant_id": ["M001", "M002"],
        "merchant_name": ["Store A", "Store B"],
    }
)

result = transactions.merge(
    merchants,
    on="merchant_id",
    how="left",
)
```

Common join types:

- `inner`: only matching records.
- `left`: all left-side records and matching right-side records.
- `right`: all right-side records and matching left-side records.
- `outer`: all records from both sides.

Always validate join cardinality when duplicates can cause unexpected row multiplication.

### **12.5.9 Time-series processing**

Pandas has extensive datetime functionality.

```python
import pandas as pd

df = pd.read_csv("energy_data.csv")
df["timestamp"] = pd.to_datetime(
    df["timestamp"],
    utc=True,
)
df = df.set_index("timestamp")

hourly = df.resample("1h").mean()
daily = df.resample("1D").sum()
```

Rolling calculations:

```python
df["rolling_average"] = (df["power"].rolling(window=24).mean())
```

Shift operations:

```python
df["previous_value"] = df["power"].shift(1)df["change"] = (df["power"] - df["previous_value"])
```

Time-zone handling is especially important for financial systems and sensor data. Store timestamps consistently, typically in UTC, and convert to local time for presentation and local-calendar reporting.

### **12.5.10 Practical transaction reconciliation example**

Imagine receiving transaction records from a payment switch and a bank settlement file.

```python
import pandas as pd

switch = pd.read_csv("switch_transactions.csv")
bank = pd.read_csv("bank_settlement.csv")

switch["transaction_ref"] = (
    switch["transaction_ref"].astype("string").str.strip()
)
bank["transaction_ref"] = (
    bank["transaction_ref"].astype("string").str.strip()
)

reconciliation = switch.merge(
    bank,
    on="transaction_ref",
    how="outer",
    suffixes=("_switch", "_bank"),
    indicator=True,
)

matched = reconciliation[reconciliation["_merge"] == "both"]
switch_only = reconciliation[reconciliation["_merge"] == "left_only"]
bank_only = reconciliation[reconciliation["_merge"] == "right_only"]

print("Matched:", len(matched))
print("Switch only:", len(switch_only))
print("Bank only:", len(bank_only))
```

This is a starting point, not a complete reconciliation engine. Production reconciliation should also consider amount and currency mismatches, reversals, partial settlements, duplicate references, time windows, fees, and settlement lifecycle rules.

### **12.5.11 Pandas performance practices**

- Use vectorized operations instead of Python row loops.
- Avoid repeated DataFrame concatenation inside loops.
- Choose appropriate data types.
- Use categorical types for repeated low-cardinality strings where suitable.
- Select only necessary columns when loading large datasets.
- Use chunked reading for large CSV files.
- Prefer Parquet for suitable analytical storage.
- Avoid unnecessary DataFrame copies.
- Use `.itertuples()` rather than `.iterrows()` if row-wise iteration is unavoidable.
- Profile memory and execution time.

Example of chunked processing:

```python
for chunk in pd.read_csv(
    "large_transactions.csv",
    chunksize=100_000,
):
    successful = chunk[chunk["status"] == "SUCCESS"]
    print(successful["amount"].sum())
```

## **12.6 Matplotlib — Data Visualization**

### **12.6.1 What is Matplotlib?**

**Matplotlib**

Matplotlib is a plotting and visualization library used to create static, animated, and interactive visualizations.

Official documentation: [Matplotlib documentation](https://matplotlib.org/stable/)

It is useful for:

- Exploratory data analysis.
- Scientific plots.
- Time-series visualization.
- Model evaluation.
- Statistical distributions.
- Research publications.
- Engineering simulations.

### **12.6.2 Figure and Axes model**

The most important Matplotlib concepts are:

- **Figure:** The complete drawing canvas.
- **Axes:** An individual plotting area.
- **Axis:** The coordinate system, including ticks and labels.
- **Artist:** A visual element such as a line, text, legend, or patch.

A Figure can contain multiple Axes.

[Introduction to Matplotlib - Zero to Mastery Data Science and Machine Learning Bootcamp](https://images.openai.com/static-rsc-4/7CKYcMIiHaji9pIpq4hUEKO9z3Htv_6WPNgIgqKSqMMd0lT832XXrofZ6iR4gIMgdOxOxHxpHEfuDKdylP8aly-rSVlfyWiiwMAdKspJqqC6Rv56EOs-D8K1-n6EIT_USntJrYjVrxigqotzy1eDDzWRMSXHjfTWR8IzJfumLwI?purpose=inline)

[dev.mrdbourke.com](https://dev.mrdbourke.com/zero-to-mastery-ml/introduction-to-matplotlib/)

### **12.6.3 Basic plotting**

```python
import matplotlib.pyplot as plt

days = [1, 2, 3, 4, 5]
temperatures = [22, 24, 23, 27, 29]

fig, ax = plt.subplots()
ax.plot(days, temperatures)
ax.set_title("Temperature Over Time")
ax.set_xlabel("Day")
ax.set_ylabel("Temperature (°C)")
ax.grid(True)

plt.show()
```

Prefer the object-oriented interface (`fig, ax = plt.subplots()`) for reusable and maintainable plotting code.

### **12.6.4 Common plot types**

**Line plot**

Trends and time-series data.

**Bar chart**

Comparisons across categories.

**Scatter plot**

Relationships and correlations.

**Histogram**

Distribution of numerical values.

### **12.6.5 Time-series visualization**

```python
import matplotlib.pyplot as plt
import pandas as pd

df = pd.read_csv("energy_data.csv")
df["timestamp"] = pd.to_datetime(df["timestamp"])

fig, ax = plt.subplots(figsize=(12, 5))
ax.plot(
    df["timestamp"],
    df["power"],
    label="Power consumption",
)
ax.set_title("Power Consumption")
ax.set_xlabel("Time")
ax.set_ylabel("Power (kW)")
ax.legend()
ax.grid(True)

fig.autofmt_xdate()
fig.tight_layout()
plt.show()
```

### **12.6.6 Multiple plots**

```python
fig, axes = plt.subplots(
    nrows=2,
    ncols=1,
    figsize=(10, 7),
    sharex=True,
)

axes[0].plot(time, power)
axes[0].set_title("Power Consumption")

axes[1].plot(time, voltage)
axes[1].set_title("Voltage")

fig.tight_layout()
plt.show()
```

### **12.6.7 Saving figures**

```python
fig.savefig(
    "analysis.png",
    dpi=300,
    bbox_inches="tight",
)
fig.savefig("analysis.pdf")
fig.savefig("analysis.svg")
```

Common formats:

- PNG: raster image for general use.
- JPEG: compressed raster image.
- PDF: document and publication output.
- SVG: scalable vector graphics.
- EPS: vector graphics for compatible publication workflows.

### **12.6.8 Visualization best practices**

- Give plots meaningful titles.
- Label axes and include measurement units.
- Use appropriate scales.
- Avoid misleading truncated axes where they distort interpretation.
- Make legends understandable.
- Ensure adequate contrast and accessibility.
- Avoid unnecessary decoration.
- Display uncertainty when relevant.
- Use consistent units and time zones.
- Save publication-quality output separately from exploratory plots.

## **12.7 scikit-learn — Classical Machine Learning**

### **12.7.1 What is scikit-learn?**

**scikit-learn**

scikit-learn provides a consistent Python interface for classical machine learning, including supervised learning, unsupervised learning, preprocessing, model evaluation, and model selection.

Official documentation: [scikit-learn documentation](https://scikit-learn.org/stable/)

It is commonly used for:

- Classification.
- Regression.
- Clustering.
- Dimensionality reduction.
- Anomaly detection.
- Feature engineering.
- Model selection and evaluation.

scikit-learn is primarily a classical machine-learning library, not a general-purpose deep-learning framework.

### **12.7.2 The estimator API**

Many scikit-learn components follow a common interface:

| Method            | Purpose                                      |
| ----------------- | -------------------------------------------- |
| `fit()`           | Learn from training data                     |
| `predict()`       | Produce predictions                          |
| `transform()`     | Transform data                               |
| `fit_transform()` | Fit and transform                            |
| `score()`         | Evaluate using the estimator's default score |

Example:

```python
from sklearn.linear_model import LinearRegression

model = LinearRegression()
model.fit(X_train, y_train)
predictions = model.predict(X_test)
```

This common interface makes it easy to replace one algorithm with another.

### **12.7.3 Machine-learning categories**

**Supervised learning**

Uses labelled examples.

- Classification: predict categories.
- Regression: predict continuous values.

**Unsupervised learning**

Finds patterns without labelled target values.

- Clustering.
- Dimensionality reduction.
- Density estimation.
- Anomaly detection.

**Model selection and validation**

Evaluates generalization and selects model configurations.

- Cross-validation.
- Hyperparameter tuning.
- Learning curves.

### **12.7.4 Important algorithms**

| Algorithm              | Typical application                      |
| ---------------------- | ---------------------------------------- |
| Linear Regression      | Continuous prediction                    |
| Logistic Regression    | Classification                           |
| Decision Tree          | Rule-based classification and regression |
| Random Forest          | Ensemble learning                        |
| Gradient Boosting      | High-performance tabular prediction      |
| Support Vector Machine | Classification and regression            |
| K-Nearest Neighbors    | Similarity-based prediction              |
| K-Means                | Clustering                               |
| DBSCAN                 | Density-based clustering                 |
| PCA                    | Dimensionality reduction                 |
| Isolation Forest       | Anomaly detection                        |

Algorithm selection should depend on the data, objective, constraints, interpretability requirements, and evaluation results.

### **12.7.5 Train/test split**

A fundamental requirement is to evaluate a model on data that was not used to train it.

```python
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(
    X,
    y,
    test_size=0.2,
    random_state=42,
)
```

For independent and identically distributed samples, a random split may be appropriate.

For time-series data, random splitting can leak future information into training. Use chronological splitting or time-aware validation strategies instead.

### **12.7.6 Preprocessing and feature scaling**

Many algorithms benefit from standardized numerical features.

```python
from sklearn.preprocessing import StandardScaler

scaler = StandardScaler()
X_train_scaled = scaler.fit_transform(X_train)
X_test_scaled = scaler.transform(X_test)
```

Notice the difference:

- Fit the scaler on training data.
- Transform both training and test data using the fitted scaler.
- Never fit preprocessing transformations on the entire dataset before splitting.

For categorical features:

```python
from sklearn.preprocessing import OneHotEncoder
encoder = OneHotEncoder(handle_unknown="ignore")
```

### **12.7.7 Pipelines**

Pipelines combine preprocessing and modelling into a single reusable estimator.

```python
from sklearn.linear_model import LogisticRegression
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler

pipeline = Pipeline(
    [
        ("scaler", StandardScaler()),
        ("classifier", LogisticRegression()),
    ]
)

pipeline.fit(X_train, y_train)
predictions = pipeline.predict(X_test)
```

Pipelines help prevent data leakage during cross-validation and hyperparameter tuning.

### **12.7.8 ColumnTransformer**

Real datasets often contain both numerical and categorical features.

```python
from sklearn.compose import ColumnTransformer
from sklearn.ensemble import RandomForestClassifier
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import OneHotEncoder, StandardScaler

numeric_features = [
    "amount",
    "transaction_count",
]
categorical_features = [
    "currency",
    "merchant_category",
]

preprocessor = ColumnTransformer(
    [
        (
            "numeric",
            StandardScaler(),
            numeric_features,
        ),
        (
            "categorical",
            OneHotEncoder(handle_unknown="ignore"),
            categorical_features,
        ),
    ]
)

model = Pipeline(
    [
        ("preprocessor", preprocessor),
        (
            "classifier",
            RandomForestClassifier(random_state=42),
        ),
    ]
)

model.fit(X_train, y_train)
predictions = model.predict(X_test)
```

This approach is especially useful for business and financial datasets with mixed feature types.

### **12.7.9 Model evaluation**

For classification, commonly used metrics include:

| Metric           | Interpretation                                    |
| ---------------- | ------------------------------------------------- |
| Accuracy         | Fraction of correct predictions                   |
| Precision        | Fraction of predicted positives that are positive |
| Recall           | Fraction of actual positives detected             |
| F1-score         | Harmonic mean of precision and recall             |
| ROC-AUC          | Ranking quality across classification thresholds  |
| PR-AUC           | Precision-recall trade-off across thresholds      |
| Confusion matrix | Breakdown of classification outcomes              |

Example:

```python
from sklearn.metrics import (
    classification_report,
    confusion_matrix,
    roc_auc_score,
)

pipeline.fit(X_train, y_train)
predictions = pipeline.predict(X_test)

print(confusion_matrix(y_test, predictions))
print(classification_report(y_test, predictions))
```

For regression:

- MAE: mean absolute error.
- MSE: mean squared error.
- RMSE: root mean squared error.
- \\(R^2\\): coefficient of determination.

Do not rely on accuracy alone when classes are imbalanced. For example, an anomaly detector that predicts every transaction as normal can achieve high accuracy while detecting no anomalies.

### **12.7.10 Cross-validation and hyperparameter tuning**

Cross-validation estimates how consistently a model performs across multiple data splits.

```python
from sklearn.model_selection import cross_val_score

scores = cross_val_score(
    pipeline,
    X_train,
    y_train,
    cv=5,
    scoring="f1",
)

print(scores)
print(scores.mean())
```

Hyperparameter search:

```python
from sklearn.model_selection import GridSearchCV

search = GridSearchCV(
    pipeline,
    param_grid={
        "classifier__n_estimators": [100, 200],
        "classifier__max_depth": [None, 10, 20],
    },
    cv=5,
    scoring="f1",
    n_jobs=-1,
)

search.fit(X_train, y_train)
print(search.best_params_)
```

Use a separate final test set for unbiased evaluation after model selection. Do not repeatedly inspect the test set and tune against it.

### **12.7.11 Data leakage**

Data leakage occurs when information unavailable at prediction time enters the training or evaluation process.

Examples:

- Scaling the entire dataset before splitting.
- Using future transaction outcomes as features.
- Including settlement information that is not available at authorization time.
- Duplicating records across train and test sets.
- Using target-derived features.
- Randomly splitting correlated time-series observations.

Data leakage can make an ineffective model appear highly accurate.

### **12.7.12 Imbalanced classification**

For fraud and anomaly detection, positive examples may be rare.

Useful techniques include:

- Class weighting.
- Appropriate sampling strategies.
- Threshold adjustment.
- Precision-recall evaluation.
- Stratified validation where suitable.
- Probability calibration.
- Cost-sensitive evaluation.

Model thresholds should reflect business costs. A false positive and a false negative may have very different consequences.

### **12.7.13 Model persistence**

A fitted pipeline can be persisted using an appropriate serialization mechanism.

```python
import joblib

joblib.dump(pipeline, "model.joblib")
loaded_model = joblib.load("model.joblib")
```

Only load trusted model artifacts. Serialization formats such as pickle and joblib can execute arbitrary code during loading.

For production, consider artifact provenance, integrity verification, versioning, and safer model interchange formats where appropriate.

## **12.8 PyTorch — Deep Learning and Tensor Computation**

### **12.8.1 What is PyTorch?**

**PyTorch**

PyTorch is a machine-learning framework built around tensor computation, automatic differentiation, neural networks, and hardware acceleration.

Official documentation: [PyTorch documentation](https://pytorch.org/docs/stable/)

It is used for:

- Neural networks.
- Computer vision.
- Natural language processing.
- Time-series modelling.
- Reinforcement learning.
- Scientific machine learning.
- Research and experimentation.
- GPU-accelerated numerical computation.

### **12.8.2 Tensor fundamentals**

A tensor is a multidimensional numerical data structure.

| Structure | Example shape                      |
| --------- | ---------------------------------- |
| Scalar    | `()`                               |
| Vector    | `(5,)`                             |
| Matrix    | `(3, 4)`                           |
| 3D tensor | `(2, 3, 4)`                        |
| 4D tensor | `(batch, channels, height, width)` |

Example:

```python
import torch

scalar = torch.tensor(10)
vector = torch.tensor([1, 2, 3])
matrix = torch.tensor(
    [
        [1, 2],
        [3, 4],
    ]
)

print(vector.shape)
print(matrix.shape)
print(matrix.dtype)
```

### **12.8.3 Tensor operations**

```python
import torch

a = torch.tensor([1.0, 2.0, 3.0])
b = torch.tensor([4.0, 5.0, 6.0])

print(a + b)
print(a * b)
print(torch.mean(a))
print(torch.sum(a))
```

Matrix multiplication:

```python
A = torch.randn(3, 4)
B = torch.randn(4, 2)
C = torch.matmul(A, B)
print(C.shape)
```

### **12.8.4 CPU and GPU**

PyTorch supports different execution devices.

```python
import torch
device = ("cuda"if torch.cuda.is_available() else "cpu")x = torch.randn(1000, 1000).to(device)
print(x.device)
```

Other hardware backends may be available depending on the operating system, hardware, and installed PyTorch build.

Important considerations:

- GPU computation has transfer overhead.
- Small workloads may run faster on CPU.
- GPU memory is limited.
- CPU and GPU tensors generally cannot be mixed in the same operation without moving them to a compatible device.
- Batch processing can improve accelerator utilization.

### **12.8.5 Automatic differentiation**

PyTorch's autograd system calculates gradients automatically.

```python
import torch
x = torch.tensor(3.0, requires_grad=True)
y = x ** 2 + 2 * x + 1y.backward()
print(x.grad)
```

For:

$[ y=x^2+2x+1 ]$

The derivative is:

$[ \frac{dy}{dx}=2x+2 ]$

At $(x=3)$, the gradient is 8.

Gradients are the foundation of gradient-based neural-network training.

### **12.8.6 Neural-network architecture**

A neural network is commonly composed of:

- Input layer.
- Hidden layers.
- Activation functions.
- Output layer.
- Loss function.
- Optimizer.

[机器学习基础入门（第七篇）：神经网络训练优化与常见问题解析-腾讯云开发者社区-腾讯云](https://images.openai.com/static-rsc-4/vqMWPYJrsln9xCXpb1OtkaVAHdRSQc5W6LL0N-xm66wgY9qEWNt0tuuH--86qrb1zfhvhGnovsXYjR9r4_rBK76TJpSl-T06HcGzeWxiJ_9csGbbIronEeY6gjEDdyil3AHdw0A-QEJkPz8BgyCkK27SbeQggiDpIbPPHn8wL8Y?purpose=inline)

A simple PyTorch model:

```python
import torch
import torch.nn as nn


class SimpleModel(nn.Module):
    def __init__(self):
        super().__init__()
        self.network = nn.Sequential(
            nn.Linear(10, 64),
            nn.ReLU(),
            nn.Linear(64, 32),
            nn.ReLU(),
            nn.Linear(32, 1),
        )

    def forward(self, x):
        return self.network(x)
```

`nn.Module` is the base class for custom neural-network modules.

### **12.8.7 Loss functions**

Loss functions measure prediction error.

| Task                      | Common loss                   |
| ------------------------- | ----------------------------- |
| Regression                | MSELoss, L1Loss, SmoothL1Loss |
| Binary classification     | BCEWithLogitsLoss             |
| Multiclass classification | CrossEntropyLoss              |
| Distribution modelling    | KLDivLoss                     |

Example:

```python
import torch.nn as nn
loss_function = nn.MSELoss()
```

The choice of loss function must match the task and the model's output representation.

### **12.8.8 Optimizers**

Optimizers update model parameters using gradients.

Common options:

- SGD.
- Adam.
- AdamW.
- RMSprop.

Example:

```python
import torch.optim as optim

model = SimpleModel()
optimizer = optim.Adam(
    model.parameters(),
    lr=0.001,
)
```

The learning rate is an important hyperparameter. Too large a learning rate can prevent convergence; too small a rate can make training unnecessarily slow.

### **12.8.9 Dataset and DataLoader**

PyTorch provides abstractions for loading and batching data.

```python
from torch.utils.data import DataLoader, TensorDataset

features = torch.randn(1000, 10)
targets = torch.randn(1000, 1)

dataset = TensorDataset(features, targets)
loader = DataLoader(
    dataset,
    batch_size=32,
    shuffle=True,
)
```

`Dataset` represents data samples, while `DataLoader` provides batching, shuffling, and optional parallel loading.

### **12.8.10 Complete training loop**

```python
import torch
import torch.nn as nn
import torch.optim as optim
from torch.utils.data import DataLoader, TensorDataset

model = SimpleModel()

X = torch.randn(1000, 10)
y = torch.randn(1000, 1)

dataset = TensorDataset(X, y)
loader = DataLoader(
    dataset,
    batch_size=32,
    shuffle=True,
)

criterion = nn.MSELoss()
optimizer = optim.Adam(
    model.parameters(),
    lr=0.001,
)

epochs = 10

for epoch in range(epochs):
    model.train()
    total_loss = 0.0

    for batch_X, batch_y in loader:
        optimizer.zero_grad()
        predictions = model(batch_X)
        loss = criterion(predictions, batch_y)
        loss.backward()
        optimizer.step()
        total_loss += loss.item() * batch_X.size(0)

    avg_loss = total_loss / len(dataset)
    print(f"Epoch {epoch + 1}/{epochs} - Loss: {avg_loss:.4f}")
```

This is a demonstration of the training mechanics, not a meaningful predictive model because the targets are randomly generated.

The training loop follows a repeated process:

1. Set the model to training mode.
2. Retrieve a batch.
3. Clear old gradients.
4. Perform forward propagation.
5. Calculate the loss.
6. Perform backward propagation.
7. Update model parameters.
8. Aggregate and monitor training metrics.

### **12.8.11 Evaluation and inference**

```python
model.eval()
with torch.no_grad():
    predictions = model(X)
```

Important distinctions:

- `model.train()` activates training behavior for relevant layers.
- `model.eval()` activates evaluation behavior for relevant layers.
- `torch.no_grad()` disables gradient tracking.
- Evaluation mode and gradient disabling serve different purposes.

### **12.8.12 Saving and loading models**

Saving weights:

```python
torch.save(model.state_dict(),"model_weights.pth")
```

Loading weights:

```python
model = SimpleModel()
state = torch.load("model_weights.pth", map_location="cpu", weights_only=True)
model.load_state_dict(state)
model.eval()
```

Use trusted model artifacts, verify their provenance, and follow the installed PyTorch version's supported safe-loading behavior. Avoid unrestricted loading of untrusted serialized objects.

### **12.8.13 Deep-learning performance practices**

- Use appropriate tensor shapes and dtypes.
- Batch training data.
- Use accelerators when they improve end-to-end performance.
- Avoid unnecessary CPU/GPU transfers.
- Use mixed precision where supported and numerically appropriate.
- Profile input pipelines and GPU utilization.
- Monitor training and validation metrics.
- Save checkpoints.
- Control random seeds where reproducibility matters.
- Document data preprocessing and model configuration.

A fixed seed does not guarantee identical results across all hardware, library versions, algorithms, or execution environments.

### **12.8.14 PyTorch for reinforcement learning**

PyTorch is frequently used to implement neural-network components of reinforcement-learning algorithms.

Typical components:

- Environment: Gymnasium or a custom simulator.
- State: observation from the environment.
- Action: selected control input.
- Reward: feedback from the environment.
- Policy network: maps states to actions.
- Value network: estimates expected returns.
- Optimizer: updates model parameters.

Examples of algorithms that can be implemented using PyTorch include:

- Deep Q-Networks (DQN).
- Policy Gradient.
- Actor-Critic.
- Proximal Policy Optimization (PPO).
- Soft Actor-Critic (SAC).

For a smart-home energy-management environment, an agent could observe demand, PV generation, battery state-of-charge, and electricity prices, then choose battery charging or discharging actions.

## **12.9 OpenCV — Computer Vision and Image Processing**

### **12.9.1 What is OpenCV?**

**OpenCV**

OpenCV is an open-source computer vision library used for image processing, video processing, camera interfaces, geometric transformations, feature detection, and related visual computing tasks.

Official documentation: [OpenCV documentation](https://docs.opencv.org/)

Common applications:

- Image processing.
- Video analytics.
- Object detection pipelines.
- Optical character recognition preprocessing.
- Camera calibration.
- Industrial inspection.
- Robotics.
- Embedded vision systems.
- Medical and scientific image processing.

### **12.9.2 Image representation**

An image is commonly represented as a multidimensional array.

For an RGB image:

$[ \text{Shape}=(H,W,3) ]

Where:

- $(H)$: image height.
- $(W)$: image width.
- 3: red, green, and blue channels.

An 8-bit image usually stores pixel values from 0 to 255.

A grayscale image commonly has shape:

$[ (H,W) ]$

An image is therefore closely related to NumPy arrays.

### **12.9.3 Reading and displaying images**

```python
import cv2

image = cv2.imread("image.jpg")
if image is None:
    raise FileNotFoundError("Could not load image")

print(image.shape)

cv2.imshow("Image", image)
cv2.waitKey(0)
cv2.destroyAllWindows()
```

Important: OpenCV commonly reads color images in BGR order rather than RGB.

For interoperability with RGB-based libraries:

```python
rgb = cv2.cvtColor(image,cv2.COLOR_BGR2RGB)
```

### **12.9.4 Resizing and cropping**

```python
resized = cv2.resize(image,(640, 480))
```

Cropping can be performed using NumPy slicing:

```python
cropped = image[ 100:300, 100:400]
```

When resizing, consider whether the operation should preserve aspect ratio and which interpolation method is appropriate.

### **12.9.5 Image filtering**

Gaussian blur:

```python
blurred = cv2.GaussianBlur( image, (5, 5), 0)
```

Median filtering:

```python
median = cv2.medianBlur(image,5)
```

These filters are commonly used to reduce noise before later image-processing stages.

### **12.9.6 Thresholding**

Thresholding separates pixels according to intensity.

```python
import cv2

gray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)
_, binary = cv2.threshold(
    gray,
    127,
    255,
    cv2.THRESH_BINARY,
)
```

Adaptive thresholding can be useful when lighting is uneven.

### **12.9.7 Edge detection**

Canny edge detection:

```python
edges = cv2.Canny(gray,threshold1=100,    threshold2=200)
```

Edge detection helps identify boundaries and structural information in images.

### **12.9.8 Contour detection**

```python
import cv2

contours, hierarchy = cv2.findContours(
    binary,
    cv2.RETR_EXTERNAL,
    cv2.CHAIN_APPROX_SIMPLE,
)

output = image.copy()
cv2.drawContours(
    output,
    contours,
    -1,
    (0, 255, 0),
    2,
)
```

Contours can be used for:

- Shape analysis.
- Object boundary detection.
- Area measurement.
- Perimeter calculation.
- Basic object segmentation.

### **12.9.9 Morphological operations**

Morphological operations process shapes in binary images.

Common operations:

- Erosion.
- Dilation.
- Opening.
- Closing.

```python
import cv2
import numpy as np

kernel = np.ones((3, 3), np.uint8)

eroded = cv2.erode(binary, kernel)
dilated = cv2.dilate(binary, kernel)

opened = cv2.morphologyEx(
    binary,
    cv2.MORPH_OPEN,
    kernel,
)
closed = cv2.morphologyEx(
    binary,
    cv2.MORPH_CLOSE,
    kernel,
)
```

These operations are useful for removing small noise, connecting regions, and refining segmentation.

### **12.9.10 Video processing**

```python
import cv2

capture = cv2.VideoCapture(0)
if not capture.isOpened():
    raise RuntimeError("Camera unavailable")

try:
    while True:
        success, frame = capture.read()
        if not success:
            break

        gray = cv2.cvtColor(
            frame,
            cv2.COLOR_BGR2GRAY,
        )
        cv2.imshow("Camera", gray)

        if cv2.waitKey(1) & 0xFF == ord("q"):
            break
finally:
    capture.release()
    cv2.destroyAllWindows()
```

The number `0` typically selects a default camera, but available camera indices depend on the system.

For production video pipelines, consider:

- Frame rate.
- Resolution.
- Camera buffering.
- Processing latency.
- Dropped frames.
- Codec support.
- Memory use.
- Threading and synchronization.
- Camera device permissions.

### **12.9.11 OpenCV and PyTorch integration**

A common workflow:

```
Camera / Image
      |
      v
OpenCV
      |
      +-- Image acquisition
      +-- Resize
      +-- Color conversion
      +-- Normalization
      |
      v
NumPy Array
      |
      v
PyTorch Tensor
      |
      v
Neural Network
      |
      v
Prediction
```

Example conversion:

```python
import cv2
import torch

image = cv2.imread("image.jpg")
if image is None:
    raise FileNotFoundError("Could not load image")

image = cv2.cvtColor(image, cv2.COLOR_BGR2RGB)
image = cv2.resize(image, (224, 224))

tensor = torch.from_numpy(image).permute(2, 0, 1).float()
tensor = tensor.unsqueeze(0) / 255.0```

This produces a tensor with a batch dimension and channel-first layout, commonly used by image models.

Actual preprocessing must match the model's training pipeline, including input size, channel order, normalization, and expected data type.

## **12.10 Integrated workflows and architecture**

Understanding the individual tools is important, but their real value comes from integration.

### **12.10.1 Data analysis workflow**

```md
flowchart LR
    A[CSV / API / Database] --> B[Pandas]
    B --> C[Cleaning and Validation]
    C --> D[NumPy]
    C --> E[SciPy]
    C --> F[Matplotlib]
    D --> G[scikit-learn]
    E --> G
    F --> H[Analysis Report]
    G --> I[Evaluation]
    I --> J[Model Artifact]
```

Example application:

- Import transaction records using Pandas.
- Validate fields and identify missing records.
- Use NumPy for numerical transformations.
- Use SciPy for statistical analysis.
- Visualize transaction distributions using Matplotlib.
- Train an anomaly-detection model with scikit-learn.
- Evaluate the model using appropriate metrics.

### **12.10.2 HEMS and energy-management workflow**

```
+----------------------------------+
| PV / Smart Meter / Battery / Grid|
+----------------------------------+
                  |
                  v
+----------------------------------+
|         Data Collection          |
+----------------------------------+
                  |
                  v
+----------------------------------+
|       SQLite Edge Storage        |
+----------------------------------+
                  |
                  v
+----------------------------------+
|     Pandas Data Processing       |
+----------------------------------+
                  |
                  v
+----------------------------------+
|     NumPy Numerical Features     |
+----------------------------------+
                  |
                  v
+----------------------------------+
| SciPy Analysis and Optimization  |
+----------------------------------+
         /                \
        v                  v
+-------------------+   +------------------------------------+
|  Matplotlib       |   | PyTorch / scikit-learn             |
|  Visualization    |   | Forecasting / Control Policy       |
+-------------------+   +------------------------------------+
                                           |
                                           v
                        +------------------------------------+
                        |    Energy Management System        |
                        +------------------------------------+
                                           |
                                           v
                        +------------------------------------+
                        |  Battery / Load / Grid Control     |
                        +------------------------------------+
```

Example variables:

| Variable            | Meaning                       |
| ------------------- | ----------------------------- |
| `pv_power`          | Solar PV generation           |
| `load_power`        | Household demand              |
| `battery_soc`       | Battery state of charge       |
| `grid_import`       | Imported grid power           |
| `grid_export`       | Exported grid power           |
| `electricity_price` | Time-dependent energy price   |
| `control_action`    | Charging/discharging decision |

A basic power balance can be represented as:

$[ P\_{\text{PV}}+P\_{\text{grid}}+P\_{\text{battery}} = P\_{\text{load}}+P\_{\text{export}}+P\_{\text{loss}} ]$

The sign convention for battery power must be defined consistently.

### **12.10.3 Edge device and centralized architecture**

```
+-----------------------------------+        +-----------------------------------+
|            Edge Device            |        |         Central Platform          |
+-----------------------------------+        +-----------------------------------+
  |                                            ^                                 ^
  v                                            |                                 |
+-----------------------------------+          |  +------------------------------+ |
|              Sensors              |          |  |         API / MQTT           | |
+-----------------------------------+          |  +------------------------------+ |
  |                                            |                 |                 |
  v                                            |                 v                 |
+-----------------------------------+          |  +------------------------------+ |
|       Embedded Application        | -------->+  |          PostgreSQL          | |
+-----------------------------------+          |  +------------------------------+ |
  |                                            |                 |                 |
  v                                            |                 v                 |
+-----------------------------------+          |  +------------------------------+ |
|              SQLite               |          |  |          Analytics           | |
+-----------------------------------+          |  +------------------------------+ |
  |                                            |                 |                 |
  v                                            |                 v                 |
+-----------------------------------+          |  +------------------------------+ |
|         Local Processing          | -------->+  |          ML Services         | |
+-----------------------------------+          |  +------------------------------+ |
                                               |                 |                 |
                                               |                 v                 |
                                               |  +------------------------------+ |
                                               +->|          Dashboard           |-+
                                                  +------------------------------+
```

SQLite is appropriate for local buffering and device-level storage, while PostgreSQL can provide centralized multi-user data management.

The edge device should be able to continue essential operations during network outages when the application requires offline resilience.

### **12.10.4 Computer vision workflow**

```
+-----------------------------------+
|              Camera               |
+-----------------------------------+
                  |
                  v
+-----------------------------------+
|              OpenCV               |
+-----------------------------------+
                  |
                  v
+-----------------------------------+
|        Frame Preprocessing        |
+-----------------------------------+
                  |
                  v
+-----------------------------------+
|               NumPy               |
+-----------------------------------+
                  |
                  v
+-----------------------------------+
|              PyTorch              |
+-----------------------------------+
                  |
                  v
+-----------------------------------+
|    Classification / Detection     |
+-----------------------------------+
                  |
                  v
+-----------------------------------+
|         Application Logic         |
+-----------------------------------+
                  |
                  v
+-----------------------------------+
|     Storage / API / Dashboard     |
+-----------------------------------+
```

Possible applications:

- Visual inspection.
- Object detection.
- Traffic monitoring.
- Agricultural monitoring.
- Medical image analysis.
- Robotics perception.

## **12.11 MLOps and production considerations**

Machine-learning development does not end when a model achieves good validation accuracy.

A production ML system needs reliable data, repeatable training, controlled deployment, and ongoing monitoring.

### **12.11.1 Model lifecycle**

```
+-----------------------------------+
|          Data Collection          |
+-----------------------------------+
                  |
                  v
+-----------------------------------+
|          Data Validation          |
+-----------------------------------+
                  |
                  v
+-----------------------------------+
|         Dataset Versioning        |
+-----------------------------------+
                  |
                  v
+-----------------------------------+
|       Feature Engineering         |
+-----------------------------------+
                  |
                  v
+-----------------------------------+
|          Model Training           |
+-----------------------------------+
                  |
                  v
+-----------------------------------+
|            Evaluation             |
+-----------------------------------+
                  |
                  v
      /-----------------------\
     / Meets Acceptance      \
    /  Criteria?              \
   +---------------------------+
     |                     |
     | (No)                | (Yes)
     v                     v
+-------------------------+  +-------------------------+
|   Retraining / Review   |  |     Model Registry      |
+-------------------------+  +-------------------------+
                                         |
                                         v
                             +-------------------------+
                             |       Deployment        |
                             +-------------------------+
                                         |
                                         v
                             +-------------------------+
                             |        Inference        |
                             +-------------------------+
                                         |
                                         v
                             +-------------------------+
                             |       Monitoring        |
                             +-------------------------+
                                         |
                                         +-------> (to Retraining / Review)
```

### **12.11.2 Data quality**

Validate:

- Schema.
- Data types.
- Missing values.
- Duplicate records.
- Valid ranges.
- Outliers.
- Referential integrity.
- Time ordering.
- Source provenance.
- Data freshness.

A model trained on corrupted or biased data may produce unreliable predictions even if its implementation is technically correct.

### **12.11.3 Reproducibility**

Record:

- Dataset version.
- Source code version.
- Model architecture.
- Training parameters.
- Random seeds.
- Python and library versions.
- Hardware environment.
- Evaluation metrics.
- Training duration.
- Model artifact checksum.

A reproducible experiment should allow another engineer to understand how the result was produced and attempt to recreate it.

### **12.11.4 Data drift and concept drift**

**Data drift:** The statistical distribution of input features changes over time.

**Concept drift:** The relationship between inputs and target outcomes changes over time.

Examples:

- Merchant transaction patterns change seasonally.
- Household electricity consumption changes with weather.
- Sensor calibration changes.
- Customer behaviour changes.
- New transaction types appear.

Monitoring only infrastructure health is insufficient. Production ML systems also need data and prediction-quality monitoring.

### **12.11.5 Model monitoring**

Monitor:

- Prediction volume.
- Prediction latency.
- Error rates.
- Input feature distributions.
- Missing feature rates.
- Prediction distributions.
- Confidence or probability distributions.
- Model version.
- Ground-truth performance when labels become available.

For high-impact applications, define human review, escalation, and rollback procedures.

### **12.11.6 ML security**

| Threat                  | Description                                               | Mitigation                            |
| ----------------------- | --------------------------------------------------------- | ------------------------------------- |
| Data poisoning          | Malicious or corrupted training data                      | Data provenance and validation        |
| Model theft             | Unauthorized extraction of model behaviour or artifacts   | Access control and monitoring         |
| Adversarial inputs      | Inputs deliberately designed to mislead a model           | Robustness testing and input controls |
| Model supply-chain risk | Compromised libraries or pretrained models                | Dependency and artifact verification  |
| Data leakage            | Sensitive information exposed through datasets or outputs | Data minimization and access controls |
| Insecure model loading  | Untrusted serialized model artifacts                      | Trusted provenance and safe loading   |

A machine-learning prediction should never automatically be treated as ground truth.

## **12.12 Best practices and engineering checklist**

### **Data engineering**

- Define schemas and data contracts.
- Validate incoming data.
- Handle missing values according to business meaning.
- Preserve data provenance.
- Use appropriate storage formats.
- Document time zones and measurement units.
- Separate raw, cleaned, and derived datasets.

### **Numerical computing**

- Select appropriate array dtypes.
- Understand broadcasting and array shapes.
- Avoid unnecessary copies.
- Check for NaN and infinity.
- Understand floating-point precision.
- Profile performance before optimizing.

### **Machine learning**

- Separate training, validation, and test datasets.
- Prevent data leakage.
- Use appropriate metrics.
- Validate against realistic operating conditions.
- Version datasets and model artifacts.
- Document preprocessing and feature definitions.
- Monitor models after deployment.

### **Production engineering**

- Validate model inputs.
- Handle inference errors.
- Monitor latency and resource consumption.
- Protect sensitive training data.
- Verify model artifact integrity.
- Maintain rollback procedures.
- Document model limitations.
- Define human oversight where decisions are consequential.

## **12.13 Practical projects**

The following projects combine multiple technologies from this chapter.

**Project 1 — Payment Transaction Analytics**

Intermediate

- Pandas for reconciliation and aggregation.
- NumPy for numerical analysis.
- Matplotlib for dashboards and plots.
- scikit-learn for experimental anomaly detection.
- SQLite for local datasets.

*Deliverable:* Transaction analysis and anomaly investigation report.

[flow: Smartes Energiemanagement für Ihr Zuhause](https://images.openai.com/static-rsc-4/X45MqlHGhhaog1Q0ny6W4MZG8em_Qlu_PxK0FS5UiXFdKteardWzFfDe3BYne-QPjIIJOhFbIjjNUu-GmB253QNZZDEVsLZR6hmtnM8Xy1iR_OW_RVvnHOOuYwF--aiqVAw9dcbGAZMFyx0fB1qVi1DLCEh1Mm6Ril5cNBJ3w2Q?purpose=inline)

**Project 2 — Smart Home Energy Analysis**

Intermediate

- Pandas for time-series processing.
- NumPy for power and energy calculations.
- SciPy for optimization and signal processing.
- Matplotlib for PV, load, and battery analysis.
- PyTorch for forecasting experiments.

*Deliverable:* Energy analysis and forecasting application.

[Object Detection with YOLO and OpenCV: A Practical Guide | by AI_Pioneer | Medium](https://images.openai.com/static-rsc-4/geo0ilpIoQtT0d9B40hJ4-XnrgFsR6dtQ7T8JnQ_Lsqke3umoiefO-W8HX4D0tmmZhizeoYIh7tvxPEzIeOn3PP1ZaK54LDhPRbs9E1DHJ17WghfvAnFVtrFYnch58jQw6qNj3YvAkd29SDhIUxxeM55_XYtlhCa3Eu_iqr3SD4?purpose=inline)

**Project 3 — Computer Vision Application**

Advanced

- OpenCV for camera and image processing.
- NumPy for image arrays.
- PyTorch for neural-network inference.

*Deliverable:* An image classification or object-detection prototype.

[IoT Data Logger Devices – Real-Time GPS Monitoring & Alerts](https://images.openai.com/static-rsc-4/VgaQhi-mNyrDtjVtQwiZEnL8bptUoY8zIgbO75uB2fhSLYYLZUs0kbls11CyZISzl6-PlzmKMwMP0OYVZRAuGXSQqQwX7cH9VwCVH85kLxgaPoKiXspPXhbAaBCjrAD-K54qIM7pX2WajGpBFJKKJKxyQgzsYBfP2hw7Pk3qMQs?purpose=inline)

**Project 4 — Local IoT Data Logger**

Intermediate

- SQLite for local persistence.
- Python for ingestion and processing.
- Pandas for historical analysis.
- Matplotlib for sensor visualization.

*Deliverable:* An offline-capable sensor data logger.

[Energy consumption forecast in peer to peer energy trading | Discover Applied Sciences | Springer Nature Link](https://images.openai.com/static-rsc-4/LJAlafs87UlGGa5h2PHeJzCEKZBmlSKBb3kvfhoTtTghidour847nQJYvunbTk6kHFdcSJ45bFzx7HQRfGIgemvpu5D8B8o-k5QZ0cgVyhN-2vP9m4QUdSGyk1bhsbW2BPmg-UsQBRrE5RghnpPKGM3vI9Y96mcyily4q20j-SA?purpose=inline)

**Project 5 — Time-Series Research**

Advanced

- Pandas for temporal data preparation.
- NumPy and SciPy for numerical processing.
- Matplotlib for diagnostics.
- scikit-learn for baseline models.
- PyTorch for neural forecasting experiments.

*Deliverable:* A reproducible forecasting experiment with chronological validation.

## **12.14 Knowledge assessment**

Use these questions to assess your understanding before moving to the next chapter.

**Self-assessment**

0 / 10 answered

**1. What is the primary architectural difference between SQLite and PostgreSQL?**

SQLite is an embedded database; PostgreSQL is a client-server database system.

SQLite is a document database; PostgreSQL is relational.

SQLite requires a dedicated server; PostgreSQL does not.



**2. What is NumPy's primary data structure?**

DataFrame

ndarray

Series



**3. What does broadcasting allow in NumPy?**

Automatic GPU execution

Compatible operations between arrays of different shapes

Automatic conversion of all arrays to strings



**4. Which SciPy module provides numerical optimization?**

scipy.optimize

scipy.signal

scipy.sparse



**5. What is the main purpose of Pandas?**

Web server development

Structured data manipulation and analysis

Deep neural-network training



**6. What is a Matplotlib Figure?**

The complete drawing canvas

A database table

A machine-learning estimator



**7. What is data leakage?**

Data compression

Information from outside the valid training process contaminating model development or evaluation

Lossless database replication



**8. What does autograd provide in PyTorch?**

Automatic gradient computation

Automatic database indexing

Automatic image annotation



**9. What is OpenCV primarily used for?**

Computer vision and image processing

Relational database management

API schema generation



**10. Why use chronological validation for time-series forecasting?**

To increase the number of features

To avoid using future information to predict the past

To eliminate all missing values



Check answers

## **12.15 Quick reference**

| Requirement                                | Recommended technology |
| ------------------------------------------ | ---------------------- |
| Local relational storage                   | SQLite                 |
| Numerical arrays and computation           | NumPy                  |
| Optimization and scientific algorithms     | SciPy                  |
| Data cleaning and transformation           | Pandas                 |
| Statistical and scientific plotting        | Matplotlib             |
| Classical ML                               | scikit-learn           |
| Neural networks and deep learning          | PyTorch                |
| Image and video processing                 | OpenCV                 |
| Reinforcement-learning neural networks     | PyTorch                |
| Time-series data manipulation              | Pandas                 |
| Signal filtering and numerical integration | SciPy                  |

## **12.16 Official documentation and learning resources**

| Technology   | Reference                                                                          |
| ------------ | ---------------------------------------------------------------------------------- |
| SQLite       | [Official documentation](https://www.sqlite.org/docs.html)  |
| NumPy        | [Official documentation](https://numpy.org/doc/stable/)     |
| SciPy        | [Official documentation](https://docs.scipy.org/doc/scipy/) |
| Pandas       | [Official documentation](https://pandas.pydata.org/docs/)   |
| Matplotlib   | [Official documentation](https://matplotlib.org/stable/)    |
| scikit-learn | [Official documentation](https://scikit-learn.org/stable/)  |
| PyTorch      | [Official documentation](https://pytorch.org/docs/stable/)  |
| OpenCV       | [Official documentation](https://docs.opencv.org/)          |

## **12.17 Chapter completion checklist**


Understand SQLite architecture, transactions, indexes, and WAL

Understand NumPy arrays, dtypes, broadcasting, and vectorization

Understand SciPy optimization, statistics, integration, and signal processing

Use Pandas for cleaning, filtering, aggregation, merging, and time-series

Create and interpret Matplotlib visualizations

Build scikit-learn pipelines and evaluate classical ML models

Understand PyTorch tensors, autograd, neural networks, and training loops

Understand OpenCV image and video processing

Integrate the tools into an end-to-end data workflow

Understand model validation, data leakage, MLOps, and ML security

