# workflows/3090-beta5

三套给 **MiniMax H3 Eros beta5 + VSA** 用的 API 格式工作流（RTX 3090 实测）。

| 文件 | 节点 | 用途 | 关键参数 |
|---|---|---|---|
| `h3_beta5_i2v_vsa_3090_api.json` | 27 | 首帧 I2V（I2VA） | `#45.image`、`#114.prompt`、`#48.value`(秒，默认10)、`#150.sparsity`(0.6) |
| `h3_beta5_i2v_ref_vsa_3090_api.json` | 31 | 首帧 + 参考图×2 + 参考音（Hybrid） | `#45/#132/#135` 图、`#133.audio`、`#51.prompt`、`#48/#47/#150` |
| `h3_beta5_lipsync_vsa_3090_api.json` | 30 | 音频驱动口播（FL2VA） | `#45/#147` 图、`#160.audio`、`#150.sparsity` |

**采样（三条相同，不要改）**：`steps=4` · `er_sde` · `beta57` · `shift_video=12` · `shift_audio=3`
（`beta57` 由 ComfyUI-DaSiWa-Nodes 注册；这是 beta5 4 步蒸馏的配套调度器）。

**VSA**：`#150 Ref2VAVSAGatePatch`，`gate_file=fasth3_vsa_gate.safetensors`，`sparsity=0.6`。

完整参数映射、实测耗时、模型/LoRA/自定义节点引用：见 [`../../docs/3090-BETA5.md`](../../docs/3090-BETA5.md)。
