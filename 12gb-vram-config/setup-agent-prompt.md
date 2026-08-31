Pass this to GPT Sol, or Claude Opus, to get set up with llama-server and pi.

# Prompt: set up Qwen 3.5 9B on 12 GB VRAM for llama-server and Pi

You are configuring a local coding-agent stack on this machine. Work carefully, inspect the current system and upstream documentation rather than assuming old llama.cpp flags or model filenames are current. Do not install a systemd service or start anything at boot without asking first. Run changes by the user for approval.

## Goal

Set up a current `llama-server` build and the Pi coding agent to use a Qwen 3.5 9B GGUF model on a single GPU with 12 GB of VRAM. The target is a responsive, single-user software-engineering agent, not maximum benchmark score.

Use this baseline:

- Model quantization: Q4_K_M.
- KV cache: q4_0 for both keys and values.
- Context: 100,000 tokens.
- One parallel slot and unified KV cache.
- Enable Flash Attention and offload all model layers that fit to the GPU.
- Use the matching Qwen 3.5 MTP/draft GGUF and llama.cpp's current MTP speculative-decoding flags. Start with a maximum of two draft tokens.
- Reasoning should be enabled with a 1,024-token budget.
- Sampling: temperature 0.6, top-p 0.95, top-k 64, min-p 0, presence penalty 0.
- Bind the server to loopback (`127.0.0.1:8080`) unless I explicitly ask for network access.
- If vision is desired, download and configure the mmproj.

## Required work

1. Inspect the OS, CPU architecture, GPU, available VRAM, driver/toolchain, disk space, existing `llama-server`, Node/npm, and Pi installation. On Linux, use `nvidia-smi`; if the detected GPU does not have roughly 12 GB VRAM, stop and explain the mismatch before making changes.
2. Use current primary sources (the official `ggml-org/llama.cpp` repo/release documentation, model publisher's page, and Pi documentation). Confirm the exact Qwen 3.5 9B Q4_K_M and matching MTP GGUF filenames before downloading. Do not guess filenames.
3. Ask for approval before downloading model weights or installing packages/build dependencies. Once approved, download the model and matching MTP GGUF to a sensible durable directory (default: `~/models/qwen3.5-9b/`) and build or install a current compatible `llama-server` at `~/bin/llama-server`.
4. Create `~/bin/start-llama-qwen-12gb.sh`, executable, using the baseline above. Keep paths explicit and do not expose the server beyond localhost. If 100k context does not fit, report the measured memory error and reduce only `--ctx-size` to the largest stable value.
5. Install Pi if absent, then configure `~/.pi/agent/models.json` with a custom provider that talks to `http://127.0.0.1:8080/v1` using `openai-completions`. Use a harmless placeholder API key if Pi requires one. Add a Qwen model entry with `reasoning: true`, a 100,000-token context window, zero costs, and compatibility settings appropriate to the actual llama-server OpenAI API behavior. Do not overwrite unrelated providers or models.
6. Verify end-to-end: start the server, query `/health` and `/v1/models`, then run a small Pi coding task in a temporary directory. Confirm tool calling works, a response is returned, and the server log shows the MTP/draft path is loaded and being used. Report prompt-processing and decode tokens/second when available.

## Guardrails

- Preserve existing user files and configuration. Back up only files you modify, and show a concise diff/summary.
- Never place API secrets in scripts, unit files, or the model configuration.
- Do not use a vision projection unless I ask for image input; prioritize context and stability on this VRAM budget.
- If the hardware cannot support this configuration, stop before downloads and propose the closest viable context size or configuration.

## Deliverables

At the end, list the installed binary, model paths, start script, Pi configuration location, exact command line, selected model identifier, and verification results. Tell me how to launch the server and select the local model in Pi.
