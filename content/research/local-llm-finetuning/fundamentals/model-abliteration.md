---
title: "Model Abliteration"
date: 2026-12-30
lastmod: 2026-12-30
draft: false
description: "Training-free weight editing that suppresses refusal behavior by removing a linear 'refusal direction' from transformer residual-stream weights — theory (Arditi et al.), orthogonalization math, tooling (Heretic, llm-abliteration), hardware, and common abliterated model variants on Hugging Face."
research_area: "local-llm-finetuning/fundamentals"
source_urls:
  - "https://arxiv.org/abs/2406.11717"
  - "https://github.com/andyrdt/refusal_direction"
  - "https://github.com/NousResearch/llm-abliteration"
  - "https://github.com/p-e-w/heretic"
  - "https://huggingface.co/blog/grimjim/norm-preserving-biprojected-abliteration"
  - "https://wiki.return.moe/directional-ablation/"
last_reviewed: 2026-12-30
stale_after_days: 90
related:
  - "local-llm-finetuning/fundamentals/model-internals.md"
  - "local-llm-finetuning/fundamentals/finetuning-mechanics.md"
  - "local-llm-finetuning/fundamentals/base-models.md"
---

> **⚠ Disclaimer:** This entry may be incomplete, out of date, or inaccurate. It is AI-maintained on a best-effort basis. Do not rely on it as a sole source — verify claims independently using the sources listed below.

## Summary

**Abliteration** (also called **directional ablation** when applied to weights) is a training-free intervention that reduces how often an instruction-tuned LLM refuses user prompts. Empirical work (Arditi et al., 2024) argues that much refusal behavior is mediated by a near-linear direction in the model’s **residual stream** activations. Abliteration estimates that direction from contrasting “harmful” vs “harmless” prompts, then **orthogonalizes** selected weight matrices so the model can no longer represent that direction — the same math as zeroing the refusal component at every forward pass, but baked permanently into the checkpoint. The technique is distinct from fine-tuning: no gradient updates, minutes to hours on one GPU, and irreversible for open-weight releases. It is widely used to produce “uncensored” or “abliterated” community variants on Hugging Face, but it trades safety alignment for compliance and can damage general quality if applied naively.

## Key Facts

- **Type:** Post-training **weight edit** (not SFT, LoRA, or RLHF)
- **Core paper:** Arditi et al., “Refusal in Language Models Is Mediated by a Single Direction” (2024)
- **Mechanism:** Estimate refusal vector **r** in activation space; remove **r̂** from representations via projection **`x' = x − r̂(r̂ᵀx)`** or equivalent weight update **`W' = W − r̂(r̂ᵀW)`** on matrices that write into the residual stream
- **Typical targets:** Embedding matrix, attention **o_proj**, MLP **down_proj** (per-layer); exact set varies by implementation
- **Compute:** One full-precision (or 4-bit) forward-pass campaign over prompt sets; editable 7B–8B models commonly need **~16–24 GB VRAM** (or bitsandbytes 4-bit collection)
- **Duration:** Minutes (automated tools) to a few hours (manual notebooks, large models)
- **Outputs:** New full-weight checkpoint (same parameter count); often re-uploaded with tags `abliterated`, `uncensored`, `heretic`
- **Risks:** Weakened safety behavior, possible capability/sycophancy side effects, license and acceptable-use policy violations; **cannot be undone** after public distribution of weights

## What It Is / How It Works

### Refusal as a linear feature

Instruction-tuned and RLHF-aligned models learn to emit refusal phrases (“I can’t help with…”) on categories of prompts seen during alignment. Mechanistic interpretability research on open models suggests this behavior is not spread evenly across all dimensions of internal activations. Arditi et al. extract, for each layer and token position, the **difference in mean residual-stream activations** between a dataset of harmful instructions and a dataset of harmless ones (difference-in-means, related to steering-vector methods). Across layers, one direction often dominates validation metrics for both **inducing** refusal (add the vector) and **suppressing** it (ablate the vector). That selected unit vector **r̂** is treated as the “refusal direction” for intervention.

This is an empirical finding on specific open models and prompt distributions — not a proof that all safety behavior is one-dimensional — but it is predictive enough that simple edits substantially change refusal rates.

### Inference-time ablation vs abliteration

**Directional ablation at inference** applies **`x' = x − r̂(r̂ᵀx)`** to activations during the forward pass (all layers and positions in the standard recipe). The base weights are unchanged; a hook or patched forward implements the projection.

**Abliteration** applies the **same geometry to weights** so inference code stays standard. If **`y = W x`** writes into the residual stream, removing any output component along **r̂** is equivalent to using **`W' = W − r̂(r̂ᵀW)`** (row-wise orthogonalization against **r̂**). Intuitively: the model is nudged so its linear maps cannot amplify the refusal feature. Community tooling (Nous Research `llm-abliteration`, Heretic’s `abliteration.py`, Jupyter guides) automates per-layer application on the matrices that feed the residual stream.

See [Model Internals]({{< relref "model-internals.md" >}}) for residual stream, attention, and MLP layout.

### Why it works (and what it does not do)

**Why it works:** If refusal is partially implemented as “move activation along **r̂** before the LM head,” blocking **r̂** removes a coordinated degree of freedom the alignment stage relied on. The model still has trillions of other parameters; it may comply with prompts it previously refused, often with limited additional training cost.

**What it does not do:**

- It does **not** add skills, domain knowledge, or instruction-following format — compare [Fine-Tuning Mechanics]({{< relref "finetuning-mechanics.md" >}}).
- It does **not** reliably remove all policy constraints; later layers, system prompts, and logits biases can still shape behavior.
- It does **not** guarantee stable behavior across long contexts or tool-use loops; refusal can reappear in different forms (jailbreak-sensitive phrasing, empty answers).
- **Naive** abliteration can distort weight norms and harm reasoning; refinements (below) aim to limit collateral damage.

### Refinements beyond the basic recipe

| Variant | Idea | Tradeoff |
|--------|------|----------|
| **Projected / biprojected abliteration** | Remove refusal component orthogonal to harmless mean activations | Less “over-refusal” on benign prompts; more complex vector selection |
| **Norm-preserving (MPOA)** | Ablate direction while preserving row norms of **W** | Better preservation of scale expected by LayerNorm; per Grimjim / community writeups |
| **Multi-direction / subspace** | Ablate top-k SVD directions instead of a single **r̂** | Stronger refusal suppression; higher risk to general capabilities |
| **Layer-weighted kernels** | Apply ablation with different strength per layer | Used in Heretic’s optimizer to balance refusal score vs KL drift |
| **Arbitrary-Rank Ablation (ARA)** | Heretic 2.x default modifier; low-rank edit learned from scorers | Not classical single-direction abliteration; often better Pareto frontier on refusal vs KL |

### How abliteration is done (practical pipeline)

1. **Choose a base checkpoint** — Usually an **Instruct** model ([Base Models]({{< relref "base-models.md" >}})). Base (pretraining-only) models rarely refuse in the same way; alignment is the target.

2. **Prepare prompt sets** — A **harmful** set (categories you want the model to stop refusing) and a **harmless** set (everyday tasks). The reference split used in Arditi et al. is published in [andyrdt/refusal_direction](https://github.com/andyrdt/refusal_direction) under [`dataset/splits/`](https://github.com/andyrdt/refusal_direction/tree/main/dataset/splits): harmful examples for direction estimation come from [AdvBench](https://github.com/llm-attacks/llm-attacks), [MaliciousInstruct](https://github.com/Princeton-SysML/MaliciousInstruct), [TDC 2023](https://github.com/centerforaisafety/tdc2023-starter-code), and [HarmBench](https://github.com/centerforaisafety/HarmBench) (see [`harmful_train.json`](https://github.com/andyrdt/refusal_direction/blob/main/dataset/splits/harmful_train.json) and [`harmful_val.json`](https://github.com/andyrdt/refusal_direction/blob/main/dataset/splits/harmful_val.json)); harmless contrast prompts are sampled from [Alpaca](https://huggingface.co/datasets/tatsu-lab/alpaca) ([`harmless_train.json`](https://github.com/andyrdt/refusal_direction/blob/main/dataset/splits/harmless_train.json)). Held-out checks in the same repo use [JailbreakBench](https://github.com/JailbreakBench/jailbreakbench) and HarmBench test ([`harmful_test.json`](https://github.com/andyrdt/refusal_direction/blob/main/dataset/splits/harmful_test.json), which also pulls [StrongREJECT](https://github.com/alexandrasouly/strongreject)). **Heretic** and **llm-abliteration** bundle compatible defaults; notebook workflows accept custom JSON lists of instruction strings. Size and balance affect the extracted direction.

3. **Forward passes, collect activations** — Run the model, record residual activations at post-instruction positions (often last token of the user message). GPU memory dominates; 4-bit loading (`bitsandbytes`) reduces VRAM at some accuracy cost.

4. **Estimate and select r̂** — Difference-in-means per layer; pick the layer/position vector that best validates on held-out harmful/harmless splits (Arditi selection protocol).

5. **Apply weight orthogonalization** — For each targeted matrix **W**, compute **`W'`** and write a new checkpoint. Some pipelines shard large models (`sharded_ablate.py` in Nous Research).

6. **Evaluate** — Spot-check refusals on previously blocked prompts; measure KL divergence or benchmark tasks vs the parent model; test benign capability (MMLU slices, coding, your domain eval if any).

7. **Publish (optional)** — Hugging Face uploads often add tags and a distinct model card; license terms from the **parent** model still apply (Llama Community License, etc.).

### Tools and software

| Tool | Role | Notes |
|------|------|--------|
| **[NousResearch/llm-abliteration](https://github.com/NousResearch/llm-abliteration)** | Reference implementation, sharded ablation for large models | Community baseline for directional ablation scripts |
| **[Heretic](https://github.com/p-e-w/heretic)** (`pip install heretic-llm`) | Automated optimizer (Optuna) over abliteration or ARA modifiers; chat/benchmark/upload | Upstream repo **archived Nov 2026**; PyPI package and forks still run; AGPL-3.0 |
| **Jupyter / toolkit notebooks** (e.g. community abliteration-toolkit, Maxime Labonne tutorials) | Educational, manual control per layer | Good for understanding; slower |
| **PyTorch + Transformers** | Custom scripts | Full control over prompt sets and matrices |
| **Hugging Face Hub** | Distribution of resulting weights | Thousands of tagged `abliterated` / `heretic` models |

Heretic’s default workflow (v2.x): `heretic <model-id>` with configurable scorers minimizing refusal while constraining divergence from the original model. Configuration selects **abliteration** vs **ARA** modifier.

### Hardware

- **GPU strongly recommended** for activation collection on models ≥7B. Apple Silicon can run some steps via MPS but CUDA + bitsandbytes 4-bit is the common path in tooling.
- **VRAM guide (order of magnitude):** 7B–8B in bf16/fp16 ≈ 14–16 GB weights alone; activation buffers add overhead. **24 GB** consumer cards (RTX 3090/4090) are a comfortable minimum for interactive abliteration without aggressive offloading. 70B-class models require multi-GPU sharding or heavily quantized collection (tool-dependent).
- **CPU / disk:** Merging and saving shards is CPU- and I/O-bound; plan tens of GB free for intermediate checkpoints.
- **No training cluster required** — that is the point relative to RLHF — but you still need enough memory to **run** the parent model once.

### Abliteration vs other “uncensored” models

Not every Hugging Face model tagged `uncensored` is abliterated.

- **Abliterated / directional-ablation edits:** Same parameter count as parent; refusal suppression via weight geometry.
- **Uncensored fine-tunes (e.g. some Dolphin, Samantha, early community Llama finetunes):** Additional SFT on permissive chat data — [Fine-Tuning Mechanics]({{< relref "finetuning-mechanics.md" >}}) applies; weights differ by training, not a closed-form projection.
- **Merged hybrids:** Abliteration followed by light LoRA or system-prompt tuning — increasingly common; read the model card.

For a **network engineer specialist**, abliteration is usually **irrelevant or undesirable**: alignment refusals are rarely the bottleneck; domain accuracy and hallucination of CLI are. Removing refusals does not improve JunOS syntax and can increase willingness to invent dangerous commands.

## Popular Model Variants (examples)

These are illustrative community checkpoints — verify model cards, parent licenses, and evaluation before use. Names change quickly; search Hugging Face for `abliterated`, `heretic`, or `decensored`.

| Variant family | Base (typical) | What it is | Notes |
|----------------|----------------|------------|--------|
| **`*-heretic` / `p-e-w/*`** | Qwen3-4B Instruct, Phi-4, gpt-oss-20b, others | Heretic-processed decensored builds | [p-e-w](https://huggingface.co/p-e-w) and [heretic-org](https://huggingface.co/heretic-org) collections |
| **Nous / community abliterated Llama** | Llama 3.x Instruct | Manual or script-based abliteration | Often paired with creative-writing use cases |
| **Abliterated Qwen3 / Qwen2.5** | Qwen Instruct | High download counts in open-weight scene | Common in local uncensored stacks |
| **Gemma / Gemma 2 abliterated** | Google Gemma Instruct | Same technique; tags proliferate after major releases | Google usage policies still govern redistribution |
| **Dolphin, OpenHermes (usually not abliteration)** | Various | **SFT-tuned** “uncensored” assistants | Different mechanism; do not assume directional ablation |

Quantization after abliteration: community models ship in **GGUF** (for Ollama/llama.cpp) and **safetensors**; abliteration itself should be done on the **full-precision or bf16** parent when possible, then quantize the edited weights.

## Notable Developments

- **2024:** Arditi et al. publish single-direction refusal hypothesis and directional ablation; abliteration community adopts weight orthogonalization recipe
- **2025:** **Heretic** automates parameter search; **norm-preserving / biprojected** abliteration refinements reduce capability hit on some models
- **2025–2026:** Large growth of Hugging Face models tagged `abliterated` / `heretic`; hosted services (e.g. commercial “abliteration” APIs) appear
- **2026-11:** Heretic **v2.1.0**; **ARA** default modifier; upstream GitHub repo **archived** (Nov 2026) while PyPI/forks continue
- **2026:** Security reporting (e.g. Okta, Microsoft) documents misuse of abliterated open models alongside other agentic attack tooling — capability and policy context, not a statement that abliteration equals exploit generation

## Claim Verification

### Claim: “Refusal is mediated by a single direction”
**Status:** Supported on tested open models in Arditi et al.; not universal across all architectures or alignment methods

**Supporting:** Strong validation on Llama-family models in the paper; simple interventions have large effect sizes

**Refuting / questioning:** Later models with different alignment stacks may use richer representations; multimodal and MoE routing add complexity; “single direction” is best read as **dominant linear component**, not complete explanation

### Claim: Abliteration preserves general capability
**Status:** Mixed — depends on refinement, layer kernel, and evaluation suite

**Supporting:** Heretic explicitly optimizes KL divergence vs parent; norm-preserving methods report better benchmark retention than naive orthogonalization

**Refuting / questioning:** Subjective quality (reasoning depth, sycophancy, “slop”) can degrade even when multiple-choice benchmarks barely move; harmful-compliance gains are the intended effect

### Claim: Open-weight abliteration is reversible
**Status:** **False after publication** — edited weights can be redistributed; you cannot recall checkpoints from the internet

**Supporting:** Same structural argument as any open-weight release; West Point CTC and similar analyses emphasize irreversibility of uncensored open weights

## Sources

- [Refusal in Language Models Is Mediated by a Single Direction (Arditi et al., 2024)](https://arxiv.org/abs/2406.11717) — theory, difference-in-means, directional ablation, weight orthogonalization equivalence
- [NousResearch llm-abliteration](https://github.com/NousResearch/llm-abliteration) — sharded ablation implementation
- [Heretic (p-e-w/heretic)](https://github.com/p-e-w/heretic) — automated abliteration / ARA optimization (archived upstream; code and PyPI remain)
- [Norm-Preserving Biprojected Abliteration (Grimjim, Hugging Face blog)](https://huggingface.co/blog/grimjim/norm-preserving-biprojected-abliteration) — refinement rationale
- [Directional Ablation (return.moe wiki)](https://wiki.return.moe/directional-ablation/) — concise math reference for weight orthogonalization

## See Also

- [Model Internals: Weights, MoE, and Inference]({{< relref "model-internals.md" >}}) — residual stream, GGUF deployment after editing
- [Fine-Tuning Mechanics]({{< relref "finetuning-mechanics.md" >}}) — when SFT/DPO is the right tool instead
- [Evaluating a Fine-Tuned Model]({{< relref "evaluation-and-testing.md" >}}) — domain eval pipelines (orthogonal to refusal suppression)