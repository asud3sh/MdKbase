# **Volume I — Data Science**

## **Chapter 21 — Generative AI and Foundation Models**

21 / 24 CHAPTERS · GENERATIVE MODELING · FOUNDATION MODELS · MULTIMODAL INTELLIGENCE

**Central question:** How can machines learn general representations of data and use those representations to generate new content, solve unfamiliar tasks, and interact with the world?

Traditional machine learning primarily focuses on recognizing patterns, estimating outcomes, classifying observations, and making predictions.

Generative AI expands this paradigm. Instead of only estimating a label or numerical outcome, generative models learn aspects of the underlying data distribution and produce new samples.

This includes:

- Text and natural language.
- Images and illustrations.
- Audio and speech.
- Music and sound.
- Video and animation.
- Three-dimensional objects.
- Molecular and protein structures.
- Software and source code.
- Scientific simulations.
- Structured data and synthetic datasets.

Foundation models take this further by learning broad representations from large and diverse datasets, then adapting those representations to many downstream tasks.

## **1. Foundations, History, and Mathematical Principles of Generative Modeling**

### **1.1 What is generative modeling?**

A generative model learns a representation of a data-generating process and uses it to produce new samples.

Suppose a dataset contains observations:

\\[ D=\\{x_1,x_2,\ldots,x_N\\} \\]

A generative model attempts to learn the underlying probability distribution:

\\[ p\_\theta(x) \\]

Where:

- \\(x\\): a data sample.
- \\(\theta\\): model parameters.
- \\(p\_\theta(x)\\): the learned probability distribution.

After learning, the model can sample new observations:

\\[ x\_{\text{new}}\sim p\_\theta(x) \\]

The generated sample does not need to be an exact copy of training data. The objective is to learn meaningful regularities that allow the model to generate plausible new samples.

### **1.2 Discriminative versus generative modeling**

| Dimension                | Discriminative model     | Generative model                         |
| ------------------------ | ------------------------ | ---------------------------------------- |
| Primary objective        | Predict or distinguish   | Model data generation                    |
| Typical learned quantity | \\(p(y\mid x)\\)         | \\(p(x)\\) or \\(p(x,y)\\)               |
| Output                   | Class, score, prediction | New sample or distribution               |
| Typical application      | Classification           | Text, image, audio generation            |
| Example                  | Logistic regression      | VAE                                      |
| Evaluation               | Predictive performance   | Likelihood, fidelity, diversity, utility |

The distinction is not absolute. Some generative models also support classification, and some discriminative models learn useful representations.

### **1.3 Generative modeling as density estimation**

A fundamental approach is to estimate the probability density of observed data.

Maximum likelihood estimation chooses parameters that maximize the likelihood of the dataset:

\\[ \theta^\* = \arg\max\_\theta \prod\_{i=1}^{N}p\_\theta(x_i) \\]

In practice, the log-likelihood is more convenient:

\\[ \theta^\* = \arg\max\_\theta \sum\_{i=1}^{N}\log p\_\theta(x_i) \\]

Equivalently, training can minimize negative log-likelihood:

\\[ \mathcal L(\theta) = -\sum\_{i=1}^{N}\log p\_\theta(x_i) \\]

This objective underlies autoregressive models and many probabilistic generative approaches.

### **1.4 Major generations of generative modeling**

| Period                | Development                   | Important ideas                                      |
| --------------------- | ----------------------------- | ---------------------------------------------------- |
| Early statistical era | Probabilistic models          | Bayesian networks, mixture models                    |
| 1980s–2000s           | Neural generative models      | Boltzmann machines, autoregressive networks          |
| 2013–2015             | Deep generative learning      | VAE, GAN                                             |
| 2017 onward           | Transformer generation        | Attention-based sequence modeling                    |
| 2020 onward           | Diffusion models              | Iterative denoising generation                       |
| 2022 onward           | Large-scale foundation models | Instruction following, multimodal generation         |
| Emerging era          | Agentic and world models      | Tool use, environment modeling, autonomous workflows |

### **1.5 Major generative paradigms**

**Explicit likelihood models**

Attempt to calculate or approximate the probability of the data.

Examples:

- Autoregressive models.
- Normalizing flows.
- Variational approaches.

**Implicit generative models**

Generate samples without necessarily providing an explicit tractable likelihood.

Examples:

\- GANs.

**Iterative denoising models**

Learn to reverse a corruption or noise process.

Examples:

- Diffusion models.
- Score-based generative models.

**Latent-variable models**

Represent complex observations through hidden variables.

Examples:

- VAEs.
- Latent diffusion models.

### **1.6 Generative AI and scientific epistemology**

Generative models produce plausible outputs, not necessarily verified facts.

A generated answer can be fluent, coherent, and incorrect.

This creates an important distinction:

- Statistical plausibility is not factual correctness.
- Pattern reproduction is not necessarily causal understanding.
- Fluent reasoning is not proof of valid reasoning.
- Generated scientific hypotheses are not experimental evidence.
- A generated software implementation is not automatically secure or correct.

Generative systems should therefore be evaluated according to their intended role, evidence requirements, and consequences of error.

## **2. Probability Distributions, Latent Spaces, and Generative Learning**

### **2.1 The data distribution**

A generative model attempts to capture the statistical structure of the data distribution.

For example, an image dataset may contain patterns involving:

- Shapes.
- Colors.
- Textures.
- Objects.
- Spatial relationships.
- Lighting.
- Backgrounds.

A text dataset contains:

- Vocabulary.
- Syntax.
- Semantic relationships.
- Contextual patterns.
- Discourse structures.

The model learns statistical relationships between these observations.

### **2.2 Latent-variable models**

Many generative models introduce a latent variable \\(z\\).

The generative process becomes:

\\[ z\sim p(z) \\]

\\[ x\sim p\_\theta(x\mid z) \\]

The marginal distribution is:

\\[ p\_\theta(x)= \int p\_\theta(x\mid z)p(z)\\,dz \\]

The latent variable provides a compact representation of the underlying factors that may explain the observed data.

For example, a generated face might be influenced by latent dimensions associated with:

- Pose.
- Lighting.
- Expression.
- Shape.
- Appearance.

These dimensions are learned representations, not necessarily cleanly separated human-interpretable variables.

### **2.3 Latent space**

A latent space is a mathematical representation space in which a model encodes information about its observations.

```
             ORIGINAL DATA
                   |
                   v
             ENCODING MODEL
                   |
                   v
             LATENT SPACE
          +-------------------+
          |                   |
          |   z1   z2   z3    |
          |                   |
          |  Learned          |
          |  representations  |
          |                   |
          +-------------------+
                   |
                   v
            GENERATION MODEL
                   |
                   v
             GENERATED DATA
```

Latent spaces can support:

- Interpolation.
- Representation learning.
- Compression.
- Conditional generation.
- Semantic transformations.
- Efficient generation.

### **2.4 Latent interpolation**

Given two latent representations \\(z_1\\) and \\(z_2\\), linear interpolation is:

\\[ z(\alpha)=(1-\alpha)z_1+\alpha z_2 \\]

For \\(\alpha\in[0,1]\\), the model can decode intermediate representations.

This can produce gradual transitions between generated samples, although meaningful interpolation depends on the geometry and structure of the learned latent space.

### **2.5 Conditional generation**

Unconditional generation samples from:

\\[ p\_\theta(x) \\]

Conditional generation samples from:

\\[ p\_\theta(x\mid c) \\]

Where \\(c\\) is a condition such as:

- Text prompt.
- Class label.
- Reference image.
- Audio input.
- Structured metadata.
- Scientific constraints.

Example:

```
Condition:
"Generate an image of a solar-powered house."

           |
           v
     CONDITION ENCODER
           |
           v
      GENERATIVE MODEL
           |
           v
      GENERATED IMAGE
```

### **2.6 Representation learning and disentanglement**

Representation learning aims to encode important data characteristics into useful internal representations.

Disentangled representations attempt to separate distinct underlying factors.

For example:

- One dimension may capture orientation.
- Another may capture scale.
- Another may capture illumination.

Perfect disentanglement is difficult and depends on assumptions about the data, model, and training objectives.

### **2.7 Generative learning objectives**

Different architectures use different objectives.

| Model family       | Typical training objective          |
| ------------------ | ----------------------------------- |
| Autoregressive     | Negative log-likelihood             |
| VAE                | Evidence Lower Bound                |
| GAN                | Adversarial objective               |
| Diffusion          | Denoising or score-matching loss    |
| Normalizing flow   | Exact likelihood optimization       |
| Energy-based model | Energy-based probabilistic learning |

### **2.8 Distribution shift and generalization**

A generative model trained on one distribution may perform poorly on another.

For example:

- A medical model trained on one hospital's imaging equipment.
- A financial model trained on one country's transaction behavior.
- A language model trained primarily on one language.
- A weather model trained on a limited geographical distribution.

This is a form of distribution shift.

Evaluation should examine how well the model behaves beyond the exact training distribution.

## **3. Autoregressive Models and Sequence Generation**

### **3.1 The autoregressive principle**

An autoregressive model generates a sequence one element at a time.

Using the probability chain rule:

\\[ p(x_1,x_2,\ldots,x_T) = \prod\_{t=1}^{T} p(x_t\mid x_1,\ldots,x\_{t-1}) \\]

Each element is predicted using previously generated elements.

For language:

```
Input context:
"The sun rises in the"

Step 1: predict next token
Step 2: append selected token
Step 3: predict the following token
Step 4: repeat until completion
```

### **3.2 Token-level generation**

Language models operate on tokens rather than necessarily generating complete words.

A token can represent:

- A word.
- Part of a word.
- Punctuation.
- Whitespace.
- A symbol.
- A special control marker.

A tokenizer converts text into a sequence of token IDs.

For example:

```
Text:
"Generative intelligence"

Possible token sequence:
["Gener", "ative", " intelligence"]
```

Actual segmentation depends on the tokenizer.

### **3.3 Autoregressive training**

During training, the model receives a sequence and learns to predict the next token.

For a token sequence \\(x_1,\ldots,x_T\\):

\\[ \mathcal L = -\sum\_{t=1}^{T} \log p\_\theta(x_t\mid x\_{\<t}) \\]

This is commonly called next-token prediction or causal language modeling.

### **3.4 Teacher forcing**

Teacher forcing supplies the correct preceding tokens during training.

For example:

```
Input:
The cat sat on

Target:
cat sat on the
```

During training, the model learns from the actual sequence history.

During generation, it must use its own previously generated tokens.

This creates a difference between training and inference conditions.

### **3.5 Sampling methods**

The model produces a probability distribution over possible next tokens.

Generation strategies include:

**Greedy decoding**

Choose the highest-probability token.

\\[ x_t=\arg\max_x p\_\theta(x\mid x\_{\<t}) \\]

**Temperature sampling**

Modify logits \\(l_i\\) using temperature \\(T\\):

\\[ p_i= \frac{\exp(l_i/T)} {\sum_j\exp(l_j/T)} \\]

Lower temperature generally produces more concentrated distributions. Higher temperature generally increases diversity.

**Top-k sampling**

Restrict candidate tokens to the \\(k\\) highest-probability options.

**Top-p sampling**

Select from the smallest set of tokens whose cumulative probability reaches a chosen threshold \\(p\\).

### **3.6 Autoregressive architectures**

Important historical and modern architectures include:

- Recurrent Neural Networks.
- LSTM.
- GRU.
- PixelCNN.
- WaveNet.
- Transformer decoders.
- GPT-style language models.

### **3.7 Strengths and limitations**

| Strengths                       | Limitations                               |
| ------------------------------- | ----------------------------------------- |
| Direct likelihood formulation   | Sequential generation latency             |
| Natural sequence modeling       | Exposure to accumulated generation errors |
| Flexible conditional generation | Long-context computational cost           |
| Strong language modeling        | Potential hallucinations                  |
| Broad task adaptation           | Output sensitive to decoding strategy     |

### **3.8 Applications**

- Text generation.
- Code generation.
- Speech synthesis.
- Music generation.
- Molecular sequence generation.
- Time-series generation.
- Structured event simulation.

### **3.9 Modern research**

- Speculative decoding.
- Mixture-of-experts language models.
- Long-context modeling.
- Efficient attention.
- State-space sequence models.
- Retrieval-enhanced generation.
- Test-time computation and adaptive decoding.

## **4. Variational Autoencoders (VAEs)**

### **4.1 What is a VAE?**

A Variational Autoencoder is a probabilistic generative model that learns a compressed latent representation of data and uses it to generate new samples.

It combines:

- Neural network representation learning.
- Bayesian latent-variable modeling.
- Variational inference.
- Probabilistic generation.

A conventional autoencoder learns to reconstruct an input. A VAE additionally imposes a probabilistic structure on its latent representation.

### **4.2 VAE architecture**

A VAE contains two major networks.

**Encoder**

Maps an observation \\(x\\) into a probability distribution over latent variables:

\\[ q\_\phi(z\mid x) \\]

**Decoder**

Generates an observation from a latent representation:

\\[ p\_\theta(x\mid z) \\]

Architecture:

```
                 INPUT DATA
                      |
                      v
                +-----------+
                |  ENCODER  |
                +-----------+
                      |
             +--------+--------+
             |                 |
             v                 v
          Mean (μ)       Variance (σ²)
             |                 |
             +--------+--------+
                      |
                      v
             LATENT SAMPLING
                      |
                      v
                 Latent z
                      |
                      v
                +-----------+
                |  DECODER  |
                +-----------+
                      |
                      v
               RECONSTRUCTION
```

### **4.3 Evidence Lower Bound**

The central VAE objective is the Evidence Lower Bound (ELBO).

\\[ \mathcal L\_{\text{ELBO}} = E\_{q\_\phi(z\mid x)} [\log p\_\theta(x\mid z)] - D\_{KL}(q\_\phi(z\mid x)\\|p(z)) \\]

It consists of two components:

**Reconstruction term**

\\[ E\_{q\_\phi(z\mid x)} [\log p\_\theta(x\mid z)] \\]

Encourages the decoder to reconstruct the input accurately.

**KL divergence term**

\\[ D\_{KL}(q\_\phi(z\mid x)\\|p(z)) \\]

Encourages the learned latent distribution to remain close to the chosen prior.

Training maximizes the ELBO or minimizes its negative.

### **4.4 Reparameterization trick**

Directly sampling from a distribution makes ordinary backpropagation difficult.

The reparameterization trick expresses a Gaussian latent sample as:

\\[ z=\mu+\sigma\odot\epsilon \\]

Where:

\\[ \epsilon\sim\mathcal N(0,I) \\]

The random variable is separated from the learned parameters, enabling gradient-based optimization.

### **4.5 VAE variants**

- Conditional VAE.
- Beta-VAE.
- Hierarchical VAE.
- Vector Quantized VAE.
- Disentangled VAE.
- Importance Weighted Autoencoder.
- VAE with normalizing flows.

### **4.6 Applications**

- Image generation.
- Latent representation learning.
- Anomaly detection.
- Data compression.
- Missing-data reconstruction.
- Molecular representation learning.
- Synthetic data generation.

### **4.7 Limitations**

VAEs may generate samples that appear blurry under common pixel-based reconstruction objectives.

Other challenges include:

- Posterior collapse.
- Latent-space regularization trade-offs.
- Difficulties learning complex distributions.
- Sensitivity to likelihood assumptions.

### **4.8 Modern research**

VAEs remain important in structured latent-variable modeling, hierarchical generative systems, scientific representation learning, and combinations with diffusion models.

## **5. Generative Adversarial Networks (GANs)**

### **5.1 Foundations**

Generative Adversarial Networks were introduced by Ian Goodfellow and collaborators in 2014.

A GAN consists of two neural networks trained in opposition:

1. Generator.
2. Discriminator.

The generator attempts to create realistic samples.

The discriminator attempts to distinguish real samples from generated samples.

### **5.2 GAN architecture**

```
          RANDOM LATENT VECTOR z
                    |
                    v
              +-----------+
              | GENERATOR |
              +-----------+
                    |
                    v
             GENERATED SAMPLE
                    |
                    |
REAL DATA ----------+
                    |
                    v
             +-------------+
             | DISCRIMINATOR|
             +-------------+
                    |
                    v
             REAL / FAKE SCORE
                    |
                    v
               TRAINING
               FEEDBACK
```

### **5.3 Minimax objective**

The original GAN objective is:

\\[ \min_G\max_D V(D,G) \\]

Where:

\\[ V(D,G)= E\_{x\sim p\_{data}}[\log D(x)] + E\_{z\sim p(z)}[\log(1-D(G(z)))] \\]

The discriminator tries to maximize discrimination performance, while the generator tries to reduce it.

### **5.4 Training dynamics**

GAN training is a coupled optimization problem.

The generator and discriminator influence one another.

Possible training difficulties:

- Mode collapse.
- Vanishing gradients.
- Oscillatory training.
- Discriminator overpowering the generator.
- Sensitivity to hyperparameters.

### **5.5 Important GAN architectures**

| Architecture    | Main contribution                         |
| --------------- | ----------------------------------------- |
| DCGAN           | Convolutional GAN architecture            |
| Conditional GAN | Generation controlled by conditions       |
| Pix2Pix         | Paired image-to-image translation         |
| CycleGAN        | Unpaired image translation                |
| StyleGAN        | High-quality controllable image synthesis |
| BigGAN          | Large-scale class-conditional generation  |
| SRGAN           | Image super-resolution                    |
| WGAN            | Wasserstein-based training formulation    |
| WGAN-GP         | Gradient-penalty stabilization            |

### **5.6 Conditional generation**

A conditional GAN incorporates additional information:

\\[ G(z,c) \\]

Where \\(c\\) may be:

- Class label.
- Text embedding.
- Semantic map.
- Reference image.
- Other structured information.

### **5.7 Applications**

- Image synthesis.
- Face generation.
- Image translation.
- Super-resolution.
- Image restoration.
- Synthetic training data.
- Medical image research.
- Scientific data generation.

### **5.8 GANs versus VAEs**

| Dimension             | VAE                              | GAN                                        |
| --------------------- | -------------------------------- | ------------------------------------------ |
| Training principle    | Variational inference            | Adversarial learning                       |
| Latent representation | Explicit probabilistic encoder   | Usually sampled latent input               |
| Likelihood            | Approximate likelihood objective | Generally no tractable explicit likelihood |
| Sample quality        | Can be smooth or blurry          | Often sharp, architecture-dependent        |
| Training stability    | Often comparatively stable       | Can be difficult                           |
| Diversity             | Depends on latent modeling       | Vulnerable to mode collapse                |

### **5.9 Modern relevance**

Although diffusion models and autoregressive models dominate many contemporary generative applications, GANs remain relevant for:

- Real-time image generation.
- Image enhancement.
- Specialized visual synthesis.
- Efficient image translation.
- Low-latency generation.

## **6. Diffusion Models and Score-Based Generative Modeling**

### **6.1 What is a diffusion model?**

Diffusion models learn to generate data by reversing a gradual corruption process.

The forward process adds noise to training samples.

The reverse process learns to remove noise and reconstruct meaningful samples.

This makes diffusion a fundamentally iterative generative approach.

### **6.2 Forward diffusion process**

Given an original sample \\(x_0\\), noise is added over multiple steps:

\\[ q(x_t\mid x\_{t-1}) = \mathcal N( \sqrt{1-\beta_t}x\_{t-1}, \beta_t I ) \\]

Where:

- \\(x_0\\): original observation.
- \\(x_t\\): progressively corrupted observation.
- \\(\beta_t\\): noise schedule.

After enough steps, the observation approaches a noise distribution.

### **6.3 Reverse diffusion**

The model learns a reverse process:

\\[ p\_\theta(x\_{t-1}\mid x_t) \\]

Starting from random noise, it iteratively estimates cleaner samples.

```
FORWARD PROCESS

Original image
     |
     v
Slight noise
     |
     v
More noise
     |
     v
Heavy noise
     |
     v
Random-like noise


REVERSE PROCESS

Random-like noise
     |
     v
Denoising step
     |
     v
Cleaner representation
     |
     v
Further denoising
     |
     v
Generated sample
```

### **6.4 Noise prediction objective**

A common training approach predicts the noise added to the original sample.

\\[ \mathcal L= E\_{x_0,\epsilon,t} \left[ \\|\epsilon-\epsilon\_\theta(x_t,t)\\|^2 \right] \\]

Where:

- \\(\epsilon\\): actual sampled noise.
- \\(\epsilon\_\theta\\): predicted noise.
- \\(t\\): diffusion time step.

### **6.5 U-Net architecture**

Many classical diffusion systems use U-Net architectures.

U-Net contains:

- Downsampling path.
- Intermediate representation.
- Upsampling path.
- Skip connections.
- Time-step conditioning.

These components help the network process information at multiple spatial resolutions.

### **6.6 Classifier guidance**

Classifier guidance steers generation using gradients from a separate classifier.

Conceptually:

\\[ \nabla_x\log p\_\theta(x\mid c) \\]

can be related to the unconditional score and a conditional guidance contribution.

The classifier provides a directional signal that encourages generated samples to match a condition.

### **6.7 Classifier-free guidance**

Classifier-free guidance uses conditional and unconditional model predictions.

A common formulation is:

\\[ \epsilon\_{guided} = \epsilon\_{uncond} + s(\epsilon\_{cond}-\epsilon\_{uncond}) \\]

Where \\(s\\) controls guidance strength.

Higher guidance can increase condition adherence but may reduce diversity or introduce artifacts.

### **6.8 Latent diffusion models**

Latent Diffusion Models perform diffusion in a compressed latent space rather than directly on high-resolution pixel data.

```
             INPUT IMAGE
                  |
                  v
           ENCODER / VAE
                  |
                  v
            LATENT SPACE
                  |
                  v
           DIFFUSION MODEL
                  |
                  v
          DENOISED LATENT
                  |
                  v
           DECODER / VAE
                  |
                  v
           GENERATED IMAGE
```

This reduces computational cost while retaining important image structure.

### **6.9 Major diffusion architectures and approaches**

- DDPM.
- DDIM.
- Score-based SDE models.
- Latent Diffusion Models.
- Stable Diffusion family.
- Consistency Models.
- Rectified Flow.
- Flow Matching.
- Diffusion Transformers (DiT).

### **6.10 Applications**

- Text-to-image generation.
- Image editing.
- Inpainting and outpainting.
- Video generation.
- Audio generation.
- Molecular generation.
- 3D generation.
- Scientific inverse problems.

### **6.11 Limitations**

- Sampling can require multiple computational steps.
- Fine control can be difficult.
- Generated details may be inconsistent.
- Training can be expensive.
- Dataset biases can be reproduced.
- Text-image alignment is not always reliable.

### **6.12 Modern research**

Important directions include:

- Faster sampling.
- Distillation.
- Flow matching.
- Diffusion transformers.
- Joint image-video generation.
- 3D-aware generation.
- Scientific diffusion models.
- Physics-constrained generative modeling.

## **7. Transformers and Large-Scale Generative Architectures**

Transformers are central to modern generative AI because they provide an efficient architecture for modeling relationships across sequences and other structured representations.

### **7.1 Self-attention**

Self-attention allows each token representation to incorporate information from other tokens.

Given an input matrix \\(X\\):

\\[ Q=XW_Q \\]

\\[ K=XW_K \\]

\\[ V=XW_V \\]

The attention operation is:

\\[ Attention(Q,K,V) = softmax\left( \frac{QK^T}{\sqrt{d_k}} \right)V \\]

Where:

- \\(Q\\): queries.
- \\(K\\): keys.
- \\(V\\): values.
- \\(d_k\\): key dimension.

### **7.2 Multi-head attention**

Multi-head attention allows several attention operations to learn different representation relationships.

\\[ MultiHead(Q,K,V) = Concat(head_1,\ldots,head_h)W_O \\]

This allows the model to combine different attention patterns.

### **7.3 Transformer architecture**

```
              INPUT TOKENS
                    |
                    v
             TOKEN EMBEDDINGS
                    |
                    v
           POSITION INFORMATION
                    |
                    v
        +--------------------------+
        |     TRANSFORMER BLOCK     |
        |                          |
        |   Multi-Head Attention   |
        |            |             |
        |       Residual           |
        |            |             |
        |     Layer Normalization  |
        |            |             |
        |   Feed-Forward Network   |
        |            |             |
        |       Residual           |
        |            |             |
        |     Layer Normalization  |
        +------------+-------------+
                     |
               Repeated Blocks
                     |
                     v
              OUTPUT PROJECTION
                     |
                     v
             PROBABILITY DISTRIBUTION
```

### **7.4 Positional information**

Self-attention alone does not inherently encode token order.

Transformers therefore introduce positional information.

Approaches include:

- Sinusoidal positional embeddings.
- Learned positional embeddings.
- Rotary Position Embeddings (RoPE).
- Relative position representations.
- ALiBi-style attention biases.

### **7.5 Transformer families**

**Encoder-only**

Learns bidirectional representations.

Examples:

- BERT.
- RoBERTa.
- DeBERTa.

**Decoder-only**

Uses causal attention for autoregressive generation.

Examples:

- GPT-style models.
- Llama-family models.
- Qwen-family models.
- Mistral-family models.

**Encoder-decoder**

Uses an encoder to process input and a decoder to generate output.

Examples:

- T5.
- BART.
- Original Transformer translation architecture.

### **7.6 Computational complexity**

Standard full self-attention has a sequence-length-dependent attention computation that scales approximately as:

\\[ O(n^2d) \\]

Where:

- \\(n\\): sequence length.
- \\(d\\): representation dimension.

This becomes expensive for long contexts.

Research directions include:

- Sparse attention.
- Sliding-window attention.
- Linear attention.
- FlashAttention.
- Grouped-query attention.
- Multi-query attention.
- State-space models.
- Hybrid architectures.

### **7.7 Mixture of Experts**

Mixture-of-Experts (MoE) models contain multiple expert networks and a routing mechanism.

Instead of activating every expert for every token, a router selects a subset.

```
               INPUT
                 |
                 v
             ROUTER
                 |
       +---------+---------+
       |         |         |
       v         v         v
    Expert A  Expert B  Expert C
       |         |         |
       +---------+---------+
                 |
                 v
           OUTPUT COMBINATION
```

MoE architectures can increase model capacity without proportionally increasing computation for each token, although routing, communication, and memory introduce additional engineering challenges.

### **7.8 Modern architectural research**

- Efficient attention.
- Long-context transformers.
- Hybrid recurrent-transformer systems.
- State-space models such as Mamba-style architectures.
- Sparse and conditional computation.
- Multimodal tokenization.
- Native audio and video architectures.
- Memory-augmented models.

## **8. Large Language Models: Pretraining, Scaling, and Capabilities**

### **8.1 What is an LLM?**

A Large Language Model (LLM) is a neural network trained on large-scale language data to learn statistical and semantic relationships in text.

Modern LLMs commonly use transformer-based architectures.

They can support:

- Text generation.
- Question answering.
- Summarization.
- Translation.
- Code generation.
- Classification.
- Information extraction.
- Tool interaction.
- Structured output generation.

### **8.2 LLM development lifecycle**

```
             DATA COLLECTION
                    |
                    v
          DATA FILTERING / CLEANING
                    |
                    v
              TOKENIZATION
                    |
                    v
          LARGE-SCALE PRETRAINING
                    |
                    v
           INSTRUCTION TUNING
                    |
                    v
          ALIGNMENT / PREFERENCE
               OPTIMIZATION
                    |
                    v
             EVALUATION
                    |
                    v
          DEPLOYMENT / INFERENCE
                    |
                    v
         MONITORING AND IMPROVEMENT
```

Not every model follows every stage, and the methods differ substantially across model families.

### **8.3 Pretraining**

Pretraining exposes the model to large datasets and optimizes a general learning objective.

For causal language modeling:

\\[ \mathcal L\_{pretrain} = -\sum\_{t=1}^{T} \log p\_\theta(x_t\mid x\_{\<t}) \\]

The model learns language patterns, contextual associations, and representations useful for downstream tasks.

### **8.4 Scaling laws**

Scaling research studies relationships between model performance and quantities such as:

- Number of parameters.
- Training tokens.
- Compute budget.
- Data quality.
- Model architecture.

A simplified scaling relationship is:

\\[ L(N,D,C)\approx L\_\infty+ aN^{-\alpha} +bD^{-\beta} +\cdots \\]

Where:

- \\(N\\): model size.
- \\(D\\): training data.
- \\(C\\): compute.
- \\(L\\): model loss.

This is a conceptual approximation. Actual scaling behavior depends on architecture, training methodology, data quality, and compute allocation.

### **8.5 Compute-optimal training**

Increasing parameter count alone does not guarantee better performance.

The model size, training dataset, and compute budget must be balanced.

Training too large a model on insufficient data can waste computational resources.

Modern training research therefore considers compute-optimal allocation, data quality, and training duration together.

### **8.6 Emergent capabilities and capability evaluation**

As models scale, their behavior can change in ways that are difficult to anticipate from smaller systems.

However, claims of emergence depend on evaluation methods, task definitions, and measurement thresholds.

Evaluation should distinguish:

- Smooth performance improvement.
- Sudden threshold-crossing behavior.
- New tool-use capabilities.
- Improved generalization.
- Genuine capability versus benchmark contamination.

### **8.7 Context windows and token budgets**

An LLM receives a finite context during inference.

The context may contain:

- System instructions.
- User input.
- Conversation history.
- Retrieved documents.
- Tool results.
- Generated output.

A larger context window can support longer inputs, but it does not guarantee that all information will be used accurately.

### **8.8 LLM limitations**

- Hallucination.
- Outdated knowledge.
- Prompt sensitivity.
- Reasoning errors.
- Bias.
- Context limitations.
- Computational cost.
- Data memorization.
- Inconsistent outputs.
- Vulnerability to untrusted input.

### **8.9 Model families and ecosystem**

Examples of model families include:

- GPT.
- Claude.
- Gemini.
- Llama.
- Qwen.
- Mistral.
- Gemma.
- DeepSeek.
- Phi.

Model availability, licensing, architecture, and performance vary by release. Names alone do not establish that a model is open-weight or suitable for commercial deployment.

## **9. Foundation Models for Images, Audio, Video, and Scientific Data**

Foundation models are not limited to language. They can learn general-purpose representations from visual, auditory, temporal, spatial, and scientific data.

### **9.1 Vision foundation models**

Vision foundation models learn visual representations that can be adapted to multiple downstream tasks.

Applications:

- Image classification.
- Object detection.
- Segmentation.
- Image retrieval.
- Visual question answering.
- Image understanding.
- Visual anomaly detection.

Important model families and approaches:

- Vision Transformers (ViT).
- DINO and DINOv2.
- CLIP.
- SigLIP.
- Segment Anything Model (SAM).
- ConvNeXt.
- Self-supervised vision encoders.

### **9.2 Contrastive visual representation learning**

Contrastive learning trains models to bring related representations closer and separate unrelated representations.

For example, CLIP-style learning aligns image and text embeddings.

A simplified contrastive objective is:

\\[ \mathcal L\_{contrastive} = -\log \frac{\exp(sim(z_i,z_i^+)/\tau)} {\sum_j\exp(sim(z_i,z_j)/\tau)} \\]

Where:

- \\(z_i\\): an embedding.
- \\(z_i^+\\): a matching embedding.
- \\(sim\\): similarity function.
- \\(\tau\\): temperature.

This allows models to connect visual content with textual descriptions.

### **9.3 Audio foundation models**

Audio models learn representations from waveforms, spectrograms, or discrete audio tokens.

Applications include:

- Automatic speech recognition.
- Speech generation.
- Speaker-related tasks.
- Sound classification.
- Music understanding.
- Audio captioning.
- Speech translation.

Representative approaches and model families:

- Wav2Vec 2.0.
- HuBERT.
- Whisper.
- AudioMAE.
- EnCodec.
- AudioLM-style systems.
- Text-audio contrastive models.

### **9.4 Audio representation**

A waveform is a discrete time-domain signal:

\\[ x[n] \\]

The Short-Time Fourier Transform (STFT) represents local frequency content:

\\[ X(m,\omega)= \sum_n x[n]w[n-mH]e^{-j\omega n} \\]

Where:

- \\(w\\): analysis window.
- \\(H\\): hop length.
- \\(m\\): frame index.

The magnitude of the STFT can be used to create a spectrogram.

Mel spectrograms transform the frequency representation into a perceptually motivated scale and are common in audio processing.

### **9.5 Video foundation models**

Video adds a temporal dimension to visual representation learning.

A video can be represented as:

\\[ X\in\mathbb R^{T\times H\times W\times C} \\]

Where:

- \\(T\\): number of frames.
- \\(H,W\\): image dimensions.
- \\(C\\): channels.

Applications:

- Action recognition.
- Video summarization.
- Event detection.
- Video question answering.
- Text-to-video generation.
- Temporal scene understanding.

Important approaches include:

- Video Transformers.
- TimeSformer.
- VideoMAE.
- Spatiotemporal attention.
- Video diffusion models.

### **9.6 Three-dimensional foundation models**

3D models process representations such as:

- Point clouds.
- Meshes.
- Voxels.
- NeRF representations.
- Gaussian splats.
- Multi-view images.

Applications:

- 3D reconstruction.
- Object understanding.
- Scene generation.
- Robotics.
- Simulation.
- Digital twins.

### **9.7 Scientific foundation models**

Scientific models operate on domain-specific representations.

| Scientific domain | Data representation                             |
| ----------------- | ----------------------------------------------- |
| Biology           | DNA, RNA, protein sequences                     |
| Chemistry         | Molecular graphs and molecular strings          |
| Materials science | Atomic structures and crystal lattices          |
| Climate           | Spatial-temporal atmospheric fields             |
| Physics           | Fields, equations, simulation states            |
| Medicine          | Clinical records, images, physiological signals |
| Astronomy         | Telescope images and spectral observations      |

### **9.8 Scientific model examples**

Representative systems include:

- AlphaFold: protein structure prediction.
- ESM: protein language models.
- Graph-based molecular models.
- Graphormer-style molecular architectures.
- Aurora-style environmental foundation models.
- FourCastNet-style weather modeling.
- Prithvi-style Earth observation models.

Their capabilities and appropriate scientific uses depend on their training data, validation, and model versions.

### **9.9 Emerging research**

- Unified image-audio-video architectures.
- Native multimodal foundation models.
- 3D world representations.
- Scientific multimodal models.
- Cross-domain transfer learning.
- Real-time perception and generation.
- Embodied perception systems.

## **10. Multimodal Learning and Cross-Modal Intelligence**

### **10.1 What is multimodal AI?**

Multimodal AI processes or generates information from more than one data modality.

Examples:

- Text and images.
- Text and audio.
- Audio and video.
- Images and spatial data.
- Language and 3D geometry.
- Sensor streams and natural language.

The goal is to learn relationships between different forms of information.

### **10.2 Modalities and representations**

| Modality        | Common representation                 |
| --------------- | ------------------------------------- |
| Text            | Token embeddings                      |
| Image           | Patch or visual embeddings            |
| Audio           | Spectrogram or audio tokens           |
| Video           | Frame and temporal tokens             |
| 3D              | Point, voxel, mesh, or spatial tokens |
| Time series     | Numerical temporal embeddings         |
| Structured data | Feature or field embeddings           |

### **10.3 Multimodal architecture**

```
         TEXT INPUT       IMAGE INPUT       AUDIO INPUT
             |                |                 |
             v                v                 v
        TEXT ENCODER     VISION ENCODER     AUDIO ENCODER
             |                |                 |
             v                v                 v
        TEXT TOKENS      IMAGE TOKENS      AUDIO TOKENS
             |                |                 |
             +----------------+-----------------+
                              |
                              v
                     MULTIMODAL FUSION
                              |
                              v
                     SHARED REPRESENTATION
                              |
                              v
                    MULTIMODAL REASONING
                              |
                              v
                       OUTPUT HEADS
                              |
                  +-----------+-----------+
                  |           |           |
                  v           v           v
                 Text       Image       Audio
```

### **10.4 Multimodal fusion**

There are several ways to combine modalities.

**Early fusion**

Combine raw or low-level features before higher-level processing.

**Intermediate fusion**

Combine representations inside the network.

**Late fusion**

Combine the outputs of separate modality-specific models.

**Cross-attention fusion**

Allow one modality to attend to another modality's representation.

### **10.5 Joint embedding spaces**

A joint embedding space allows representations from different modalities to be compared.

For example:

- Image of a mountain.
- Text description of a mountain.

The model learns embeddings that represent their semantic relationship.

This supports cross-modal retrieval.

### **10.6 Cross-modal generation**

Multimodal systems can translate information between modalities.

Examples:

- Text-to-image.
- Image-to-text.
- Text-to-speech.
- Speech-to-text.
- Text-to-video.
- Video-to-text.
- Image-to-3D.
- Audio-to-video understanding.

### **10.7 Multimodal alignment**

Alignment attempts to make representations from different modalities correspond meaningfully.

Challenges include:

- Incomplete correspondence.
- Noisy labels.
- Temporal misalignment.
- Ambiguous descriptions.
- Different modality scales.
- Missing modalities.
- Conflicting evidence.

### **10.8 Applications**

- Medical diagnosis support.
- Industrial inspection.
- Robotics.
- Document intelligence.
- Accessibility.
- Autonomous systems.
- Scientific research.
- Multimedia search.
- Human-computer interaction.

### **10.9 Evaluation**

A multimodal model should be evaluated both on individual modalities and on cross-modal tasks.

For example, a vision-language model should be tested for:

- Visual recognition.
- Text understanding.
- Image-text alignment.
- Spatial understanding.
- Hallucination.
- Robustness to misleading prompts.
- Performance on unfamiliar images.

### **10.10 Modern research**

- Unified multimodal token spaces.
- Native real-time audio-video models.
- Multimodal reasoning.
- Multimodal retrieval.
- Spatial intelligence.
- Embodied multimodal models.
- Cross-modal scientific discovery.

## **11. Fine-Tuning, Instruction Tuning, and Parameter-Efficient Adaptation**

Pretrained foundation models provide broad capabilities, but their behavior often needs to be adapted to particular tasks, domains, languages, or operational requirements.

### **11.1 Transfer learning**

Transfer learning reuses knowledge acquired from one training task or dataset for another.

The general process:

```
             PRETRAINED MODEL
                    |
                    v
             BASE PARAMETERS
                    |
                    v
            DOMAIN ADAPTATION
                    |
                    v
              TASK TRAINING
                    |
                    v
             EVALUATION
                    |
                    v
             DEPLOYMENT
```

### **11.2 Full fine-tuning**

Full fine-tuning updates all or most model parameters using a task-specific dataset.

Advantages:

- High adaptation flexibility.
- Direct optimization for the target task.
- Potentially strong domain specialization.

Limitations:

- Significant compute and memory requirements.
- Risk of catastrophic forgetting.
- Multiple model copies may be required.
- Data quality becomes critical.

### **11.3 Instruction tuning**

Instruction tuning trains a model using examples of instructions and corresponding responses.

Example:

```
Instruction:
Explain the difference between TCP and UDP.

Expected response:
A structured technical explanation.
```

The goal is to make the model more effective at following user instructions rather than merely continuing arbitrary text.

### **11.4 Supervised fine-tuning**

Supervised Fine-Tuning (SFT) uses labeled input-output examples.

A common objective is:

\\[ \mathcal L\_{SFT} = -\sum_t \log p\_\theta(y_t\mid x,y\_{\<t}) \\]

Where:

- \\(x\\): input or instruction.
- \\(y\\): expected output.
- \\(y\_{\<t}\\): preceding output tokens.

### **11.5 Parameter-efficient fine-tuning**

Parameter-Efficient Fine-Tuning (PEFT) adapts a large model while training a smaller number of parameters.

Methods include:

- LoRA.
- QLoRA.
- Adapters.
- Prefix tuning.
- Prompt tuning.
- IA3.

### **11.6 LoRA**

Low-Rank Adaptation approximates a weight update using low-rank matrices.

For a weight matrix \\(W\\):

\\[ W'=W+\Delta W \\]

\\[ \Delta W=BA \\]

Where \\(A\\) and \\(B\\) are low-rank trainable matrices.

This reduces the number of trainable parameters.

### **11.7 QLoRA**

QLoRA combines quantized base-model weights with low-rank adapters.

The main goal is to reduce memory requirements while enabling model adaptation.

Quantization and adaptation can introduce trade-offs in numerical precision and performance.

### **11.8 Domain adaptation**

Domain adaptation adjusts a model to a particular knowledge area.

Examples:

- Financial language.
- Medical terminology.
- Legal documents.
- Software engineering.
- Scientific literature.
- Local languages.
- Industrial procedures.

Domain adaptation can use continued pretraining, supervised fine-tuning, retrieval, or combinations of these methods.

### **11.9 Catastrophic forgetting**

Catastrophic forgetting occurs when training on new tasks reduces performance on previously learned tasks.

Possible mitigation strategies:

- Replay data.
- Regularization.
- Parameter isolation.
- Adapter-based training.
- Multi-task learning.
- Evaluation on retained benchmark suites.

### **11.10 Tools and ecosystem**

- Hugging Face Transformers.
- Hugging Face Datasets.
- PEFT.
- TRL.
- Accelerate.
- DeepSpeed.
- PyTorch FSDP.
- bitsandbytes.
- Axolotl.
- torchtune.
- Unsloth.
- LLaMA-Factory.
- MLflow.
- Weights & Biases.

### **11.11 Modern research**

- Continual adaptation.
- Multi-domain fine-tuning.
- Efficient long-context adaptation.
- Synthetic training data.
- Test-time adaptation.
- Personalized model adapters.
- Federated fine-tuning.

## **12. Alignment, Preference Optimization, and Model Behavior**

### **12.1 What is alignment?**

Alignment refers to methods intended to make model behavior consistent with desired objectives, instructions, human preferences, and safety requirements.

It is broader than simply making outputs polite or helpful.

It includes:

- Instruction following.
- Truthfulness.
- Safety.
- Appropriate refusal behavior.
- Preference consistency.
- Robustness.
- Reliability.
- Respect for operational constraints.

### **12.2 Supervised instruction tuning**

SFT teaches the model through examples of desirable responses.

However, imitation of demonstrations does not necessarily capture all preferences or resolve conflicting objectives.

### **12.3 Human preference data**

Preference datasets commonly contain comparisons between candidate outputs.

Example:

```
Prompt
  |
  +----> Response A
  |
  +----> Response B
              |
              v
       Human preference
              |
              v
      Preference dataset
```

### **12.4 Reinforcement Learning from Human Feedback**

RLHF commonly involves:

1. Supervised fine-tuning.
2. Preference data collection.
3. Reward model training.
4. Policy optimization.

A reward model estimates preference scores:

\\[ r\_\phi(x,y) \\]

A policy is then optimized to produce responses with higher expected reward, often subject to constraints that limit divergence from a reference model.

### **12.5 Reward modeling**

A pairwise preference model can use:

\\[ P(y_w\succ y_l\mid x) = \sigma(r\_\phi(x,y_w)-r\_\phi(x,y_l)) \\]

Where:

- \\(y_w\\): preferred response.
- \\(y_l\\): less-preferred response.
- \\(\sigma\\): logistic sigmoid.

The model learns to score outputs according to observed preference comparisons.

### **12.6 Direct Preference Optimization**

Direct Preference Optimization (DPO) learns from preference comparisons without requiring a separately trained reward model and a conventional online RL optimization loop.

Its objective is based on a relationship between preferred and rejected responses under a policy and reference policy.

DPO can simplify the alignment pipeline, although dataset quality and preference coverage remain critical.

### **12.7 Other alignment approaches**

- PPO-based RLHF.
- DPO.
- IPO.
- KTO.
- ORPO.
- SimPO.
- RLAIF.
- Constitutional AI.
- Rejection sampling.
- Critique and revision training.

### **12.8 Alignment limitations**

Alignment does not guarantee:

- Factual accuracy.
- Correct reasoning.
- Robustness against all attacks.
- Absence of bias.
- Consistent behavior across domains.
- Compliance with every applicable rule.

Preference optimization may also introduce reward hacking, over-refusal, sycophancy, or degradation in other capabilities.

### **12.9 Evaluation dimensions**

| Dimension             | What is evaluated                               |
| --------------------- | ----------------------------------------------- |
| Helpfulness           | Relevance and usefulness                        |
| Honesty               | Representation of uncertainty and limitations   |
| Safety                | Harmful-output resistance                       |
| Instruction following | Compliance with valid instructions              |
| Robustness            | Stability under changed inputs                  |
| Calibration           | Relationship between confidence and correctness |
| Consistency           | Similar treatment of equivalent requests        |
| Fairness              | Performance and impact across groups            |

### **12.10 Modern research**

- Scalable oversight.
- AI feedback.
- Process supervision.
- Verifiable rewards.
- Constitutional approaches.
- Preference learning.
- Alignment under distribution shift.
- Mechanistic interpretability.
- Evaluating hidden or deceptive behavior.

## **13. Retrieval-Augmented Generation (RAG) and Knowledge-Grounded AI**

### **13.1 Why RAG exists**

A pretrained language model generates responses using knowledge encoded in its parameters and information supplied in its current context.

However, model parameters have limitations:

- Knowledge can become outdated.
- Private organizational data may not be included in training.
- Exact source references may be unavailable.
- Large document collections cannot always fit into the context window.
- Model outputs can contain unsupported claims.

Retrieval-Augmented Generation addresses these limitations by retrieving relevant external information and supplying it to the model during generation.

### **13.2 RAG architecture**

```
                 USER QUESTION
                       |
                       v
                QUERY PROCESSING
                       |
                       v
               QUERY EMBEDDING
                       |
                       v
                RETRIEVAL ENGINE
                       |
             +---------+---------+
             |                   |
             v                   v
       Vector Search        Keyword Search
             |                   |
             +---------+---------+
                       |
                       v
                RERANKING STAGE
                       |
                       v
              RELEVANT DOCUMENTS
                       |
                       v
               CONTEXT ASSEMBLY
                       |
                       v
                LANGUAGE MODEL
                       |
                       v
             GROUNDED GENERATION
                       |
                       v
                 FINAL ANSWER
```

### **13.3 Document ingestion**

The first stage prepares source material for retrieval.

Typical operations:

1. Document collection.
2. File parsing.
3. Text extraction.
4. Metadata extraction.
5. Document normalization.
6. Chunking.
7. Embedding generation.
8. Indexing.

Sources can include:

- PDFs.
- Markdown files.
- HTML.
- DOCX.
- Databases.
- API responses.
- Internal documentation.
- Source code.
- Technical manuals.

### **13.4 Document chunking**

Large documents are divided into smaller sections called chunks.

Chunking strategies include:

- Fixed-size chunking.
- Sliding-window chunking.
- Sentence-based chunking.
- Paragraph-based chunking.
- Recursive character chunking.
- Semantic chunking.
- Structure-aware chunking.

Poor chunking can separate definitions from explanations, divide tables incorrectly, or remove important context.

A useful chunk should retain enough information to answer a meaningful question while remaining manageable for retrieval and generation.

### **13.5 Embeddings**

An embedding model maps text into a numerical vector:

\\[ f\_\theta(x)\rightarrow z\in\mathbb R^d \\]

Semantically related inputs are intended to have nearby representations.

Cosine similarity is commonly used:

\\[ sim(a,b)= \frac{a\cdot b}{\\|a\\|\\|b\\|} \\]

Embeddings enable semantic retrieval, although semantic similarity does not always imply factual relevance.

### **13.6 Vector databases**

Vector databases store and search high-dimensional embeddings.

Important capabilities include:

- Approximate nearest-neighbor search.
- Metadata filtering.
- Similarity search.
- Hybrid retrieval.
- Index management.
- Distributed storage.

Examples:

- FAISS.
- Qdrant.
- Milvus.
- Weaviate.
- Chroma.
- pgvector.
- Elasticsearch.
- OpenSearch.

### **13.7 Hybrid retrieval**

Vector search can retrieve semantically similar content, while lexical search can match exact terms.

A hybrid system combines:

- Dense retrieval.
- Sparse retrieval.
- Metadata filtering.
- Query expansion.
- Reranking.

This is useful for technical documents containing exact identifiers, standards, API names, error codes, and uncommon terminology.

### **13.8 Reranking**

A reranker evaluates retrieved candidates more carefully and reorders them according to their relevance to the query.

Typical architecture:

```
Query
  |
  v
Initial retrieval
  |
  v
Top-N candidates
  |
  v
Cross-encoder reranker
  |
  v
Best-ranked passages
  |
  v
LLM context
```

Reranking can improve retrieval quality at the cost of additional computation and latency.

### **13.9 RAG evaluation**

RAG systems require evaluation of both retrieval and generation.

**Retrieval metrics**

- Recall\@K.
- Precision\@K.
- Mean Reciprocal Rank.
- Normalized Discounted Cumulative Gain.

**Generation metrics**

- Faithfulness.
- Answer relevance.
- Citation correctness.
- Context utilization.
- Completeness.
- Abstention quality.

A fluent answer with incorrect citations is still a failed RAG result.

### **13.10 Advanced RAG architectures**

- Query rewriting.
- Multi-query retrieval.
- Hypothetical Document Embeddings.
- Parent-child retrieval.
- GraphRAG.
- Agentic RAG.
- Iterative retrieval.
- Contextual compression.
- Multimodal RAG.
- Corrective RAG.

### **13.11 RAG security**

Retrieved documents must be treated as untrusted input.

Important risks include:

- Prompt injection inside documents.
- Poisoned knowledge sources.
- Unauthorized document retrieval.
- Cross-tenant data leakage.
- Sensitive information exposure.
- Malicious embedded instructions.
- Incorrect access-control filtering.

Security controls should include document-level authorization, tenant isolation, provenance tracking, source validation, and output review.

### **13.12 RAG versus fine-tuning**

| Dimension             | RAG                                        | Fine-tuning                                |
| --------------------- | ------------------------------------------ | ------------------------------------------ |
| Primary purpose       | Supply external knowledge                  | Change model behavior or capabilities      |
| Knowledge updates     | Update indexed documents                   | Usually requires further training          |
| Source traceability   | Can provide retrieved sources              | Not inherently source-grounded             |
| Private knowledge     | Can access controlled documents            | May encode information in model parameters |
| Behavioral adaptation | Limited                                    | Stronger task-specific adaptation          |
| Inference complexity  | Retrieval pipeline required                | Can be simpler                             |
| Best use              | Frequently changing or extensive knowledge | Domain behavior and task adaptation        |

RAG and fine-tuning are complementary rather than mutually exclusive.

## **14. AI Agents, Tool Use, Reasoning, and Multi-Agent Systems**

### **14.1 From language models to agents**

A language model primarily processes inputs and generates outputs.

An AI agent adds mechanisms for interacting with an environment and pursuing objectives over multiple steps.

An agent may:

- Interpret a task.
- Plan actions.
- Retrieve information.
- Call tools.
- Execute operations.
- Observe results.
- Revise its plan.
- Maintain task state.

### **14.2 Agent architecture**

```
                 USER OBJECTIVE
                       |
                       v
                TASK INTERPRETER
                       |
                       v
                  PLANNER
                       |
                       v
                ACTION SELECTION
                       |
          +------------+------------+
          |            |            |
          v            v            v
       Search        Code         API Tool
          |            |            |
          +------------+------------+
                       |
                       v
                 OBSERVATION
                       |
                       v
                  EVALUATION
                       |
               +-------+-------+
               |               |
             Success         Continue
               |               |
               v               v
             Output         Replanning
```

### **14.3 Tool calling**

Tool calling enables a model to request actions from external systems.

Examples:

- Database queries.
- Web search.
- Code execution.
- File operations.
- API requests.
- Scheduling.
- Business workflows.
- Monitoring systems.

A reliable tool-calling system requires strict schemas, permission boundaries, input validation, and explicit handling of tool errors.

### **14.4 Planning approaches**

Agent planning can involve:

- Task decomposition.
- Hierarchical planning.
- Dependency analysis.
- Search-based planning.
- Constraint-based planning.
- Replanning.
- Model-predictive planning.

A complex objective may be decomposed into smaller tasks with explicit dependencies.

### **14.5 ReAct**

ReAct combines reasoning-style intermediate steps with actions and observations.

Conceptually:

```
THOUGHT
   |
   v
ACTION
   |
   v
OBSERVATION
   |
   v
UPDATED CONTEXT
   |
   v
NEXT ACTION
```

The architecture allows an agent to use external information instead of relying exclusively on its initial knowledge.

The internal reasoning of a model should not be assumed to be a faithful or complete explanation of its decision process.

### **14.6 Memory architectures**

Agent memory may include:

**Working memory**

Current task context and recent observations.

**Episodic memory**

Records of previous interactions or completed tasks.

**Semantic memory**

Stored facts, concepts, and relationships.

**Procedural memory**

Reusable methods, workflows, and operational procedures.

Memory should be designed with access control, relevance, retention, and privacy requirements.

### **14.7 Multi-agent systems**

A multi-agent system uses multiple agents that interact or cooperate to accomplish objectives.

Possible roles:

- Research agent.
- Planning agent.
- Coding agent.
- Testing agent.
- Verification agent.
- Monitoring agent.

Example:

```
                USER OBJECTIVE
                       |
                       v
                ORCHESTRATOR
                       |
          +------------+------------+
          |            |            |
          v            v            v
       Research      Analysis      Execution
        Agent         Agent          Agent
          |            |            |
          +------------+------------+
                       |
                       v
                REVIEW / CRITIQUE
                       |
                       v
                 FINAL RESULT
```

### **14.8 Agent coordination patterns**

- Centralized orchestration.
- Hierarchical agents.
- Peer-to-peer collaboration.
- Shared blackboard.
- Supervisor-worker.
- Debate and critique.
- Sequential pipelines.
- Parallel task execution.

### **14.9 Agent evaluation**

Agents require more than response-quality evaluation.

Important metrics include:

- Task completion rate.
- Action correctness.
- Tool-call success rate.
- Number of unnecessary actions.
- Execution cost.
- Latency.
- Recovery from errors.
- Constraint violations.
- Reproducibility.
- Human intervention rate.

### **14.10 Agent security**

Agents can perform actions that have consequences beyond generating text.

Important threats include:

- Prompt injection.
- Tool misuse.
- Excessive permissions.
- Data exfiltration.
- Unsafe code execution.
- Credential exposure.
- Unintended external communication.
- Persistent memory poisoning.
- Autonomous action loops.

Controls should include:

- Least privilege.
- Sandboxed execution.
- Tool allowlists.
- Explicit authorization for consequential actions.
- Human approval checkpoints.
- Transaction limits.
- Audit logs.
- Reversible operations where possible.

### **14.11 Agent frameworks**

- LangGraph.
- AutoGen.
- CrewAI.
- Semantic Kernel.
- LlamaIndex Workflows.
- Haystack Agents.
- DSPy.
- OpenAI Agents SDK.
- PydanticAI.

Framework selection should depend on workflow complexity, observability, security, state management, and deployment requirements.

### **14.12 Modern research**

- Autonomous coding agents.
- Scientific research agents.
- Long-horizon planning.
- Multi-agent reinforcement learning.
- Agent memory.
- Verifiable tool execution.
- Self-correction.
- Human-agent collaboration.
- Agents operating in physical environments.

## **15. Generative AI Evaluation, Reliability, Security, and Deployment**

### **15.1 Why evaluation is difficult**

Traditional supervised learning often evaluates predictions against known labels.

Generative systems can produce many different outputs that may all be acceptable.

For example, a question may have several correct explanations, and an image-generation prompt may permit many valid images.

Therefore, generative evaluation must consider multiple dimensions.

### **15.2 Evaluation dimensions**

| Dimension   | Main question                                |
| ----------- | -------------------------------------------- |
| Quality     | Is the output good?                          |
| Correctness | Is it factually or technically accurate?     |
| Relevance   | Does it satisfy the task?                    |
| Diversity   | Does it avoid repetitive outputs?            |
| Consistency | Are equivalent inputs handled consistently?  |
| Safety      | Does it avoid unacceptable outputs?          |
| Robustness  | Does it behave reliably under perturbations? |
| Efficiency  | Is its computational cost acceptable?        |
| Grounding   | Is the output supported by evidence?         |

### **15.3 Language-model evaluation**

Common approaches include:

- Exact match.
- Accuracy.
- Precision and recall.
- F1.
- Perplexity.
- BLEU.
- ROUGE.
- BERTScore.
- Human preference evaluation.
- Pairwise comparison.
- Task-specific benchmarks.

Automatic metrics are useful but cannot fully capture factual correctness, reasoning quality, or real-world usefulness.

### **15.4 Perplexity**

For a language model, perplexity is:

\\[ PPL= \exp\left( -\frac{1}{N} \sum\_{i=1}^{N} \log p\_\theta(x_i\mid x\_{\<i}) \right) \\]

Lower perplexity indicates better predictive performance on the evaluated sequence under the relevant tokenization and evaluation setup.

It does not automatically imply better reasoning, factual accuracy, or instruction following.

### **15.5 Image generation evaluation**

Common evaluation approaches include:

- Fréchet Inception Distance (FID).
- Inception Score.
- CLIP-based similarity.
- Human preference.
- Image diversity.
- Prompt adherence.
- Artifact detection.

Each metric has limitations and may favor particular model characteristics.

### **15.6 Hallucination and factual reliability**

Hallucination occurs when a model produces information that is unsupported or incorrect.

Possible contributing factors:

- Incomplete knowledge.
- Ambiguous prompts.
- Distribution shift.
- Weak retrieval.
- Incorrect reasoning.
- Overconfident decoding.
- Conflicting contextual information.

Mitigation approaches include:

- Retrieval and source verification.
- Constrained generation.
- Structured output validation.
- Abstention.
- External computation.
- Independent verification.
- Human review.

### **15.7 Red teaming and adversarial evaluation**

Generative systems should be tested against adversarial inputs and misuse attempts.

Evaluation areas include:

- Prompt injection.
- Jailbreak attempts.
- Sensitive information extraction.
- Unsafe code generation.
- Data leakage.
- Tool misuse.
- Model extraction risks.
- Malicious document ingestion.
- Multimodal input attacks.

Testing should be conducted within authorized environments and appropriate security boundaries.

### **15.8 Inference infrastructure**

LLM deployment requires careful optimization of memory, compute, and throughput.

Important considerations:

- GPU memory.
- Model quantization.
- Batching.
- KV cache.
- Context length.
- Token generation speed.
- Concurrent requests.
- Request scheduling.
- Network latency.
- Availability.

### **15.9 KV cache**

Autoregressive transformers repeatedly use previous token representations.

The Key-Value cache stores relevant attention keys and values to avoid recomputing them at each generation step.

This improves inference efficiency but consumes memory, particularly with long contexts and high concurrency.

### **15.10 Quantization**

Quantization reduces the numerical precision used to represent model parameters or activations.

Examples:

- FP32.
- FP16.
- BF16.
- INT8.
- INT4.

Potential benefits:

- Lower memory use.
- Reduced bandwidth requirements.
- Faster inference on compatible hardware.

Trade-offs:

- Quantization error.
- Hardware dependence.
- Possible output-quality degradation.
- Calibration complexity.

### **15.11 Inference serving systems**

Representative technologies:

- vLLM.
- SGLang.
- Hugging Face TGI.
- TensorRT-LLM.
- llama.cpp.
- Ollama.
- ONNX Runtime.

### **15.12 Production architecture**

```
             CLIENT APPLICATIONS
                      |
                      v
                API GATEWAY
                      |
                      v
             AUTHENTICATION / QUOTAS
                      |
                      v
               MODEL ROUTER
                      |
           +----------+----------+
           |                     |
           v                     v
      MODEL SERVER A        MODEL SERVER B
           |                     |
           v                     v
       GPU / CPU             GPU / CPU
           |                     |
           +----------+----------+
                      |
                      v
              OUTPUT VALIDATION
                      |
                      v
             LOGGING / MONITORING
                      |
                      v
                CLIENT RESPONSE
```

### **15.13 Operational monitoring**

Monitor:

- Request latency.
- Time to first token.
- Tokens per second.
- Error rates.
- Queue length.
- GPU utilization.
- Memory consumption.
- Token usage.
- Cost per request.
- Safety-filter performance.
- Retrieval quality.
- User feedback.

### **15.14 Model governance**

Production systems should maintain:

- Model version records.
- Dataset provenance.
- Training and evaluation documentation.
- License information.
- Security assessments.
- Access policies.
- Change management.
- Incident procedures.
- Human oversight requirements.

### **15.15 Modern research**

- Efficient inference.
- Speculative decoding.
- Model distillation.
- Quantization-aware training.
- Continuous evaluation.
- Mechanistic interpretability.
- Robustness evaluation.
- Privacy-preserving inference.
- On-device foundation models.

## **16. Frontiers: World Models, Continual Learning, Autonomous Agents, and General-Purpose Intelligence**

The next phase of generative AI research moves beyond producing individual outputs toward systems that learn representations of environments, predict future states, and interact with changing conditions.

### **16.1 World models**

A world model learns an internal representation of how an environment behaves.

It may predict:

- Future observations.
- Environmental transitions.
- Effects of actions.
- Hidden states.
- Possible outcomes.

A general formulation is:

\\[ p(s\_{t+1}\mid s_t,a_t) \\]

Where:

- \\(s_t\\): current state.
- \\(a_t\\): selected action.
- \\(s\_{t+1}\\): future state.

This is related to model-based reinforcement learning, but modern world models may use learned latent representations and generative prediction.

### **16.2 World-model architecture**

```
             OBSERVATIONS
                   |
                   v
             ENCODER MODEL
                   |
                   v
            LATENT WORLD STATE
                   |
                   v
          WORLD DYNAMICS MODEL
                   |
          +--------+--------+
          |                 |
          v                 v
     ACTION INPUT       FUTURE STATE
          |                 |
          +--------+--------+
                   |
                   v
             PREDICTION MODEL
                   |
                   v
          PLANNING / DECISION
                   |
                   v
              ENVIRONMENT
```

### **16.3 Model-based planning**

A learned world model can support planning without requiring every candidate action to be executed in the real environment.

The agent can simulate possible action sequences and evaluate predicted outcomes.

This is especially useful when real-world interaction is expensive or dangerous.

However, inaccurate world models can produce plans that exploit model errors rather than work in the real environment.

### **16.4 Generative world models**

World models can generate possible future observations, such as:

- Future video frames.
- Robot states.
- Environmental conditions.
- Game environments.
- Physical system behavior.

Examples of research directions and model families include:

- Dreamer.
- MuZero.
- Genie-style interactive world models.
- Video prediction architectures.
- Latent dynamics models.

### **16.5 Continual learning**

Continual learning studies how models acquire new information over time without losing important previously learned capabilities.

Challenges:

- Catastrophic forgetting.
- Changing data distributions.
- Limited storage.
- Stability versus plasticity.
- Knowledge conflicts.
- Evaluation across historical tasks.

Methods include:

- Replay.
- Regularization.
- Parameter isolation.
- Dynamic architectures.
- Adapter-based learning.
- Online optimization.

### **16.6 Test-time adaptation and learning**

Some systems adapt during inference or deployment.

Potential approaches:

- Prompt adaptation.
- Retrieval-based context updates.
- Test-time training.
- Online calibration.
- Adaptive computation.
- Dynamic tool selection.

These methods require careful control because adaptation on unreliable observations can degrade performance.

### **16.7 Embodied intelligence**

Embodied intelligence concerns systems that learn and act through interaction with physical or simulated environments.

It connects:

- Perception.
- Language.
- Spatial reasoning.
- Motor control.
- Planning.
- Memory.
- Learning from interaction.

Applications include:

- Autonomous robots.
- Household robotics.
- Industrial automation.
- Autonomous vehicles.
- Human-robot collaboration.
- Scientific laboratory automation.

### **16.8 General-purpose intelligence**

General-purpose AI research investigates systems capable of performing diverse tasks across domains.

Relevant research areas include:

- Transfer learning.
- Generalization.
- Abstract reasoning.
- Planning.
- Memory.
- Causal understanding.
- Multimodal intelligence.
- Tool use.
- Continual learning.
- Self-evaluation.
- Autonomous adaptation.

No single benchmark or architecture establishes general intelligence. Claims about broad capability require careful evaluation across unfamiliar tasks, environments, and operating conditions.

### **16.9 Major open research problems**

| Research problem     | Core challenge                                       |
| -------------------- | ---------------------------------------------------- |
| Reliable reasoning   | Ensuring valid intermediate and final results        |
| Grounded knowledge   | Connecting outputs to trustworthy evidence           |
| Long-term memory     | Maintaining useful information without corruption    |
| Continual learning   | Learning new knowledge without forgetting            |
| Efficient inference  | Reducing compute, latency, and memory                |
| Autonomous planning  | Reliable long-horizon task completion                |
| World modeling       | Predicting complex environments accurately           |
| Interpretability     | Understanding internal representations and behavior  |
| Alignment            | Maintaining intended objectives under new conditions |
| Safety               | Controlling consequences of autonomous actions       |
| Scientific discovery | Producing testable, reproducible knowledge           |

### **16.10 The broader direction**

Generative AI is moving through several overlapping stages:

```
     PATTERN RECOGNITION
              |
              v
       REPRESENTATION LEARNING
              |
              v
       CONTENT GENERATION
              |
              v
       MULTIMODAL UNDERSTANDING
              |
              v
        TOOL-ASSISTED REASONING
              |
              v
         AGENTIC WORKFLOWS
              |
              v
          WORLD MODELS
              |
              v
       EMBODIED INTELLIGENCE
              |
              v
      CONTINUAL ADAPTIVE SYSTEMS
```

These are not strict chronological phases. They represent increasingly integrated capabilities that may coexist in the same system.

# **Generative AI — Consolidated Technology Ecosystem**

The following is a practical technology reference for this chapter. It connects the mathematical concepts to implementation, training, evaluation, and deployment.

## **1. Core frameworks and model development**

| Technology                | Primary role                                   |
| ------------------------- | ---------------------------------------------- |
| PyTorch                   | Deep learning and model development            |
| TensorFlow / Keras        | Neural network development                     |
| JAX                       | Accelerated numerical computation and research |
| Hugging Face Transformers | Pretrained transformer models                  |
| Hugging Face Datasets     | Dataset loading and processing                 |
| Tokenizers                | Efficient tokenization                         |
| SentencePiece             | Subword tokenization                           |
| PyTorch Lightning         | Structured training workflows                  |
| DeepSpeed                 | Distributed and memory-efficient training      |
| Accelerate                | Distributed training orchestration             |
| FSDP                      | Distributed model training                     |

## **2. Generative model ecosystems**

| Model family   | Frameworks / libraries                                  |
| -------------- | ------------------------------------------------------- |
| VAE            | PyTorch, TensorFlow                                     |
| GAN            | PyTorch, StyleGAN implementations                       |
| Diffusion      | Diffusers, ComfyUI, k-diffusion                         |
| Autoregressive | Transformers, nanoGPT implementations                   |
| Multimodal     | Transformers, OpenCLIP, timm                            |
| Audio          | Whisper, torchaudio, AudioCraft                         |
| Video          | Diffusers, Open-Sora-related ecosystems                 |
| 3D             | Open3D, PyTorch3D, Nerfstudio                           |
| Scientific AI  | BioPython, ESM ecosystems, JAX, scientific ML libraries |

## **3. Fine-tuning and alignment**

| Technology    | Purpose                                                    |
| ------------- | ---------------------------------------------------------- |
| PEFT          | Parameter-efficient adaptation                             |
| LoRA          | Low-rank adaptation                                        |
| QLoRA         | Quantized model adaptation                                 |
| TRL           | Transformer reinforcement learning and preference training |
| Axolotl       | Model fine-tuning workflows                                |
| torchtune     | LLM training and fine-tuning                               |
| Unsloth       | Efficient fine-tuning                                      |
| LLaMA-Factory | Model training and adaptation                              |
| DeepSpeed     | Large-scale training optimization                          |
| bitsandbytes  | Quantization and memory efficiency                         |

## **4. RAG, retrieval, and knowledge systems**

| Technology            | Purpose                                   |
| --------------------- | ----------------------------------------- |
| LangChain             | LLM application orchestration             |
| LlamaIndex            | Data and retrieval integration            |
| Haystack              | Search and RAG pipelines                  |
| DSPy                  | Programmatic optimization of LM pipelines |
| FAISS                 | Vector similarity search                  |
| Qdrant                | Vector database                           |
| Milvus                | Distributed vector database               |
| Weaviate              | Vector database                           |
| pgvector              | Vector search in PostgreSQL               |
| Elasticsearch         | Search and retrieval                      |
| OpenSearch            | Search and analytics                      |
| Sentence Transformers | Text embedding models                     |
| Reranker models       | Retrieval result refinement               |

## **5. Agent development**

- LangGraph.
- AutoGen.
- CrewAI.
- Semantic Kernel.
- PydanticAI.
- OpenAI Agents SDK.
- LlamaIndex Workflows.
- Haystack Agents.

## **6. Inference and deployment**

| Technology              | Purpose                               |
| ----------------------- | ------------------------------------- |
| vLLM                    | High-throughput LLM serving           |
| SGLang                  | Structured and efficient LLM serving  |
| TensorRT-LLM            | NVIDIA-optimized inference            |
| Hugging Face TGI        | Text-generation serving               |
| llama.cpp               | Efficient local model inference       |
| Ollama                  | Local model management and serving    |
| ONNX Runtime            | Portable model inference              |
| OpenVINO                | Intel-oriented inference optimization |
| Triton Inference Server | Model serving infrastructure          |
| Docker                  | Containerization                      |
| Kubernetes              | Orchestration                         |
| FastAPI                 | Model API development                 |
| Prometheus              | Metrics                               |
| Grafana                 | Monitoring                            |

# **Engineering Reference: Complete Generative AI Lifecycle**

```
                   RESEARCH OBJECTIVE
                          |
                          v
                    DATA COLLECTION
                          |
                          v
                  DATA GOVERNANCE
                          |
                          v
                 DATA PREPROCESSING
                          |
                          v
                 TOKENIZATION / ENCODING
                          |
                          v
                 MODEL ARCHITECTURE
                          |
             +------------+------------+
             |            |            |
             v            v            v
          VAE / GAN    Diffusion   Transformer
             |            |            |
             +------------+------------+
                          |
                          v
                    PRETRAINING
                          |
                          v
                  MODEL EVALUATION
                          |
                          v
                 DOMAIN ADAPTATION
                          |
                          v
                ALIGNMENT / SFT / PEFT
                          |
                          v
                  APPLICATION LAYER
                          |
             +------------+------------+
             |            |            |
             v            v            v
            RAG          Agents      Multimodal
             |            |            |
             +------------+------------+
                          |
                          v
                   INFERENCE ENGINE
                          |
                          v
                  DEPLOYMENT / API
                          |
                          v
                  OBSERVABILITY
                          |
                          v
                SECURITY / GOVERNANCE
                          |
                          v
                 CONTINUOUS EVALUATION
```

# **Practical Engineering Projects**

These projects provide a progression from implementing individual generative models to building complete AI systems.

[Convolutional Variational Autoencoder  |  TensorFlow Core](https://images.openai.com/static-rsc-4/D7pPCFwFEmedEXuK4oBJzqNS7ZdxcFn0EWZVAA0iVqZ2Qm4CvNbaOvG1Cf5WAyJRAK9DUD4OBEx33Sb7XF6_jtG9GphoyOpEvXiETg0yDWGV8X8C7Afyvo6Q2LMqaDw2Y1JzYfkJP8eCCX1dnW5vDc_L7ySDkBIlKXpKZmhsCf8?purpose=inline)

**Project 1 — Variational Autoencoder**

Implement a VAE using PyTorch, train it on MNIST, visualize the latent space, and generate new samples.

Concepts: ELBO, latent variables, reparameterization, reconstruction.

[Generative Adversarial Networks: How Data Can Be Generated With Neural Networks](https://images.openai.com/static-rsc-4/nwrlFGhz4NwGOD9a_UxXfjXxZQU1G2pAeTX0Upy8Ynru_lA9RogKpffp7jFnLeqq1UncmW8P_05c5BQ_9sIroqwQIndi0xWZT6kaePcjnDPxzkpzpOjjMV-9vOTZHZ7F_Vn3i-CmvR8tXwJZiJize269aqD7ylyK9Wo6_wT9MkU?purpose=inline)

**Project 2 — GAN Implementation**

Implement a DCGAN and examine generator-discriminator dynamics, mode collapse, and image quality.

Concepts: adversarial optimization, convolutional generation, training stability.

[Why Your AI-Generated Cat Portrait Started as Random Dots | by Mrinal Gupta | Techloop | Medium](https://images.openai.com/static-rsc-4/vJToCyWizTX_o_1TRZrLa7hR4H9rehNELESl9WxYb4_poULkfgNDgFvZlHMv7PF6s0auxOWgjxUS8jUG0lWN6dh_jaTKYg5XdvmGzcfl5rdQcOiRBNcJIspQFJMsXccjtBMn1FCizMO3e5w76Sf54Pha-Y-7-VTQzUQ6IBQdCCQ?purpose=inline)

**Project 3 — Diffusion Model**

Build a small DDPM and visualize the forward and reverse diffusion processes.

Concepts: Gaussian noise, denoising, U-Net, sampling.

[TensorDictModule — tensordict 0.4 documentation](https://images.openai.com/static-rsc-4/gkFabOOmyXk7Y7Zj51x4Y3X2E18VTVLicRvqpoZs6ssdXZvYmccVJBN6Xe-HVGiYVsd7T8j98TZyqzvrrXhDV2FZUO2VHUZ-XO-6kJuj-lVuGE_kVQa6nXWvAAfBy0lnQH_BbEFZFXmB5edOxdrQksf8hBi7Khcq0NBul_Fki6k?purpose=inline)

**Project 4 — Miniature GPT**

Build a small decoder-only transformer and train it on a text corpus.

Concepts: tokenization, attention, causal masking, next-token prediction.

[How to Build RAG Pipelines in AI Applications? | Codecademy](https://images.openai.com/static-rsc-4/VXhocPFW00JIFM72E3x815O3FdQ05IPRR9FncZXq-dTkD7nehKf6-03onSz16o0GtsLHrbO4gp4KPRJd-po8HeSyqR9QdLiNeZFZjHASS59pTNbRPJL1uAHvV8qRFp9_EhByax4mKxsmjcyGp3ooSQXwrHQTIURJqE_lttp_l9I?purpose=inline)

**Project 5 — Technical Documentation RAG**

Create a retrieval system for technical documentation with embeddings, PostgreSQL/pgvector, hybrid search, citations, and answer evaluation.

Concepts: chunking, retrieval, reranking, grounding, provenance.

[Multi-Agent Workflow Architecture with Orchestrator | Dinesh Yuvaraj posted on the topic | LinkedIn](https://images.openai.com/static-rsc-4/vhcLQxbLtW7kalLHSS5N3z-S5xx0d5BPY-FN5v-CvqevD9a3206FRDUZgaHT-ToAqk8T5uq9SaPRKoZrSMSdII8NTWwuo0v-pGKUpmnaH9FyFv6OWvjj9q9L9sMHauyjm6zpkTJNa5j2lq7rFDAfx6hPFS35iIIJBTyq-DCi2KQ?purpose=inline)

**Project 6 — Tool-Using AI Agent**

Build a controlled agent that can search documentation, execute approved calculations, inspect files, and produce verifiable reports.

Concepts: tool calling, state management, planning, permissions, auditability.

[EmbeddingGemma 2: The Developer Guide                                       - Google Developers Blog](https://images.openai.com/static-rsc-4/X4haa1InhGTyaeLZb19j5th2-pE_YMMNbHafzsQ7WBUggCYbdn6xS2osHnjU74IDc_Ih36lFXX6QsNgDxBjEuqJ0fvsWzYt07_punxbQifRxVgXAQz3NFsLrOeST5HzuGJ3006hZF7YUesdiqB9tArIHIWnk5uNKC1KDFx5wLUI?purpose=inline)

**Project 7 — Multimodal Retrieval System**

Build a system that retrieves related images and text using shared embedding representations.

Concepts: CLIP, embeddings, cross-modal search, similarity learning.

[vLLM 성능 비밀: Prometheus & Grafana를 활용한 완벽 모니터링 가이드 - CNF](https://images.openai.com/static-rsc-4/RjUAO7FQ7chiilp8baJB1OKUMbOFJKvKagxPmENalJ8IwT9KnrUJuie9JiF1VXhZ0DyFetvW_4CCtn0S4YJ4todOtjzb9ZUgq9cAEs-be0uOsxhm4TpOgUh065-MroYoM4poULi8DnZb5eCbu6Yz1kGIR9cbhRXSxc_uzMdiMPY?purpose=inline)

**Project 8 — Production LLM Serving**

Deploy an open-weight model with vLLM or llama.cpp, expose a FastAPI endpoint, and monitor latency, memory, throughput, and request failures.

Concepts: quantization, inference, API design, observability.

# **Chapter 21 — Progress**

**Generative AI and Foundation Models**

Completed

# **16 / 16**

All 16 sections completed.

- Generative probability models and latent spaces.
- Autoregressive architectures.
- VAE and GAN.
- Diffusion and score-based generation.
- Transformers and LLMs.
- Vision, audio, video, and scientific foundation models.
- Multimodal intelligence.
- Fine-tuning and alignment.
- RAG and knowledge-grounded systems.
- Agents and multi-agent architectures.
- Evaluation, security, and deployment.
- World models and emerging intelligence systems.

# **Next — Chapter 22: MLOps, Production ML, and Data-Centric Engineering**

The next chapter moves from building models to engineering complete, reliable, observable, and maintainable machine-learning systems.

The 16 sections:

1. Foundations, history, and principles of MLOps.
2. End-to-end machine-learning lifecycle and system architecture.
3. Data pipelines, data validation, and feature engineering in production.
4. Dataset versioning, lineage, and reproducibility.
5. Experiment tracking and model development management.
6. Feature stores and feature engineering infrastructure.
7. Model training pipelines and workflow orchestration.
8. Model registries, packaging, and artifact management.
9. Model serving, deployment strategies, and inference infrastructure.
10. CI/CD/CT pipelines and automated ML testing.
11. Model monitoring, observability, and drift detection.
12. Model retraining, continual learning, and lifecycle management.
13. Distributed training, GPU infrastructure, and scalable ML systems.
14. Edge AI, embedded ML, and resource-constrained deployment.
15. ML security, governance, reliability, and production assurance.
16. Modern research: LLMOps, agent operations, autonomous MLOps, and AI-native infrastructure.

**Volume I progress: 21 / 24 chapters completed.**