### **Deep Learning Specialization – Andrew Ng (Coursera)**

* Platform: Coursera
* Level: Intermediate
* Why it matters:

  * Covers **LayerNorm vs BatchNorm**
  * Covers **MLP blocks**, residuals, scaling intuition
  * Gives you the **mental framework** needed to understand RMSNorm later
* Limitation:

  * Does **not** explicitly cover RoPE or gated MLPs (they post-date the course)

This course gives you the **conceptual substrate**, even though it stops before modern LLM tricks.

---

## 2. The single best modern “Transformer internals” course

### **CS25 – Transformers United (Stanford)**

* Free (YouTube + notes)
* Advanced
* Explicitly discusses:

  * Positional encodings (including rotary-style ideas)
  * Attention variants
  * Architectural evolution beyond “Attention Is All You Need”

This is where RoPE *starts to make sense* historically.

---

## 3. Where RoPE is actually learned (in practice)

### **Research papers + implementation walkthroughs**

There is no “RoPE course.” People learn it by:

1. Reading **RoFormer / Rotary Embedding papers**
2. Looking at **LLaMA / GPT-NeoX / Qwen implementations**
3. Tracing how Q/K are rotated before dot product

RoPE is considered an **implementation-level primitive**, not a teaching concept.

This is why even many ML engineers “use it” without deeply understanding it.

---

## 4. RMSNorm & Gated MLPs (where those are taught)

### RMSNorm

* Usually learned via:

  * Papers (RMSNorm paper)
  * LLaMA / GPT-NeoX architecture writeups
* Treated as:

  * “LayerNorm without mean subtraction”
  * Better numerical stability

### Gated MLPs (SwiGLU / GeGLU)

* Learned via:

  * PaLM, LLaMA, Qwen papers
  * Code (you literally see `gate * value`)

Again: **architecture evolution**, not courseware.

---

## 5. Best “code-first” way to learn all three together (recommended for you)

### **Hugging Face Transformer Internals**

* Blog posts + source code
* Trace:

  * RoPE application
  * RMSNorm forward pass
  * Gated MLP blocks
* This is how **most serious practitioners** learn them

Once you read HF code, Andrew’s math suddenly “snaps into place.”

---

## 6. Why no single course exists (important insight)

These ideas:

* Emerge from **scaling failures**
* Are responses to **training instabilities**
* Are hardware- and precision-driven

So they’re not taught as:

> “Here is a concept”

They’re taught as:

> “Here is why the old thing broke, and what replaced it.”

That’s why you’re encountering them **only now**, in real research conversations.

---

## 7. A realistic learning path for *you* (tailored)

Given what you already understand:

1. Andrew Ng (NN + normalization intuition) ✅
2. CS25 (transformer evolution)
3. Read **one RoPE explainer + code**
4. Read **one RMSNorm explainer**
5. Read **one gated MLP explainer**
6. Tie them together by **running a small model forward pass**

At that point, Sydney’s comments will feel completely natural, not exotic.

---

## One-sentence summary

There’s no single course that “teaches RoPE, RMSNorm, and gated MLPs” — these are modern transformer design responses learned through advanced courses, papers, and real code, not introductory curricula.

