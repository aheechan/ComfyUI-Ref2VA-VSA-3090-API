# ComfyUI-Ref2VA-VSA: Ultra-Fast Character Video Generation (72s on RTX 4090)

<p align="center">
  <img src="https://img.shields.io/badge/ComfyUI-Custom%20Node-blue?style=for-the-badge" alt="ComfyUI">
  <img src="https://img.shields.io/badge/Model-MiniMax--H3%20Ref2VA-orange?style=for-the-badge" alt="MiniMax-H3">
  <img src="https://img.shields.io/badge/Speed-72s%20%2F%205s%20Video-brightgreen?style=for-the-badge" alt="Speed">
  <img src="https://img.shields.io/badge/Hardware-RTX%204090%20(24GB)-purple?style=for-the-badge" alt="Hardware">
</p>

> **Breakthrough inference speed for MiniMax H3 Reference-to-Video (Ref2VA / R2VA)**: Generate a full 5-second, 24 fps video conditioned on reference character images in **~72s (warm) / 95s (first run)** on a single consumer **NVIDIA GeForce RTX 4090 (24GB)**.


---

## 🇨🇳 RTX 3090 · MiniMax H3 **beta5** · 4-step · VSA — fork additions (2026-12-19)

This fork adds **three API-format H3 workflows for Eros beta5**, tuned for 4 steps, plus measured numbers on an **RTX 3090 24GB**.

**The beta5 sweet spot — keep these sampler settings:**

```
steps        = 4
sampler_name = er_sde
scheduler    = beta57          (registered by ComfyUI-DaSiWa-Nodes)
shift_video  = 12
shift_audio  = 3
```

4 steps matches the turbo LoRA stack the beta5 weights were built for
(`H3_lightx2v_hybrid-4to8step-Turbo` 0.52, `turbo_v4_step600` 0.52, `fl2v_turbo_4step` 0.65),
and `beta57` + `er_sde` with the dual-clock shift (12 / 3) is what makes 4 steps converge cleanly.
Changing the scheduler or step count degrades quality — do not substitute `simple`/`normal`.

**VSA**: `Ref2VAVSAGatePatch`, `fasth3_vsa_gate.safetensors`, `sparsity = 0.6`.
The four attention/chunking nodes (`MiniMaxH3MemoryEfficientSageAttentionPatch`, `ModelAttentionBackend`,
`MiniMaxLowVRAMAttention`, `MiniMaxChunkFeedForward`) were removed — VSA refuses to stack with them.

| Workflow (`workflows/3090-beta5/`) | Nodes | 10 s video (RTX 3090) | Prompt executed |
|---|---|---|---|
| `h3_beta5_i2v_vsa_3090_api.json` (I2VA, 16:9 0.6MP) | 27 | **3.60 min** | 209.1 s |
| `h3_beta5_i2v_ref_vsa_3090_api.json` (Hybrid, 9:16 0.6MP) | 31 | **4.40 min** | 249.4 s |
| `h3_beta5_lipsync_vsa_3090_api.json` (FL2VA, 6.7 s audio) | 30 | **1.97 min** | 100.7 s |
| *(TTS companion, VoxCPM2)* | 3 | 0.64 min | 25.0 s |

Peak VRAM ≈ **23.8 GB / 24 GB**.  Same-input A/B (`i2v_ref` 10 s): cu128 **9.4 min** → cu130 **4.70 min** → cu130 + VSA **4.04 min**.
Environment: torch **2.9.1+cu130**, comfy-kitchen 0.2.41, sageattention 2.2.0+cu130torch2.9.1.post6, triton-windows 3.5.1.post24, MSVC `vcvars64` + `CC=cl.exe`.

Full parameters, per-parameter mapping, all model/LoRA/custom-node references and measured tables: **[docs/3090-BETA5.md](docs/3090-BETA5.md)** (中文).

---

## 🎬 Empirical Benchmark & Results

Both videos were generated on the exact same **NVIDIA GeForce RTX 4090 (24GB)**, using the exact same prompt, character reference image, seed (`981445682258077`), and resolution (**1344×768, 5.16s @ 24 fps / 124 frames**).

<p align="center">
  <img src="assets/example_character.jpg" width="220" style="border-radius: 8px;" alt="Input Reference Character">
  <br>
  <b>Input Character Reference Image</b>
</p>

<table>
  <thead>
    <tr align="center">
      <th width="50%">
        <h3>🚀 Ref2VA VSA (Ours - 4 Steps)</h3>
        <b>⏱️ 95s (1st run) / ~72s (warm)</b>
      </th>
      <th width="50%">
        <h3>🔬 Video Delta Net / VDN-H3 (8 Steps)</h3>
        <b>⏱️ 213s (1st run) / ~135s (warm)</b>
      </th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">
        <img src="assets/vsa_ref2va_preview.webp" width="100%" alt="Ref2VA VSA Preview">
        <br>
        <a href="assets/vsa_ref2va_4step_95s.mp4"><b>▶ Download Full 1344x768 Video (MP4)</b></a>
      </td>
      <td align="center">
        <img src="assets/vdn_ref2va_preview.webp" width="100%" alt="VDN-H3 Preview">
        <br>
        <a href="assets/vdn_ref2va_8step_213s.mp4"><b>▶ Download Full 1344x768 Video (MP4)</b></a>
      </td>
    </tr>
    <tr>
      <td>
        <ul>
          <li><b>Sampling:</b> 4 steps (<code>euler</code> / <code>simple</code>)</li>
          <li><b>Attention:</b> 75% video sparsity top-k (sparse DiT)</li>
          <li><b>Speedup:</b> <b>2.24x faster</b> than VDN; <b>9x faster</b> than native H3</li>
          <li><b>Peak VRAM:</b> ~13.5 GB</li>
        </ul>
      </td>
      <td>
        <ul>
          <li><b>Sampling:</b> 8 steps (<code>er_sde</code> / <code>beta</code>)</li>
          <li><b>Attention:</b> Hybrid (windowed dense + linear delta state)</li>
          <li><b>Speedup:</b> ~3.5x faster than native H3</li>
          <li><b>Peak VRAM:</b> ~18.5 GB</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

---

## 📊 Comprehensive Performance Comparison (RTX 4090)

| Pipeline | Attention Mechanism | Steps / Sampler | 1st Run Latency | Warm Wall Time | Peak VRAM |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **MiniMax H3 Native Dense** | Dense Global Softmax | 50 steps / Euler | ~650s | **~650s (10.8 min)** | ~22.5 GB |
| **H3 Turbo LoRA (Dense)** | Dense Global Softmax | 4 steps / Euler | ~210s | **~190s (3.1 min)** | ~21.0 GB |
| **Video Delta Net (VDN-H3)** | Windowed + Linear Delta | 8 steps / er_sde | 213.0s | **~135s (2.2 min)** | ~18.5 GB |
| **Ref2VA VSA (This Repo)** 🚀 | **75% Video Sparsity + Dense Prefix** | **4 steps / Euler** | **95.2s** | **~72 seconds** | **~13.5 GB** |

---

## 🧠 Technical Architecture: Why Ref2VA was Hard for VSA

[FastVideo](https://github.com/hao-ai-lab/FastVideo) pioneered Visual Sparse Attention (VSA) for text-to-video (T2V) by clustering video tokens into 3D spatial-temporal tiles (4×4×4) and dynamically pruning 75–90% of tiles via a learned gating projection (`to_gate_compress`).

However, **Ref2VA (Reference-to-Video)** was widely considered incompatible with VSA because:
1. Ref2VA prepends dynamic multimodal condition segments (reference image latents, reference audio latents, and text prompt tokens) ahead of the generated video sequence.
2. Naive 3D tiling causes tokens from different modalities to straddle the same tile, corrupting the conditioning masks and breaking identity fidelity.

### The Solution: `Ref2VAVSAGatePatch`
Our patch resolves this with an engineered two-tier attention layout:
1. **Multimodal Dense-Exempt Prefix**: The geometry mapper isolates text, reference image, and reference audio tokens into segment-pure tiles that are **completely exempt from top-k pruning**. Reference tokens always remain 100% dense, guaranteeing strict character identity adherence.
2. **Video-Only Sparse Attention**: VSA top-k pruning is applied *strictly* to generated-video key tiles.
3. **Gate Transplant**: The 50 learned `to_gate_compress` projection matrices are transplanted directly onto the Ref2VA base model (`minimax_h3_ref2va_pruned_int8_convrot.safetensors`).

---

## 📦 Requirements

- **ComfyUI** (latest version with native MiniMax-H3 support).
- **comfy-kitchen** installed with CUDA `sol_attn` support.
- PyTorch 2.4+ and CUDA 12.1+.
- NVIDIA GPU with 24GB VRAM (RTX 3090, RTX 4090, A5000, L40S, etc.).

### Checkpoints & Direct Download Links
Place the following files in your `ComfyUI/models/` directories:

| Model Type | File Name | Destination Directory | Download Link |
| :--- | :--- | :--- | :--- |
| **Diffusion Model** | `minimax_h3_ref2va_pruned_int8_convrot.safetensors` | `models/diffusion_models/` | [Download from Comfy-Org](https://huggingface.co/Comfy-Org/MiniMax_H3_repackaged/resolve/main/split_files/diffusion_models/minimax_h3_ref2va_pruned_int8_convrot.safetensors) |
| **VSA Gate** | `fasth3_vsa_gate.safetensors` | `models/loras/` | [Download from Hugging Face](https://huggingface.co/barelymining/ComfyUI-MiniMax-H3-FastVideo/resolve/main/fasth3_vsa_gate.safetensors) |
| **Turbo LoRA (4-Step)** | `minimax_h3_ref2v_turbo_4step_v0.1_comfyui_bf16.safetensors` | `models/loras/` | [Download from LightX2V](https://huggingface.co/lightx2v/Minimax-h3-Turbo/resolve/main/minimax_h3_ref2v_turbo_4step_v0.1_comfyui_bf16.safetensors) |
| **Text Encoder** | `qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors` | `models/text_encoders/` | [Download from Comfy-Org](https://huggingface.co/Comfy-Org/MiniMax_H3_repackaged/resolve/main/split_files/text_encoders/qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors) |
| **Video VAE** | `minimax_h3_video_vae_fp16.safetensors` | `models/vae/` | [Download from Comfy-Org](https://huggingface.co/Comfy-Org/MiniMax_H3_repackaged/resolve/main/split_files/vae/minimax_h3_video_vae_fp16.safetensors) |
| **Audio VAE** | `minimax_h3_audio_vae_fp32.safetensors` | `models/vae/` | [Download from Comfy-Org](https://huggingface.co/Comfy-Org/MiniMax_H3_repackaged/resolve/main/split_files/vae/minimax_h3_audio_vae_fp32.safetensors) |

> 💡 *Tip: The VSA Gate can also be extracted locally from any official FastH3 base checkpoint using the included `tools/extract_vsa_gate.py` script.*

---

## 🚀 Quick Start

1. Clone or copy this repository into your ComfyUI `custom_nodes` directory:
   ```bash
   cd ComfyUI/custom_nodes
   git clone https://github.com/Kablex/ComfyUI-Ref2VA-VSA
   ```

2. Copy the example character image into your ComfyUI input folder:
   ```bash
   cp ComfyUI-Ref2VA-VSA/assets/example_character.jpg ComfyUI/input/
   ```

3. Restart ComfyUI. The node appears under:
   `FastH3/VSA -> Ref2VA VSA Gate Transplant (EXPERIMENTAL)`

4. Load the ready-to-use workflow from `workflows/ref2va_vsa_4step_rtx4090.json` and click **Queue Prompt**.

---

## 🛠️ Node Wiring

```
[UNETLoader (Ref2VA INT8)]
        │
        ▼
[LoraLoaderModelOnly (Turbo 4-Step LoRA, strength=1.0)]
        │
        ▼
[Ref2VAVSAGatePatch (fasth3_vsa_gate.safetensors, sparsity=0.75)]
        │
        ▼
[MiniMaxH3SigmaShift (shift_video=12, shift_audio=3)]
        │
        ├──► [BasicScheduler (steps=4, scheduler=simple)]
        │
        └──► [BasicGuider] ──► [SamplerCustomAdvanced (sampler=euler)]
```

---

## 🧰 Extracting the Gate File (`tools/extract_vsa_gate.py`)

If you have a FastH3 VSA base checkpoint (`minimax_h3_fastvideo_vsa_datafree_1300step_4step_int8_convrot.safetensors`), you can extract `fasth3_vsa_gate.safetensors` yourself:

```bash
python tools/extract_vsa_gate.py \
    --input /path/to/minimax_h3_fastvideo_vsa_datafree_1300step_4step_int8_convrot.safetensors \
    --output /path/to/ComfyUI/models/loras/fasth3_vsa_gate.safetensors
```

---

## 📄 License & Acknowledgements

- Licensed under the [Apache License 2.0](LICENSE).
- Special thanks to the **FastVideo** team for the VSA-H3 attention concept and to the **ComfyUI** / **comfy-kitchen** developers for the CUDA Sol-Attention kernel primitives.

---

## 🛠️ Professional help

Need this tuned for your own pipeline, GPU or model? We do speed and VRAM audits for ComfyUI image and video workflows, measured before and after. hello@grawwww.xyz
