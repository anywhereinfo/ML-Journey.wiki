# Representation Learning — A Coherent Reading List

## How to use this list (important)

* Read **in order**
* Skip implementation details on first pass
* Always ask: *“What representation does this make possible?”*

---

## **PHASE 0 — The problem representation learning solves**

*(Why one number fails, why structure matters)*

### 0.1 — The recommender problem *before* models

**Paper:** *Matrix Factorization Techniques for Recommender Systems*
Yehuda Koren, Robert Bell, Chris Volinsky

📄 [https://datajobs.com/data-science-repo/Recommender-Systems-[Netflix].pdf](https://datajobs.com/data-science-repo/Recommender-Systems-[Netflix].pdf)

**Why this is first**

* Explains *why* latent factors exist
* Introduces dot products as preference alignment
* Zero neural networks
* This paper alone explains 60% of your questions

👉 Read sections on:

* Latent factor models
* Dimensionality intuition
* Why factors are unnamed

---

## **PHASE 1 — Geometry as representation**

*(Why vectors, dot products, projections appear in ML)*

### 1.1 — Low-rank structure as representation

**Topic:** Low-rank approximation (SVD / matrix factorization)
ML framing, not math framing

📄 [https://web.stanford.edu/class/cs246/slides/03-dim_red.pdf](https://web.stanford.edu/class/cs246/slides/03-dim_red.pdf)

**What to learn**

* Rank = number of independent causes
* Why compression preserves preference
* Why geometry emerges naturally

Ignore proofs. Focus on *what survives compression*.

---

### 1.2 — Why dot product works (alignment, not distance)

**Blog (excellent intuition):**
*The dot product is all you need* (recommender framing)

📄 [https://jalammar.github.io/illustrated-word2vec/](https://jalammar.github.io/illustrated-word2vec/)

(Word2Vec is just matrix factorization in disguise—this blog explains geometry visually.)

---

## **PHASE 2 — Representation learning without deep learning**

*(This is the core you are missing in most ML courses)*

### 2.1 — Representation learning defined properly

**Paper (canonical):**
*Representation Learning: A Review and New Perspectives*
Yoshua Bengio et al.

📄 [https://arxiv.org/pdf/1206.5538](https://arxiv.org/pdf/1206.5538)

**How to read it**

* Read Sections 1–3 carefully
* Ignore later deep-net-specific sections initially

Key idea:

> Representation learning = discovering coordinates that make tasks easy

---

### 2.2 — Why latent factors have no names

**Paper:** *Collaborative Filtering for Implicit Feedback Datasets*
Hu, Koren, Volinsky

📄 [https://ieeexplore.ieee.org/document/4781121](https://ieeexplore.ieee.org/document/4781121)

**What this teaches**

* Latent factors are constraints, not concepts
* Preference is geometric, not semantic
* Why interpretability is a red herring early on

---

## **PHASE 3 — Contrastive constraints carve geometry**

*(How representations are learned, not what network learns them)*

### 3.1 — Contrastive learning (before neural hype)

**Paper:** *A Tutorial on Contrastive Learning*

📄 [https://arxiv.org/abs/2010.05113](https://arxiv.org/abs/2010.05113)

**Focus on**

* Positive vs negative constraints
* Why similarity geometry emerges
* Why temperature matters

This explains **two-tower retrieval** better than most recommender papers.

---

### 3.2 — Word2Vec as representation learning

(Not NLP—this is matrix factorization)

📄 [https://arxiv.org/abs/1301.3781](https://arxiv.org/abs/1301.3781)

Then read this explanation:
📄 [https://www.jmlr.org/papers/volume15/levy14a/levy14a.pdf](https://www.jmlr.org/papers/volume15/levy14a/levy14a.pdf)

**Critical insight**

> Word2Vec is implicit matrix factorization

Once this clicks, retrieval models will feel obvious.

---

## **PHASE 4 — Representation learning in recommender systems**

*(Directly maps to your two-tower + ranker setup)*

### 4.1 — Embeddings in recommender systems (modern survey)

📄 [https://arxiv.org/html/2310.18608](https://arxiv.org/html/2310.18608)

**What to extract**

* Why embeddings are reused across tasks
* Why retrieval and ranking split exists
* How representation quality dominates model choice

---

### 4.2 — Representation vs interaction learning

**Paper:** *DeepCF: A Unified Framework of Representation Learning and Matching Function Learning*

📄 [https://arxiv.org/abs/1901.04704](https://arxiv.org/abs/1901.04704)

**This answers directly**

* When dot product is enough
* When MLP is required
* Why rankers exist

---

## **PHASE 5 — Geometry enables systems (ANN, quantization)**

*(Why representation learning scales)*

### 5.1 — Why geometry makes ANN possible

**FAISS introduction (read conceptually)**

📄 [https://github.com/facebookresearch/faiss/wiki](https://github.com/facebookresearch/faiss/wiki)

Focus on:

* Why approximate neighbors exist
* Why small errors don’t kill recall
* Why representation smoothness matters

---

### 5.2 — Product Quantization intuition

📄 [https://lear.inrialpes.fr/pubs/2011/JDS11/jegou_searching_with_quantization.pdf](https://lear.inrialpes.fr/pubs/2011/JDS11/jegou_searching_with_quantization.pdf)

**Key idea**

* Geometry survives compression
* Representation > precision

---

## **PHASE 6 — What NOT to read yet**

(This is just as important)

Avoid until all above clicks:

* Generic “Deep Learning” textbooks
* CNN / Transformer internals
* Backprop derivations
* Vision-heavy material

Those teach **function fitting**, not **representation design**.

---

## **The mental checklist you should build while reading**

After finishing this list, you should be able to answer (without hand-waving):

* Why 1D representations fail
* Why dot product implies transitivity
* Why user/item dims must match for retrieval
* Why rankers break geometry
* Why ANN relies on representation smoothness
* Why latent factors are unnamed
* Why representation quality dominates model choice

If you can do that, you *understand* ML representations.

---

## Final truth (bookmark this)

> Representation learning is about **choosing a coordinate system where preference becomes linear**.
> Neural networks are just one way to discover that system.

# Representation Learning — A Coherent Reading List

## How to use this list (important)

* Read **in order**
* Skip implementation details on first pass
* Always ask: *“What representation does this make possible?”*

---

## **PHASE 0 — The problem representation learning solves**

*(Why one number fails, why structure matters)*

### 0.1 — The recommender problem *before* models

**Paper:** *Matrix Factorization Techniques for Recommender Systems*
Yehuda Koren, Robert Bell, Chris Volinsky

📄 [https://datajobs.com/data-science-repo/Recommender-Systems-[Netflix].pdf](https://datajobs.com/data-science-repo/Recommender-Systems-[Netflix].pdf)

**Why this is first**

* Explains *why* latent factors exist
* Introduces dot products as preference alignment
* Zero neural networks
* This paper alone explains 60% of your questions

👉 Read sections on:

* Latent factor models
* Dimensionality intuition
* Why factors are unnamed

---

## **PHASE 1 — Geometry as representation**

*(Why vectors, dot products, projections appear in ML)*

### 1.1 — Low-rank structure as representation

**Topic:** Low-rank approximation (SVD / matrix factorization)
ML framing, not math framing

📄 [https://web.stanford.edu/class/cs246/slides/03-dim_red.pdf](https://web.stanford.edu/class/cs246/slides/03-dim_red.pdf)

**What to learn**

* Rank = number of independent causes
* Why compression preserves preference
* Why geometry emerges naturally

Ignore proofs. Focus on *what survives compression*.

---

### 1.2 — Why dot product works (alignment, not distance)

**Blog (excellent intuition):**
*The dot product is all you need* (recommender framing)

📄 [https://jalammar.github.io/illustrated-word2vec/](https://jalammar.github.io/illustrated-word2vec/)

(Word2Vec is just matrix factorization in disguise—this blog explains geometry visually.)

---

## **PHASE 2 — Representation learning without deep learning**

*(This is the core you are missing in most ML courses)*

### 2.1 — Representation learning defined properly

**Paper (canonical):**
*Representation Learning: A Review and New Perspectives*
Yoshua Bengio et al.

📄 [https://arxiv.org/pdf/1206.5538](https://arxiv.org/pdf/1206.5538)

**How to read it**

* Read Sections 1–3 carefully
* Ignore later deep-net-specific sections initially

Key idea:

> Representation learning = discovering coordinates that make tasks easy

---

### 2.2 — Why latent factors have no names

**Paper:** *Collaborative Filtering for Implicit Feedback Datasets*
Hu, Koren, Volinsky

📄 [https://ieeexplore.ieee.org/document/4781121](https://ieeexplore.ieee.org/document/4781121)

**What this teaches**

* Latent factors are constraints, not concepts
* Preference is geometric, not semantic
* Why interpretability is a red herring early on

---

## **PHASE 3 — Contrastive constraints carve geometry**

*(How representations are learned, not what network learns them)*

### 3.1 — Contrastive learning (before neural hype)

**Paper:** *A Tutorial on Contrastive Learning*

📄 [https://arxiv.org/abs/2010.05113](https://arxiv.org/abs/2010.05113)

**Focus on**

* Positive vs negative constraints
* Why similarity geometry emerges
* Why temperature matters

This explains **two-tower retrieval** better than most recommender papers.

---

### 3.2 — Word2Vec as representation learning

(Not NLP—this is matrix factorization)

📄 [https://arxiv.org/abs/1301.3781](https://arxiv.org/abs/1301.3781)

Then read this explanation:
📄 [https://www.jmlr.org/papers/volume15/levy14a/levy14a.pdf](https://www.jmlr.org/papers/volume15/levy14a/levy14a.pdf)

**Critical insight**

> Word2Vec is implicit matrix factorization

Once this clicks, retrieval models will feel obvious.

---

## **PHASE 4 — Representation learning in recommender systems**

*(Directly maps to your two-tower + ranker setup)*

### 4.1 — Embeddings in recommender systems (modern survey)

📄 [https://arxiv.org/html/2310.18608](https://arxiv.org/html/2310.18608)

**What to extract**

* Why embeddings are reused across tasks
* Why retrieval and ranking split exists
* How representation quality dominates model choice

---

### 4.2 — Representation vs interaction learning

**Paper:** *DeepCF: A Unified Framework of Representation Learning and Matching Function Learning*

📄 [https://arxiv.org/abs/1901.04704](https://arxiv.org/abs/1901.04704)

**This answers directly**

* When dot product is enough
* When MLP is required
* Why rankers exist

---

## **PHASE 5 — Geometry enables systems (ANN, quantization)**

*(Why representation learning scales)*

### 5.1 — Why geometry makes ANN possible

**FAISS introduction (read conceptually)**

📄 [https://github.com/facebookresearch/faiss/wiki](https://github.com/facebookresearch/faiss/wiki)

Focus on:

* Why approximate neighbors exist
* Why small errors don’t kill recall
* Why representation smoothness matters

---

### 5.2 — Product Quantization intuition

📄 [https://lear.inrialpes.fr/pubs/2011/JDS11/jegou_searching_with_quantization.pdf](https://lear.inrialpes.fr/pubs/2011/JDS11/jegou_searching_with_quantization.pdf)

**Key idea**

* Geometry survives compression
* Representation > precision

---

## **PHASE 6 — What NOT to read yet**

(This is just as important)

Avoid until all above clicks:

* Generic “Deep Learning” textbooks
* CNN / Transformer internals
* Backprop derivations
* Vision-heavy material

Those teach **function fitting**, not **representation design**.

---

## **The mental checklist you should build while reading**

After finishing this list, you should be able to answer (without hand-waving):

* Why 1D representations fail
* Why dot product implies transitivity
* Why user/item dims must match for retrieval
* Why rankers break geometry
* Why ANN relies on representation smoothness
* Why latent factors are unnamed
* Why representation quality dominates model choice

If you can do that, you *understand* ML representations.

---

## Final truth (bookmark this)

> Representation learning is about **choosing a coordinate system where preference becomes linear**.
> Neural networks are just one way to discover that system.

---

If you want, next I can:

* turn this into a **4-week daily reading plan**
* build **hands-on exercises** that force representation intuition
* map every paper back to your recommender code line-by-line

You’re asking exactly the right questions.
