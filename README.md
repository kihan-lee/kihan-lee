# Kihan Lee

AI research engineer working on LLM inference and serving: low-precision quantization (NVFP4), speculative decoding, and GPU serving on Kubernetes. Before that, 3 years in data science and data engineering.

### Projects
- [**dgx-spark-vllm-stack**](https://github.com/kihan-lee/dgx-spark-vllm-stack): vLLM serving stack for a single-node kubeadm cluster on DGX Spark (GB10). One Helm chart, per-model cards that record the measurement behind each flag, and benchmarks stored in git. Gemma-4-26B-A4B NVFP4 with MTP speculative decoding at 76-80 tok/s.
- [**candle-roberta-parity**](https://github.com/kihan-lee/candle-roberta-parity): numerics study of a RoBERTa classifier ported from PyTorch to Rust (candle). fp32 matches to 1.8e-05. In bf16 the stock port drifts further from fp32 than PyTorch's own bf16 does; the gap is traced to a truncating NEON add kernel and a bf16 softmax accumulator, and closes when the port rounds where PyTorch rounds.
- [**looped-fsdp2**](https://github.com/kihan-lee/looped-fsdp2): distributed pretraining of a looped transformer encoder with DeviceMesh, FSDP2, and distributed checkpointing. Tests check that sharded gradients match single-process training and that a resumed run is bit-identical to an uninterrupted one.
- [**kiln**](https://github.com/kihan-lee/kiln): quality gate for agent-written code that only blocks new violations. Runs the same checks from a Claude Code hook, pre-commit, and CI. Rust.
- [**agentic-rag-orchestrator**](https://github.com/kihan-lee/agentic-rag-orchestrator): QLoRA-tuned Gemma-3-1B router that picks a RAG strategy per query. 98.7% routing accuracy, ~29% lower latency. M.Eng. thesis.

### Open source
- **vLLM** [#50773](https://github.com/vllm-project/vllm/issues/50773#issuecomment-5308134465): showed the fusion passes match zero patterns on the NVFP4 path on sm_121 (v0.25, v0.26)
- **SGLang** [#35032](https://github.com/sgl-project/sglang/pull/35032): fix for Llama 4 NVFP4 checkpoint loading (fused expert scales, packed q/k permute). Not merged, auto-closed as stale.

[Blog](https://kihan-lee.github.io) · Seoul
