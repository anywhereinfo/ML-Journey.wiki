## 1. What a transformer actually is (structurally)

A **transformer is a stack of identical blocks** (e.g., 6 encoder blocks in the original paper).

Each block is **not one layer**, but a **composition of sublayers**:

1. **Multi-Head Self-Attention**
2. **Output projection ((W_O))**
3. **Residual + LayerNorm**
4. **Feed-Forward Network (FFN)**
5. **Residual + LayerNorm**

Residuals are **feed-forward skip connections**, not loops or recurrence.

---

## 2. What attention is (and is not)

Attention is:

> **A learned, query-conditioned routing mechanism across tokens**

Attention is **not**:

* memory
* storage
* recurrence
* per-dimension weighting
* explicit reasoning or planning

Attention answers:

> *Given this token’s current representation, which other tokens are relevant right now?*

---

## 3. Q, K, V (resolved cleanly)

For each token’s **current hidden representation** (x_i):

* **Q (Query)** = *what this token is looking for*
* **K (Key)** = *what this token represents*
* **V (Value)** = *what information this token contributes if selected*

All three are:

* learned
* dense linear projections
* produced by attention’s own dense layers

They are **roles**, not literal tokens or values.

---

## 4. What softmax does in attention

Softmax:

* operates over **tokens**, not dimensions
* produces a **probability distribution**
* one scalar weight per token
* weights sum to 1

In self-attention:

* each token compares itself to all tokens
* per head, this yields one relevance distribution over tokens

---

## 5. Multi-head attention (the critical clarification)

If:

* sequence length = 8 tokens
* number of heads = 8
* head dimension = 64
* model dimension = 512

Then **for one token**:

* each head produces **8 relevance weights**
* total = **64 weights**
* structured as **8 softmax distributions of length 8**

Heads:

* all see the **entire token representation**
* differ by **learned projections**, not by slicing the vector
* represent different notions of “relevance”

---

## 6. What attention produces

Each head outputs:

* **one 64-dimensional vector per token**

These are:

* **aggregated representations**, not just “views”
* built by weighting value vectors from other tokens

---

## 7. What (W_O) really does (key insight)

(W_O) is:

* a **fully learnable dense matrix**
* shape (512 \times 512)

It:

* sees **every feature from every head**
* assigns **feature-level weights**
* mixes features **across heads**
* re-entangles head outputs into one coherent representation

Important distinction:

* **attention weights tokens**
* **(W_O) weights and combines features**

---

## 8. Role of the FFN

The **FFN does not do attention**.

FFN:

* operates **independently per token**
* applies nonlinear feature transformation
* increases expressiveness
* never mixes tokens

Mental split:

* Attention → *gather information*
* (W_O) → *integrate information*
* FFN → *transform information*

---

## 9. Recurrence vs attention (settled)

* **Recurrence** updates a single evolving state
* **Attention** reads from a fixed set of states

Under an **event-sourced view**:

* recurrence = eager fold over history
* attention = lazy query over history

They share a substrate but differ in **commitment timing**.

---

## 10. Why attention exists at all

Earlier models (CNNs, RNNs) worked because:

* relevance was fixed, local, or compressible

Attention exists because:

* relevance can be **unknown until the question is asked**
* commitment must be deferred
* multiple interpretations must coexist

Attention is about **deferring relevance decisions**, not storing memory.

---

## 11. User relevance vs token relevance (important)

Transformers do **not** rank tokens “for the user”.

Instead:

* user input becomes tokens
* those tokens generate **query vectors**
* relevance emerges via **Q–K alignment**
* “user relevance” collapses only at output generation

Relevance is:

* token-to-token
* head-specific
* layer-specific
* emergent, not explicit

---

## 12. Why task decomposition is not native to transformers

Transformers are good at:

* **correlation**
* **semantic alignment**
* **pattern discovery**

They are weak at:

* procedural decomposition
* coverage guarantees
* iteration
* auditability

So for tasks like **OAS review**:

* decomposition must be **external**
* attention must be **preserved for correlation**

---

## 13. Pattern 3 (Attention + External Memory)

The correct governance-grade architecture:

1. **Global ingestion with attention** (discover relationships)
2. **Extract and store artifacts**:

   * relationship graph
   * embeddings per schema/endpoint
   * semantic annotations
3. **Deterministic control loop**:

   * iterate endpoints/schemas
   * guarantee coverage
4. **Scoped semantic analysis**:

   * feed relevant context back to model
   * let attention operate locally

Critical correction:

* you **do not store attention**
* you store **what attention discovered**

Attention is ephemeral; structure is persistent.

---

## 14. Why courses feel fragmented

Intro DL courses (Andrew Ng, MIT 6.S191):

* teach **foundations**
* avoid architecture-specific commitments

Transformers are:

* a **systems-level synthesis**
* built from known primitives
* learned deeply only after foundations

There is no single canonical “Transformer 101” course yet.

---

## Final mental model (keep this)

> **A transformer block alternates between attention (token routing), linear synthesis ((W_O)), and nonlinear per-token transformation (FFN), using residuals for stability. Attention discovers relationships; structure and control must be externalized for deterministic tasks.**


