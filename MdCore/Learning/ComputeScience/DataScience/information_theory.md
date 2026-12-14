# **Volume I — Data Science**

## **Chapter 06 — Information Theory and Uncertainty**

Information theory is the mathematical study of information, uncertainty, communication, and the limits of data representation.

Originally developed to understand communication systems, it has become fundamental to data science, machine learning, artificial intelligence, compression, cryptography, neuroscience, and statistical inference.

Its central question is:

**How much information does an observation provide, how can information be represented efficiently, and how reliably can it be transmitted?**

### **06.01 — Origins and Foundations of Information Theory**

Information theory emerged primarily through the work of **Claude Shannon**, whose 1948 paper *A Mathematical Theory of Communication* established a mathematical framework for quantifying information.

Before Shannon, communication engineering focused heavily on physical signals, transmission channels, electrical noise, and bandwidth. Shannon introduced a framework that separated the meaning of a message from the information required to represent and transmit it.

#### **Historical foundations**

Important intellectual influences include:

- Probability theory: Quantifying uncertainty and random events.
- Statistics: Understanding observations and distributions.
- Boolean algebra: Mathematical representation of binary states.
- Communication engineering: Signal transmission and channel behavior.
- Coding theory: Efficient and reliable representation of information.

Other important contributors include:

- Claude Shannon — Information theory.
- Norbert Wiener — Cybernetics and communication.
- Ralph Hartley — Early quantitative measures of information.
- Andrey Kolmogorov — Algorithmic complexity foundations.
- Robert Fano — Information theory and coding.
- David Huffman — Optimal prefix coding.
- Richard Hamming — Error-detecting and error-correcting codes.

#### **The communication model**

[Happy Birthday, Claude Shannon | COMSOL Blog](https://images.openai.com/static-rsc-4/7bkv_tQl-iMIQanUyzR43cmCPf9eCAVwVDGVAfhOiIIKNFQTooQl4jozLzDS4bpus-7oaSr-kQAXXQRJ4Cmh_fS91BckHCf4F_If_3KMrAcPzy6kVltWqVKWdZUCCQQfMYH_jkNY0TjVM6ooLa80i_GL9IsD8WoXZIt76NSDRAU?purpose=inline)

[comsol.com](https://www.comsol.com/blogs/happy-birthday-claude-shannon?utm_source=chatgpt.com)

A classical communication system contains:

1. Information source — Generates a message.
2. Transmitter — Encodes the message.
3. Channel — Carries the encoded signal.
4. Noise source — Introduces interference.
5. Receiver — Decodes the signal.
6. Destination — Receives the reconstructed message.

For example, a POS terminal sends an authorization request to a payment switch. The request is encoded into a protocol message, transmitted through a network, and interpreted by the receiving system.

Information theory helps analyze the efficiency and reliability of such communication.

#### **Three important perspectives**

| Perspective   | Main question                                    |
| ------------- | ------------------------------------------------ |
| Information   | How much uncertainty does an observation remove? |
| Compression   | How efficiently can information be represented?  |
| Communication | How reliably can information be transmitted?     |

Information theory does not determine whether a message is meaningful or true. It quantifies information-related properties independently of semantic meaning.

### **06.02 — Information, Uncertainty, and Surprise**

Information can be understood as the reduction of uncertainty resulting from observing an event.

An unexpected event generally provides more information than an event that was already highly predictable.

#### **A. Information content**

The information content, or self-information, of an event \\(x\\) is:

\\[ I(x)=-\log_2 P(x) \\]

Where:

- \\(P(x)\\): Probability of the event.
- \\(I(x)\\): Information content measured in bits.

Examples:

| Event probability | Information content |
| ----------------- | ------------------- |
| 1                 | 0 bits              |
| 0.5               | 1 bit               |
| 0.25              | 2 bits              |
| 0.125             | 3 bits              |
| 0.01              | 6.64 bits           |

An event with probability 1 provides no new information because it is certain.

An event with probability 0.01 provides approximately 6.64 bits of information when it occurs.

#### **B. Surprise**

Surprise is closely related to information content.

\\[ Surprise(x)=-\log P(x) \\]

A rare observation produces greater surprise than a common observation.

Applications include:

- Fraud detection.
- Anomaly detection.
- Intrusion detection.
- Unusual network traffic identification.
- Scientific outlier analysis.

#### **C. Information and probability**

Information content has three important properties:

1. More probable events carry less information.
2. Less probable events carry more information.
3. Independent events have additive information content.

For independent events \\(X\\) and \\(Y\\):

\\[ I(X,Y)=I(X)+I(Y) \\]

This additive property motivates the logarithmic definition.

#### **D. Units of information**

- Bit: Logarithm base 2.
- Nat: Natural logarithm, base \\(e\\).
- Hartley: Logarithm base 10.

Most computing and communication applications use bits.

### **06.03 — Shannon Entropy**

Entropy measures the average uncertainty of a random variable.

It is one of the most fundamental concepts in information theory.

For a discrete random variable \\(X\\):

\\[ H(X)=-\sum\_{i=1}^{n}P(x_i)\log_2P(x_i) \\]

Where \\(P(x_i)\\) represents the probability of outcome \\(x_i\\).

#### **A. Binary entropy**

For a binary random variable with probability \\(p\\) of success:

\\[ H(X)=-p\log_2p-(1-p)\log_2(1-p) \\]

Consider two systems:

**System A:** A transaction succeeds with probability 0.5.

\\[ H(X)=1\text{ bit} \\]

**System B:** A transaction succeeds with probability 0.99.

\\[ H(X)\approx0.081\text{ bits} \\]

System A has greater uncertainty because its outcomes are less predictable.

#### **B. Entropy properties**

- Entropy is non-negative.
- A certain outcome has zero entropy.
- Entropy increases as outcomes become more evenly distributed.
- For \\(n\\) equally probable outcomes, maximum entropy is:

\\[ H(X)=\log_2n \\]

\- Entropy depends on the probability distribution, not the numerical values assigned to outcomes.

#### **C. Entropy and data science**

Entropy is used in:

- Decision tree splitting.
- Classification uncertainty.
- Feature selection.
- Language modeling.
- Probabilistic prediction.
- Anomaly detection.
- Bayesian modeling.

#### **D. Entropy and model confidence**

A classifier might produce:

\\[ P=[0.98,0.01,0.01] \\]

This represents a highly concentrated prediction.

Another classifier might produce:

\\[ P=[0.34,0.33,0.33] \\]

This represents a much more uncertain prediction.

Entropy provides a mathematical way to compare these distributions.

**Important:** Low predictive entropy does not necessarily mean a prediction is correct. A model can be confidently wrong.

### **06.04 — Joint and Conditional Entropy**

When multiple random variables are involved, entropy can describe uncertainty about their combined outcomes or the remaining uncertainty after observing one variable.

#### **A. Joint entropy**

Joint entropy measures the uncertainty associated with two random variables together.

\\[ H(X,Y)= -\sum_x\sum_y P(x,y)\log_2P(x,y) \\]

It describes the information needed to represent the combined outcomes of \\(X\\) and \\(Y\\).

#### **B. Conditional entropy**

Conditional entropy measures the remaining uncertainty in one variable after observing another.

\\[ H(Y|X)= -\sum_x\sum_y P(x,y)\log_2P(y|x) \\]

For example:

- \\(X\\): Transaction amount category.
- \\(Y\\): Fraud status.

If transaction amount provides useful information about fraud status, observing \\(X\\) may reduce uncertainty about \\(Y\\).

#### **C. Chain rule of entropy**

A fundamental identity is:

\\[ H(X,Y)=H(X)+H(Y|X) \\]

It states that the total information required to describe two variables equals:

- The information required to describe the first variable.
- The additional information required to describe the second after knowing the first.

#### **D. Conditional entropy properties**

\\[ H(Y|X)\leq H(Y) \\]

On average, knowing another variable cannot increase uncertainty about the target in the standard Shannon entropy framework.

Equality occurs when the variables are independent.

**Applications**

- Feature relationships.
- Bayesian networks.
- Language modeling.
- Sensor fusion.
- Multivariate prediction.
- Information-based feature selection.

### **06.05 — Mutual Information**

Mutual information measures how much information one random variable provides about another.

It quantifies statistical dependence, including relationships that are not necessarily linear.

\\[ I(X;Y)=H(X)-H(X|Y) \\]

An equivalent expression is:

\\[ I(X;Y)=H(X)+H(Y)-H(X,Y) \\]

It can also be expressed using probability distributions:

\\[ I(X;Y)= \sum\_{x,y} P(x,y) \log_2 \frac{P(x,y)}{P(x)P(y)} \\]

#### **A. Interpretation**

- \\(I(X;Y)=0\\): The variables are independent.
- Larger mutual information: Greater statistical dependence.
- \\(I(X;Y)=H(Y)\\): Knowing \\(X\\) completely determines \\(Y\\), for discrete variables.

#### **B. Example: Fraud detection**

Consider these features:

- Transaction amount.
- Transaction location.
- Time of transaction.
- Device identifier.
- Fraud status.

Mutual information can help identify which features provide information about fraud status.

A feature with higher mutual information may be useful for prediction, although usefulness also depends on data quality, redundancy, leakage, and generalization.

#### **C. Mutual information versus correlation**

| Correlation                                                | Mutual information                                  |
| ---------------------------------------------------------- | --------------------------------------------------- |
| Measures linear association when using Pearson correlation | Measures general statistical dependence             |
| Range: -1 to +1                                            | Non-negative                                        |
| Zero means no linear correlation                           | Zero means independence                             |
| Sensitive to linear scaling in its numerical value         | Invariant under suitable invertible transformations |
| Simple to interpret                                        | More general but harder to estimate                 |

A nonlinear relationship may have zero Pearson correlation but positive mutual information.

#### **D. Applications**

- Feature selection.
- Representation learning.
- Clustering.
- Neural networks.
- Information retrieval.
- Statistical dependence analysis.
- Causal discovery methods, with additional assumptions.

### **06.06 — KL Divergence and Cross-Entropy**

These concepts measure differences between probability distributions and are central to modern machine learning.

#### **A. Kullback–Leibler divergence**

KL divergence measures how one probability distribution differs from another.

For discrete distributions \\(P\\) and \\(Q\\):

\\[ D\_{KL}(P\parallel Q)= \sum_xP(x)\log_2 \frac{P(x)}{Q(x)} \\]

Interpretation:

- \\(P\\): Reference or true distribution.
- \\(Q\\): Approximation or modeled distribution.

KL divergence is non-negative:

\\[ D\_{KL}(P\parallel Q)\geq0 \\]

It is zero when the distributions are identical, subject to the usual support conditions.

**Important properties:**

- KL divergence is asymmetric.
- It is not a true metric.
- It does not generally satisfy the triangle inequality.
- If \\(Q(x)=0\\) where \\(P(x)>0\\), the divergence is infinite.

For continuous distributions, the summation is replaced by integration.

#### **B. Cross-entropy**

Cross-entropy measures the expected coding cost when observations follow distribution \\(P\\), but are encoded using distribution \\(Q\\).

\\[ H(P,Q)=-\sum_xP(x)\log Q(x) \\]

The relationship between cross-entropy, entropy, and KL divergence is:

\\[ H(P,Q)=H(P)+D\_{KL}(P\parallel Q) \\]

This is particularly important in machine learning.

Minimizing cross-entropy with respect to \\(Q\\) is equivalent to minimizing KL divergence from \\(P\\) to \\(Q\\), when \\(P\\) is fixed.

#### **C. Binary cross-entropy**

For binary classification:

\\[ L= -[y\log(\hat y)+(1-y)\log(1-\hat y)] \\]

Where:

- \\(y\\): Actual binary label.
- \\(\hat y\\): Predicted probability.

The loss penalizes incorrect and overconfident predictions.

#### **D. Categorical cross-entropy**

For multiclass classification:

\\[ L=-\sum\_{i=1}^{C}y_i\log(\hat y_i) \\]

Where \\(C\\) is the number of classes.

This is widely used for training neural networks.

#### **E. Practical applications**

- Neural-network training.
- Language-model optimization.
- Probabilistic classification.
- Variational inference.
- Distribution matching.
- Generative modeling.
- Bayesian approximation.

**Important distinction:** Cross-entropy is commonly used as a training loss, but a low training loss does not guarantee good calibration or performance on unseen data.

## **Chapter 06 — Progress**

**Information Theory and Uncertainty**

# **6 / 16**

37.5% completed

Completed: 06.01–06.06

**Next sections:**

7. Jensen–Shannon Divergence
8. Information Gain and Decision Trees
9. Coding Theory and Data Compression
10. Lossless and Lossy Compression
11. Source Coding and Channel Capacity
12. Error Detection and Correction

These sections will connect information-theoretic mathematics to practical machine learning, data representation, and reliable digital communication.

# **Volume I — Data Science**

## **Chapter 06 — Information Theory and Uncertainty (Continued)**

### **06.07 — Jensen–Shannon Divergence**

Jensen–Shannon divergence (JSD) measures the similarity or difference between two probability distributions. It is derived from KL divergence but addresses some of its limitations.

Unlike KL divergence, JSD is symmetric and bounded when using a fixed logarithm base.

#### **A. Mathematical definition**

For probability distributions \\(P\\) and \\(Q\\), define their average distribution:

\\[ M=\frac{1}{2}(P+Q) \\]

Then:

\\[ JSD(P\parallel Q)= \frac{1}{2}D\_{KL}(P\parallel M) + \frac{1}{2}D\_{KL}(Q\parallel M) \\]

Using base-2 logarithms:

\\[ 0\leq JSD(P\parallel Q)\leq1 \\]

The upper bound applies to distributions with disjoint supports.

#### **B. Properties**

- Symmetric: \\(JSD(P,Q)=JSD(Q,P)\\).
- Non-negative.
- Zero when the distributions are identical.
- Bounded when using a fixed logarithm base.
- More stable than KL divergence when comparing distributions with limited overlapping support.

The square root of Jensen–Shannon divergence is a metric.

#### **C. Applications**

- Comparing probability distributions.
- Evaluating generative models.
- Measuring dataset distribution shifts.
- Comparing language-model outputs.
- Clustering probability distributions.
- Detecting changes in operational systems.

**Practical example:** A payment fraud model may produce one fraud-score distribution during training and another during live operation. JSD can help quantify the difference between these distributions.

### **06.08 — Information Gain and Decision Trees**

Information gain measures how much uncertainty is reduced when a dataset is divided according to a feature.

It is a fundamental concept in information-based decision-tree algorithms.

#### **A. Entropy before splitting**

Suppose a dataset contains two classes:

- Legitimate transactions.
- Fraudulent transactions.

The initial entropy is:

\\[ H(Y)=-\sum_iP(y_i)\log_2P(y_i) \\]

If both classes are equally represented:

\\[ H(Y)=1\text{ bit} \\]

#### **B. Entropy after splitting**

A feature divides the dataset into subsets.

The weighted conditional entropy is:

\\[ H(Y|X)= \sum_xP(x)H(Y|X=x) \\]

#### **C. Information gain**

\\[ IG(Y,X)=H(Y)-H(Y|X) \\]

A feature producing greater uncertainty reduction has higher information gain.

#### **D. Decision-tree construction**

[Understanding Decision Trees for Classification in Python - KDnuggets](https://images.openai.com/static-rsc-4/nX8tokllgiFekk24vKyU8uCvm6ZXGz4WmcOn9sSqHPnMFYI9r7T9-A8YpBFlxdzAHJSAGDKAodYC4pSg4LBJzERnwh_g8RCQRc8_Yo7xr_GcTbzPXr3g00L5VGciT30P-bUkb4big7mMSIExmzPFfpjZIJcaEBZi9tP2NBiv2jA?purpose=inline)

[kdnuggets.com](https://www.kdnuggets.com/2019/08/understanding-decision-trees-classification-python.html?utm_source=chatgpt.com)

A decision-tree algorithm generally:

1. Calculates the entropy of the target.
2. Evaluates candidate features.
3. Calculates the information gain for each feature.
4. Selects a splitting feature.
5. Repeats recursively.
6. Stops according to configured criteria.

#### **E. Important algorithms**

| Algorithm              | Splitting approach                        |
| ---------------------- | ----------------------------------------- |
| ID3                    | Information gain                          |
| C4.5                   | Gain ratio                                |
| CART                   | Commonly Gini impurity for classification |
| Random Forest          | Aggregates randomized decision trees      |
| Gradient Boosted Trees | Sequentially improves an ensemble         |

#### **F. Information gain limitations**

Information gain can favor features with many distinct values.

For example, a transaction identifier might divide every observation into a separate subset, producing an apparently useful split without meaningful predictive value.

C4.5 addresses this tendency through gain ratio.

Other important controls include:

- Maximum tree depth.
- Minimum samples per leaf.
- Minimum samples per split.
- Pruning.
- Cross-validation.

**Applications:** Fraud classification, credit-risk modeling, medical diagnosis, customer segmentation, and interpretable rule-based prediction.

### **06.09 — Coding Theory and Data Compression**

Coding theory studies how information can be represented as sequences of symbols, especially binary symbols, for efficient storage and communication.

It provides the mathematical foundation for compression and reliable digital communication.

#### **A. Basic concepts**

- Source: Produces information.
- Symbol: An individual element of a message.
- Alphabet: Set of possible symbols.
- Codeword: Binary or symbolic representation of a source symbol.
- Codebook: Collection of codewords.
- Code length: Number of symbols used to represent a codeword.

Example:

| Symbol | Codeword |
| ------ | -------- |
| A      | 00       |
| B      | 01       |
| C      | 10       |
| D      | 11       |

This is a fixed-length binary code.

#### **B. Fixed-length and variable-length coding**

Fixed-length coding assigns the same number of bits to every symbol.

Variable-length coding assigns shorter representations to more frequent symbols and longer representations to less frequent symbols.

For example:

| Symbol | Probability | Code length |
| ------ | ----------- | ----------- |
| A      | 0.50        | 1           |
| B      | 0.25        | 2           |
| C      | 0.125       | 3           |
| D      | 0.125       | 3           |

Expected code length:

\\[ L=\sum_iP(x_i)l_i \\]

\\[ L=0.5(1)+0.25(2)+0.125(3)+0.125(3) \\]

\\[ L=1.75\text{ bits/symbol} \\]

#### **C. Prefix codes**

A prefix code is a code in which no codeword is the prefix of another codeword.

This property permits unambiguous decoding without requiring explicit separators between codewords.

#### **D. Important coding algorithms**

- Huffman coding.
- Shannon–Fano coding.
- Arithmetic coding.
- Range coding.
- Lempel–Ziv (LZ) family.
- LZ77 and LZ78.
- LZW.

#### **E. Applications**

- File compression.
- Network protocols.
- Database storage.
- Image and video formats.
- Log compression.
- Efficient data transmission.

### **06.10 — Lossless and Lossy Compression**

Compression reduces the amount of data needed to represent information.

There are two fundamental approaches.

#### **A. Lossless compression**

Lossless compression allows the original data to be reconstructed exactly.

\\[ Decode(Encode(X))=X \\]

Examples:

- ZIP.
- GZIP.
- DEFLATE.
- PNG.
- FLAC.
- Zstandard (Zstd).

Common techniques include:

- Run-length encoding.
- Huffman coding.
- Dictionary-based compression.
- Lempel–Ziv algorithms.
- Arithmetic coding.

Applications:

- Source code.
- Financial transactions.
- Database records.
- Configuration files.
- Logs.
- Scientific datasets requiring exact recovery.

#### **B. Lossy compression**

Lossy compression removes or approximates information to achieve greater compression.

\\[ Decode(Encode(X))\approx X \\]

Examples:

- JPEG.
- WebP lossy.
- AV1.
- H.264.
- MP3.
- AAC.

Applications:

- Images.
- Audio.
- Video.
- Streaming media.
- Large-scale visual datasets.

#### **C. Compression metrics**

Compression ratio:

\\[ CR=\frac{\text{Original size}}{\text{Compressed size}} \\]

Percentage size reduction:

\\[ Reduction= \left(1-\frac{Compressed}{Original}\right)\times100 \\]

For lossy compression, quality metrics include:

- Mean Squared Error (MSE).
- Peak Signal-to-Noise Ratio (PSNR).
- Structural Similarity Index (SSIM).
- Perceptual quality metrics.

#### **D. Compression trade-offs**

| Factor                | Lossless         | Lossy                 |
| --------------------- | ---------------- | --------------------- |
| Exact reconstruction  | Yes              | No                    |
| Compression potential | Often lower      | Often higher          |
| Data integrity        | Preserved        | Information discarded |
| Typical applications  | Records and code | Media                 |
| Quality degradation   | None             | Possible              |

**Engineering principle:** Financial records, cryptographic material, and transaction messages generally require exact preservation. Lossy compression is appropriate only where controlled information loss is acceptable.

### **06.11 — Source Coding and Channel Capacity**

This section connects information theory to the mathematical limits of data representation and communication.

#### **A. Source coding theorem**

Shannon's source coding theorem establishes a fundamental limit on lossless compression.

For a discrete memoryless source with entropy \\(H(X)\\), the average code length per symbol for an appropriate uniquely decodable code cannot be smaller than the source entropy:

\\[ L\geq H(X) \\]

For suitably designed codes, the average length can approach this bound.

This means entropy provides a theoretical lower bound on the average number of bits needed to represent a source.

#### **B. Channel capacity**

Channel capacity is the maximum reliable information transmission rate of a communication channel under a specified channel model.

It is commonly expressed in bits per second.

For a discrete memoryless channel:

\\[ C=\max\_{P(X)}I(X;Y) \\]

Where:

- \\(X\\): Transmitted input.
- \\(Y\\): Received output.
- \\(I(X;Y)\\): Mutual information.

The maximization is over allowable input distributions.

#### **C. Shannon–Hartley theorem**

For an idealized band-limited channel with additive white Gaussian noise:

\\[ C=B\log_2\left(1+\frac{S}{N}\right) \\]

Where:

- \\(C\\): Channel capacity in bits/second.
- \\(B\\): Bandwidth in hertz.
- \\(S\\): Signal power.
- \\(N\\): Noise power.

The ratio \\(S/N\\) is the signal-to-noise ratio (SNR).

#### **D. Important implications**

- Greater bandwidth can increase channel capacity.
- Greater SNR can increase channel capacity.
- Noise limits reliable transmission.
- Increasing transmission rate beyond capacity prevents arbitrarily reliable communication.

#### **E. Practical applications**

- Wi-Fi and cellular network engineering.
- Fiber-optic communication.
- Satellite links.
- IoT connectivity.
- Network capacity planning.
- High-speed data transmission.

### **06.12 — Error Detection and Correction**

Digital communication is vulnerable to errors caused by noise, interference, hardware faults, and transmission failures.

Coding theory provides mechanisms to detect and, in some cases, correct these errors.

#### **A. Error detection**

Error detection identifies whether transmitted data has been corrupted.

Common techniques:

**1. Parity bit**

Adds a bit to make the number of ones even or odd.

It can detect certain errors but cannot reliably detect all multiple-bit errors.

**2. Checksum**

Computes a value from the data and verifies it at the receiver.

Used in networking and storage systems.

**3. Cyclic Redundancy Check (CRC)**

Uses polynomial arithmetic over binary data to detect common transmission errors.

CRC is widely used in:

- Ethernet frames.
- Storage devices.
- Communication protocols.
- Embedded systems.

CRC detects accidental corruption; it is not a cryptographic integrity mechanism.

#### **B. Error correction**

Error-correcting codes introduce redundancy that allows a receiver to recover corrupted information under specified conditions.

Important families include:

- Hamming codes.
- Reed–Solomon codes.
- BCH codes.
- Convolutional codes.
- Turbo codes.
- LDPC codes.
- Polar codes.

#### **C. Hamming distance**

Hamming distance counts the number of bit positions in which two equal-length binary strings differ.

Example:

```
101101
100001
```

Their Hamming distance is 2.

For a code with minimum Hamming distance \\(d\_{\min}\\):

- It can detect up to \\(d\_{\min}-1\\) bit errors.
- It can correct up to:

\\[ t=\left\lfloor\frac{d\_{\min}-1}{2}\right\rfloor \\]

bit errors.

#### **D. Forward error correction and retransmission**

| Technique  | Principle                                    |
| ---------- | -------------------------------------------- |
| FEC        | Correct errors using redundant information   |
| ARQ        | Request retransmission after detected errors |
| Hybrid ARQ | Combines FEC and retransmission              |

#### **E. Applications**

- Wireless communication.
- Satellite communication.
- Storage systems.
- Data-center networks.
- Embedded communication buses.
- Deep-space communication.
- Cellular networks.

## **Chapter 06 — Progress**

**Information Theory and Uncertainty**

# **12 / 16**

75% completed

Completed: 06.01–06.12

### **Next — Final sections**

13. Information Theory in Machine Learning
14. Information Bottleneck and Representation Learning
15. Information Theory in Communications and Cryptography
16. Modern Research: Neural Compression, Information Geometry, and Information-Theoretic Learning

These final sections connect classical information theory with deep learning, modern communication systems, and contemporary AI research.

# **Volume I — Data Science**

## **Chapter 06 — Information Theory and Uncertainty (Final Sections)**

### **06.13 — Information Theory in Machine Learning**

Information theory provides mathematical tools for understanding learning, prediction, uncertainty, feature relevance, and model optimization.

Machine learning models learn statistical relationships from observations. Information theory helps quantify how much useful information those observations contain and how effectively a model captures it.

#### **A. Entropy-based learning**

Entropy measures uncertainty in a target variable.

For classification:

\\[ H(Y)=-\sum\_{i=1}^{C}P(y_i)\log P(y_i) \\]

A classifier attempts to produce a predictive distribution that assigns high probability to the correct class.

Entropy can also measure uncertainty in model predictions.

#### **B. Cross-entropy loss**

Cross-entropy is widely used to train classification models.

\\[ L=-\sum\_{i=1}^{C}y_i\log(\hat y_i) \\]

It penalizes predictions that assign insufficient probability to the correct class.

Applications:

- Logistic regression.
- Neural-network classification.
- Transformer training.
- Language modeling.
- Multiclass prediction.

#### **C. Information-based feature selection**

Mutual information can rank features according to their statistical relationship with the target.

\\[ I(X;Y)=H(Y)-H(Y|X) \\]

For example, a fraud detection model might evaluate transaction amount, merchant category, transaction time, and device characteristics.

However, selecting features independently by mutual information can overlook redundancy between features.

More advanced approaches include:

- Mutual Information Maximization.
- Minimum Redundancy Maximum Relevance (mRMR).
- Conditional mutual information.
- Joint mutual information selection.

#### **D. Information theory in deep learning**

Important applications include:

- Entropy regularization.
- Representation learning.
- Contrastive learning.
- Variational inference.
- Latent-variable models.
- Generative modeling.
- Knowledge distillation.

#### **E. Information-theoretic regularization**

A regularization term can encourage a model to have desired information properties.

For example:

\\[ L\_{total}=L\_{task}+\lambda R \\]

Where:

- \\(L\_{task}\\): Main prediction loss.
- \\(R\\): Regularization term.
- \\(\lambda\\): Regularization strength.

Depending on the architecture, \\(R\\) may involve entropy, KL divergence, or mutual information.

**Important:** Maximizing information is not always beneficial. Models can learn irrelevant details, noise, and sensitive information. Useful learning requires balancing predictive performance, generalization, robustness, and privacy.

### **06.14 — Information Bottleneck and Representation Learning**

The Information Bottleneck (IB) principle provides a theoretical framework for learning representations that preserve information relevant to a prediction task while discarding irrelevant input information.

It is especially interesting in deep learning, feature extraction, and compression of learned representations.

#### **A. Fundamental concept**

Consider three variables:

- \\(X\\): Input data.
- \\(Y\\): Target variable.
- \\(Z\\): Learned representation.

The objective is to construct \\(Z\\) that retains information about \\(Y\\) while limiting unnecessary information about \\(X\\).

The classical Information Bottleneck objective is:

\\[ \mathcal L\_{IB} = I(X;Z)-\beta I(Z;Y) \\]

Where:

- \\(I(X;Z)\\): Information retained from the input.
- \\(I(Z;Y)\\): Information retained about the target.
- \\(\beta\\): Trade-off parameter.

The objective balances compression and predictive relevance.

#### **B. Intuition**

Suppose a computer vision system identifies whether an image contains a vehicle.

The raw image contains:

- Vehicle shape.
- Color.
- Background.
- Lighting.
- Shadows.
- Camera noise.
- Irrelevant objects.

A useful representation should preserve vehicle-related information while reducing dependence on irrelevant visual details.

#### **C. Connection to representation learning**

Representation learning transforms raw input into meaningful internal features.

Examples:

| Domain          | Learned representation              |
| --------------- | ----------------------------------- |
| NLP             | Token and semantic embeddings       |
| Computer vision | Visual feature vectors              |
| Audio           | Acoustic representations            |
| Time-series     | Temporal latent states              |
| Graph learning  | Node and graph embeddings           |
| Robotics        | Environmental state representations |

#### **D. Variational Information Bottleneck**

Direct mutual-information calculations can be difficult.

Variational methods introduce approximate probability distributions to make optimization practical.

A common formulation uses an encoder:

\\[ q\_\phi(z|x) \\]

and a predictive model:

\\[ p\_\theta(y|z) \\]

The training objective can combine prediction loss and a KL-based compression penalty.

#### **E. Related methods**

- Variational Autoencoders (VAEs).
- Contrastive representation learning.
- Self-supervised learning.
- Disentangled representation learning.
- Predictive coding.
- Latent-variable models.

**Research consideration:** The Information Bottleneck is a useful theoretical lens, but its interpretation in deep neural networks remains an active research area. Claims that all neural networks universally optimize the classical bottleneck objective would be too strong.

### **06.15 — Information Theory in Communications and Cryptography**

Information theory has a major role in communication engineering and provides important foundations for understanding cryptographic security.

These are related but distinct fields.

#### **A. Communication systems**

Information theory helps determine how efficiently data can be transmitted through communication channels.

Important concepts include:

- Entropy.
- Source coding.
- Channel capacity.
- Signal-to-noise ratio.
- Error probability.
- Channel coding.
- Redundancy.
- Reliable transmission.

Applications include Ethernet, Wi-Fi, cellular networks, satellite communication, and IoT systems.

#### **B. Cryptographic uncertainty**

Cryptography uses mathematical constructions to protect information against unauthorized access.

Information-theoretic security examines security without relying solely on assumptions about computational limitations.

A classical concept is perfect secrecy.

For a message \\(M\\) and ciphertext \\(C\\):

\\[ I(M;C)=0 \\]

This means observing the ciphertext provides no information about the plaintext.

The one-time pad achieves perfect secrecy under strict requirements:

- The key is truly random.
- The key is at least as long as the message.
- The key remains secret.
- The key is never reused.

#### **C. Entropy in cryptographic systems**

Entropy is important for:

- Cryptographic key generation.
- Random-number generation.
- Nonce generation.
- Session-token generation.
- Key provisioning.
- Secure device initialization.

A distinction is necessary between statistical randomness and cryptographic unpredictability.

A sequence may appear statistically random but still be predictable by an attacker.

Cryptographic systems therefore require appropriate cryptographically secure random-number generators and secure entropy sources.

#### **D. Conditional min-entropy**

Shannon entropy describes average uncertainty. Cryptographic applications often need stronger measures of uncertainty.

Min-entropy is defined as:

\\[ H\_\infty(X)=-\log_2\left(\max_xP(x)\right) \\]

It measures uncertainty based on the most probable outcome.

Conditional min-entropy can represent uncertainty remaining when an attacker possesses side information.

#### **E. Applications in payment systems**

Information-theoretic concepts support the design and analysis of:

- PIN encryption systems.
- Secure key generation.
- Hardware Security Modules (HSMs).
- Terminal key provisioning.
- Secure communication.
- Authentication tokens.
- Secure boot and device identity.

**Important:** High entropy alone does not establish cryptographic security. Security also depends on algorithm selection, key management, implementation, side-channel resistance, access control, and protocol design.

### **06.16 — Modern Research: Neural Compression, Information Geometry, and Information-Theoretic Learning**

Modern information theory extends beyond classical communication systems into AI, scientific computing, and probabilistic learning.

Three particularly important research directions are neural compression, information geometry, and information-theoretic learning.

#### **A. Neural compression**

Neural compression uses learned models to encode and reconstruct data.

Traditional compression relies heavily on manually designed coding and statistical models.

Neural approaches learn representations that can exploit complex patterns in data.

Major areas include:

- Learned image compression.
- Learned video compression.
- Neural audio compression.
- Learned entropy models.
- Latent-space quantization.
- Rate-distortion optimization.

A central objective is the rate-distortion trade-off:

\\[ R(D)=\min\_{p(\hat x|x):E[d(X,\hat X)]\leq D} I(X;\hat X) \\]

Where:

- \\(R\\): Required information rate.
- \\(D\\): Maximum allowed distortion.
- \\(d(X,\hat X)\\): Distortion measure.

The objective is to minimize the information rate while respecting a reconstruction-quality constraint.

Applications include high-resolution imaging, video streaming, edge devices, and scientific data storage.

#### **B. Information geometry**

Information geometry studies probability distributions using concepts from differential geometry.

Instead of treating probability distributions merely as numerical objects, it treats them as points on a mathematical space called a statistical manifold.

Important concepts include:

- Statistical manifolds.
- Fisher information metric.
- Natural gradients.
- Geodesics.
- Statistical curvature.
- Divergence functions.

The Fisher information matrix is:

\\[ F(\theta)= E\left[ \nabla\_\theta\log p(X|\theta) \nabla\_\theta\log p(X|\theta)^T \right] \\]

It describes the sensitivity of a probability model to changes in its parameters.

#### **C. Natural gradient optimization**

Ordinary gradient descent uses the local parameter-space geometry.

Natural gradient methods account for the geometry of the underlying probability distributions.

Conceptually:

\\[ \widetilde{\nabla}\_\theta L = F(\theta)^{-1}\nabla\_\theta L \\]

Where \\(F(\theta)\\) is the Fisher information matrix.

This can produce more meaningful optimization steps for probabilistic models, although computing and approximating the Fisher matrix can be expensive.

Applications include:

- Bayesian learning.
- Neural-network optimization.
- Probabilistic modeling.
- Reinforcement learning.
- Variational inference.

#### **D. Information-theoretic learning**

Information-theoretic learning uses entropy, divergences, and related measures directly in learning objectives.

Examples include:

- Entropy minimization.
- Mutual-information maximization.
- Information-theoretic feature selection.
- Distribution alignment.
- Information-theoretic clustering.
- Robust representation learning.
- Uncertainty-aware learning.

#### **E. Emerging research directions**

| Research direction                   | Main objective                               |
| ------------------------------------ | -------------------------------------------- |
| Neural compression                   | Efficient learned data representation        |
| Information geometry                 | Geometry of probabilistic models             |
| Information Bottleneck               | Predictively useful compression              |
| Federated learning                   | Learning across distributed data             |
| Privacy-preserving learning          | Limiting sensitive information exposure      |
| Information-theoretic generalization | Understanding model generalization           |
| Multimodal information fusion        | Combining information across modalities      |
| Quantum information theory           | Information processing using quantum systems |

#### **F. Open research questions**

- How much information do deep neural networks retain about their training data?
- How can representation quality be measured reliably?
- What information is necessary for generalization?
- How can neural compression approach theoretical rate-distortion limits?
- How can information leakage be quantified in federated and distributed learning?
- How does information geometry improve optimization in large-scale models?
- How can information-theoretic methods improve trustworthy AI?

## **Chapter 06 — Practical Concept Map**

**Information theory connects five major engineering areas**

**Information Theory**

Quantifying information and uncertainty

**Machine Learning**

Entropy, cross-entropy, mutual information, representation learning

**Compression**

Source coding, Huffman, LZ, neural compression

**Communication**

Channel capacity, noise, error correction

**Cryptography**

Entropy sources, min-entropy, perfect secrecy

**Scientific and statistical modeling**

Uncertainty quantification, distribution comparison, information geometry, inference

## **Chapter 06 — Progress**

**Information Theory and Uncertainty**

# **16 / 16**

Chapter completed

All 16 sections completed.

## **Next — Chapter 07: Scientific Method and Research Design**

The next chapter moves from mathematical foundations into the systematic production of scientific knowledge.

It will cover:

1. Philosophy of scientific inquiry and research paradigms.
2. Research questions, objectives, and problem formulation.
3. Hypothesis development and theoretical frameworks.
4. Deductive, inductive, and abductive research.
5. Research methodologies: quantitative, qualitative, and mixed methods.
6. Experimental, observational, and computational research.
7. Variables, constructs, operationalization, and measurement.
8. Sampling methods and sample-size determination.
9. Experimental design and control groups.
10. Randomization, confounding, and bias.
11. Reproducibility and replicability.
12. Research validity and reliability.
13. Data provenance, documentation, and research integrity.
14. Literature reviews and systematic evidence synthesis.
15. Scientific computing, simulation, and computational experiments.
16. Modern research practices: open science, AI-assisted research, and autonomous scientific discovery.
