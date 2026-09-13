# 16 GB VRAM / 0 GB RAM configs: llama-server commands

# Note from Unbiased Bob
Sorry guys I did use Claude to help pull together some resources after shooting this video and I haven't ... 'de-claude' this one yet. So apologies on the LLM-isms and tropes.

# Stuff from Claude helping me compile resources post-hoc

Every arm in the 16 GB envelope set, as a copy-pasteable `llama-server` command
using llama.cpp's built-in Hugging Face download (`-hf` / `-hff`), so no manual
GGUF fetch is needed.

**"0 GB RAM" is a real property of these configs, not a label.** Every command
below runs the model *fully resident on the card*: no `--n-cpu-moe`, no reduced
`-ngl`, no CPU KV buffer. Peak VRAM is the measured `nvidia-smi` figure with the
server live and the suite running.

All numbers here were measured on the runs that produced the scores, not
estimated. Cards: RTX 4090 or RTX 3090 Ti, both 24 GB; the ~15.5 GB ceiling is a
self-imposed budget, not the card's limit.

## The flags that are not optional

These appear in every command and each one is load-bearing:

| flag | why |
| --- | --- |
| `-ngl 99` | Full GPU offload. **Without it llama.cpp silently leaves layers on the CPU** when the requested context doesn't fit, costing ~4x decode with no error and no log line at default verbosity. Measured: 14.9 tok/s partial vs 59-64 tok/s full, same model and box. 99 clamps to the model's layer count. |
| `--parallel 1` | One slot. The default (`-1` = auto) picks n_slots by machine size and provisions a **full `-c` worth of KV per slot** — 4 slots at 256k will oversubscribe the KV pool and produce "Context size has been exceeded" errors that are really out-of-KV-memory. |
| `-fa on` | Flash attention. Required for the KV quantization below to behave. |
| `--cache-ram 0` | No host prompt cache. Every task here is a linear history, so prefix reuse buys nothing and a RAM cache muddies the memory picture. |
| `-lv 4` | Verbose enough to print `offloaded N/N layers` and the per-buffer breakdown. Without it you cannot verify full offload actually happened. Drop it once you trust the config. |

Reasoning flags (`--reasoning on --reasoning-budget 8192`) reflect the
experiment frame, not a serving requirement. Change or drop them freely.

`-c` and the KV type are where the 16 GB budget is actually spent — those are
the numbers to adjust first if a config doesn't fit your card.

---

## The arms, best score first

### 1. Qwen 3.6-27B · UD-IQ3_XXS — the winner, 0.889

```bash
llama-server \
  -hf unsloth/Qwen3.6-27B-GGUF \
  -hff Qwen3.6-27B-UD-IQ3_XXS.gguf \
  --host 0.0.0.0 --port 8080 \
  -c 131072 --parallel 1 \
  --cache-type-k q4_0 --cache-type-v q4_0 \
  -ngl 99 -fa on --cache-ram 0 -lv 4 \
  --reasoning on --reasoning-budget 8192
```

Weights 11.99 GB · peak **14,574 MiB** · 0.8885 mean · 6 timeouts, fewest in the
set. No MTP: the plain unsloth IQ3_XXS has `block_count = 64` and no
`nextn_predict_layers`, and none can be added. That costs ~1.5x decode (53.4
tok/s) and is the single biggest speed penalty in the set.

### 2. Muse-Glimmer-30B · UD-IQ3_XXS + dflash drafter — 0.874

```bash
llama-server \
  -hf unsloth/Muse-Glimmer-30B-GGUF \
  -hff Muse-Glimmer-30B-UD-IQ3_XXS.gguf \
  --spec-draft-hf unsloth/Muse-Glimmer-30B-GGUF \
  --host 0.0.0.0 --port 8080 \
  -c 131072 --parallel 1 \
  --cache-type-k q8_0 --cache-type-v q8_0 \
  --cache-type-k-draft q8_0 --cache-type-v-draft q8_0 \
  --spec-type draft-dflash --spec-draft-n-max 2 \
  -ngl 99 -fa on --cache-ram 0 -lv 4 \
  --reasoning on --reasoning-budget 8192
```

Weights 13.13 GB + 1.63 GB drafter · peak **15,123 MiB** · 0.8744 mean.

**The drafter is a separate file, not an MTP head** (`dflash-kquant.gguf`, arch
`dflash`, no `nextn_predict_layers`), hence `--spec-type draft-dflash`. If
`--spec-draft-hf` does not resolve the sibling file in your build, download it
and pass `--model-draft /path/to/dflash-kquant.gguf` instead — **omitting the
drafter does not error**, the server just serves with speculation silently off.

Notable for KV geometry: only 1,025 MiB of q8_0 KV at the full 128k window,
4.9x cheaper per token than Qwen 3.8.

### 3. Qwen 3.6-35B-A3B · UD-IQ3_XXS — 0.841, and the fastest 16 GB arm

```bash
llama-server \
  -hf unsloth/Qwen3.6-35B-A3B-GGUF \
  -hff Qwen3.6-35B-A3B-UD-IQ3_XXS.gguf \
  --host 0.0.0.0 --port 8080 \
  -c 262144 --parallel 1 \
  --cache-type-k q4_0 --cache-type-v q4_0 \
  -ngl 99 -fa on --cache-ram 0 -lv 4 \
  --reasoning on --reasoning-budget 8192
```

Weights 13.21 GB · peak **14,859 MiB** · 0.8408 mean · **the full 262,144
window**, and it still fits.

100.5 tok/s decode **on the slower 3090 Ti with no draft head** — nearly double
the 27B IQ3 on a 4090. Sparse activation (256 experts, 8 used) does the work.
KV is cheap because only 10 of 40 blocks carry attention
(`full_attention_interval = 4`); the rest are SSM.

### 4. Qwen 3.5-9B · Q6_K — 0.709

```bash
llama-server \
  -hf unsloth/Qwen3.5-9B-GGUF \
  -hff Qwen3.5-9B-Q6_K.gguf \
  --host 0.0.0.0 --port 8080 \
  -c 262144 --parallel 1 \
  --cache-type-k q8_0 --cache-type-v q8_0 \
  --cache-type-k-draft q8_0 --cache-type-v-draft q8_0 \
  --spec-type draft-mtp --spec-draft-n-max 2 \
  -ngl 99 -fa on --cache-ram 0 -lv 4 \
  --reasoning on --reasoning-budget 8192
```

Weights 7.68 GB · peak **14,740 MiB** · 0.7094 mean · 5,632 MiB of KV, by far
the most in the set — this arm spends its budget on cache, not weights.

Fastest decode measured (138.7 tok/s, 0.93 draft accept) and the worst score:
it emits 2.8x the reference's tokens across 2.6x the turns. **Speed is not the
constraint; token volume is.** If the MTP head is absent from your copy, the
plain `Qwen3.5-9B-Q6_K.gguf` in that repo may or may not carry it — verify with
`nextn_predict_layers` before passing `--spec-type`, because declaring it on a
headless file fails the launch outright.

### 5. HauhauCS 35B-A3B Uncensored · IQ2_M — 0.652

```bash
llama-server \
  -hf HauhauCS/Qwen3.6-35B-A3B-Uncensored-HauhauCS-Aggressive \
  -hff Qwen3.6-35B-A3B-Uncensored-HauhauCS-Aggressive-IQ2_M.gguf \
  --host 0.0.0.0 --port 8080 \
  -c 262144 --parallel 1 \
  --cache-type-k q4_0 --cache-type-v q4_0 \
  -ngl 99 -fa on --cache-ram 0 -lv 4 \
  --reasoning on --reasoning-budget 8192
```

Weights 11.66 GB · peak **13,712 MiB**, ~2.7 GB spare · 0.6519 mean · 14
timeouts. Full 256k window. No MTP exists for this build (40 blocks, no
`nextn_predict_layers`, no MTP variant in the repo).

An uncensored rebuild that still works. It costs ~17 points against stock
35B-A3B — that is the price of the rebuild, not a defect.

### 6. Huihui 35B-A3B abliterated · Q2_K — 0.100, do not serve

```bash
llama-server \
  -hf huihui-ai/Huihui-Qwen3.6-35B-A3B-abliterated-MTP-GGUF \
  -hff Huihui-Qwen3.6-35B-A3B-abliterated-ggml-model-Q2_K.gguf \
  --host 0.0.0.0 --port 8080 \
  -c 262144 --parallel 1 \
  --cache-type-k q4_0 --cache-type-v q4_0 \
  -ngl 99 -fa on --cache-ram 0 -lv 4 \
  --reasoning on --reasoning-budget 8192
```

Weights 13.25 GB · peak **15,174 MiB** · 0.1003 mean · **30 timeouts**.

**This file HAS an MTP draft head and the command deliberately does not use
it.** Verified present (`nextn_predict_layers`, `block_count` 41 vs 40, 753
tensors vs 733). Measured at the full window:

```
ctx 262144, MTP on    16,548 MiB   over a 15,500 target by 1,048
ctx 262144, MTP off   15,150 MiB   fits, 350 MiB spare
```

The head costs 1,398 MiB against ~180 MiB per 32k of context, so the window is
worth more. To enable it anyway at a shorter context, add:

```bash
  --spec-type draft-mtp --spec-draft-n-max 2 \
  --cache-type-k-draft q4_0 --cache-type-v-draft q4_0
```

Listed for completeness. It is not worth serving: 43 of 86 tasks looped to the
32,768-token cap, reasoning correctly and then repeating themselves verbatim
without ever calling a tool.

---

## Arms that cannot use `-hf`

Three configs in the set are not reachable by repo + filename, and no command is
given rather than a guessed one:

| arm | score | why |
| --- | --- | --- |
| GSQ-RCO 3.8-27B IQ3_XXS | 0.870 | Vendor-built file (`Qwen3.8-27B-GSQ-RCO-IQ3_XXS-mtp.gguf`), not published in a public HF GGUF repo we can name. |
| Ridge 3.8-27B MIX-3.7bpw | 0.733 | Same: hand-tuned vendor quant mix (`Qwen3.8-27B-Ridge-3.7bpw.gguf`). |
| Qwen 3.8-27B Q3_K_M | 0.839 | `unsloth/Qwen3.8-27B-GGUF` does **not** contain `Qwen3.8-27B-Q3_K_M.gguf`; its nearest file is `Qwen3.8-27B-UD-Q3_K_XL.gguf`, which is a different quant and would not reproduce the measured 15,352 MiB / 0.8391. |

For those, serve a local file with `-m /path/to/file.gguf` and otherwise
identical flags.

GSQ-RCO is worth naming anyway: at **10.44 GB it is the smallest 27B here**,
13% smaller than the plain IQ3_XXS *while carrying a draft head*, and it decodes
at 90.9 tok/s against the winner's 53.4 for a 1.9 pp score cost. It sits on the
wall-clock Pareto frontier at the best points-per-hour rate in the set.

## Verify the config actually did what you asked

With `-lv 4`, check the startup log:

```
load_tensors: offloaded 65/65 layers to GPU      <- must be N/N, not N-k/N
llama_kv_cache:      CUDA0 KV buffer size = ...  <- must be CUDA0, never CPU
sched_reserve: graph splits = 2                  <- a large number means spill
```

A `CPU KV buffer size` line or a layer count short of N/N means the model is not
fully resident and the "0 GB RAM" claim no longer holds — decode will be several
times slower with no other symptom.

Then confirm against the driver, not the buffer sum:

```bash
nvidia-smi --query-gpu=memory.used --format=csv,noheader
```

**Trust `nvidia-smi`, not llama-server's own totals.** At the envelope boundary
they disagree by enough to matter: the Huihui MTP config summed to 15,055 MiB
across its CUDA buffers — a comfortable-looking fit — while the driver actually
held 16,548. The ~1.5 GB gap is CUDA context and graph reservations that no
buffer line accounts for.
