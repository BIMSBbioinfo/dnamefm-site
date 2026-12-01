# Model overview

DNAmeFM is a family of foundation models for DNA methylation. It treats an ordered stretch of CpG sites as a sequence and learns contextual representations by combining observed methylation, the underlying DNA sequence and genomic position.

```{figure} _static/images/overview.png
:alt: Overview of DNAmeFM. (a) Input features, (b) CpG sequence models, (c) self-supervised pretraining, (d) training objectives.
:width: 100%
:class: overview-figure

**DNAmeFM overview.** **a**, Input features. **b**, CpG sequence models. **c**, Self-supervised pretraining. **d**, Training objectives.
```

## a. Input features

Each input is a sequence of $L$ consecutive CpG sites. Every CpG is described by three feature channels that are embedded and combined by a `FeatureEmbedder`:

- **CpG methylation** ($d = 2$). The observed methylation fraction $\hat\mu = m / n$ and the read coverage $n$, where $m$ is the number of methylated counts.
- **DNA sequence** ($d = 512$). Multi-scale genomic language model (gLM) embeddings of the sequence around each CpG, with a *global context* and a *local context* component. We currently use [Caduceus](https://yair-schiff.github.io/caduceus/), a bidirectional, reverse-complement-equivariant DNA language model, to model the DNA sequence.
- **Genomic coordinates** ($d = 16$). A GapFourier encoding of each site's position, which captures the uneven spacing between neighbouring CpGs.

## b. CpG sequence models

All models share one architecture: input features pass through the `FeatureEmbedder` and a `Sequence Encoder` to produce contextualized embeddings of shape $[B, L, D]$, which are read out by a task-specific `Task Head`. Two sequence-modelling backbones are available for the encoder:

- **CpGBiTE**, a `TransformerEncoder` built from stacked blocks of multi-head attention and an MLP, with residual connections, normalization and positional encoding.
- **CpGMaSS**, a `BiMambaEncoder` that reads the CpG sequence in both directions with [Mamba](https://arxiv.org/abs/2312.00752) state-space layers (forward and flipped), merged through residual connections, normalization and an MLP.

## c. Self-supervised pretraining

The models are pretrained by masking methylation and reconstructing it from context:

1. The methylation channel is corrupted with a mixed strategy, combining **point** and **span** masking in an 80:20 ratio at a masking rate of 30%.
2. The sequence and coordinate channels remain uncorrupted and are given to CpGBiTE or CpGMaSS together with the corrupted methylation channel.
3. A **Beta-Binomial head** predicts, for each CpG, the average methylation probability $\mu$ and a concentration (inverse dispersion) parameter $\phi$.
4. The model is trained with the Beta-Binomial negative log-likelihood of the observed counts, computed on the corrupted sites only.

## d. Training objectives

The Beta-Binomial likelihood is parametrized as $\alpha = \mu\phi$ and $\beta = (1-\mu)\phi$:

$$
P(m \mid n, \alpha, \beta) = \binom{n}{m} \frac{B(m + \alpha,\; n - m + \beta)}{B(\alpha, \beta)}
$$

Because it models the counts $m$ given coverage $n$, the likelihood accounts for sampling noise at low coverage. Optimization follows a curriculum-style schedule that interpolates between two loss terms with a time-dependent weight $\lambda(t)$:

$$
\mathcal{L}(t) = \lambda(t)\,\mathcal{L}_{\text{meth}} + \bigl(1 - \lambda(t)\bigr)\,\mathcal{L}_{\text{no-meth}}
$$

## Applications

```{figure} _static/images/dnamefm_applications_v7.svg
:alt: Downstream applications of DNAmeFM. A central DNAmeFM block providing pre-trained CpG representations branches to two groups of applications. Imputation and reconstruction (imputation of sparse methylomes, differential methylation, cell-type deconvolution, single-cell methylomes) and classification and regression (functional element annotation, age prediction, disease classification, cell-type classification). Reconstruction also works zero-shot on other species.
:width: 100%
:class: overview-figure

**Downstream applications of DNAmeFM.** The pre-trained CpG representations support two groups of applications: imputation and reconstruction, and classification and regression, the latter via task-specific heads or fine-tuning. Reconstruction also works zero-shot on other species without fine-tuning. The framework is array-compatible.
```

- DNA methylation imputation
- Contextual CpG representations
- Regulatory element characterization
- Sample-level representation learning
- Low-input methylome analysis
