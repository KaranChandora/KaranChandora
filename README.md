# Hi, I'm Karan Chandora 👋

**AI/ML & Agentic Systems Engineer** building production **LLM orchestration, Hybrid RAG, Multimodal GPU Pipelines, and Fine-Tuning/Serving** systems in **Python & Go**.

- 🔭 Currently: **Data Scientist @ Globussoft Technology** (vLLM, Go, LangGraph, FastMCP, Vision-LLM QA)
- 🧰 Core Stack: `Python` · `Go` · `LangGraph` · `MCP` · `vLLM` · `Qdrant` · `PyTorch` · `FastAPI` · `Docker`
- 📫 Reach me: [karan45chandora@gmail.com](mailto:karan45chandora@gmail.com) · [LinkedIn](https://linkedin.com/in/karan-chandora)

---

### Featured Projects

| Project | What It Does | Key Metrics |
|---|---|---|
| [**Self-Checking Hybrid RAG Engine**](https://github.com/KaranChandora) | Two-stage hybrid retrieval (Qdrant + BM25 + RRF + Cross-Encoder) with a stateful LangGraph `retrieve → answer → critique` loop & SQLite caching | **100%** citation hit rate · **79.8%** mean grounding · **100%** adversarial refusal |
| [**Enterprise Multi-Agent Orchestration (`mao`)**](https://github.com/KaranChandora) | LangGraph supervisor-worker orchestration with DuckDB memory/checkpointing, MCP tools, HITL gates, and input/output guardrails | **100%** routing & tool-schema validity · **100%** prompt-injection/PII block rate · **75%** trace overhead reduction |
| [**LLM Fine-Tuning & Serving Pipeline**](https://github.com/KaranChandora) | End-to-end LLaMA 3 (8B/70B) QLoRA fine-tuning (4-bit NF4, `r=16`, `alpha=32`), ROUGE/BLEU/perplexity eval, and FastAPI + vLLM serving | Fits **8B** training on a single **24GB** GPU · PagedAttention streaming |
