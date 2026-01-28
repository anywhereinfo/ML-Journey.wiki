##Frameworks
## Memory-first agent frameworks (most opinionated)

* **Letta (formerly MemGPT)**: purpose-built around long-term memory management (in-context + external store) with explicit memory techniques, not just chat history persistence. ([[GitHub](https://github.com/letta-ai/letta?utm_source=chatgpt.com)][1])

## Modular memory components you can compose

* **LlamaIndex Memory module**: provides memory “blocks” (e.g., fact extraction, vector memory) and controls *where* recalled memory is injected (system vs latest user). This is closer to “serious” memory policy than a transcript buffer. ([[LlamaIndex](https://developers.llamaindex.ai/python/framework/module_guides/deploying/agents/memory/?utm_source=chatgpt.com)][2])
  (It also has token-budgeted summary buffers like `ChatSummaryMemoryBuffer`.) ([[LlamaIndex](https://developers.llamaindex.ai/python/examples/agent/memory/summary_memory_buffer/?utm_source=chatgpt.com)][3])

## Orchestration frameworks with persistence + stores (you add the policy)

* **LangGraph (LangChain)**: has (a) checkpointing/persistence of state across runs, and (b) a long-term “store” abstraction, but it does **not** by itself implement sophisticated selection/packing policies—you build those nodes. ([[LangChain Docs](https://docs.langchain.com/oss/python/langgraph/persistence?utm_source=chatgpt.com)][4])
  There are also official-ish external store/checkpointer integrations (e.g., Redis). ([[GitHub](https://github.com/redis-developer/langgraph-redis?utm_source=chatgpt.com)][5])

## Agent frameworks with explicit “memory + RAG” hooks

* **Microsoft AutoGen**: documents “memory and RAG” patterns for adding a store of facts/snippets to inject before a step. ([[GitHub Pages](https://microsoft.github.io/autogen/stable//user-guide/agentchat-user-guide/memory.html?utm_source=chatgpt.com)][6])
* **Microsoft Semantic Kernel**: has an “agent memory” concept, including using the **Mem0** provider for long-term memory across threads. ([[Microsoft Learn](https://learn.microsoft.com/en-us/semantic-kernel/frameworks/agent/agent-memory?utm_source=chatgpt.com)][7])

## “Batteries included” agent frameworks (opinionated, but lighter-weight)

* **CrewAI**: exposes short/long-term memory concepts as a first-class feature in its framework docs (shared memory types across agents). ([[CrewAI Documentation](https://docs.crewai.com/en/concepts/memory?utm_source=chatgpt.com)][8])

## RAG/agent frameworks with conversational memory primitives

* **Haystack**: offers conversational memory patterns for conversational RAG/agents (in-memory chat stores, etc.). ([[Haystack](https://haystack.deepset.ai/tutorials/48_conversational_rag?utm_source=chatgpt.com)][9])

## Managed memory services (if you want “outsourced” memory ops)

* **AWS Bedrock AgentCore Memory**: provides a memory store/saver and claims to extract summaries/preferences and enable search over “intelligent memories.” ([[AWS Documentation](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/memory-integrate-lang.html?utm_source=chatgpt.com)][10])

---

### If you want the shortest path to “not rudimentary”

* If you want a **memory policy that’s already a core design** → **Letta**. ([[GitHub](https://github.com/letta-ai/letta?utm_source=chatgpt.com)][1])
* If you want **pluggable blocks** (fact extraction + vector recall + controlled injection) → **LlamaIndex Memory**. ([[LlamaIndex](https://developers.llamaindex.ai/python/framework/module_guides/deploying/agents/memory/?utm_source=chatgpt.com)][2])
* If you want **a graph runtime** (determinism/checkpoints) and you’ll implement your own memory lanes + retrieval/rerank/packing → **LangGraph + Store/Checkpointer**. ([[LangChain Docs](https://docs.langchain.com/oss/python/langgraph/persistence?utm_source=chatgpt.com)][4])

If you tell me your target behavior (e.g., “pinned constraints + episodic archive + vector+cross-encoder recall + procedural playbook”), I’ll map it to one of these stacks and outline the concrete state schema + prompt assembly contract.

[1]: https://github.com/letta-ai/letta?utm_source=chatgpt.com "letta-ai/letta: Letta is the platform for building stateful agents"
[2]: https://developers.llamaindex.ai/python/framework/module_guides/deploying/agents/memory/?utm_source=chatgpt.com "Memory | LlamaIndex Python Documentation"
[3]: https://developers.llamaindex.ai/python/examples/agent/memory/summary_memory_buffer/?utm_source=chatgpt.com "Chat Summary Memory Buffer"
[4]: https://docs.langchain.com/oss/python/langgraph/persistence?utm_source=chatgpt.com "Persistence - Docs by LangChain"
[5]: https://github.com/redis-developer/langgraph-redis?utm_source=chatgpt.com "redis-developer/langgraph-redis: Redis checkpointer and ..."
[6]: https://microsoft.github.io/autogen/stable//user-guide/agentchat-user-guide/memory.html?utm_source=chatgpt.com "Memory and RAG — AutoGen"
[7]: https://learn.microsoft.com/en-us/semantic-kernel/frameworks/agent/agent-memory?utm_source=chatgpt.com "Adding memory to Semantic Kernel Agents"
[8]: https://docs.crewai.com/en/concepts/memory?utm_source=chatgpt.com "Memory"
[9]: https://haystack.deepset.ai/tutorials/48_conversational_rag?utm_source=chatgpt.com "Conversational RAG Agent using InMemoryChatMessageStore"
[10]: https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/memory-integrate-lang.html?utm_source=chatgpt.com "Integrate AgentCore Memory with LangChain or LangGraph"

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