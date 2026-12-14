# **Volume I — Data Science**

# **Chapter 14 — Natural Language Processing and Language Models**

Natural Language Processing (NLP) is the branch of artificial intelligence concerned with enabling computers to process, analyze, interpret, and generate human language.

Language is one of humanity's most complex information systems. It carries meaning, intent, emotion, knowledge, culture, and context. Unlike structured numerical data, natural language is ambiguous, context-dependent, hierarchical, and constantly evolving.

NLP combines several disciplines:

- Linguistics: How human language is structured and used.
- Mathematics: Probability, statistics, linear algebra, and optimization.
- Computer science: Algorithms, data structures, and information retrieval.
- Machine learning: Learning patterns from language data.
- Deep learning: Learning contextual representations and generative models.
- Cognitive science: Language understanding, reasoning, and communication.
- Information theory: Measuring uncertainty and information in language.

The field has evolved from manually constructed linguistic rules to statistical language models, neural networks, transformers, and large language models (LLMs).

**Central question:** How can machines transform human language into useful representations, extract meaning, retrieve knowledge, and produce coherent responses?

## **14.01 — Linguistic Foundations and the Evolution of NLP**

### **A. What is human language?**

Human language is a structured communication system involving symbols, rules, meaning, and context.

A language system contains several interconnected levels:

| Level      | Subject                        | Example                |
| ---------- | ------------------------------ | ---------------------- |
| Phonetics  | Physical speech sounds         | Acoustic properties    |
| Phonology  | Sound systems                  | Sound patterns         |
| Morphology | Word formation                 | `un` + `happy`         |
| Syntax     | Sentence structure             | Subject–verb–object    |
| Semantics  | Literal meaning                | Meaning of a sentence  |
| Pragmatics | Meaning in context             | Implied requests       |
| Discourse  | Relationships across sentences | Conversation coherence |

Written-language NLP focuses heavily on morphology, syntax, semantics, pragmatics, and discourse. Speech and multimodal NLP also incorporate phonetics, phonology, and acoustic modeling.

### **B. Language as a hierarchical structure**

A sentence is not merely a sequence of independent words.

Consider:

> The engineer configured the payment terminal.

Its structure includes:

- Words: engineer, configured, payment, terminal.
- Phrase: the payment terminal.
- Grammatical relationship: engineer performs the action.
- Semantic relationship: configuration acts on a terminal.
- Context: the sentence may describe a technical operation.

A language system must model these relationships to interpret text reliably.

### **C. Linguistic ambiguity**

Natural language contains multiple forms of ambiguity.

**Lexical ambiguity:** A word has multiple meanings.

Example: *bank* can refer to a financial institution or a riverbank.

**Syntactic ambiguity:** A sentence has multiple possible grammatical structures.

Example: "I saw the man with the telescope."

**Semantic ambiguity:** A sentence permits multiple interpretations.

**Referential ambiguity:** It is unclear which entity a pronoun refers to.

**Pragmatic ambiguity:** Meaning depends on the situation or speaker's intention.

These ambiguities explain why simple word matching is insufficient for language understanding.

### **D. Evolution of NLP**

1. **Rule-based NLP**

   Handwritten grammars, dictionaries, symbolic rules, and expert knowledge.
2. **Statistical NLP**

   Probabilistic models, n-grams, Hidden Markov Models, and statistical machine translation.
3. **Classical machine-learning NLP**

   Feature engineering, TF-IDF, Naive Bayes, SVMs, and conditional random fields.
4. **Neural NLP**

   Word embeddings, recurrent networks, CNNs, LSTMs, and GRUs.
5. **Transformer NLP**

   Attention-based architectures, contextual embeddings, and large-scale pretraining.
6. **Foundation language models**

   Large pretrained models adapted for generation, reasoning, retrieval, translation, and interactive applications.

### **E. Major NLP tasks**

- Text classification.
- Sentiment analysis.
- Language identification.
- Named-entity recognition.
- Information extraction.
- Machine translation.
- Text summarization.
- Question answering.
- Semantic search.
- Dialogue systems.
- Speech recognition and synthesis.
- Text generation.

## **14.02 — Text Representation, Tokenization, and Normalization**

Computers operate on numerical representations. NLP therefore requires converting text into structured units and numerical values.

### **A. Text preprocessing pipeline**

A conventional pipeline may include:

1. Text collection.
2. Character encoding normalization.
3. Sentence segmentation.
4. Tokenization.
5. Normalization.
6. Optional stop-word removal.
7. Stemming or lemmatization.
8. Numerical representation.

Modern transformer systems often perform much of this through model-specific tokenizers rather than traditional preprocessing pipelines.

### **B. Character encoding**

Text must be represented consistently.

Important concepts:

- ASCII.
- Unicode.
- UTF-8.
- Unicode normalization.
- Grapheme clusters.
- Code points.
- Combining characters.

For multilingual NLP, Unicode support is essential. Two visually identical strings may have different underlying code-point sequences.

### **C. Tokenization**

Tokenization divides text into units called tokens.

Example:

```
Input:
Natural language processing is useful.

Word tokens:
["Natural", "language", "processing", "is", "useful", "."]
```

Common approaches:

| Method                  | Description                            |
| ----------------------- | -------------------------------------- |
| Whitespace tokenization | Splits on whitespace                   |
| Word tokenization       | Identifies word units                  |
| Character tokenization  | Uses individual characters             |
| Subword tokenization    | Splits words into smaller units        |
| Byte-level tokenization | Represents text through byte sequences |
| SentencePiece           | Learns tokenization directly from text |

### **D. Subword tokenization**

Subword tokenization balances vocabulary size and the ability to represent unfamiliar words.

Common algorithms include:

- Byte Pair Encoding (BPE).
- WordPiece.
- Unigram Language Model tokenization.
- SentencePiece.

For example, a rare word may be decomposed into familiar subword units instead of being treated as an unknown token.

### **E. Vocabulary**

A tokenizer maintains a vocabulary mapping tokens to integer IDs.

\\[ V=\\{t_1,t_2,\ldots,t_n\\} \\]

The tokenization process transforms text into:

\\[ Text\rightarrow[t_1,t_2,\ldots,t_m] \\]

The model then processes token IDs through an embedding layer.

Vocabulary design affects:

- Sequence length.
- Computational cost.
- Multilingual coverage.
- Rare-word handling.
- Model efficiency.

### **F. Text normalization**

Typical normalization operations include:

- Lowercasing.
- Whitespace normalization.
- Unicode normalization.
- Punctuation handling.
- HTML removal.
- URL normalization.
- Spelling correction.
- Number normalization.

Normalization must be task-specific. For example, removing punctuation can damage sentiment analysis, code processing, and legal-text interpretation.

### **G. Stemming and lemmatization**

**Stemming** removes affixes using heuristic rules.

Example:

```
connected → connect
connecting → connect
```

**Lemmatization** identifies the dictionary base form using linguistic information.

Example:

```
better → good
running → run
```

Lemmatization is generally more linguistically informed, while stemming is often faster.

### **H. Sentence segmentation**

Sentence segmentation identifies sentence boundaries.

Challenges include:

- Abbreviations.
- Decimal numbers.
- Initials.
- Quoted text.
- Multilingual punctuation.
- Informal messages.

### **I. Practical libraries**

- spaCy.
- NLTK.
- Hugging Face Tokenizers.
- SentencePiece.
- Stanza.
- Unicode and regular-expression libraries.

## **14.03 — Morphology, Syntax, Semantics, and Pragmatics**

Language understanding requires more than identifying words. NLP systems must model how words are formed, how sentences are structured, and how meaning emerges from context.

### **A. Morphology**

Morphology studies the internal structure of words.

Important concepts:

- Morpheme: Smallest meaningful linguistic unit.
- Root: Core lexical element.
- Prefix: Morpheme added at the beginning.
- Suffix: Morpheme added at the end.
- Inflection: Grammatical modification.
- Derivation: Creation of a new word or lexical category.

Example:

```
un + predict + able
```

Morphological analysis is especially important in languages with rich inflection and agglutination.

### **B. Part-of-Speech tagging**

Part-of-Speech (POS) tagging assigns grammatical categories to tokens.

Examples:

- Noun.
- Verb.
- Adjective.
- Adverb.
- Pronoun.
- Determiner.
- Preposition.
- Conjunction.

Example:

| Token      | POS        |
| ---------- | ---------- |
| The        | Determiner |
| engineer   | Noun       |
| configured | Verb       |
| terminal   | Noun       |

POS tagging can use rules, statistical models, or neural architectures.

### **C. Syntax**

Syntax describes how words combine into grammatical structures.

Two important approaches are:

**Constituency parsing:** Represents sentences as nested phrases.

**Dependency parsing:** Represents grammatical relationships between individual words.

Example:

```
Engineer → configured → terminal
```

Dependency relations can identify:

- Subject.
- Object.
- Modifier.
- Determiner.
- Auxiliary.
- Adverbial relationship.

### **D. Semantics**

Semantics concerns meaning.

Important NLP concepts include:

- Word sense disambiguation.
- Semantic roles.
- Semantic similarity.
- Entailment.
- Contradiction.
- Synonymy.
- Antonymy.
- Hyponymy.
- Hypernymy.

For example, "a terminal processes a payment" expresses a relationship between an agent, an action, and an object.

### **E. Semantic role labeling**

Semantic Role Labeling (SRL) identifies the roles played by sentence elements.

Typical roles:

- Agent: Who performs the action?
- Patient: What is affected?
- Instrument: What is used?
- Location: Where does it happen?
- Time: When does it happen?

This helps convert natural-language statements into structured representations.

### **F. Pragmatics**

Pragmatics interprets language in context.

Consider:

> Can you close the window?

Literally, this asks about someone's ability. Pragmatically, it is usually a request.

Pragmatic understanding requires:

- Speaker intention.
- Conversational context.
- Shared knowledge.
- Social conventions.
- Implicit meaning.
- Discourse history.

### **G. Discourse and coreference resolution**

Discourse analysis studies relationships across sentences.

Coreference resolution identifies expressions referring to the same entity.

Example:

> The engineer inspected the terminal. She then restarted it.

The system must resolve:

- She → engineer.
- It → terminal.

### **H. Why linguistic foundations matter**

These concepts support:

- Information extraction.
- Document understanding.
- Conversational AI.
- Legal and medical NLP.
- Multilingual processing.
- Question answering.
- Knowledge graph construction.

Modern transformers learn many linguistic patterns from data, but explicit linguistic analysis remains valuable for evaluation, interpretation, specialized applications, and low-resource languages.

## **14.04 — Statistical Language Modeling and N-Gram Models**

A language model estimates the probability of a sequence of tokens.

Given a sequence:

\\[ W=(w_1,w_2,\ldots,w_n) \\]

The language model estimates:

\\[ P(W)=P(w_1,w_2,\ldots,w_n) \\]

Using the chain rule:

\\[ P(W)= \prod\_{i=1}^{n} P(w_i\mid w_1,\ldots,w\_{i-1}) \\]

This is the fundamental probabilistic formulation of language modeling.

### **A. N-gram models**

An N-gram model approximates the probability of a token using a limited history.

**Unigram:**

\\[ P(w_i) \\]

**Bigram:**

\\[ P(w_i\mid w\_{i-1}) \\]

**Trigram:**

\\[ P(w_i\mid w\_{i-2},w\_{i-1}) \\]

More generally:

\\[ P(w_i\mid w_1,\ldots,w\_{i-1}) \approx P(w_i\mid w\_{i-n+1},\ldots,w\_{i-1}) \\]

### **B. Maximum likelihood estimation**

For a bigram:

\\[ P(w_i\mid w\_{i-1})= \frac{Count(w\_{i-1},w_i)} {Count(w\_{i-1})} \\]

This estimates probabilities from observed token frequencies.

### **C. The sparsity problem**

Many valid word sequences do not appear in the training corpus.

Their estimated probabilities become zero, which can make an entire sentence probability zero.

### **D. Smoothing**

Smoothing assigns nonzero probability to unseen events.

Methods include:

- Laplace smoothing.
- Add-k smoothing.
- Good-Turing estimation.
- Backoff.
- Interpolation.
- Kneser-Ney smoothing.

### **E. Backoff and interpolation**

Backoff uses shorter contexts when longer contexts are unavailable.

Interpolation combines multiple N-gram estimates:

\\[ P(w_i)= \lambda_1P_1(w_i)+ \lambda_2P_2(w_i)+ \lambda_3P_3(w_i) \\]

Where the weights sum to one.

### **F. Perplexity**

Perplexity measures how well a language model predicts a token sequence.

\\[ PP(W)= P(w_1,\ldots,w_N)^{-1/N} \\]

Lower perplexity generally indicates better predictive performance on the evaluated corpus, provided tokenization and evaluation conditions are comparable.

### **G. Limitations of N-gram models**

- Limited context.
- Sparse observations.
- Large storage requirements for high-order models.
- Weak semantic generalization.
- Difficulty modeling long-range dependencies.

N-gram models are historically important because they established probabilistic language modeling as a practical NLP framework. Neural language models later addressed many of their limitations.

## **14.05 — Vector-Space Models, TF-IDF, and Information Retrieval**

Before contextual neural models became dominant, much NLP relied on representing documents as numerical vectors.

These methods remain important in search engines, document classification, information retrieval, and hybrid RAG systems.

### **A. Bag-of-Words**

Bag-of-Words represents a document using word frequencies.

Example:

```
Document:
"payment terminal processes payment"

Vocabulary:
["payment", "terminal", "processes"]

Vector:
[2, 1, 1]
```

It ignores word order and most grammatical structure.

### **B. Document-term matrix**

A collection of documents can be represented as a matrix:

\\[ X\in\mathbb R^{N\times V} \\]

Where:

- \\(N\\): Number of documents.
- \\(V\\): Vocabulary size.
- \\(X\_{ij}\\): Frequency or weight of term \\(j\\) in document \\(i\\).

### **C. Term Frequency**

Term Frequency (TF) measures how often a term occurs in a document.

\\[ TF(t,d)=Count(t,d) \\]

A normalized version divides by document length.

### **D. Inverse Document Frequency**

IDF measures how rare a term is across the document collection.

A common form is:

\\[ IDF(t)= \log\left( \frac{N}{DF(t)} \right) \\]

Where \\(DF(t)\\) is the number of documents containing term \\(t\\).

### **E. TF-IDF**

\\[ TFIDF(t,d)=TF(t,d)\times IDF(t) \\]

Common words receive lower weights, while informative terms receive higher weights.

### **F. Cosine similarity**

For document vectors \\(A\\) and \\(B\\):

\\[ Cosine(A,B)= \frac{A\cdot B} {\\|A\\|\\|B\\|} \\]

This measures angular similarity between vectors.

### **G. Information retrieval**

Information Retrieval (IR) concerns finding relevant documents for a query.

A basic retrieval system:

1. Collects documents.
2. Normalizes and indexes text.
3. Processes a user query.
4. Retrieves matching documents.
5. Ranks results.
6. Presents relevant passages.

### **H. Ranking algorithms**

Important approaches include:

- TF-IDF ranking.
- BM25.
- Vector-space retrieval.
- Language-model-based retrieval.
- Learning-to-rank.
- Dense retrieval.
- Hybrid retrieval.

BM25 improves on simple term-frequency approaches by incorporating document length normalization and term-frequency saturation.

### **I. Sparse versus dense retrieval**

| Property       | Sparse retrieval            | Dense retrieval               |
| -------------- | --------------------------- | ----------------------------- |
| Representation | Sparse term vectors         | Dense embedding vectors       |
| Matching       | Lexical relevance           | Semantic similarity           |
| Strength       | Exact terms and identifiers | Conceptual similarity         |
| Weakness       | Vocabulary mismatch         | May miss exact identifiers    |
| Examples       | BM25, TF-IDF                | Bi-encoders, embedding models |

Hybrid retrieval combines lexical and semantic approaches.

### **J. Practical applications**

- Technical documentation search.
- Enterprise knowledge bases.
- Legal document retrieval.
- Academic literature search.
- Payment-system log investigation.
- Customer support search.

## **14.06 — Word Embeddings and Distributional Semantics**

Word embeddings represent words as dense numerical vectors that capture patterns of linguistic usage.

The central idea of distributional semantics is:

> Words occurring in similar contexts tend to have related meanings.

### **A. One-hot encoding limitation**

A vocabulary with \\(V\\) words represents each word using a vector of length \\(V\\).

Each vector contains one active position.

Problems:

- Very high dimensionality.
- Sparse representation.
- No natural similarity between words.
- No semantic structure.

### **B. Dense word embeddings**

An embedding maps a token to a lower-dimensional vector:

\\[ Embedding(w)\in\mathbb R^d \\]

For example, \\(d\\) might be 100, 300, or another learned dimension.

Words used in similar contexts may have nearby representations.

### **C. Word2Vec**

Word2Vec learns embeddings through a predictive objective.

Two architectures:

**Continuous Bag-of-Words (CBOW):**

Predicts a target word from surrounding context.

**Skip-gram:**

Predicts surrounding words from a target word.

### **D. GloVe**

Global Vectors (GloVe) learns word representations using global word co-occurrence statistics.

It combines local context information with global corpus statistics.

### **E. FastText**

FastText represents words using character n-grams.

This helps model:

- Morphologically rich languages.
- Rare words.
- Unseen word forms.
- Subword similarities.

### **F. Embedding geometry**

Word relationships can sometimes be reflected through vector operations.

A famous conceptual example is:

\\[ Vector(king)-Vector(man)+Vector(woman) \approx Vector(queen) \\]

This is an empirical property of certain embedding spaces, not a universal mathematical rule.

### **G. Static versus contextual embeddings**

| Property       | Static embeddings                | Contextual embeddings             |
| -------------- | -------------------------------- | --------------------------------- |
| Representation | One vector per word              | Representation depends on context |
| Polysemy       | Limited                          | Better handled                    |
| Context        | Mostly local training statistics | Sentence/document context         |
| Examples       | Word2Vec, GloVe, FastText        | ELMo, BERT, transformer encoders  |

For example, the word *bank* receives one static representation in Word2Vec, while a contextual model can generate different representations in financial and geographical contexts.

### **H. Sentence and document embeddings**

Embedding models can represent entire sentences or documents.

Applications:

- Semantic search.
- Clustering.
- Similarity detection.
- Duplicate detection.
- Retrieval-augmented generation.
- Recommendation systems.

### **I. Limitations**

Embedding spaces may encode:

- Social biases.
- Dataset-specific associations.
- Cultural imbalances.
- Frequency effects.
- Domain-specific distortions.

Embeddings should therefore be evaluated for both semantic performance and undesirable associations.

## **14.07 — Sequence Models for Language: RNN, LSTM, and GRU**

Language is sequential. The meaning of a token often depends on tokens that appeared earlier.

Sequence models process ordered data while attempting to preserve information about previous elements.

### **A. Recurrent Neural Networks**

A Recurrent Neural Network (RNN) maintains a hidden state that is updated as each token is processed.

\\[ h_t=f(W_xx_t+W_hh\_{t-1}+b) \\]

Where:

- \\(x_t\\): Input representation at time \\(t\\).
- \\(h_t\\): Hidden state.
- \\(W_x,W_h\\): Learned weight matrices.
- \\(f\\): Activation function.

The hidden state acts as a representation of the sequence observed so far.

### **B. RNN architectures**

**One-to-one:** Single input, single output.

**One-to-many:** One input, sequence output.

**Many-to-one:** Sequence input, single output.

**Many-to-many:** Sequence input, sequence output.

Applications include classification, sequence labeling, and language generation.

### **C. Backpropagation Through Time**

RNNs are trained using Backpropagation Through Time (BPTT).

The network is conceptually unfolded across sequence positions, and gradients are propagated through the recurrent computation.

This creates difficulties when sequences are long.

### **D. Vanishing and exploding gradients**

Repeated multiplication of derivatives can cause gradients to:

- Become extremely small: vanishing gradients.
- Become excessively large: exploding gradients.

Consequences include difficulty learning long-range dependencies and unstable optimization.

Common responses:

- Gradient clipping.
- Better initialization.
- Gated recurrent architectures.
- Normalization.
- Residual connections where appropriate.

### **E. Long Short-Term Memory**

Long Short-Term Memory (LSTM) networks introduce a cell state and gates.

The principal gates are:

- Forget gate.
- Input gate.
- Output gate.

They regulate information retention, modification, and exposure.

The cell state provides a mechanism for preserving information over longer sequences.

### **F. Gated Recurrent Units**

GRUs simplify the LSTM architecture using:

- Update gate.
- Reset gate.

They combine aspects of memory and hidden-state control with fewer parameters.

### **G. Bidirectional RNNs**

A bidirectional RNN processes a sequence in both forward and backward directions.

It is useful when the entire input sequence is available, such as document classification and named-entity recognition.

It is not directly suitable for strictly causal next-token generation because future tokens would not yet be available.

### **H. Sequence-to-sequence models**

Sequence-to-sequence (Seq2Seq) architectures map one sequence to another.

Typical components:

- Encoder.
- Intermediate representation.
- Decoder.

Applications:

- Machine translation.
- Text summarization.
- Conversational systems.
- Speech recognition.

Attention mechanisms were developed in part to overcome the limitations of compressing an entire input sequence into one fixed-size representation.

### **I. Historical significance**

RNNs, LSTMs, and GRUs established neural sequence modeling as a major NLP paradigm. They remain useful in some streaming, low-latency, and resource-constrained settings, although transformers dominate many large-scale language applications.

## **14.08 — Attention Mechanisms and Transformer-Based NLP**

Attention allows a model to determine which parts of an input sequence are most relevant when processing a particular token.

It became a foundational mechanism in modern NLP.

### **A. The attention problem**

In conventional sequence models, information must pass through recurrent hidden states.

Long sequences can make it difficult to preserve important information.

Attention provides direct connections between positions.

### **B. Query, Key, and Value**

Attention uses three representations:

- Query (Q): What information is being sought?
- Key (K): What information does a token represent?
- Value (V): What information does a token provide?

Scaled dot-product attention:

\\[ Attention(Q,K,V)= softmax\left( \frac{QK^T}{\sqrt{d_k}} \right)V \\]

The dot products determine attention scores, and softmax converts them into weights.

### **C. Self-attention**

Self-attention allows each token to interact with other tokens in the same sequence.

For example, in:

> The engineer restarted the terminal because it had frozen.

The representation of *it* can attend to *terminal* to help resolve the reference.

### **D. Multi-head attention**

Instead of using one attention operation, transformers use multiple attention heads.

\\[ MultiHead(Q,K,V)= Concat(head_1,\ldots,head_h)W^O \\]

Different heads can learn different relationships, such as positional, syntactic, or semantic patterns. These interpretations are not guaranteed to correspond neatly to human-defined linguistic categories.

### **E. Transformer architecture**

The original transformer architecture contains:

**Encoder**

- Self-attention.
- Feed-forward network.
- Residual connections.
- Layer normalization.

**Decoder**

- Masked self-attention.
- Encoder–decoder attention.
- Feed-forward network.
- Residual connections.
- Layer normalization.

### **F. Positional information**

Attention alone does not inherently encode token order.

Transformers therefore incorporate positional information.

Approaches include:

- Sinusoidal positional encoding.
- Learned positional embeddings.
- Relative position representations.
- Rotary Position Embeddings (RoPE).
- Other position-aware attention mechanisms.

### **G. Transformer architecture families**

| Architecture    | Structure              | Typical applications                       |
| --------------- | ---------------------- | ------------------------------------------ |
| Encoder-only    | Bidirectional encoder  | Classification, extraction, understanding  |
| Decoder-only    | Autoregressive decoder | Text generation, conversational models     |
| Encoder-decoder | Encoder plus decoder   | Translation, transformation, summarization |

### **H. Computational complexity**

Standard self-attention has approximately quadratic computational and memory scaling with sequence length:

\\[ O(n^2d) \\]

Where \\(n\\) is sequence length and \\(d\\) is hidden dimension, ignoring other architectural terms.

This motivates:

- FlashAttention-style optimized kernels.
- Sparse attention.
- Sliding-window attention.
- Linear-attention approximations.
- Memory-efficient attention.
- Sequence chunking.
- Context compression.

### **I. Why transformers changed NLP**

Transformers enabled:

- Large-scale parallel training.
- Effective contextual representations.
- Transfer learning.
- Long-range token interactions.
- Foundation-model pretraining.
- Scalable language generation.

They also became influential beyond NLP, including computer vision, audio, scientific computing, and multimodal learning.

## **14.09 — Pretrained Language Models: BERT, GPT, T5, and Related Families**

Pretrained language models learn general linguistic representations from large text corpora before being adapted to particular tasks.

This approach significantly reduces the need to train a separate language model from scratch for every application.

### **A. Transfer learning in NLP**

The general process:

1. Train a model on large-scale text.
2. Learn reusable language representations.
3. Adapt the model to downstream tasks.
4. Evaluate its behavior on the target domain.

### **B. BERT**

[知识分享](https://images.openai.com/static-rsc-4/MKQ5LOgTjTfPutlPpVwcxgs3ixHU4mx8gDFe8eG2kE8Ty_k1eR_-3kK1mn-bgtkRnXRk9cc1CKSkn-IsbiQ2gEAwNn5ztFdVDl1snroMfMJ7Kx3zWQY-OTQWZ_8nYR-PrS6zWI3wp5ToQ5bSouQG7wWnFbzYPikoGporJN7nm0o?purpose=inline)

**BERT**

Bidirectional Encoder Representations from Transformers.

BERT is an encoder-only transformer model.

Original training objectives included:

- Masked Language Modeling (MLM).
- Next Sentence Prediction (NSP), in the original BERT setup.

BERT is especially useful for language understanding tasks.

Applications:

- Classification.
- Named-entity recognition.
- Question answering.
- Semantic representation.
- Sentence-pair classification.

### **C. GPT**

["Comparing BERT, GPT, T5, and XLNet Architectures" | AI Tutorial | Next Electronics](https://images.openai.com/static-rsc-4/G5D1bfy2V-OtnemLTRqXNpI602RxPLoY4aa6jqgo4ou-BoK1A-1qbJjXw6z3LW7H3qIq6jHUAO1wAjY1QJ3duTOfd45ogKnvSqx6EkD5wrhU60aOk0wTKgjq51LAe-lspMUGFJQwXml323M30c_Syd5TvJZeyQyJeDawGhVQpjo?purpose=inline)

**GPT**

Generative Pretrained Transformer.

GPT-style models typically use decoder-only transformer architectures.

Their central training objective is autoregressive next-token prediction:

\\[ P(x_1,\ldots,x_n)= \prod\_{i=1}^{n}P(x_i\mid x_1,\ldots,x\_{i-1}) \\]

Applications:

- Text generation.
- Conversational AI.
- Code generation.
- Summarization.
- Question answering.
- Tool-using systems.

### **D. T5**

["Comparing BERT, GPT, T5, and XLNet Architectures" | AI Tutorial | Next Electronics](https://images.openai.com/static-rsc-4/WVcDkHFx0i3brEMmlP-4cZXQrVNAseZwYXnP9gMujR9EuVwDJ5lAcQZ1aA16O12P5muYpdWHOD3ZueRk9h6IXDeOBQG5WuzCA_Hl1rCZimTsDh4kpB7ctaSZr1wFzqvyQ3Rx_fWO6H_hmVuNxpCN9j7TgocwsQamNCFQyoLItC0?purpose=inline)

**T5**

Text-to-Text Transfer Transformer.

T5 uses an encoder-decoder architecture.

It frames multiple NLP tasks as text-to-text transformations.

Examples:

```
Translate English to French: Hello
Summarize: [document]
Classify sentiment: [review]
```

### **E. Related model families**

- RoBERTa: A refined BERT-style pretraining approach.
- ALBERT: Parameter-sharing and model-efficiency techniques.
- ELECTRA: Replaced-token detection pretraining.
- DeBERTa: Enhanced attention and positional modeling.
- XLNet: Permutation-based autoregressive pretraining.
- BART: Denoising encoder-decoder pretraining.
- FLAN-T5: Instruction-tuned T5 family.
- Llama: Decoder-only foundation-model family.
- Mistral: Decoder-only model family.
- Qwen: Multilingual and multimodal model family.

These families differ in architecture, training data, objectives, capabilities, licensing, and deployment requirements.

### **F. Choosing an architecture**

| Requirement           | Suitable starting point                          |
| --------------------- | ------------------------------------------------ |
| Text classification   | Encoder-only                                     |
| Entity extraction     | Encoder-only or generative model                 |
| Translation           | Encoder-decoder or multilingual generative model |
| Long-form generation  | Decoder-only                                     |
| Text transformation   | Encoder-decoder                                  |
| Semantic retrieval    | Embedding model                                  |
| Interactive assistant | Instruction-tuned generative model               |

Architecture selection should be driven by the task, constraints, evaluation results, and deployment environment.

## **14.10 — Language-Model Training, Pretraining, Fine-Tuning, and Alignment**

A language model is not created through architecture alone. Training data, optimization, objective design, and post-training procedures determine much of its behavior.

### **A. Pretraining**

Pretraining teaches a model general language patterns using large text collections.

Common objectives:

**Causal Language Modeling**

Predict the next token from previous tokens.

\\[ \mathcal L\_{CLM}= -\sum_t\log P(x_t\mid x\_{\<t}) \\]

**Masked Language Modeling**

Predict masked tokens using surrounding context.

\\[ \mathcal L\_{MLM}= -\sum\_{t\in M}\log P(x_t\mid x\_{\setminus M}) \\]

**Denoising objectives**

Reconstruct original text from corrupted input.

### **B. Training-data preparation**

High-quality pretraining requires:

- Data acquisition.
- Deduplication.
- Quality filtering.
- Language identification.
- Content classification.
- Personal-data and privacy review.
- Copyright and licensing review.
- Toxicity and harmful-content analysis.
- Data balancing.
- Tokenization.
- Training/validation separation.

Training-data quality can be as important as model architecture.

### **C. Fine-tuning**

Fine-tuning adapts a pretrained model to a narrower task or domain.

Common approaches:

- Full-parameter fine-tuning.
- Supervised fine-tuning.
- Domain-adaptive pretraining.
- Task-adaptive pretraining.
- Instruction tuning.

### **D. Parameter-efficient fine-tuning**

Parameter-Efficient Fine-Tuning (PEFT) adapts models without updating all parameters.

Important techniques:

- LoRA.
- QLoRA.
- Adapters.
- Prefix tuning.
- Prompt tuning.
- IA³.

LoRA introduces trainable low-rank updates to selected weight matrices:

\\[ W'=W+\Delta W \\]

\\[ \Delta W=BA \\]

Where \\(A\\) and \\(B\\) are low-rank trainable matrices.

### **E. Instruction tuning**

Instruction tuning trains a model on examples of instructions and appropriate responses.

It aims to improve the model's ability to follow natural-language requests.

### **F. Alignment**

Alignment attempts to make model behavior more consistent with intended human goals, preferences, and safety constraints.

Methods include:

- Supervised fine-tuning.
- Reinforcement Learning from Human Feedback (RLHF).
- Direct Preference Optimization (DPO).
- Reinforcement learning with verifiable rewards.
- Constitutional or principle-guided training approaches.
- Safety-specific fine-tuning.

Alignment is not a guarantee of correctness, factuality, or safe behavior in every context.

### **G. Training lifecycle**

1

Data collection and preparation

2

Tokenization and dataset construction

3

Foundation-model pretraining

4

Supervised fine-tuning

5

Preference optimization and alignment

6

Evaluation and safety testing

7

Deployment and inference

8

Monitoring and iterative improvement

### **H. Inference-time controls**

Generation behavior is influenced by:

- Temperature.
- Top-k sampling.
- Top-p sampling.
- Repetition penalties.
- Maximum output length.
- Stop sequences.
- Constrained decoding.
- Beam search for suitable tasks.

These controls change generation behavior but do not independently guarantee truthfulness.

## **14.11 — Text Classification, Information Extraction, and Named-Entity Recognition**

A major NLP objective is converting unstructured language into structured information.

### **A. Text classification**

Text classification assigns categories to text.

Types:

- Binary classification.
- Multiclass classification.
- Multilabel classification.
- Hierarchical classification.
- Multi-task classification.

Applications:

- Spam detection.
- Sentiment analysis.
- Document routing.
- Complaint categorization.
- Fraud-related text screening.
- Topic classification.

### **B. Sentiment analysis**

Sentiment analysis identifies expressed opinions or emotional polarity.

Common categories:

- Positive.
- Negative.
- Neutral.

Advanced approaches include:

- Aspect-based sentiment analysis.
- Emotion classification.
- Opinion extraction.
- Stance detection.
- Subjectivity detection.

### **C. Named-Entity Recognition**

Named-Entity Recognition (NER) identifies entities in text.

Typical entity types:

- Person.
- Organization.
- Location.
- Date.
- Time.
- Monetary amount.
- Product.
- Identifier.

Example:

> A payment of NPR 2,500 was received by ABC Store on 13 December.

Possible extraction:

| Text        | Entity          |
| ----------- | --------------- |
| NPR 2,500   | Monetary amount |
| ABC Store   | Organization    |
| 13 December | Date            |

### **D. BIO tagging**

A common sequence-labeling representation uses:

- B: Beginning of entity.
- I: Inside entity.
- O: Outside entity.

Example:

```
NPR       B-CURRENCY
2,500     I-CURRENCY
ABC       B-ORG
Store     I-ORG
```

### **E. Information extraction**

Information Extraction (IE) converts text into structured records.

Tasks include:

- Entity recognition.
- Relation extraction.
- Event extraction.
- Attribute extraction.
- Coreference resolution.
- Temporal extraction.
- Slot filling.

### **F. Relation extraction**

Relation extraction identifies relationships between entities.

Example:

```
Merchant: ABC Store
Transaction: TX1001
Amount: NPR 2,500
Status: Successful
```

The system identifies structured associations among entities.

### **G. Event extraction**

Event extraction identifies events and their attributes.

For example:

- Transaction initiated.
- Payment authorized.
- Settlement completed.
- Device disconnected.
- Security alert generated.

### **H. Evaluation**

Common metrics:

\\[ Precision=\frac{TP}{TP+FP} \\]

\\[ Recall=\frac{TP}{TP+FN} \\]

\\[ F1=2\frac{Precision\times Recall} {Precision+Recall} \\]

NER is often evaluated using entity-level exact-match precision, recall, and F1.

Token-level accuracy alone can be misleading because most tokens may belong to the outside category.

## **14.12 — Machine Translation, Summarization, and Question Answering**

These are major language-transformation tasks.

### **A. Machine Translation**

Machine Translation (MT) converts text from a source language to a target language.

Modern neural machine translation generally uses encoder-decoder transformers or multilingual generative models.

Key challenges:

- Ambiguity.
- Idioms.
- Grammar differences.
- Word-order differences.
- Cultural context.
- Terminology.
- Low-resource language coverage.

Evaluation metrics include:

- BLEU.
- chrF.
- TER.
- COMET.
- Human adequacy and fluency assessments.

No single automatic metric fully captures translation quality.

### **B. Text summarization**

Summarization produces a shorter representation of a source document.

Two broad types:

**Extractive summarization:** Selects important sentences or passages.

**Abstractive summarization:** Generates new text that conveys the source's main ideas.

Important evaluation dimensions:

- Coverage.
- Conciseness.
- Coherence.
- Factual consistency.
- Attribution.
- Readability.

### **C. Question answering**

Question Answering (QA) systems respond to questions using language data.

Types include:

| Type               | Description                             |
| ------------------ | --------------------------------------- |
| Extractive QA      | Selects an answer span from source text |
| Generative QA      | Produces a natural-language answer      |
| Open-domain QA     | Answers from broad knowledge sources    |
| Knowledge-based QA | Uses structured knowledge               |
| Conversational QA  | Uses previous dialogue context          |
| Retrieval-based QA | Retrieves evidence before answering     |

### **D. Reading comprehension**

Reading comprehension systems must identify relevant information, interpret relationships, and formulate answers.

Tasks may require:

- Span extraction.
- Multi-hop reasoning.
- Numerical reasoning.
- Temporal reasoning.
- Evidence aggregation.

### **E. Evaluation**

For extractive QA:

- Exact Match.
- Token-level F1.

For generated answers:

- Semantic correctness.
- Evidence support.
- Completeness.
- Factuality.
- Citation correctness.
- Human evaluation.

### **F. Practical examples**

- Translating technical documentation.
- Summarizing payment-system incident reports.
- Extracting decisions from engineering meetings.
- Answering questions over internal technical manuals.
- Processing multilingual customer support messages.

## **14.13 — Information Retrieval, Semantic Search, and Retrieval-Augmented Generation**

Traditional language models store knowledge in learned parameters. However, parameterized knowledge can be incomplete, outdated, difficult to update, or unreliable for exact source attribution.

Retrieval-Augmented Generation (RAG) combines external information retrieval with language generation.

### **A. Basic RAG architecture**

**User query**

**Query processing and embedding**

**Retriever and search index**

**Relevant document chunks**

**Context construction and prompt**

**Language model generates grounded response**

### **B. Document ingestion**

A RAG pipeline typically performs:

1. Document acquisition.
2. Parsing and extraction.
3. Cleaning and normalization.
4. Chunking.
5. Metadata extraction.
6. Embedding generation.
7. Index construction.
8. Storage and access control.

### **C. Chunking strategies**

Common approaches:

- Fixed-size chunking.
- Sentence-based chunking.
- Paragraph-based chunking.
- Semantic chunking.
- Recursive chunking.
- Structure-aware chunking.

Chunk size affects retrieval precision, context completeness, and inference cost.

Overly small chunks may lose context; overly large chunks may contain irrelevant information.

### **D. Retrieval methods**

**Sparse retrieval:** BM25 and lexical search.

**Dense retrieval:** Semantic embedding search.

**Hybrid retrieval:** Combines sparse and dense results.

**Reranking:** Uses a more sophisticated model to reorder retrieved candidates.

### **E. Advanced RAG architectures**

- Query expansion.
- Multi-query retrieval.
- HyDE-style hypothetical-document retrieval.
- Parent-child retrieval.
- Contextual retrieval.
- Multi-hop retrieval.
- Graph-based retrieval.
- Iterative retrieval.
- Agentic retrieval.
- Multimodal RAG.

### **F. GraphRAG**

Graph-based retrieval uses entities and relationships to support retrieval across connected information.

This can help with:

- Multi-document relationships.
- Organizational knowledge.
- Complex technical systems.
- Multi-hop questions.
- Entity-centric exploration.

### **G. RAG versus fine-tuning**

| Dimension          | RAG                                   | Fine-tuning                   |
| ------------------ | ------------------------------------- | ----------------------------- |
| Main purpose       | Supply external context               | Adapt model behavior          |
| Knowledge updates  | Update the knowledge base             | May require further training  |
| Source citations   | Can provide retrieved evidence        | Not inherent                  |
| Domain terminology | Supplied through context              | Can be learned                |
| Model behavior     | Indirectly influenced by context      | Directly adapted              |
| Operational needs  | Indexing and retrieval infrastructure | Training and model management |

The two approaches can be combined.

### **H. RAG evaluation**

Evaluate the complete pipeline, not just the generated answer.

**Retrieval metrics:**

- Recall\@k.
- Precision\@k.
- Mean Reciprocal Rank.
- Normalized Discounted Cumulative Gain.

**Generation metrics:**

- Correctness.
- Completeness.
- Faithfulness to retrieved context.
- Citation accuracy.
- Unsupported-claim rate.

**System metrics:**

- Latency.
- Throughput.
- Token consumption.
- Cost.
- Access-control correctness.

### **I. Security considerations**

RAG systems introduce their own risks:

- Prompt injection embedded in documents.
- Sensitive information retrieval.
- Cross-tenant data leakage.
- Poisoned knowledge sources.
- Unauthorized document indexing.
- Incorrect citation mapping.

Retrieved content must be treated as untrusted input. Access control should be enforced during retrieval, not left solely to the language model.

Recent RAG research increasingly examines retrieval fusion, graph-based retrieval, multimodal grounding, privacy, security, and deployment reliability.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://link.springer.com\&sz=32)

Springer+1



## **14.14 — LLM Evaluation, Hallucination, Factuality, and Reliability**

A language model can produce grammatically fluent and convincing responses that are incorrect.

Therefore, language-model evaluation must measure more than fluency or user preference.

### **A. Hallucination**

Hallucination refers to generated content that is false, fabricated, or unsupported by the available evidence.

Two useful distinctions:

**Factual hallucination:** The output contradicts established facts.

**Faithfulness hallucination:** The output is not supported by the provided source or context.

### **B. Causes of unreliable outputs**

- Incomplete training data.
- Conflicting evidence.
- Ambiguous prompts.
- Poor retrieval.
- Weak reasoning.
- Distribution shift.
- Overconfident generation.
- Context-window limitations.
- Incorrect tool results.
- Evaluation incentives that reward plausible completion over abstention.

### **C. Evaluation dimensions**

| Dimension    | What it measures                         |
| ------------ | ---------------------------------------- |
| Fluency      | Linguistic quality                       |
| Relevance    | Responsiveness to the prompt             |
| Correctness  | Whether claims are accurate              |
| Faithfulness | Whether output is supported by context   |
| Completeness | Whether essential information is covered |
| Calibration  | Whether confidence matches accuracy      |
| Robustness   | Stability under input variations         |
| Safety       | Avoidance of harmful outputs             |
| Fairness     | Performance across relevant groups       |
| Efficiency   | Latency and computational cost           |

### **D. Benchmark categories**

- General language understanding.
- Reading comprehension.
- Mathematical reasoning.
- Coding.
- Knowledge retrieval.
- Multilingual performance.
- Long-context understanding.
- Tool use.
- Safety.
- Factuality.

### **E. Automated evaluation methods**

- Exact-match evaluation.
- Token-level F1.
- BLEU and ROUGE.
- BERTScore.
- Semantic similarity.
- Model-based evaluation.
- Evidence-based factuality checking.
- Task-specific test suites.

LLM-as-judge evaluation can be useful, but judges may have their own biases, inconsistency, and sensitivity to answer style.

### **F. Human evaluation**

Human evaluation remains important for:

- Factual correctness.
- Domain-specific terminology.
- Translation quality.
- Reasoning validity.
- Safety.
- Cultural appropriateness.

Evaluation guidelines should define criteria clearly and use multiple reviewers when appropriate.

### **G. Reliability techniques**

- Retrieval-grounded generation.
- Source attribution.
- Tool-assisted verification.
- Structured outputs.
- Constrained decoding.
- Confidence calibration.
- Abstention.
- Cross-checking.
- Human review.
- Domain-specific testing.

### **H. Why evaluation design matters**

A 2026 Nature study highlights how accuracy-focused evaluation incentives can encourage hallucinated answers rather than appropriate uncertainty or abstention. Evaluation should therefore reward calibrated behavior, evidence support, and justified refusal to answer when information is insufficient.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.nature.com\&sz=32)

Nature+1



## **14.15 — Multilingual NLP, Low-Resource Languages, and Linguistic Diversity**

Language technology must work across more than a small number of globally dominant languages.

Multilingual NLP studies how computational systems process and generate multiple languages.

### **A. Multilingual NLP**

A multilingual model learns representations across multiple languages.

Potential benefits:

- Shared representations.
- Cross-lingual transfer.
- Multilingual search.
- Translation.
- Language identification.
- Cross-language question answering.

### **B. Cross-lingual transfer**

A model trained on high-resource languages may transfer knowledge to lower-resource languages.

This is especially useful when labeled datasets are limited.

### **C. Low-resource languages**

A language may be considered low-resource in a particular NLP task because of limited availability of:

- Digitized text.
- Labeled datasets.
- Linguistic annotations.
- Tokenizers.
- Speech recordings.
- Evaluation benchmarks.
- Domain-specific terminology.

Low-resource status is relative to the task and technology ecosystem, not a measure of the language's importance or complexity.

### **D. Challenges**

- Limited training corpora.
- Script variation.
- Rich morphology.
- Code-switching.
- Dialect diversity.
- Transliteration.
- Orthographic inconsistency.
- Domain terminology.
- Unequal representation in foundation-model training.

### **E. Cross-lingual approaches**

- Multilingual pretraining.
- Cross-lingual embeddings.
- Machine translation-based transfer.
- Parallel-corpus training.
- Few-shot learning.
- Instruction tuning.
- Language adapters.
- Synthetic-data augmentation.
- Human-in-the-loop annotation.

### **F. Nepali and regional-language NLP**

For Nepali and other South Asian languages, relevant research challenges include:

- Devanagari tokenization.
- Morphological analysis.
- Nepali-English code-switching.
- Transliteration.
- Named-entity recognition.
- Speech recognition.
- Machine translation.
- Low-resource domain adaptation.
- Regional vocabulary and dialect representation.

A multilingual system should be tested using native-language data rather than assuming English performance transfers automatically.

### **G. Evaluation and fairness**

Multilingual evaluation should compare:

- Accuracy by language.
- Translation quality.
- Factuality by language.
- Retrieval quality.
- Toxicity and safety behavior.
- Dialect coverage.
- Code-switching performance.

Recent research continues to identify significant differences in factuality and reliability between high-resource and lower-resource languages. A 2026 multilingual hallucination benchmark evaluates aligned claims across 11 languages and reports notable cross-lingual disparities.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://aclanthology.org\&sz=32)

ACL Anthology+1



### **H. Future directions**

- Language-specific foundation models.
- Multilingual retrieval.
- Community-created datasets.
- Speech-text integration.
- Culturally aware evaluation.
- Better representation of under-resourced scripts.
- Open and reproducible language resources.

## **14.16 — Modern Research: Foundation Language Models, Agents, Reasoning, and Language-Centric AI**

Modern NLP increasingly treats language models as general-purpose computational interfaces rather than isolated text-processing algorithms.

The model can interpret instructions, generate structured outputs, interact with tools, retrieve external knowledge, and participate in multi-step workflows.

### **A. Foundation language models**

Foundation models are large models trained on broad datasets and adapted to a wide range of downstream tasks.

Their capabilities may include:

- Text understanding.
- Text generation.
- Translation.
- Summarization.
- Question answering.
- Code generation.
- Information extraction.
- Tool interaction.
- Multimodal processing.

Their performance depends on architecture, data, training, inference, and post-training—not parameter count alone.

### **B. Reasoning-oriented language models**

Research increasingly investigates models that perform more explicit multi-step computation during inference.

Areas include:

- Mathematical reasoning.
- Logical reasoning.
- Planning.
- Program synthesis.
- Scientific problem solving.
- Multi-hop question answering.
- Tool-assisted verification.

Important distinction: A convincing reasoning explanation does not itself prove that the internal computation was correct. Evaluation should focus on verifiable outcomes, intermediate constraints where available, and reproducibility.

### **C. Language-model agents**

An agentic system combines a language model with tools, memory, and an execution loop.

Common components:

1. Model: Interprets instructions and selects actions.
2. Tools: External functions, APIs, databases, and applications.
3. Memory: Maintains relevant state.
4. Planner: Decomposes objectives into steps.
5. Executor: Performs actions.
6. Observer: Reads results.
7. Evaluator: Checks progress and completion.

### **D. Agent interaction loop**

User objective

Language model interprets and plans

Tool selection and execution

Observe tool results

Verify, continue, or return result

Conceptual agent loop. Production systems need explicit permissions, limits, and error handling.

### **E. Tool use and function calling**

Language models can select structured tools such as:

- Database queries.
- Search systems.
- Calculators.
- Python execution.
- Internal APIs.
- Document retrieval.
- Workflow automation.

A reliable tool-using system needs schema validation, authorization, error handling, logging, and result verification.

### **F. Memory architectures**

Agent memory can be separated into:

- Working memory: Current task context.
- Episodic memory: Previous interactions or events.
- Semantic memory: Stable knowledge and facts.
- Procedural memory: Instructions and learned workflows.
- External memory: Databases, document stores, and knowledge graphs.

Memory retrieval must consider relevance, freshness, access control, and privacy.

### **G. Planning and orchestration**

Common patterns:

- Sequential workflows.
- Planner-executor.
- ReAct-style reasoning and action.
- Reflection and verification.
- Hierarchical agents.
- Multi-agent collaboration.
- Event-driven agents.

More agents do not automatically produce better outcomes. Additional coordination can increase latency, cost, and failure opportunities.

### **H. Multimodal language models**

Language-centric AI increasingly incorporates:

- Text.
- Images.
- Audio.
- Video.
- Documents.
- Spatial representations.
- Structured sensor data.

This enables applications such as document understanding, speech interfaces, visual question answering, and robotics.

### **I. Efficient model deployment**

Important techniques:

- Quantization.
- Pruning.
- Knowledge distillation.
- KV caching.
- Speculative decoding.
- Continuous batching.
- Tensor parallelism.
- Pipeline parallelism.
- Mixture-of-Experts architectures.
- Efficient attention kernels.

These methods balance memory, throughput, latency, and model quality.

### **J. Research frontiers**

| Frontier                       | Research objective                          |
| ------------------------------ | ------------------------------------------- |
| Long-context models            | Process larger and more complex information |
| Reasoning models               | Improve multi-step problem solving          |
| Agentic AI                     | Execute structured workflows                |
| Graph-enhanced LLMs            | Integrate relational knowledge              |
| Multilingual foundation models | Improve language coverage                   |
| Retrieval-native architectures | Ground outputs in external evidence         |
| Efficient transformers         | Reduce inference and training costs         |
| Continual learning             | Adapt to changing information               |
| Verifiable generation          | Connect claims to evidence                  |
| Language-centric scientific AI | Support research and discovery              |

Recent 2026 surveys emphasize the full LLM lifecycle: pretraining, post-training, inference, tool use, agentic reasoning, evaluation, and deployment. They also identify efficiency, reliability, alignment, and generalization as continuing research challenges.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://link.springer.com\&sz=32)

Springer Nature Link+2



# **Chapter 14 — Practical Technology and Framework Ecosystem**

The following ecosystem covers traditional NLP, neural NLP, language-model development, retrieval systems, and production deployment.

## **A. Core NLP libraries**

| Technology   | Primary purpose                            |
| ------------ | ------------------------------------------ |
| NLTK         | Linguistic processing and NLP education    |
| spaCy        | Production NLP, parsing, NER               |
| Stanza       | Linguistic annotation and multilingual NLP |
| Gensim       | Word embeddings and topic modeling         |
| Flair        | Sequence labeling and text classification  |
| scikit-learn | Classical NLP pipelines                    |

## **B. Deep learning and transformer ecosystems**

| Technology                | Primary purpose                   |
| ------------------------- | --------------------------------- |
| PyTorch                   | Neural-network development        |
| Hugging Face Transformers | Pretrained language models        |
| Hugging Face Tokenizers   | High-performance tokenization     |
| SentencePiece             | Subword tokenization              |
| TensorFlow                | Deep-learning development         |
| JAX                       | Accelerated numerical computation |

## **C. Embedding and retrieval ecosystem**

| Technology            | Primary purpose                     |
| --------------------- | ----------------------------------- |
| Sentence Transformers | Sentence and document embeddings    |
| FAISS                 | Vector similarity search            |
| Qdrant                | Vector storage and retrieval        |
| Milvus                | Large-scale vector retrieval        |
| Weaviate              | Semantic and hybrid search          |
| Elasticsearch         | Lexical, vector, and hybrid search  |
| OpenSearch            | Search and retrieval infrastructure |

## **D. LLM development and orchestration**

| Technology | Primary purpose              |
| ---------- | ---------------------------- |
| LangChain  | Model and tool orchestration |
| LlamaIndex | Document indexing and RAG    |
| DSPy       | Optimization of LM programs  |
| Haystack   | Search and RAG pipelines     |
| vLLM       | Model serving                |
| Ollama     | Local model execution        |
| llama.cpp  | CPU and GPU inference        |

Official resources:

- [spaCy](https://spacy.io/?utm_source=chatgpt.com)
- [NLTK](https://www.nltk.org/?utm_source=chatgpt.com)
- [Hugging Face Transformers](https://huggingface.co/docs/transformers?utm_source=chatgpt.com)
- [PyTorch](https://pytorch.org/?utm_source=chatgpt.com)
- [Sentence Transformers](https://www.sbert.net/?utm_source=chatgpt.com)
- [FAISS](https://faiss.ai/?utm_source=chatgpt.com)
- [vLLM](https://docs.vllm.ai/?utm_source=chatgpt.com)
- [LlamaIndex](https://docs.llamaindex.ai/?utm_source=chatgpt.com)
- [DSPy](https://dspy.ai/?utm_source=chatgpt.com)

# **Applied NLP Engineering Projects**

These projects progress from traditional NLP to modern language-model systems.

| Level        | Project                               | Core concepts                                   |
| ------------ | ------------------------------------- | ----------------------------------------------- |
| Beginner     | Document classifier                   | TF-IDF, Naive Bayes, SVM                        |
| Beginner     | Sentiment analyzer                    | Text preprocessing, classification              |
| Beginner     | Language identifier                   | N-grams, character features                     |
| Intermediate | Named-entity extraction               | spaCy, transformers, BIO tagging                |
| Intermediate | Semantic document search              | Embeddings, cosine similarity                   |
| Intermediate | Multilingual translation evaluator    | Translation metrics, linguistic evaluation      |
| Advanced     | Technical-document RAG                | Chunking, embeddings, retrieval, generation     |
| Advanced     | Payment incident assistant            | Information extraction, RAG, structured outputs |
| Advanced     | Multilingual Nepali-English assistant | Tokenization, multilingual models, evaluation   |
| Advanced     | Tool-using engineering agent          | Planning, APIs, tools, memory, verification     |

## **Suggested integrated projects**

### **1. Technical Documentation Intelligence System**

Build an NLP platform that can:

- Ingest Markdown, PDF, and technical documents.
- Extract headings, tables, and code references.
- Identify entities, technologies, and relationships.
- Build semantic indexes.
- Answer questions with document-grounded citations.
- Track document versions and provenance.

### **2. Payment Operations Intelligence**

Process transaction logs, incident reports, and technical documentation to:

- Classify incidents.
- Extract transaction identifiers and error codes.
- Identify related terminal, merchant, and service entities.
- Search historical incidents.
- Summarize recurring failures.
- Generate evidence-linked operational reports.

### **3. Nepali-English Language Technology**

Build a multilingual research pipeline involving:

- Text collection and corpus preparation.
- Unicode and script normalization.
- Tokenizer evaluation.
- Language identification.
- Named-entity recognition.
- Translation evaluation.
- Semantic search.
- Low-resource language model adaptation.

### **4. HEMS Natural-Language Interface**

Connect a language interface to an energy-management platform.

Possible capabilities:

- Interpret user energy-management requests.
- Summarize PV generation and consumption.
- Explain battery operating conditions.
- Retrieve historical energy reports.
- Convert natural-language objectives into validated control parameters.

The language model should communicate with the HEMS control system through a constrained, validated interface—not directly control safety-critical equipment through unrestricted generated commands.

# **Chapter 14 — Key Conceptual Relationships**

| Concept          | Builds upon                 | Enables                            |
| ---------------- | --------------------------- | ---------------------------------- |
| Linguistics      | Language structure          | Language interpretation            |
| Tokenization     | Text normalization          | Numerical language processing      |
| N-gram modeling  | Probability theory          | Statistical language prediction    |
| TF-IDF           | Information retrieval       | Lexical search                     |
| Word embeddings  | Distributional semantics    | Semantic representations           |
| RNN / LSTM / GRU | Neural sequence modeling    | Sequential language processing     |
| Attention        | Neural computation          | Contextual information integration |
| Transformers     | Attention and deep learning | Foundation language models         |
| Pretraining      | Self-supervised learning    | Transfer learning                  |
| Fine-tuning      | Pretrained models           | Domain and task adaptation         |
| RAG              | Retrieval and generation    | Evidence-grounded applications     |
| LLM agents       | Language models and tools   | Interactive task execution         |

# **Chapter 14 — Progress**

**Natural Language Processing and Language Models**

# **16 / 16**

Chapter completed

All 16 sections completed, from linguistic foundations to foundation language models and agentic AI.

# **Volume I — Data Science Progress**

**Completed chapters**

# **14 / 24**

14 completed · 10 remaining · 58.3%

01 — Philosophical and Intellectual Foundations

02 — History and Evolution of Data Science

03 — Mathematical Foundations

04 — Probability Theory

05 — Statistics and Statistical Inference

06 — Information Theory and Uncertainty

07 — Scientific Method and Research Design

08 — Data Acquisition, Modeling, and Management

09 — Data Engineering and Computational Infrastructure

10 — Exploratory Data Analysis and Visualization

11 — Classical Machine Learning

12 — Advanced Statistical and Bayesian Learning

13 — Deep Learning and Neural Computation

14 — Natural Language Processing and Language Models

**Remaining chapters**

15 — Computer Vision and Multimodal Intelligence

16 — Time-Series Analysis and Forecasting

17 — Causal Inference and Causal Machine Learning

18 — Reinforcement Learning and Sequential Decision-Making

19 — Optimization, Operations Research, and Decision Science

20 — Specialized Data Science Branches

21 — Generative AI and Foundation Models

22 — MLOps, Production ML, and Data-Centric Engineering

23 — Responsible, Secure, and Governed Data Science

24 — Frontiers, Research Directions, and Integrated Systems

# **Next — Chapter 15: Computer Vision and Multimodal Intelligence**

The next chapter explores how machines perceive, represent, analyze, and understand visual information, progressing from classical image processing to modern multimodal AI.

**16-section roadmap:**

1. Foundations, history, and mathematical principles of computer vision.
2. Digital image formation, acquisition, representation, and color science.
3. Image processing, filtering, enhancement, and restoration.
4. Image geometry, transformations, features, and classical vision.
5. Segmentation, edge detection, contours, and morphological operations.
6. Feature extraction, matching, tracking, and visual recognition.
7. Classical machine learning for computer vision.
8. Convolutional neural networks and visual representation learning.
9. Image classification, object detection, and localization.
10. Semantic, instance, and panoptic segmentation.
11. Video understanding, motion estimation, and action recognition.
12. Three-dimensional vision, depth estimation, and reconstruction.
13. Vision transformers and foundation vision models.
14. Multimodal learning: vision-language models and cross-modal representations.
15. Evaluation, robustness, explainability, and production computer vision.
16. Modern research: multimodal foundation models, visual reasoning, generative vision, and embodied perception.