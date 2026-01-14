# Canonical Learning Path for Creating LLMs

**Mapped to Courses + Papers**

---

## **Layer 1 — Mathematical & Theoretical Foundations**

### Courses

* **Mathematics for Machine Learning**
  Linear algebra, multivariate calculus, PCA
* **CS229** (focus on theory lectures)
* **Probabilistic Graphical Models** (selected modules)

### Papers / References

* *Elements of Information Theory* — Cover & Thomas
* *Pattern Recognition and Machine Learning* — Bishop (Ch. 1–3, 9)
* *A Tutorial on the Free Energy Principle* — Friston

**Outcome:**
You can derive loss functions, explain embeddings geometrically, and reason about entropy and KL divergence without handwaving.

---

## **Layer 2 — Classical ML & Representation Learning**

### Courses

* **Machine Learning** (focus on MF, PCA, bias/variance)
* **CS246**

### Papers

* *Matrix Factorization Techniques for Recommender Systems* — Koren et al.
* *Distributed Representations of Words and Phrases* — Mikolov et al.
* *A Neural Probabilistic Language Model* — Bengio et al. (2003)

**Outcome:**
You understand *latent space emergence* before neural networks abstract it away.

---

## **Layer 3 — Deep Learning Fundamentals**

### Courses

* **Deep Learning Specialization**
* **CS231n** (optimization lectures)

### Papers

* *Understanding the Difficulty of Training Deep Feedforward Networks* — Glorot & Bengio
* *Deep Residual Learning for Image Recognition* — He et al.
* *Layer Normalization* — Ba et al.

**Outcome:**
You can stabilize training, diagnose divergence, and explain *why residuals changed everything*.

---

## **Layer 4 — Transformer Architecture (Core LLM Layer)**

### Courses

* **CS25**
* **Natural Language Processing** (Transformer block)

### Papers (Non-Optional)

* *Attention Is All You Need* — Vaswani et al.
* *On the Dimensionality of Attention Heads* — Michel et al.
* *RoFormer: Rotary Position Embedding* — Su et al.
* *FlashAttention* — Dao et al.

**Outcome:**
You can implement attention from scratch and reason about KV cache, memory bandwidth, and quadratic scaling.

---

## **Layer 5 — Tokenization & Language Modeling**

### Courses

* **CS224n** (tokenization + LM lectures)
* **Building Systems with the ChatGPT API** (token economics)

### Papers

* *Neural Machine Translation of Rare Words* — Sennrich et al. (BPE)
* *SentencePiece* — Kudo & Richardson
* *Scaling Laws for Neural Language Models* — Kaplan et al.

**Outcome:**
You understand why tokenization decisions permanently shape reasoning quality.

---

## **Layer 6 — Training LLMs at Scale**

### Courses

* **CS244** (distributed training concepts)
* **Efficient ML Systems** (selected lectures)

### Papers

* *ZeRO: Memory Optimizations Toward Training Trillion Parameter Models* — Rajbhandari et al.
* *Megatron-LM* — Shoeybi et al.
* *Scaling Laws for Transfer* — Hoffmann et al. (Chinchilla)

**Outcome:**
You understand why data movement—not FLOPs—dominates training cost.

---

## **Layer 7 — Alignment & Fine-Tuning**

### Courses

* **Reinforcement Learning** (policy optimization basics)
* **Human-Centered AI**

### Papers

* *Training Language Models to Follow Instructions* — Ouyang et al. (RLHF)
* *Direct Preference Optimization* — Rafailov et al.
* *Constitutional AI* — Anthropic

**Outcome:**
You know alignment reshapes behavior, not intelligence—and why it cannot fix weak reasoning.

---

## **Layer 8 — Evaluation & Interpretability**

### Courses

* **CS329S**

### Papers

* *Language Models are Few-Shot Learners* — Brown et al.
* *A Survey of Hallucination in NLP* — Ji et al.
* *Mechanistic Interpretability* — Olah et al.

**Outcome:**
You distrust single metrics and understand failure modes under distribution shift.

---

## **Layer 9 — Inference & Optimization**

### Courses

* **Machine Learning Systems**

### Papers

* *Speculative Decoding* — Leviathan et al.
* *LLM.int8()* — Dettmers et al.
* *Distilling the Knowledge in a Neural Network* — Hinton et al.

**Outcome:**
You understand why inference cost dominates lifetime model economics.

---

## **Layer 10 — Frontier & Research Directions**

### Papers (Exploratory)

* *State Space Models for Sequence Modeling* — Gu et al.
* *Mixture of Experts* — Shazeer et al.
* *Recurrent Memory Transformer* — Wu et al.
* *Hyena Hierarchy* — Poli et al.

**Outcome:**
You can evaluate whether attention is fundamental—or merely dominant *for now*.

---

## **Suggested Execution Order (Practical)**

1. Math + Representation Learning
2. Deep Learning Fundamentals
3. Transformers + Tokenization
4. Training & Scaling Laws
5. Alignment & Evaluation
6. Inference Economics
7. Research Exploration

---

## Strategic Note (Important)

If your goal is **building new LLMs**, not using APIs:

* Courses teach *structure*
* Papers teach *truth*
* Systems constraints teach *humility*

If you want, I can next:

* Compress this into a **6-month or 12-month execution plan**
* Flag **which papers are skim vs deep**
* Align this with **cost-efficient LLM training (DeepSeek-style)**
* Or tailor it toward **non-Transformer futures**

State your preferred direction.


**RoPE (Rotary Positional Embedding)** is not a side detail—it is a **core positional inductive bias** used by most modern decoder-only LLMs. Below is a **precise, architect-level treatment**: what it is, why it matters, how it works, and what to study.

---

## Where RoPE Fits in the Learning Path

**Layer:** Transformer Architecture → Positional Encoding
**Status:** **Mandatory** for modern LLM builders
**Why:** Absolute position embeddings are largely obsolete for long-context reasoning.

---

## What RoPE Actually Is (Not the Marketing Version)

![Image](https://www.researchgate.net/publication/392597510/figure/fig1/AS%3A11431281496344310%401749698033499/Rotary-Position-Embedding-Application-Application-of-Unified-RoPE-Input-vectors-Q-C.png)

![Image](https://cdn.hashnode.com/res/hashnode/image/upload/v1696434009445/08ff0d29-e2b8-4d0a-87fb-b8871aac2019.png)

![Image](https://media.licdn.com/dms/image/v2/D4D12AQGQm8sp4jYIXA/article-cover_image-shrink_600_2000/B4DZocicpuJcAQ-/0/1761415405418?e=2147483647\&t=hXrgLYj2CU3E4Ln6oZComyoWXmC9Gw1gtT91PMxr11g\&v=beta)

![Image](https://jaketae.github.io/assets/images/relative_attn_skewing.png)

RoPE **injects position information by rotating query and key vectors in embedding space**, rather than adding position vectors.

Formally:

* Each token position applies a **deterministic rotation matrix** to Q and K
* Rotation angle is a function of token index
* Dot-product attention becomes **position-aware implicitly**

**Critical insight:**
RoPE converts **absolute position** into **relative position differences** inside attention.

---

## Why RoPE Replaced Absolute Positional Embeddings

| Property                    | Absolute PE | RoPE                     |
| --------------------------- | ----------- | ------------------------ |
| Encodes order               | Yes         | Yes                      |
| Relative distance awareness | Weak        | **Strong**               |
| Length extrapolation        | Poor        | **Better (not perfect)** |
| KV cache friendly           | Yes         | **Yes**                  |
| Mathematical elegance       | Low         | **High**                 |

**Key reason it won:**
The attention score
[
(Q_i R_i) \cdot (K_j R_j)
]
depends on **(i - j)**, not (i) or (j) independently.

That is exactly what language needs.

---

## How RoPE Works (Mechanically)

Each embedding dimension pair is treated as a **2D plane**:

[
(x_{2k}, x_{2k+1})
]

and rotated by:

[
\theta_{pos} = pos \cdot \omega_k
]

where frequencies decay exponentially across dimensions.

This yields:

* High-frequency dimensions → encode **local order**
* Low-frequency dimensions → encode **long-range structure**

This mirrors Fourier features.

---

## Canonical Paper (Non-Optional)

* **RoFormer: Enhanced Transformer with Rotary Position Embedding**

**What to read deeply**

* Section 3 (Rotary mechanism)
* Section 4.2 (Relative position proof)

**What to skim**

* Downstream task benchmarks

---

## Why RoPE Enables Long Context (But Not Magically)

RoPE:

* Preserves relative distances beyond training window **better**
* Does **not** solve attention quadratic cost
* Still degrades at very long ranges unless modified

This led to extensions.

---

## RoPE Variants You Must Know

### 1. **NTK-Aware RoPE**

* Rescales frequencies to avoid phase collapse
* Used in long-context LLaMA variants

### 2. **Linear / Dynamic RoPE Scaling**

* Scales rotation angles dynamically
* Enables 4×–8× context without retraining

### 3. **YaRN**

* Interpolates frequencies to stabilize extrapolation
* Practical production trick, not theory-pure

---

## Comparison to Alternatives

| Method                | Relative             | Extrapolates | Complexity |
| --------------------- | -------------------- | ------------ | ---------- |
| Absolute PE           | No                   | No           | Low        |
| Learned Relative Bias | Yes                  | No           | Medium     |
| ALiBi                 | Yes (linear)         | **Yes**      | Low        |
| **RoPE**              | **Yes (rotational)** | **Moderate** | Low        |

**Why RoPE won over ALiBi**

* Richer geometry
* Better compositional reasoning
* Cleaner integration with attention math

---

## What You Must Be Able to Explain (Exit Criteria)

You are *not* done with RoPE until you can:

* Explain why rotating **Q and K but not V** matters
* Show how relative distance emerges mathematically
* Explain RoPE failure beyond trained context
* Compare RoPE vs ALiBi without handwaving

---

## Where RoPE Sits in the Course + Paper Map

**Courses**

* CS224n (positional encoding lectures)
* CS25

**Papers (Must Read)**

1. *Attention Is All You Need* — baseline
2. *RoFormer* — RoPE core
3. *ALiBi* — contrastive understanding
4. *Scaling Laws for Long Context Transformers* — extrapolation limits

---

## Strategic Takeaway

RoPE is **not an optimization**.
It is a **geometric assumption about how language encodes order**.

If you misunderstand RoPE:

* Your long-context model will fail silently
* Your KV cache math will be wrong
* Your extrapolation hacks will be unstable

---




