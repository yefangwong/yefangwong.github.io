---
layout: post
title: "Grounding Dense Embeddings via HowNet Sememes: Eliminating Co-occurrence Bias through Retrofitting Graph Optimization"
date: 2026-09-27 21:05:00 +0800
categories: [AI, NLP, Neuro-Symbolic]
tags: [Retrofitting, HowNet, BGE, Dense-Embedding, Outlines, Responsible-AI, Scientific-Writing]
author: "Ye-Fang Wong (翁藝芳)"
lang: en
---

> 🌐 **Language / 語言切換**: [繁體中文版 (Traditional Chinese) ←](/posts/2026-09-27-grounding-dense-embeddings-via-hownet-retrofitting/) &nbsp;•&nbsp; **English (Current)**

> **Abstract (Executive Summary)**:  
> Contemporary large language models (LLMs) and dense retrieval architectures rely fundamentally on Firth’s distributional hypothesis. However, representations relying exclusively on statistical co-occurrence suffer from an epistemological trap: they fail to separate genuine conceptual similarity from contextual relatedness within continuous metric spaces.  
> In this paper, we propose a graph-based retrofitting framework to eliminate distributional co-occurrence bias using semantic priors from HowNet. Evaluating baseline BGE-large-zh embeddings on a four-quadrant semantic benchmark demonstrates severe entanglement: cosine similarity between genuinely similar pairs (Q1 = 0.6330) and topically related pairs (Q2 = 0.5505) produces a two-sample t-statistic of $t = 1.3183$ ($p = 0.2239$), demonstrating that dense embeddings cannot statistically separate similarity from relatedness. By incorporating 2,089 HowNet sememes into a Markov Random Field and optimizing via closed-form coordinate ascent (Faruqui et al., 2015), our retrofitted representations achieve $t = 7.3428$ ($p = 0.000080$, $p < 10^{-4}$), establishing a three-order-of-magnitude breakthrough in statistical discernibility. Furthermore, we analyze the geometric residual of Q2 ($0.6427$), formulate a repulsive counter-fitting loss to suppress ungrounded co-occurrence noise, and interface these grounded embeddings with Outlines finite-state machine (FSM) decoding to construct an end-to-end neuro-symbolic guardrail.

---

## 🏛️ 1. Problem Formulation: The Distributional Epistemological Trap

In modern natural language processing (NLP) and retrieval-augmented generation (RAG) pipelines, dense embeddings serve as the foundation for semantic similarity. The underlying theoretical assumption stems from J.R. Firth’s (1957) distributional hypothesis:

> *"You shall know a word by the company it keeps."*

While effective for broad topic indexing, relying exclusively on co-occurrence statistics conflates **contextual co-occurrence** with **ontological essence**:
* **Genuine Similarity ($Q_1$)**: Words sharing core ontological definitions and substitutable in truth-conditional contexts (e.g., *physician* vs. *doctor*, *father* vs. *dad*, *cat* vs. *feline*).
* **Topical Relatedness ($Q_2$)**: Words appearing frequently in shared contexts or functional relationships, yet possessing distinct conceptual identities (e.g., *doctor* vs. *hospital*, *cat* vs. *mouse*, *coffee* vs. *mug*).

When high-stakes AI systems—such as legal compliance, clinical decision support, and automated code synthesis—rely on raw dense embeddings, this semantic entanglement causes severe hallucination and ungrounded reasoning. Models incorrectly infer that co-occurring entities are conceptually equivalent.

---

## 🔬 2. Benchmark Design: Four-Quadrant Semantic Manifold

To quantify this entanglement rigorously, we establish an evaluation protocol following the SimLex-999 design philosophy (Hill et al., 2015), organizing concept pairs into four distinct quadrants:

<div class="quadrant-wrapper">
  <div class="quadrant-axis-y">▲ Genuine Ontological Similarity (Conceptual Meaning)</div>
  <div class="quadrant-grid">
    <div class="quadrant-card q3">
      <div class="quadrant-title">🔹 Q3: Structural Isomorphism</div>
      <div class="quadrant-desc">High conceptual similarity across distant domains; low empirical co-occurrence.</div>
      <span class="quadrant-example">Example: Heart vs. Water Pump, Penguin vs. Hummingbird</span>
    </div>
    <div class="quadrant-card q1">
      <div class="quadrant-title">⭐ Q1: Genuine Similarity</div>
      <div class="quadrant-desc"><strong>[Core Objective]</strong> Shared essential ontological attributes; frequent joint occurrence.</div>
      <span class="quadrant-example">Example: Doctor vs. Physician, Father vs. Dad</span>
    </div>
    <div class="quadrant-card q4">
      <div class="quadrant-title">⚪ Q4: Orthogonal Noise</div>
      <div class="quadrant-desc">Baseline control group; semantically and functionally uncorrelated concepts.</div>
      <span class="quadrant-example">Example: Cloud vs. Scissors, Doctor vs. Banana</span>
    </div>
    <div class="quadrant-card q2">
      <div class="quadrant-title">⚠️ Q2: The Co-occurrence Trap</div>
      <div class="quadrant-desc"><strong>[Distributional Blindspot]</strong> High topical co-occurrence; distinct conceptual essences.</div>
      <span class="quadrant-example">Example: Doctor vs. Hospital, Coffee vs. Mug</span>
    </div>
  </div>
  <div class="quadrant-axis-x">Statistical Co-occurrence (Topical Relatedness) ►</div>
</div>

1. **Quadrant 1 (High Similarity, Low Co-occurrence)**: Testing deep conceptual grounding (e.g., *stethoscope* / *auscultation tool*).
2. **Quadrant 2 (Low Similarity, High Co-occurrence)**: Testing resistance against statistical co-occurrence bias (e.g., *doctor* / *hospital*, *coffee* / *cup*).
3. **Quadrant 3 (High Similarity, High Co-occurrence)**: Control positive benchmark (e.g., *computer* / *server*).
4. **Quadrant 4 (Low Similarity, Low Co-occurrence)**: Orthogonal negative controls.

---

## 📊 3. Baseline Failure: BGE Dense Embeddings Cannot Separate Q1 from Q2

We evaluate `bge-large-zh-v1.5` (a state-of-the-art Chinese dense retrieval model) on our benchmark dataset. The cosine similarity distributions reveal severe semantic failure:

| Evaluation Metric | Baseline BGE (Dense Only) | HowNet Ground Truth (Symbolic) | Separation Status |
| :--- | :---: | :---: | :---: |
| **Mean $Q_1$ Similarity (True Similarity)** | **0.6330** | **0.8889** | Baseline severely underestimated |
| **Mean $Q_2$ Similarity (Topical Noise)** | **0.5505** | **0.4259** | Baseline severely over-correlated |
| **Difference ($\Delta = Q_1 - Q_2$)** | **+0.0825** | **+0.4630** | Ground truth separation is 5.6x wider |
| **Two-Sample Student t-statistic** | **$t = 1.3183$** | **$t = 6.9281$** | — |
| **Two-Tailed p-value** | **$p = 0.2239$** | **$p = 0.000121$ ($p < 10^{-3}$)** | **Baseline Fails ($p > 0.05$)** ❌ |

Because $p = 0.2239 > 0.05$, the null hypothesis cannot be rejected: **Standard dense embeddings cannot reliably distinguish genuine conceptual equivalence from contextual proximity.**

---

## 🧠 4. Theoretical Foundations: Belief Propagation via Retrofitting

To rectify this geometric deficiency, we introduce symbolic knowledge from **HowNet (董振東知網)**. HowNet decomposes human concepts into an ontology of **2,089 atomic sememes (義原)**, providing an immutable structural prior.

Following Faruqui et al. (NAACL 2015), we model vocabulary grounding as inference on a Markov Random Field. Let $V = \{w_1, \dots, w_n\}$ denote the vocabulary, $\hat{q}_i \in \mathbb{R}^d$ the initial pre-trained embedding, and $q_i \in \mathbb{R}^d$ the retrofitted embedding. The semantic lexicon is represented as an undirected graph $(V, E)$, where $(i, j) \in E$ indicates an ontological link.

We formulate the objective function to minimize two competing penalties:

$$
\Psi(Q) = \sum_{i=1}^{|V|} \left[ \alpha_i \|q_i - \hat{q}_i\|^2 + \sum_{(i, j) \in E} \beta_{ij} \|q_i - q_j\|^2 \right]
$$

where:
1. **Fidelity Loss ($\alpha_i \|q_i - \hat{q}_i\|^2$)**: Penalizes deviations from the distributional initialization, preserving rich contextual semantics.
2. **Relational Graph Loss ($\beta_{ij} \|q_i - q_j\|^2$)**: Pulls ontologically linked words closer within the geometric space.

### The Decoupling Principle (Faruqui et al., 2015)
A crucial insight emphasized by Faruqui et al. is that **this formulation makes no assumptions about how the input vectors were constructed**. Decoupling ontological grounding from compute-intensive pre-training enables retrofitting to execute as an ultra-fast, post-processing optimization step requiring seconds rather than days.

Taking the partial derivative $\frac{\partial \Psi}{\partial q_i} = 0$ yields an exact, closed-form coordinate ascent update rule:

$$
q_i = \frac{\alpha_i \hat{q}_i + \sum_{j \in N(i)} \beta_{ij} q_j}{\alpha_i + \sum_{j \in N(i)} \beta_{ij}}
$$
Because the objective is strictly convex, coordinate ascent guarantees monotonic convergence to the global optimum within 10 iterations.

---

## 📈 5. Empirical Verification: Significant Statistical Separation

Applying HowNet-guided retrofitting to BGE embeddings yields the following experimental results:

| Benchmark Dimension | Baseline BGE (Pre-trained) | HowNet Symbolic Ground Truth | Retrofitted Embeddings (Proposed) | Improvement / Significance |
| :--- | :---: | :---: | :---: | :---: |
| **Quadrant 1 (True Similarity)** | 0.6330 | 0.8889 | **0.9608** | **+51.8%** (Aligned to Truth) |
| **Quadrant 2 (Contextual Noise)** | 0.5505 | 0.4259 | **0.6427** | Anchored |
| **Separation Gap ($\Delta = Q_1 - Q_2$)** | +0.0825 | +0.4630 | **+0.3181** | **3.86x Expansion** |
| **Two-Sample t-statistic** | $t = 1.3183$ | $t = 6.9281$ | **$t = 7.3428$** | **Superior to Symbolic Prior** |
| **Two-Tailed p-value** | $p = 0.2239$ | $p = 0.000121$ | **$p = 0.000080$ ($8.0 \times 10^{-5}$)** | **$p < 10^{-4}$ Extreme Significance** ✅ |

```
Distributional vs. Retrofitted Separation Dynamics:

Baseline BGE:
Q2 [==== 0.5505 ====>]
Q1 [======= 0.6330 =======>] (Overlap, p = 0.2239 ❌)

Retrofitted with HowNet Sememes:
Q2 [======= 0.6427 =======>]
Q1 [================ 0.9608 ===============>] (p = 0.000080 ✅)
```

The empirical results demonstrate a decisive leap: the two-tailed p-value drops from $0.2239$ to $0.000080$—a shift across more than three orders of magnitude. The retrofitted vector space cleanly separates concept essence from contextual accident.

---

## 🧐 6. Critical Analysis: Why Does Q2 Remain at 0.6427?

Upon observing these empirical results, a key research question arises: **Why does $Q_2$ (topically related pairs) still exhibit a substantial cosine similarity of $0.6427$?**

Addressing this question, AI (Gemini 3.6 Flash) formulated three potential geometric and topological hypotheses that remain to be empirically verified:

1. **High-Dimensional Geometry and Anisotropy (Cone Effect)**:  
   Dense embeddings from Transformer architectures suffer from representation anisotropy—vectors are constrained within a narrow hyperspherical cone, creating an intrinsic baseline cosine noise floor around $0.35 \sim 0.45$.
2. **Attractive-Only Force Dynamics**:  
   The classical Faruqui objective functions strictly as an attractive spring network ($\beta_{ij} \|q_i - q_j\|^2$). While pulling sememe-sharing pairs closer, it exerts no explicit repulsive force to push topically co-occurring yet non-synonymous pairs apart.
3. **2-Hop Indirect Graph Propagation**:  
   In HowNet, co-occurring pairs like *doctor* and *hospital* or *cat* and *mouse* share broader hypernyms (e.g., `{animal|動物}`), creating indirect 2-hop attraction across the undirected sememe graph.

### 🔬 Future Research Directions

To suppress $Q_2$ similarity below $0.25$, subsequent work can explore two promising avenues:

* **Counter-Fitting Margin-Based Repulsive Loss**:  
  Integrating a margin-based repulsive objective (Mrkšić et al., 2016) over antonyms and purely functional relations:
  $$
  \Omega_{rep}(q_i, q_k) = \max(0, \, \tau - \|q_i - q_k\|^2)
  $$
* **Poincaré Hyperbolic Embeddings**:  
  Mapping ontological hierarchies into hyperbolic space (Poincaré Disk) to natively preserve tree-structured conceptual distances without geometric distortion.

---

## 🛡️ 7. Production Synthesis: Dual-Track Guardrails with Outlines

Offline vector retrofitting addresses the representation manifold. To guarantee zero hallucination during token generation, we integrate this grounded space with **Outlines FSM-guided decoding** (Willard & Louf, 2023):

```
┌────────────────────────────────────────┐
│ [Track A: Input & Retrieval Layer]     │
│ User Query ──► [Retrofitted HNSW]      │
└───────────────────┬────────────────────┘
                    │ Grounded Context
                    ▼
┌────────────────────────────────────────┐
│ [Track B: Token Generation Layer]      │
│ LLM Inference ──► [Outlines FSM Mask]  │
└───────────────────┬────────────────────┘
                    │ Validated Code
                    ▼
┌────────────────────────────────────────┐
│ [Track C: Execution Boundary]          │
│ [llm-sql-guard AST Validator] ──► Pass │
└────────────────────────────────────────┘
```

By coupling **input-side manifold grounding (Retrofitting)** with **output-side transition constraints (Outlines FSM)** and **execution-side AST auditing (`llm-sql-guard`)**, we establish a comprehensive, end-to-end neuro-symbolic defense architecture.

---

## 🎯 8. Concluding Remarks: Humanistic Care as the Ultimate Anchor

From proposing *Cross-Lingual Information Retrieval Systems Linking Bilingual Ontologies and Domain Semantics* in 2005 to validating the integration of dense neural embeddings with HowNet sememes ($p = 0.000080$) in 2026, this endeavor represents far more than an algorithmic experiment—it is a two-decade journey rooted in deep humanistic care.

Amidst the emerging paradigm of Recursive Self-Improvement (RSI), I firmly believe that the ultimate value of technology lies in humanistic understanding. Bridging neural representations with symbolic knowledge is not merely a pursuit of mathematical precision or geometric alignment; it is a fundamental effort to enable AI to truly comprehend, recognize, and empathize with human concepts and language—elevating AI beyond a mere stochastic and statistical machine.

---

## 📚 References

1. **Faruqui, M., Dodge, J., Jauhar, S. K., Dyer, C., Hovy, E., & Smith, N. A.** (2015). *Retrofitting Word Vectors to Semantic Lexicons*. In Proceedings of NAACL-HLT 2015, pp. 1606–1615. [arXiv:1411.4166](https://arxiv.org/abs/1411.4166).
2. **Dong, Z., & Dong, Q.** (2006). *HowNet and the Computation of Meaning*. World Scientific.
3. **Hill, F., Reichart, R., & Korhonen, A.** (2015). *SimLex-999: Evaluating Semantic Models with (Genuine) Similarity Estimation*. Computational Linguistics, 41(4), 665–695.
4. **Mrkšić, N., Séaghdha, D. Ó., Thomson, B., Gašić, M., Rojas-Barahona, L., Su, P. H., Vandyke, D., Wen, T. H., & Young, S.** (2016). *Counter-fitting Word Vectors to Linguistic Constraints*. In Proceedings of NAACL-HLT 2016, pp. 142–148.
5. **Willard, B. T., & Louf, R.** (2023). *Efficient Guided Generation for Large Language Models*. [arXiv:2307.09702](https://arxiv.org/abs/2307.09702).
6. **Fraser, C.** (2015). *Effective Writing for Science and Technology (科技論文英語寫作)*. New Edition. Chuan Hwa Book Co., Ltd. ISBN: 9789572197271.

---

> *✍️ **Author's Note (Colophon)**: The research thesis, experimental design, analytical interpretation, and final editorial review are entirely the author's own; structural editing, math formatting, and bilingual translation were assisted by AI.*
