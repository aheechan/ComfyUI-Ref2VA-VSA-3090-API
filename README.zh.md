# ComfyUI-Ref2VA-VSA-3090-API

**中文** | [English](README.md)

**一个 DSH skill · RTX 3090 24GB · MiniMax H3 beta5 · 4-step · VSA**

> **这是给 DSH agent 用的 skill 仓库**：根目录的 [`SKILL.md`](SKILL.md) 是运行规则（环境、进程自愈、
> 内存/重启策略、接口语义、踩过的坑）。本 README 是给人看的总览，完整实测与全部引用在
> [`docs/3090-BETA5.md`](docs/3090-BETA5.md)，可直接导入的三个 API 格式工作流在
> [`workflows/3090-beta5/`](workflows/3090-beta5/)。
>
> 基于 [Kablex/ComfyUI-Ref2VA-VSA](https://github.com/Kablex/ComfyUI-Ref2VA-VSA)（VSA gate 节点）
> 的 3090 分支：落地到 **Eros beta5 H3** + 4 step + VSA，并给出实测数据。

---

## ⚡ beta5 的特色采样参数（建议使用）

```
steps        = 4
sampler_name = er_sde
scheduler    = beta57          ← 由 ComfyUI-DaSiWa-Nodes 注册；建议优先用 beta57，而非 simple / normal
shift_video  = 12
shift_audio  = 3
```

**为什么这套值高效：**

- **4 step 与权重契合度较高**：Eros beta5 自带 H3 turbo LoRA 栈，就是按 4 步蒸馏训练的 ——
  `H3_lightx2v_hybrid-4to8step-Turbo` 0.52、`minimax_h3_turbo_v4_step600` 0.52、
  `minimax_h3_fl2v_turbo_4step` 0.65。
- **`beta57` 是这套 4 步推荐搭配的调度器**（beta scheduler，α 0.5 / β 0.7）。此前缺少该调度器时，
  曾出现整链被判无效的情况；换成默认调度器**质感可能会下降**，建议自行对比。
- **`er_sde`** 采样器 + 视频/音频**双时钟 shift (12 / 3)** 是 H3 `MiniMaxH3DualClockSamplerT8`
  的配套组合，让 4 步就收敛。
- 一般不建议加步数：4 → 8 收益通常不明显，耗时约翻倍（可自行实测对比）。

**VSA**：`Ref2VAVSAGatePatch` · `fasth3_vsa_gate.safetensors` · `sparsity = 0.6`（默认，**不用传**）。
VSA 与 `MiniMaxH3MemoryEfficientSageAttentionPatch` / `ModelAttentionBackend` /
`MiniMaxLowVRAMAttention` / `MiniMaxChunkFeedForward` **互斥**（节点源码硬性拒绝），三套工作流已把这四个节点全部删除。

---

## 📊 实测（RTX 3090 24GB · 2026-12-19 · `i2v_ref` VSA）

**参考图**（601×1012）＋提示词 `女孩跪下来，抬头看着镜头，镜头推进到面部特写，俯视女孩`；
`image = ref_image_1 = ref_image_2`，`audio = EP22_P01_vo.mp3`，`megapixels = 0.6`，
`sparsity = 0.6`，输出 912×1584 @24fps。

| 请求时长 | 实际帧数 / 时长 | **Prompt executed** | 网关墙钟 | 显存峰值 | 产物 |
|---|---|---|---|---|---|
| **6 s** | 158 帧 / 6.58 s | **178.1 s（2.97 分钟）** | 187.4 s（3.12 分钟）| 23,801 MB | [▶ 6 s](assets/vsa3090_i2v_ref_6s.mp4) · 11.4 MB |
| **9 s** | 226 帧 / 9.42 s | **215.0 s（3.58 分钟）** | 229.4 s（3.82 分钟）| 23,873 MB | [▶ 9 s](assets/vsa3090_i2v_ref_9s.mp4) · 14.5 MB |
| **13 s** | 328 帧 / 13.67 s | **352.0 s（5.87 分钟）** | 611.4 s* | 23,898 MB | [▶ 13 s](assets/vsa3090_i2v_ref_13s.mp4) · 21.8 MB |

\* 13 s 那次的墙钟里包含了同参数请求的排队（当时另有一条 13 s 的 `i2v_ref` 排在前面跑 267 s），
**纯执行 352.0 s**。显存三条都贴着 24 GB 上限。

<p align="center">
  <a href="assets/vsa3090_i2v_ref_6s.mp4"><img src="assets/vsa3090_i2v_ref_6s.jpg" width="250" alt="6 s preview"></a>
  <a href="assets/vsa3090_i2v_ref_9s.mp4"><img src="assets/vsa3090_i2v_ref_9s.jpg" width="250" alt="9 s preview"></a>
  <a href="assets/vsa3090_i2v_ref_13s.mp4"><img src="assets/vsa3090_i2v_ref_13s.jpg" width="250" alt="13 s preview"></a>
</p>

*(视频文件直接提交在 `assets/` 下，和上游的 `assets/*.mp4` 一样；点预览图用 GitHub 的视频播放器打开。GitHub 不会在 README 里自动播放 MP4。)*

### 对照：其他工作流（10 秒，sparsity 0.6，0.6MP）

| 工作流 | 节点 | 网关总耗时 | Prompt executed |
|---|---|---|---|
| `i2v`（16:9） | 27 | **3.60 分钟** | 209.1 s |
| `i2v_ref`（9:16） | 31 | **4.40 分钟** | 249.4 s |
| `lipsync`（6.7 s 音频） | 30 | **1.97 分钟** | 100.7 s |
| `tts`（VoxCPM2） | 3 | 0.64 分钟 | 25.0 s |

**同输入 A/B（`i2v_ref` 10 s）**：torch cu128 → **9.4 分钟**；升级 torch **cu130**（含 SageAttention）→
**4.70 分钟**；再开 **VSA sparsity 0.6** → **4.04 分钟**（再快约 14%）。显存峰值三者相同（≈23.8 GB）。

**环境**：ComfyUI 0.46.0 · torch **2.9.1+cu130** · comfy-kitchen 0.2.41 ·
sageattention 2.2.0+cu130torch2.9.1.post6 · triton-windows 3.5.1.post24 · MSVC `vcvars64` + `CC=cl.exe` ·
Python 3.12（conda `comfy_cu130`）· ComfyUI 端口 **8189** · API 网关 8000。

---

## 📁 仓库内容

| 路径 | 说明 |
|---|---|
| [`SKILL.md`](SKILL.md) | **DSH skill 规则**：cu130/VSA 环境、看门狗、内存与重启策略、`/result` 三态、反模式 |
| [`docs/3090-BETA5.md`](docs/3090-BETA5.md) | 完整中文文档：参数映射、实测、**全部模型 / LoRA / 自定义节点引用** |
| [`workflows/3090-beta5/`](workflows/3090-beta5/) | 三套 **API 格式** H3 工作流（i2v 27 节点 / i2v_ref 31 / lipsync 30）|
| `nodes.py`, `__init__.py` | 上游 VSA 节点（`Ref2VAVSAGatePatch` 等）|
| `workflows/ref2va_vsa_4step_*.json` | 上游 4090 的 Ref2VA VSA 示例（原样保留）|
| `assets/`, `tools/`, `example_character.jpg` | 上游资产与 `extract_vsa_gate.py` |

### 三个工作流与接口参数（网关 `http://<host>:8000`，`X-API-Token`）

| 接口 | 参数（默认 / 范围） |
|---|---|
| `POST /i2v` | `image`、`prompt`、`duration` 10（2–15）、`sparsity` 0.6（0–0.98） |
| `POST /i2v_ref` | `image`、`ref_image_1`、`ref_image_2`、`audio`、`prompt`、`duration` 10、`megapixels` 0.6（0.6–2）、`sparsity` 0.6 |
| `POST /lipsync` | `audio`、`image`、`image_last`、`sparsity` 0.6 |
| `POST /tts` | `text` |

提交 `?async=1` → 轮询 `/result/{prompt_id}`（`completed` / `pending` / `lost`）→ `/view` 下载。

---

## 🔗 引用（摘录；完整见 docs）

- **基座**：Eros beta5 H3 `10Eros_Max_h3_TURBO-hybrid_beta5_int8.safetensors`
- **CLIP**：`qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors`（[Comfy-Org/MiniMax_H3_repackaged](https://huggingface.co/Comfy-Org/MiniMax_H3_repackaged)）
- **VAE**：`minimax_h3_video_vae_int8_convrot.safetensors` + `minimax_h3_audio_vae_fp32.safetensors`
- **VSA gate**：`fasth3_vsa_gate.safetensors`（[barelymining/ComfyUI-MiniMax-H3-FastVideo](https://huggingface.co/barelymining/ComfyUI-MiniMax-H3-FastVideo)）
- **LoRA**：9 个（4-step turbo 栈 + 风格/动作 LoRA，文件名与强度见 docs）
- **自定义节点**：ComfyUI-Ref2VA-VSA、comfyui-minimax-h3-audio-T8、ComfyUI-DaSiWa-Nodes（`beta57`）、
  ComfyUI-Easy-Use、ComfyUI_Comfyroll_CustomNodes、Nvidia_RTX_Nodes_ComfyUI、audio-separation-nodes-comfyui、
  soundflow、comfyui-vrgamedevgirl、ComfyUI-VideoHelperSuite

## License

Apache 2.0（沿用上游）。
