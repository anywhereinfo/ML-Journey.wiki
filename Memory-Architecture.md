

## YouTube sessions that *explicitly focus on agent memory architecture*

[[Architecting Agent Memory for AI Agents (YouTube)](https://www.youtube.com/watch?v=W2HVdB4Jbjs&utm_source=chatgpt.com)](https://www.youtube.com/watch?v=W2HVdB4Jbjs&utm_source=chatgpt.com)

A developer-oriented talk that digs into *how memory structures* are designed for autonomous agents and how they support planning, recall, and context.

[[Building Agents That Learn: Managing Memory in AI Agents (YouTube)](https://www.youtube.com/watch?v=mfYuDueCQkU&utm_source=chatgpt.com)](https://www.youtube.com/watch?v=mfYuDueCQkU&utm_source=chatgpt.com)

A practical session on building **memory management systems** for agents — this covers retention, recall, and architectural considerations.

Additional useful memory-focused talks:

* *Building Brain-Like Memory for AI Agents* — breaks down memory types and implementations. ([[YouTube](https://www.youtube.com/watch?v=VKPngyO0iKg&utm_source=chatgpt.com)][1])
* *AI Agent Memory Systems: Production Architecture Deep Dive* — discusses working, episodic, semantic, and procedural memory types in an agent context. ([[YouTube](https://www.youtube.com/watch?v=pwxNsk5yQ7Y&utm_source=chatgpt.com)][2])
* *AI Dev 25 | Long Term Memory with LangGraph* — focuses on memory that enables learning and adaptation over time. ([[YouTube](https://www.youtube.com/watch?v=R0OdB-p-ns4&utm_source=chatgpt.com)][3])
* *Where Should Agent Memory Actually Live?* — architecture talk specifically about “memory beyond prompt context.” ([[YouTube](https://www.youtube.com/watch?v=iVoWI67NqRY&utm_source=chatgpt.com)][4])

These are practical, engineering-oriented discussions — not just high-level definitions.

---

## Short online course explicitly about agent memory

### **LLMs as Operating Systems: Agent Memory** (DeepLearning.AI / Letta)

This **free short course (~1 hr 22 min)** explicitly teaches how to:

* manage persistent memory beyond the context window,
* build agents with memory that persists, edits, and retrieves facts,
* implement memory via tool calling and memory blocks,
* manage memory that agents can use over multiple tasks. ([[DeepLearning.ai](https://www.deeplearning.ai/short-courses/llms-as-operating-systems-agent-memory/?utm_source=chatgpt.com)][5])

It uses real code examples and shows concrete patterns for:

* **context vs persistent memory**
* memory editing and compression
* memory retrieval strategies
* multi-agent memory sharing

Even though it’s platform-specific (Letta), the concepts apply to any agent memory architecture.

---

## Why these resources matter

Most AI courses discuss language models as transformers that generate text. The resources above instead focus on **agents as systems whose behavior depends on memory structures** — where memory is:

* persistent, not just “prompt context”
* typed (episodic, procedural, semantic, reflective)
* *explicitly engineered* rather than incidental

This aligns with memory architecture—not just recall.

---

## Recommended study progression

1. **Intro talks on agent memory** (YouTube)
   Get intuition on memory types and trade-offs.

2. **Architectural deep dives** (deep production videos)
   Learn where memory *lives* in an agent system and how it influences planning and execution.

3. **Hands-on course like the Letta/DeepLearning.AI short course**
   Follow code examples to build agents that actually **store and use memory**.

4. **Research literature on memory architectures**
   If you want academic depth beyond tutorials:

   * *Hindsight: Building Agent Memory that Retains, Recalls, Reflects* — structured memory framework with separate memory types. ([[arXiv](https://arxiv.org/abs/2512.12818?utm_source=chatgpt.com)][6])
   * *Learn to Memorize: Adaptive Memory for LLM Agents* — optimization of memory cycle and retrieval. ([[arXiv](https://arxiv.org/abs/2508.16629?utm_source=chatgpt.com)][7])
   * *Remember Me, Refine Me: Procedural Memory for Experience-Driven Agents* — more explicit procedural memory framework. ([[arXiv](https://arxiv.org/abs/2512.10696?utm_source=chatgpt.com)][8])

These are relevant if you want to design **production-grade memory systems** that support lifelong learning.

---

## Bottom line

Yes — there *are* focused materials on:

* the **architecture of memory for AI agents**,
* how different memory types are stored and retrieved,
* how memory shapes planning and reasoning.

Start with the practical YouTube sessions for conceptual grounding, then take the **DeepLearning.AI “Agent Memory” short course** for hands-on architectural patterns that actually implement long-term memory.

Would you like me to also recommend a **reading list of academic papers** that map specific memory systems (procedural, episodic, semantic) to agent learning?

[1]: https://www.youtube.com/watch?v=VKPngyO0iKg&utm_source=chatgpt.com "Building Brain-Like Memory for AI | LLM Agent Memory Systems"
[2]: https://www.youtube.com/watch?v=pwxNsk5yQ7Y&utm_source=chatgpt.com "AI Agent Memory Systems: Production Architecture Deep Dive"
[3]: https://www.youtube.com/watch?v=R0OdB-p-ns4&utm_source=chatgpt.com "AI Dev 25 | Harrison Chase: Long Term Memory with LangGraph"
[4]: https://www.youtube.com/watch?v=iVoWI67NqRY&utm_source=chatgpt.com "Where Should Agent Memory Actually Live? (ft. Richmond ..."
[5]: https://www.deeplearning.ai/short-courses/llms-as-operating-systems-agent-memory/?utm_source=chatgpt.com "LLMs as Operating Systems: Agent Memory"
[6]: https://arxiv.org/abs/2512.12818?utm_source=chatgpt.com "Hindsight is 20/20: Building Agent Memory that Retains, Recalls, and Reflects"
[7]: https://arxiv.org/abs/2508.16629?utm_source=chatgpt.com "Learn to Memorize: Optimizing LLM-based Agents with Adaptive Memory Framework"
[8]: https://arxiv.org/abs/2512.10696?utm_source=chatgpt.com "Remember Me, Refine Me: A Dynamic Procedural Memory Framework for Experience-Driven Agent Evolution"