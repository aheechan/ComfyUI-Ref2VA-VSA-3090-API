# ComfyUI-Ref2VA-VSA-3090-API

**English** | [中文](README.zh.md)

**A DSH skill · RTX 3090 24GB · MiniMax H3 beta5 · 4-step · VSA**

> **This is a skill repository for DSH agents**: [`SKILL.md`](SKILL.md) at the repo root is the operating rule
> set (cu130/VSA environment, process self-healing, memory & restart policy, API semantics, pitfalls).
> This README is the human overview. Full measurements and all references are in
> [`docs/3090-BETA5.md`](docs/3090-BETA5.md) (Chinese); the three API-format workflows live in
> [`workflows/3090-beta5/`](workflows/3090-beta5/).
>
> A fork of [Kablex/ComfyUI-Ref2VA-VSA](https://github.com/Kablex/ComfyUI-Ref2VA-VSA) that lands the VSA gate
> node on **Eros beta5 H3** + 4 steps, with measured numbers on an **RTX 3090 24GB**.

---

## ⚡ beta5 sampler settings — recommended

```
steps        = 4
sampler_name = er_sde
scheduler    = beta57          ← registered by ComfyUI-DaSiWa-Nodes; beta57 is recommended over simple / normal
shift_video  = 12
shift_audio  = 3
```

**Why this is fast:**

- **4 steps are the intended fit for these weights** — Eros beta5 ships the H3 turbo LoRA stack that was distilled for
  4 steps: `H3_lightx2v_hybrid-4to8step-Turbo` 0.52, `minimax_h3_turbo_v4_step600` 0.52,
  `minimax_h3_fl2v_turbo_4step` 0.65.
- **`beta57` is the recommended scheduler for these 4 steps** (beta scheduler, α 0.5 / β 0.7). When it was missing,
  the chain could be judged invalid; swapping to a default scheduler may degrade quality — worth a comparison of your own.
- **`er_sde`** plus the dual-clock shifts (video 12 / audio 3) are the intended companions of
  `MiniMaxH3DualClockSamplerT8`, so 4 steps converge.
- Adding steps is usually not worthwhile: 4 → 8 typically gives little gain and roughly doubles the time — worth an A/B of your own.

**VSA**: `Ref2VAVSAGatePatch` · `fasth3_vsa_gate.safetensors` · `sparsity = 0.6` (default — no need to pass it).
VSA is **mutually exclusive** with `MiniMaxH3MemoryEfficientSageAttentionPatch` / `ModelAttentionBackend` /
`MiniMaxLowVRAMAttention` / `MiniMaxChunkFeedForward` — the node refuses to stack with them, and all four
were removed from the three workflows.

---

## 📊 Benchmarks (RTX 3090 24GB · 2026-12-19 · `i2v_ref` VSA)

Reference image **601×1012**, prompt `女孩跪下来，抬头看着镜头，镜头推进到面部特写，俯视女孩`;
`image = ref_image_1 = ref_image_2`, `audio = EP22_P01_vo.mp3`, `megapixels = 0.6`, `sparsity = 0.6`,
output 912×1584 @24 fps.

| Requested | Frames / actual | **Prompt executed** | Gateway wall | Peak VRAM | Video |
|---|---|---|---|---|---|
| **6 s** | 158 fr / 6.58 s | **178.1 s (2.97 min)** | 187.4 s (3.12 min) | 23,801 MB | [▶ 6 s](assets/vsa3090_i2v_ref_6s.mp4) · 11.4 MB |
| **9 s** | 226 fr / 9.42 s | **215.0 s (3.58 min)** | 229.4 s (3.82 min) | 23,873 MB | [▶ 9 s](assets/vsa3090_i2v_ref_9s.mp4) · 14.5 MB |
| **13 s** | 328 fr / 13.67 s | **352.0 s (5.87 min)** | 611.4 s* | 23,898 MB | [▶ 13 s](assets/vsa3090_i2v_ref_13s.mp4) · 21.8 MB |

\* the 13 s wall time includes queueing behind another identical 13 s request (267 s); pure execution is 352.0 s.
All three sit at the 24 GB VRAM ceiling.

<p align="center">
  <a href="assets/vsa3090_i2v_ref_6s.mp4"><img src="assets/vsa3090_i2v_ref_6s.jpg" width="250" alt="6 s preview"></a>
  <a href="assets/vsa3090_i2v_ref_9s.mp4"><img src="assets/vsa3090_i2v_ref_9s.jpg" width="250" alt="9 s preview"></a>
  <a href="assets/vsa3090_i2v_ref_13s.mp4"><img src="assets/vsa3090_i2v_ref_13s.jpg" width="250" alt="13 s preview"></a>
</p>

*(Videos are committed under `assets/` just like upstream's `assets/*.mp4`; click a preview to open GitHub's
video player. GitHub does not autoplay MP4 inside a README.)*

### Other workflows (10 s, sparsity 0.6, 0.6MP)

| Workflow | Nodes | Gateway wall | Prompt executed |
|---|---|---|---|
| `i2v` (16:9) | 27 | **3.60 min** | 209.1 s |
| `i2v_ref` (9:16) | 31 | **4.40 min** | 249.4 s |
| `lipsync` (6.7 s audio) | 30 | **1.97 min** | 100.7 s |
| `tts` (VoxCPM2) | 3 | 0.64 min | 25.0 s |

**Same-input A/B (`i2v_ref`, 10 s)**: torch cu128 → **9.4 min**; torch **cu130** (+SageAttention) → **4.70 min**;
with **VSA sparsity 0.6** → **4.04 min** (~14% more). Peak VRAM is the same in all three (≈ 23.8 GB).

**Environment**: ComfyUI 0.46.0 · torch **2.9.1+cu130** · comfy-kitchen 0.2.41 ·
sageattention 2.2.0+cu130torch2.9.1.post6 · triton-windows 3.5.1.post24 · MSVC `vcvars64` + `CC=cl.exe` ·
Python 3.12 (conda `comfy_cu130`) · ComfyUI port **8189** · API gateway 8000.

---

## 📁 Repository layout

| Path | What |
|---|---|
| [`SKILL.md`](SKILL.md) | **DSH skill rules**: cu130/VSA environment, watchdog, memory/restart policy, `/result` states, anti-patterns |
| [`docs/3090-BETA5.md`](docs/3090-BETA5.md) | Full Chinese doc: parameter mapping, benchmarks, **all model / LoRA / custom-node references** |
| [`workflows/3090-beta5/`](workflows/3090-beta5/) | Three **API-format** H3 workflows (i2v 27 nodes / i2v_ref 31 / lipsync 30) |
| `nodes.py`, `__init__.py` | Upstream VSA nodes (`Ref2VAVSAGatePatch`, …) |
| `workflows/ref2va_vsa_4step_*.json` | Upstream RTX 4090 Ref2VA VSA example (kept as-is) |
| `assets/` | Sample media + the three 3090 videos and posters |
| `tools/`, `example_character.jpg` | Upstream tools and sample character |

### API parameters (gateway `http://<host>:8000`, header `X-API-Token`)

| Endpoint | Params (default / range) |
|---|---|
| `POST /i2v` | `image`, `prompt`, `duration` 10 (2–15), `sparsity` 0.6 (0–0.98) |
| `POST /i2v_ref` | `image`, `ref_image_1`, `ref_image_2`, `audio`, `prompt`, `duration` 10, `megapixels` 0.6 (0.6–2), `sparsity` 0.6 |
| `POST /lipsync` | `audio`, `image`, `image_last`, `sparsity` 0.6 |
| `POST /tts` | `text` |

Submit with `?async=1` → poll `/result/{prompt_id}` (`completed` / `pending` / `lost`) → download via `/view`.

---

## 🔗 References (excerpt — full list in docs)

- **Base model**: Eros beta5 H3 `10Eros_Max_h3_TURBO-hybrid_beta5_int8.safetensors`
- **CLIP**: `qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors` ([Comfy-Org/MiniMax_H3_repackaged](https://huggingface.co/Comfy-Org/MiniMax_H3_repackaged))
- **VAE**: `minimax_h3_video_vae_int8_convrot.safetensors` + `minimax_h3_audio_vae_fp32.safetensors`
- **VSA gate**: `fasth3_vsa_gate.safetensors` ([barelymining/ComfyUI-MiniMax-H3-FastVideo](https://huggingface.co/barelymining/ComfyUI-MiniMax-H3-FastVideo))
- **LoRA**: 9 files (4-step turbo stack + style/motion LoRAs; names and strengths in docs)
- **Custom nodes**: ComfyUI-Ref2VA-VSA, comfyui-minimax-h3-audio-T8, ComfyUI-DaSiWa-Nodes (`beta57`),
  ComfyUI-Easy-Use, ComfyUI_Comfyroll_CustomNodes, Nvidia_RTX_Nodes_ComfyUI, audio-separation-nodes-comfyui,
  soundflow, comfyui-vrgamedevgirl, ComfyUI-VideoHelperSuite

## License

Apache 2.0 (same as upstream).
