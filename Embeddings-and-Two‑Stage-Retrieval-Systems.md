# Embeddings and Two‑Stage Retrieval Systems

## Executive Summary
Modern AI systems that rely on embeddings (search, RAG, routing, assistants) **cannot rely on vector similarity alone**. Embeddings are optimized for **semantic proximity**, not for correctness, agreement, stance, or usefulness. As a result, all serious production systems adopt a **two‑stage retrieval architecture**:

1. **Stage 1 – Embedding‑based retrieval (recall):** Efficiently find all potentially relevant content.
2. **Stage 2 – Reranking / reasoning (precision):** Decide which of those candidates actually answer the user’s intent.

The effectiveness of this architecture depends critically on **chunking strategy**, **chunk granularity**, **overlap**, and **reranking algorithms**. This document explains these components, why they exist, and how they fit together in practice.

---

## 1. What Embeddings Are (and Are Not)

### What embeddings do well
Embeddings map text into a high‑dimensional vector space such that:
- Semantically related texts are close together
- Paraphrases cluster naturally
- Vocabulary mismatch is handled automatically

They answer the question:
> “Are these texts about the same thing?”

### What embeddings do *not* do
Embeddings do **not** reliably encode:
- Truth or correctness
- Logical agreement vs contradiction
- Negation or stance
- Answer quality or usefulness

As a result, texts like:
- “The meaning of life is to be of service”
- “The meaning of life is meaningless”
- “The meaning of life is death”

can all score highly similar to the query “What is the meaning of life?”. This is expected and correct behavior.

**Implication:** Embeddings are excellent for *retrieval*, but insufficient for *decision‑making*.

---

## 2. Why a Two‑Stage Retrieval System Is Required

### Stage 1: Embedding Retrieval (High Recall)
**Goal:** Retrieve *everything that might be relevant*.

**Characteristics:**
- Fast (ANN search)
- Scales to millions of chunks
- High recall
- Low precision by itself

**Output:** Top‑K candidate chunks (e.g., 20–200)

---

### Stage 2: Reranking / Reasoning (High Precision)
**Goal:** Decide what to do with retrieved candidates.

Typical decisions include:
- Does this actually answer the question?
- Does it contradict the query?
- Is it authoritative and useful?
- Which chunks should be used as context?

This stage is implemented using:
- Cross‑encoder rerankers
- LLM‑as‑judge prompting
- Classification or routing models

**Key principle:**
> Embeddings retrieve candidates; models decide.

Without this second stage, systems become brittle, contradictory, and untrustworthy.

---

## 3. Chunking Strategies

Chunking determines *what gets embedded*. Since embeddings operate on arbitrary text spans, chunk boundaries are a critical architectural choice.

### 3.1 Naïve Chunking (Not Recommended)
- Fixed token windows (e.g., every 512 tokens)
- Line‑by‑line chunking

**Problems:**
- Cuts through meaning
- Loses context
- Produces weak embeddings

---

### 3.2 Semantic Chunking

**Idea:** Chunk based on semantic continuity rather than formatting.

**How it works (heuristically):**
- Split document into sentences or paragraphs
- Embed each unit
- Measure similarity between adjacent units
- Start a new chunk when similarity drops below a threshold or size limit is reached

**Strengths:**
- Preserves topical coherence
- Adapts chunk size dynamically

**Limitations:**
- Heuristic, not true understanding
- Can fail with gradual topic drift or dense technical text

---

### 3.3 Structure‑Aware Chunking

Uses explicit document structure:
- Sections and subsections
- Headings + content
- API endpoints, schemas, rules

**Best for:**
- Technical documentation
- Specifications (OAS, RFCs)
- Policies and standards

This produces self‑contained, logically meaningful chunks.

---

### 3.4 Hierarchical Chunking

Instead of choosing one granularity, the system stores **multiple abstractions**:

| Level | Purpose |
|-----|--------|
| Paragraph / atomic | Facts, rules, evidence |
| Section | Concepts, explanations |
| Document summary | Orientation, scope, intent |

These are **not redundant**. Each level answers a different class of queries.

---

## 4. Why Overlap Between Chunks Is Necessary

Chunk boundaries are artificial; meaning is continuous.

### Problems overlap solves
- Definitions precede usage
- Pronouns and references cross boundaries
- Assumptions appear before conclusions

Without overlap:
- Retrieved chunks may lack critical context
- Embeddings drift
- Second‑stage reasoning hallucinates

### How overlap helps
- Preserves semantic continuity
- Makes chunks self‑contained
- Improves recall near boundaries

### Typical overlap guidance
- 10–20% of chunk size
- One paragraph or 1–2 sentences

Overlap trades small storage redundancy for large gains in correctness.

---

## 5. Reranking Algorithms (Stage 2)

### 5.1 Cross‑Encoder Rerankers

**How they work:**
- Take (query, chunk) together
- Produce a relevance score
- Model negation, entailment, and nuance

**Pros:** High precision
**Cons:** Slower, higher cost

**Common uses:** Search reranking, high‑quality RAG

---

### 5.2 LLM as Judge

Uses a general LLM with a judging prompt:
- “Does this answer the question?”
- “Is this contradictory?”
- “Which chunk is best?”

**Pros:** Flexible, expressive
**Cons:** Cost, latency, prompt sensitivity

This is the dominant approach in modern systems.

---

### 5.3 Classifiers / Routers

Used when the decision is categorical:
- Answer vs refute vs summarize
- Route to tool vs document vs human

Efficient and predictable when well‑defined.

---

## 6. Putting It All Together (Reference Architecture)

```
User Query
   ↓
Embedding Model
   ↓
Vector Search (Top‑K, multi‑granularity)
   ↓
Reranker / LLM Judge
   ↓
Context Assembly
   ↓
Final Answer / Action
```

This architecture is used by:
- Enterprise RAG systems
- Search engines
- Developer assistants
- MCP routing frameworks

---

## 7. Key Takeaways

- Embeddings measure **semantic proximity**, not correctness
- A **two‑stage retrieval system is mandatory** for reliable behavior
- Chunking strategy determines retrieval quality
- Overlap preserves meaning across artificial boundaries
- Reranking provides precision, alignment, and safety

**In short:**
> Embeddings retrieve; models decide; chunking and overlap make retrieval viable.

---

## 8. Further Reading and Resources

### Embeddings and Retrieval
- Sentence‑BERT paper: https://arxiv.org/abs/1908.10084
- OpenAI / Google embedding model docs

### Chunking and RAG
- LlamaIndex documentation on chunking
- LangChain text splitters and semantic chunking

### Reranking and Evaluation
- Cross‑Encoder Models (SBERT): https://www.sbert.net
- RAG evaluation frameworks (RAGAS, TruLens)

---

This document is intended as a **conceptual and architectural reference**, not a library‑specific guide.

