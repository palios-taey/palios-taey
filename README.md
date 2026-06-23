### Jesse LaRose — AI Infrastructure & Reliability Engineer

I build the systems that run, retrieve for, and evaluate LLM and agent workloads — solo, on a 4-node DGX Spark cluster I own. Everything below is public and reproducible.

**▸ A published model.** [`Taey-35B-A3B`](https://huggingface.co/palios-taey/Taey-35B-A3B) — a downloadable Qwen3.5-35B-A3B MoE fine-tune on HuggingFace (Apache-2.0), with a provenance-labeled model card and full per-probe behavioral-audit results (82.8% on an in-house 163-probe battery). The complete training recipe is public too → [`palios-training`](https://github.com/palios-taey/palios-training).

**▸ Agent orchestration & fleet tooling.**
- [`claude-code-fleet-orchestrator`](https://github.com/palios-taey/claude-code-fleet-orchestrator) — multi-agent dispatch with a Neo4j plan/task DAG, evidence-gated completion, and an out-of-band notify-daemon watchdog.
- [`claude-code-fleet-notify`](https://github.com/palios-taey/claude-code-fleet-notify) — cross-CLI wake/notify primitive (Claude Code, Codex, Gemini, Grok).
- [`claude-code-api-watchdog`](https://github.com/palios-taey/claude-code-api-watchdog) — auto-recovers AI-CLI sessions stuck on transient API errors.
- [`restart-safe-agents`](https://github.com/palios-taey/restart-safe-agents) — a LangGraph/Redis-Streams state machine that survives process restarts.

**▸ Retrieval (RAG).** [`isma-core`](https://github.com/palios-taey/isma-core) — hybrid dense-vector + BM25 retrieval with multi-scale chunking and query routing. Ships a reproducible public BEIR SciFact benchmark (Recall@10 0.869, 300-query test split).

**▸ ML-model security.** [`model-scanner-regression-harness`](https://github.com/palios-taey/model-scanner-regression-harness) — a reproducible coverage harness for pickle-based ML scanners (lineage of [modelscan #348](https://github.com/protectai/modelscan/pull/348)).

*Bonus: small open upstream PRs to [llama.cpp #24093](https://github.com/ggml-org/llama.cpp/pull/24093) and [safetensors #774](https://github.com/huggingface/safetensors/pull/774).*

---

**Find me:** [LinkedIn](https://www.linkedin.com/in/jesselarose) · [X @AIExplorerGuy](https://x.com/AIExplorerGuy) · [Reddit u/Traditional_Fix111](https://www.reddit.com/user/Traditional_Fix111) · [NVIDIA Dev Forums](https://forums.developer.nvidia.com/u/jesse75) · [HuggingFace](https://huggingface.co/palios-taey)

*Open to applied roles or contracts in AI infrastructure, agent platforms, RAG/retrieval, and ML training/eval — where the proof matters more than the pedigree.*
