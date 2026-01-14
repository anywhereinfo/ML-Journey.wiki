# Canonical Transformer Learning Path (Practical + Current)

## Phase 1 — Training Fundamentals (Model-Agnostic Backbone)

### 1. **Deep Learning Specialization** — *Selective*

**Instructor:** Andrew Ng
🔗 [https://www.coursera.org/specializations/deep-learning](https://www.coursera.org/specializations/deep-learning)

**What to focus on (do not do everything):**

* Backpropagation & gradient descent
* Loss functions (cross-entropy)
* Regularization & overfitting
* Optimization intuition

**What to skip:**

* CNN-specific details
* Sequence models beyond conceptual exposure

**Outcome:**
You understand **why SFT works**, why loss can go down but behavior degrades, and how to reason about training stability.

---

## Phase 2 — Transformer Architecture (Full Block Internals)

### 2. **CS25: Transformers United**

🔗 [https://web.stanford.edu/class/cs25/](https://web.stanford.edu/class/cs25/)

**This is the single most important architecture course.**

**What it covers:**

* Full transformer block anatomy

  * Q / K / V projections
  * Multi-head attention
  * Residuals + LayerNorm
  * MLP blocks
* Decoder-only vs encoder–decoder
* Architectural trade-offs

**Outcome:**
You understand **exactly where LoRA hooks in and why those layers matter**.

---

### 3. **The Annotated Transformer**

🔗 [https://nlp.seas.harvard.edu/annotated-transformer/](https://nlp.seas.harvard.edu/annotated-transformer/)

**Purpose:** mechanical understanding

**What you gain:**

* Step-by-step attention computation
* Masking and softmax intuition
* Minimal code tied to equations

**Note:**
Encoder–decoder based, but **architecturally foundational**.

---

## Phase 3 — Decoder-Only GPT-Style Models (Modern Reality)

### 4. **Andrej Karpathy — *Let’s Build GPT from Scratch***

🔗 [https://www.youtube.com/watch?v=kCc8FmEb1nY](https://www.youtube.com/watch?v=kCc8FmEb1nY)

**What this gives you:**

* Decoder-only transformer internals
* Token → embedding → attention → logits
* Backprop intuition in real code

**Outcome:**
You can **mentally simulate a forward + backward pass** in a GPT-style model.

---

## Phase 4 — Practical Fine-Tuning (LoRA / QLoRA)

### 5. **Hugging Face PEFT Documentation**

🔗 [https://huggingface.co/docs/peft/index](https://huggingface.co/docs/peft/index)

**Learn:**

* LoRA configuration (`r`, `alpha`, target modules)
* Adapter injection points
* Merging adapters

---

### 6. Hugging Face QLoRA + bitsandbytes

🔗 [https://huggingface.co/docs/transformers/main/en/quantization/bitsandbytes](https://huggingface.co/docs/transformers/main/en/quantization/bitsandbytes)

**Learn:**

* 4-bit NF4 quantization
* Why QLoRA is stable
* Memory/VRAM trade-offs

---

### 7. QLoRA Paper (Selective Reading)

**QLoRA
🔗 [https://arxiv.org/abs/2305.14314](https://arxiv.org/abs/2305.14314)

**Focus on:**

* Motivation
* Memory math
* Why adapters still train well on quantized bases

---

## Phase 5 — Quantization & Deployment

### 8. llama.cpp + GGUF

🔗 [https://github.com/ggerganov/llama.cpp](https://github.com/ggerganov/llama.cpp)

**Learn:**

* Adapter merging
* GGUF conversion
* Q4/Q5 quantization trade-offs

---

### 9. Ollama (optional but practical)

🔗 [https://ollama.com/](https://ollama.com/)

**Purpose:**
Rapid local deployment and testing.

---

## How this all fits together (mental map)

| Layer             | What you gain                        |
| ----------------- | ------------------------------------ |
| DL Specialization | Training & optimization intuition    |
| CS25              | Full transformer block understanding |
| Karpathy GPT      | Decoder-only internals               |
| HF PEFT           | How weights are actually modified    |
| QLoRA + bnb       | Memory-efficient fine-tuning         |
| GGUF / llama.cpp  | Real deployment                      |

---

## Recommended pacing (realistic)

**Weeks 1–2**

* DL Specialization (selected modules)
* CS25 lectures

**Weeks 3–4**

* Karpathy GPT
* Annotated Transformer

**Weeks 5–6**

* PEFT + QLoRA hands-on
* One fine-tuning run

**Weeks 7–8**

* Quantize
* Deploy locally
* Evaluate regressions

---

## Bottom line

* **Andrew Ng** gives you *training intuition*
* **CS25 + Karpathy** give you *transformer anatomy*
* **Hugging Face + QLoRA** give you *production skills*

This combination is **exactly what a modern practitioner needs** to be fluent in today’s transformers.
