# treebird331

**Local LLM inference on my own hardware, measured and reproducible.**

## Highlights

- **142 tok/s on a 2018 GPU:** Qwen4-35B-A3B on a Quadro RTX 8000, 1.82x faster decode with n-gram + MTP speculation, and a 304K-token context window verified for recall and images. [Recipe](https://github.com/treebird331/local-ai-cookbook/blob/main/quadro-rtx-8000/qwen4-35b-a3b-q5-llamacpp/README.md)
- **Two GPU vendors:** llama.cpp on NVIDIA Turing and vLLM on Intel Arc Pro B70 (XPU), each with pinned, reproducible recipes. [local-ai-cookbook](https://github.com/treebird331/local-ai-cookbook)
- **Every model on the same metrics:** decode, prefill, quality vs BF16, agent tasks and memory, compared side by side. [Comparison](https://github.com/treebird331/local-ai-cookbook/blob/main/comparisons/local-llm-comparison.md) · [CSV dataset on Hugging Face](https://huggingface.co/datasets/treebird331/local-llm-benchmarks)

I build and run a self-hosted AI server: open large language models, image generation, and the agent and automation tooling around them, all on one headless Linux machine with a hand-swapped GPU (NVIDIA Quadro RTX 8000 48 GB or Intel Arc Pro B70 32 GB).

What I focus on:

- **Speed I can measure.** Every tuning change is an A/B test against a baseline, one change at a time, kept or reverted on the numbers. For example, on the 2018-era RTX 8000, speculative decoding (n-gram + multi-token prediction) runs Qwen4-35B-A3B at 142 tokens/s decode, 1.82x the 78 without it, and the card serves a 304K-token context window; earlier it took Qwen3.8-27B from 20.6 to 68.4 tokens/s (geometric means of four workloads). The Arc B70 served Qwen3.8-27B at about 60 tokens/s with a 131K-token context through vLLM on Intel XPU.
- **Changes I can undo.** Configuration goes through validated, backed-up steps with automatic rollback. Upgrades take a snapshot first and roll back on their own if a health check fails.
- **Recipes someone else can follow.** Exact versions, commands, flags, measured results and the gotchas.

## Projects

- **[hermes-upgrade](https://github.com/treebird331/hermes-upgrade)**: safe, repeatable upgrades for a self-hosted [Hermes Agent](https://github.com/NousResearch/hermes-agent), with a preflight check, snapshot, local-patch carry, health check and automatic rollback.
- **[local-ai-cookbook](https://github.com/treebird331/local-ai-cookbook)**: eleven measured recipes for running open LLM, image and video models on a Quadro RTX 8000 and an Arc Pro B70, with pinned versions, exact commands and dated results, plus a comparison of every model measured on the machine.

## Tools I use

| Area | Tools |
|---|---|
| Model serving | llama.cpp (CUDA and SYCL builds), vLLM on Intel XPU, GGUF and GPTQ quantization, speculative decoding, contexts up to 304K tokens |
| Hardware | NVIDIA Quadro RTX 8000, Intel Arc Pro B70 (oneAPI) |
| Systems | Ubuntu (headless), systemd services and timers, Docker, Tailscale, NAS backups |
| Monitoring | Prometheus, Grafana, Tempo, OpenTelemetry |
| Agents and code | Hermes Agent (Telegram and Discord), Claude Code, Python, Bash, unit tests |

## How these projects are built

I design, direct and test the work on my own hardware. Much of the code is written by AI coding agents, mainly Claude Code, working from my specifications, and it is reviewed and tested before it ships.
