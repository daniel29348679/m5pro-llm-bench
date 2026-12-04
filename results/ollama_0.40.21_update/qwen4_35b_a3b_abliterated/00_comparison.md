# Qwen4-35B-A3B Abliterated Mix-33G on Ollama

By [daniel29348679](https://github.com/daniel29348679)

Tested December 3–4, 2026, from 23:59:24 to 00:02:09 PST on an Apple M5 Pro with 64 GB of unified memory.

Built-in MTP raised the three-scenario decode average from **56.39 to 65.38 tokens/s (+15.9%)**. Both configurations completed all 12 benchmark requests. The MTP configuration ranks third in the project leaderboard. Its first 11K-token request took **15.44 s** end to end with MTP and **14.35 s** with MTP disabled.

## MTP on versus off

The two Ollama tags share the same GGUF weights and 16,384-token context. The MTP tag sets `draft_num_predict=2`, the setting shown in the publisher's serving example. The control sets it to `0`. Decode rates use `eval_count / eval_duration`. Each case reports the mean and population standard deviation. [Publisher model card](https://huggingface.co/orcarouter/Qwen4-35B-A3B-abliterated-GGUF/blob/a5c72b83fb99fefc1efc9416bca6be1b80ba7224/README.md)

| Case | Samples per tag | Input tokens | Output limit | MTP off (tok/s) | MTP on (tok/s) | Change |
|---|---:|---:|---:|---:|---:|---:|
| Short | 5 | 38 | 256 | 57.18 ± 0.36 | 68.28 ± 0.34 | +19.4% |
| Long | 4 | 161 | 512 | 57.01 ± 0.41 | 66.06 ± 0.38 | +15.9% |
| 11K context | 3 | 11,076 | 256 | 54.98 ± 0.34 | 61.78 ± 0.44 | +12.4% |
| **Mean of case means** | **12** | | | **56.39** | **65.38** | **+15.9%** |

Ollama exposed `qwen4exp.nextn_predict_layers=1` and launched the MTP tag with `--spec-type draft-mtp --spec-draft-n-max 2`. The runner accepted **2,071 of 4,003 draft tokens (51.74%)** across the 12 formal requests. The control launched without a speculative decoder. [Runner launch and per-request acceptance](runtime_evidence.log)

| Case | Draft tokens accepted | Acceptance |
|---|---:|---:|
| Short | 660 / 1,220 | 54.10% |
| Long | 1,036 / 2,012 | 51.49% |
| 11K context | 375 / 771 | 48.64% |

## Latency and response completion

| Metric | MTP off | MTP on |
|---|---:|---:|
| Model load after unload | 1.31 s | 1.57 s |
| Short mean time to first streamed token | 0.034 s | 0.036 s |
| Short mean time to first answer token | 3.30 s | 2.79 s |
| Long first-request prefill | 692.49 tok/s | 623.27 tok/s |
| 11K first-request prefill | 1,148.97 tok/s | 984.88 tok/s |
| 11K first-request time to first streamed token | 9.65 s | 11.26 s |
| 11K first-request wall time | 14.35 s | 15.44 s |

Time to first streamed token includes thinking. The first long and 11K requests measure those prompts before their repeated samples can reuse the prefix cache. Model load was measured after unloading the runner, with the macOS file cache left warm by the smoke tests.

All 24 measured requests reached their output limit with the renderer's default high reasoning effort. Every short request streamed some answer text. Long and 11K requests reached their caps during thinking, so the timings for those cases describe the capped generation. [MTP-off samples](qwen4-35b-a3b-abliterated_mix-33g.json), [MTP-on samples](qwen4-35b-a3b-abliterated_mix-33g-mtp.json)

## Comparison with earlier project reports

| Model or setting | Runtime | Short | Long | 11K context | Overall |
|---|---|---:|---:|---:|---:|
| **Qwen4 Mix-33G, draft 2** | **Ollama 0.40.21** | **68.28** | **66.06** | **61.78** | **65.38** |
| Qwen4 Mix-33G, draft 0 | Ollama 0.40.21 | 57.18 | 57.01 | 54.98 | 56.39 |
| Qwen3.6 35B-A3B Q4_K_M, draft 4 retest | Ollama 0.30.6 | 86.79 | 87.97 | 79.94 | 84.90 |
| Nemotron 3.5 Lightning 30B MLX | Ollama 0.32.9 | 68.36 | 70.01 | 64.69 | 67.69 |
| Qwen3.6 35B-A3B Coding NVFP4 | Ollama 0.30.6 | 64.57 | 64.58 | 59.15 | 62.77 |
| Gemma 4 26B NVFP4 | Ollama 0.30.6 | 59.16 | 58.33 | 49.07 | 55.52 |
| Qwen3.6 35B-A3B Q4_K_M, draft 8 retest | Ollama 0.30.6 | 35.75 | 45.55 | 39.81 | 40.37 |
| Qwen3.8 27B MLX | Ollama 0.32.13 | 34.25 | 32.79 | 34.38 | 33.81 |
| Nemotron 3.5 Bolt 74B | Ollama 0.40.6 | 4.97 | Failed | Failed | — |

Rates are decode tokens/s. The Qwen4 MTP result is **23.0% below** the Qwen3.6 draft-4 leader and **4.2% above** Qwen3.6 Coding NVFP4 on the same three benchmark prompts. The historical data span different Ollama versions, model packages, quantization, power modes, and short/long context defaults. The Qwen4 on/off pair keeps the weights, context and runtime fixed. [Leaderboard and MTP retests](https://github.com/daniel29348679/m5pro-llm-bench/blob/a0f6113e9e1a3d156949e3fbd4cf3b91cb78ec08/README.md), [Nemotron Bolt report](https://github.com/daniel29348679/m5pro-llm-bench/blob/a0f6113e9e1a3d156949e3fbd4cf3b91cb78ec08/results/ollama_0.40.6_update/nemotron_3.5_bolt/00_comparison.md)

## Environment and checkpoint

- Apple M5 Pro, 64 GB, macOS 27.3, Python 3.14.4. Both runs used AC power in Automatic mode (`powermode=0`) with idle sleep blocked by `caffeinate -i`.
- Ollama was upgraded from 0.40.19 to **0.40.21**, which adds Qwen4 support. Both tags used its bundled llama.cpp runner on Metal. [Ollama 0.40.21 release](https://github.com/ollama/ollama/releases/tag/v0.40.21)
- Mix-33G is **33,102,024,960 bytes**. The GGUF uses mixed per-tensor quantization and Ollama displays its file type as `Q4_K_M`. Metadata reports `qwen4exp`, 56.4B total parameters including the n-gram table and MTP head, and 8 experts selected from 256.
- Both tags resolve to the same Ollama weight blob. Its SHA-256 is `3f21677a16d5177a5901701cd7f86680972b84541fdc41d906e1d90dd3538811`, matching the pinned Hugging Face file.
- Both smoke tests showed 21 GB and 100% GPU in `ollama ps`. The runner reported 42/42 layers offloaded and a roughly 10.7 GiB CPU-mapped, lazily read n-gram table. The 16K test covers text generation. [Runtime evidence](runtime_evidence.log)

## Reproduce

With access to the Hugging Face repository, download the pinned checkpoint. [Mix-33G file](https://huggingface.co/orcarouter/Qwen4-35B-A3B-abliterated-GGUF/blob/a5c72b83fb99fefc1efc9416bca6be1b80ba7224/Qwen4-35B-A3B-abliterated-Mix-33G.gguf)

```sh
hf download orcarouter/Qwen4-35B-A3B-abliterated-GGUF \
  Qwen4-35B-A3B-abliterated-Mix-33G.gguf \
  --revision a5c72b83fb99fefc1efc9416bca6be1b80ba7224 --local-dir .
```

Create `Modelfile.mix-33g` alongside the GGUF with these contents.

```text
FROM ./Qwen4-35B-A3B-abliterated-Mix-33G.gguf
RENDERER qwen4
PARSER qwen4
PARAMETER num_ctx 16384
PARAMETER draft_num_predict 0
PARAMETER temperature 1
PARAMETER top_k 20
PARAMETER top_p 0.95
PARAMETER min_p 0
PARAMETER presence_penalty 0
PARAMETER repeat_penalty 1
```

Create `Modelfile.mix-33g-mtp` with the shared base and draft setting.

```text
FROM qwen4-35b-a3b-abliterated:mix-33g
PARAMETER draft_num_predict 2
```

```sh
ollama create qwen4-35b-a3b-abliterated:mix-33g -f Modelfile.mix-33g
ollama create qwen4-35b-a3b-abliterated:mix-33g-mtp -f Modelfile.mix-33g-mtp
ollama run qwen4-35b-a3b-abliterated:mix-33g-mtp
```

From the benchmark repository, run its existing script. It uses the streaming `/api/generate` endpoint with `temperature=0`, `seed=42`, an 8-token load check and a 64-token warmup before each tag's 12 formal samples. [Benchmark script](https://github.com/daniel29348679/m5pro-llm-bench/blob/a0f6113e9e1a3d156949e3fbd4cf3b91cb78ec08/bench.py)

```sh
TZ=America/Los_Angeles caffeinate -i python3 -u bench.py \
  --models qwen4-35b-a3b-abliterated:mix-33g qwen4-35b-a3b-abliterated:mix-33g-mtp \
  --output-dir ./qwen4-rerun --timeout 600
```
