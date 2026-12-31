---
name: ComfyUI-Ref2VA-VSA-3090-API
description: RTX 3090 上 ComfyUI + MiniMax H3 beta5 + VSA 的长期稳定运行规则集（cu130 环境、8189 端口、VSA 三条 H3 工作流）与局域网 API 的运维经验：进程自愈、内存与重启策略、接口语义、以及踩过的坑。
---

# ComfyUI-Ref2VA-VSA-3090-API · 运维规则（cu130 · VSA）

> 2026-12-19：已迁移到 cu130 + VSA（ComfyUI 端口 8189，网关 8000）。
> 三套 H3 工作流（i2v / i2v_ref / lipsync）均为 VSA 版；新增参数 `sparsity`（默认 0.6）。
> 工作流与实测数据见 `docs/3090-BETA5.md`，三个 API 工作流见 `workflows/3090-beta5/`。
> 当前环境：conda `comfy_cu130`（torch 2.9.1+cu130，sageattention 2.2.0+cu130，triton-windows 3.5.1），`portskill312` 已删除；ComfyUI 8189、网关 8000。

面向的生产形态：**一台机器、一块 3090、一个 ComfyUI、一个 API 网关，B 端持续提交任务，无人在现场。**
目标不是"跑得快"，而是"**不中断、不丢任务、出事能自愈**"。

本规则来自 2026-11-30 至 12-05 的真实事故复盘（3 次整机级中断、2 次内存硬杀、多次静默失败）。

## 一、三条铁律

1. **任何"未验证就上线"的改动都会被 B 端放大成事故。** 参数改完必须跑一条真任务，dry_run 不算。
2. **接口永远不许对客户端撒谎。** 任务没了就说 lost，不许返回 pending 让它无限等（这是最长一次停摆的真凶）。
3. **重启必须发生在队列空的时候。** 队列有任务时的重启 = 丢任务 + 客户端卡死。

## 二、架构基线

| 组件 | 端口 | 职责 |
|---|---|---|
| ComfyUI | 8189 | 执行工作流，唯一 GPU 使用者（cu130）|
| API 网关 | 8000 | 鉴权、参数白名单、产物下载、任务计数 |
| 看门狗 | — | 每分钟探活，空闲/超限时重启 ComfyUI |
| 计划任务 | — | 看门狗每分钟、清理每 3 天 |

**串行是前提**：ComfyUI 队列天然单线程（`queue_running ≤ 1`），不要试图并行跑多个工作流。

## 三、内存：先量化，再决策

### 3.1 会发生的现象

- 进程内存随任务数**波动上行**，不是稳定线性；单条任务执行中可能瞬时 +20 GB。
- 提交上限 = 物理内存 + 页面文件。24 GB 显存 + 20 GB 模型 + 15 GB 文本编码器，靠动态显存（`fast_disk`）流式搬运维持。
- 一旦提交上限被击穿，Windows 进入资源枯竭：先弹"虚拟内存不足"，随后 **CUDA 不可用**（`No CUDA GPUs are available`），进程重启也救不回来。

### 3.2 必做配置

| 项 | 值 | 依据 |
|---|---|---|
| 页面文件 | **C 盘固定 32 GB** | 提交上限抬到约 96 GB；32 GB 足够配合下面的重启策略 |
| 休眠 | 关闭（`standby-timeout-ac 0`） | 曾因 5 小时空闲休眠导致服务睡死 |

> 2026-12-29: 按用户要求关闭了防自动休眠策略，standby-timeout-ac 已从 0 改为 30 分钟（AC）。powercfg /requests 为空。注意：30 分钟空闲后机器会睡眠，8189/8000 会离线，watchdog 无法唤醒。
| 动态显存 | **保持开启** | 关掉后 2 分钟内冲到 81 GB，比开着更糟 |

**禁止把页面文件放在 USB / 外接盘**：Windows 在启动最早期创建页面文件，此时 USB 盘尚未枚举完成（实测开机 20:07:09、D 盘 20:07:19 才挂载），注册表写了也不生效，只会得到"零页面文件 + 提交上限反而更低"。

### 3.3 重启策略（核心）

| 规则 | 阈值 | 行为 |
|---|---|---|
| 计数重启 | 每 **12** 条完成任务（2026-12-29 由 6 改 12，方案 A）| 队列空则重启，队列忙则按 13 秒轮询最多 4 轮 |
| 内存软阈值 | **40 GB** | 与计数重启同逻辑，谁先到用谁 |
| 内存硬阈值 | **65 GB** | 无条件强杀（会丢当前任务，仅作最后防线） |
| 重启冷却 | 5 分钟 | 防重启风暴 |
| 启动宽限 | 150 秒 | ComfyUI 冷启动 60–80 秒，期间不干预 |

**为什么是 6 条（历史）**：实测严重中断发生在第 5 条（连续 Lip-sync 触发 TDR）与第 10 条（内存硬杀）。10 条正好踩在临界点，6 条留出约 23 GB 缓冲。

**2026-12-29 改 12 条（方案 A）**：VSA + cu130 后看门狗再没出现过 `内存 ≥40GB` 日志（12-26 有 88 条、12-27 有 7 条、12-28/29 为 0）；`mem_before.comfy_rss_gb` 0.1–15.2GB，空闲私有内存 ~12.9GB。6 条重启每轮净损 1.2–2.3 分钟（约 4–8%），且重启时机撞过任务（500 重试 / 误报 lost）。故 `restart_every_jobs: 6 → 12`，**保留 40GB 软闸 / 65GB 硬闸**兜底；看门狗计数重启日志已加私有内存值。观察两天再评估。

**为什么必须轮询而不是每分钟看一眼**：B 端流水线可能连续提交，1 分钟采样会错过 10–30 秒的空窗，导致重启请求永远等不到机会。

### 3.4 所有重启路径都必须清零计数

计数文件（`.job_count`）、重启标记（`.restart_requested`）、探活计数（`.watchdog_state`）必须在**每一条**重启路径上一起清掉：

```
计数重启 / 空闲重启 / 内存硬杀 / GPU 进程重启
```

实测漏掉一次：空闲重启只清了探活计数、没清任务计数，导致下一轮只跑 3 条就提前触发重启。

### 3.5 实测效果（2026-12-05 19:45）

```
19:40–19:44  连续 5 轮：内存 55–57 GB，队列不空，本轮放弃
19:45:28     第 6 轮抓到空窗 → 主动重启（无任务在飞）
19:46:06     服务就绪
```

| 指标 | 重启前 | 重启后 |
|---|---|---|
| 提交内存 | 62.4 GB | 14.2 GB |
| GPU 显存 | 15.5 GB | 1.2 GB |

**结论**：零间隙流水线下，13 秒轮询仍能在几分钟内等到缝隙；无需暂停接单。

## 四、接口语义（最容易出事的部分）

### 4.1 `/result/{id}` 必须三态

| 条件 | 返回 |
|---|---|
| 在 history 且有产物 | `completed` |
| 在 queue（running/pending） | `pending` |
| **都不在** | **`lost`**（任务已不存在，请重新提交） |

第三态缺失会导致客户端永久卡死并停止提交——这是实测中最隐蔽、影响最大的一类故障。

### 4.1.1 完成记录必须持久化（重启后仍能返回 completed）

**现象**：空闲重启经常在任务刚出片 2–3 秒后触发（队列刚空、内存仍高）。ComfyUI 的 history
只在内存里，重启即清空，于是已经成功的任务被 `/result` 判成 `lost`，客户端白白重跑一遍 10 分钟的活。

**对策**（两层都要）：

1. 网关每次返回 `completed` 时，把 `prompt_id → files` 写进 `.completed.json`
2. 看门狗在**每一条重启路径**杀进程前，先调 `POST /snapshot` 把 ComfyUI 的 history 全量落盘
3. `/result` 查不到 history 时，先查 `.completed.json`；**还要校验产物文件确实存在**，再返回 `completed`

**实测**（2026-12-17）：

```
16:21:37  Prompt executed in 595.50 seconds，产物 00072 已写入
16:21:40  空闲重启（3 秒后）
旧行为：/result → lost  → 客户端重跑
新行为：/result → completed + 文件校验通过
```

**边界**：如果进程死在 VAE 解码中途（尚未 `Prompt executed`），产物不存在，落盘记录也救不回来，
只能重跑。收尾阶段峰值约 49–58 GB，离 65 GB 硬线还有余量，不要为了这个放宽阈值。

**2026-12-28 的坑**：迁到 8189 后 `app.py` 里 `OUT_ROOT` 还指向旧的 `C:\ComfyUI-portskill\ComfyUI\output`（实际输出在 `ComfyUI_VSA\output`）。`lookup_completion` 校验产物路径失败 → 即使 `.completed.json` 有记录，重启后的 `/result` 依然判 `lost`。已把 `OUT_ROOT` 改成 `C:\ComfyUI-portskill\ComfyUI_VSA\output`（app.py:340）。**以后再改输出目录，记得同步改 OUT_ROOT**。

### 4.2 换工作流必须卸载

模型常驻（`free_after_run=false`）时，TTS → I2V 会让两套权重同时占显存。
网关记录上一条工作流名，一旦变化就调 `/free` 卸载，再等 5 秒。

### 4.3 任务间最小间隔

`min_job_gap_seconds = 13`：从上一条**结束**算起，不足则提交前等待。
作用是打断"上一条刚出片、下一条立刻加载"的模式（实测该模式 50 秒内触发驱动 TDR）。

### 4.4 无产物必须报错

ComfyUI 遇到非法参数值时会"成功"返回但整链被判定无效，结果零产出。
网关必须在无产物时返回错误码，而不是 200 空结果。

### 4.5 参数白名单要带上下限

对外暴露的每个数字参数都要有 `min` / `max`，超出范围时**钳制到边界并给出 warning**，而不是直接透传。

透传的后果：`duration=120` 会让帧数涨到 2880，序列长度翻倍，注意力内存平方增长，
轻则整条失败，重则把驱动压垮（同 11-30 的 TDR 事故路径）。

实测参考（1584×912、4 步、24fps）：

| duration | 帧数 | 耗时 |
|---|---|---|
| 6 秒 | 157 | 约 5.8 分钟 |
| 10 秒 | 262 | 约 9 分钟 |

`duration` 节点链路：`#48 PrimitiveFloat(秒)` → `#44 ComfyMathExpression(算帧数)` → `#54.length`。

### 4.5 产物文件名要 URL 编码

输出名可能含空格（如 `h3 broadcasting__00016-audio.mp4`），`/view` 链接必须编码。

## 五、排障决策树

```
服务不可用
├─ nvidia-smi 能跑吗？
│   ├─ 不能 → 驱动层挂死，只有重启整机能救；进程重启无效，应告警而非自动重启
│   └─ 能   → 继续
├─ 8189 能返回 200 吗？
│   ├─ 不能且进程存在 → 僵死，等 3 次探活后杀进程重启
│   ├─ 不能且进程不存在 → 直接拉起
│   └─ 能 → 继续
├─ 客户端说"任务没完成"
│   ├─ /result 返回 pending 但队列和历史都没有 → 接口 bug（缺 lost 态）
│   └─ history 空但队列有 → 正常排队
└─ 反复重启
    └─ 检查是否双开：启动文件夹与计划任务同时拉起
```

## 六、每次改动后的验证清单

1. `curl 127.0.0.1:8189/system_stats` → 200
2. `curl 127.0.0.1:8000/health` → 200
3. 四个工作流各跑一次 `?dry_run=1` → 200 且节点数正确
4. 跑**一条真任务**，确认产物落地、`/result` 返回 `completed`
5. 若改过模板：核对模型名、步数、调度器是否被旧标签页覆盖
6. 若改过重启逻辑：手动置 `.restart_requested`，确认队列空时能重启、计数被清空

## 七、反模式（试过且无效）

| 做法 | 结果 |
|---|---|
| `--cache-none --disable-pinned-memory` | 内存照样涨，每条慢 59 秒 |
| `free_after_run=true`（每条卸载） | 增加加载次数，未改善泄漏 |
| 分块 `head_chunks 4→2`、`chunks 2→1` | 内存曲线不变（可保留，无害） |
| `--disable-dynamic-vram` | **更糟**，2 分钟 81 GB |
| 页面文件放 USB 外置盘 | 启动早期未枚举，创建失败 |
| 每分钟采样等空窗 | 错过短空窗，重启永远不触发 |
| 用 `wmic`/`Set-WmiInstance` 改页面文件 | 静默失败，导致页面文件丢失；改注册表 `PagingFiles` 才可靠 |

## 八、客户端配合要求

- 探活间隔 ≤ 13 秒，连续 2 次失败判定 DOWN 并**停止提交**
- DOWN 期间不提交；恢复后先查原 jobId
- 收到 `lost` 才重提，重提次数设上限（建议 ≤ 3）
- 网关重启窗口约 70 秒，客户端必须能容忍这段时间的 5xx 并重试

## 九、脚本文件约束

- `.bat` 必须是 **CRLF**，LF 会导致 cmd 逐行乱码报错（`'o' is not recognized`）
- 含中文的脚本用 `chcp 65001`，但仍可能在部分终端渲染成方块；**关键脚本一律用 `chcp 437` + 英文输出**
- 启动器判断"是否已在运行"要用**进程判断**，不能用端口判断（端口绑定晚于进程创建，会造成双开）
- 只用一种自启机制：要么启动文件夹，要么计划任务，不要两个同时留


## 十、无人值守总开关：autopilot.bat / autopilot.json

**开关文件**：`C:\ComfyUI-portskill\autopilot.json` → `{"enabled": true|false, "updated": "..."}`

**交互菜单**（双击 `C:\ComfyUI-portskill\autopilot.bat`）：`[1] ON` / `[2] OFF` / `[3] 状态` / `[0] 退出`

| 状态 | 看门狗（`watchdog.ps1`，计划任务 `ComfyUI-Watchdog` 每分钟）|
|---|---|
| `enabled=true` | 正常探活：拉起服务、空闲/超限重启、僵死重启 |
| `enabled=false` | **只待命**：立即 exit，不拉起服务、不重启、不探活；**不会停掉正在运行的服务**（要停服务用 `停止全部.bat`）|

机制细节：

- `watchdog.ps1` 顶部读 `autopilot.json` 的 `enabled`（文件缺失或读取异常时默认 **true**）
  - false → 写 `.autopilot_state = off` 后 exit 0
  - true → 写 `.autopilot_state = on`，继续走后续逻辑
- 切换后**下一个整分钟 tick** 生效（不是立即）
- `GET http://127.0.0.1:8000/health` 返回 `autopilot` 字段（读同一个 `autopilot.json`）
- 菜单 `[3] 状态` 显示 8189 / 8000 端口与网关 `/health`

操作约定：

- 改模板 / 迁移 / 要真正停服前，先 `[2] OFF`；恢复后 `[1] ON`，并确认 `/health` 的 `autopilot=true`、`comfy="ok"`
- OFF 期间服务若崩溃或重启，看门狗不会拉起 → 客户机会一直连不上；**不要误以为 OFF 是在"维护模式"还指望自愈**
- 已发生过：迁移时把 autopilot 置 true，之后又被切回 false（2026-12-20 08:55）——每次切换后都去 `/health` 核对一遍


## 十一、蓝窗闪烁（计划任务 powershell 窗口）

**现象**：即使 `autopilot` 已 OFF，仍会每分钟闪一下蓝色 PowerShell 窗口，打断输入。

**原因**：`ComfyUI-Watchdog` 计划任务每分钟启动 `powershell.exe ... -WindowStyle Hidden -File watchdog.ps1`。
`-WindowStyle Hidden` 要等 PowerShell 进程起来后才生效，Task Scheduler 先给 powershell 建的**控制台窗口仍会闪一下**。
autopilot OFF 只让脚本在开头 `exit 0`，**任务本身照常每分钟触发**（看 `Get-ScheduledTaskInfo` 的 LastRunTime 每分钟前进即可确认）。

**修复（2026-12-20）**：

- 新增 `C:\ComfyUI-portskill\watchdog_hidden.vbs`：
  `CreateObject("WScript.Shell").Run "powershell.exe ... -File watchdog.ps1", 0, False`
  （窗口样式 0 = 真正隐藏）
- 把 `ComfyUI-Watchdog` 的 Action 改成：`wscript.exe //B //Nologo "C:\ComfyUI-portskill\watchdog_hidden.vbs"`
- `ComfyUI-DailyCleanup` 同样改成 `cleanup_daily_hidden.vbs`（每天 18:00 也会闪一次 cmd 窗口）
- 两个任务的 `Settings.Hidden = true`
- 验证：手动 `Start-ScheduledTask` 期间 watchdog 的 powershell 进程 `MainWindowHandle=0`，任务 `LastResult=0`

**以后改计划任务**：不要把 Action 改回直接 `powershell.exe`；否则蓝窗复发。


## 十二、VSA sol_attn CUDA 崩溃（2026-12-27/28，已升级 comfy-kitchen）

**症状**：13 s i2v_ref 跑第 3–4 步时 `torch.AcceleratorError: CUDA error: an illegal memory access was encountered`
（或 `unknown error`），栈在 `ComfyUI-Ref2VA-VSA/nodes.py _vsa_attention → comfy_kitchen ck.sol_attn → _topk_threshold → _block_means`；
随后 Display 4101 TDR、nvidia-smi 失效、系统卡死，只能硬重启（Kernel-Power 41, BugcheckCode 0，无 minidump）。

- 三次：12-27 18:15:40 / 18:40:31、12-28 15:36:54（`test_8189.log` 行 38726 / 39272 / 43045）
- 不是 OOM（页面文件 32GB / 提交 95.9GB，无 OOM 报错）；不是 13 s 本身（12-19→12-26 数百条没事）；不是 watchdog/llama
- **已做**：`comfy-kitchen 0.2.41 → 0.2.45`（comfy_cu130），重启 8189；复跑 13 s 请求 3 次全成功（291/284/275 s，峰值 23.8GB）
- 上报：Comfy-Org/comfy-kitchen #450、Kablex/ComfyUI-Ref2VA-VSA #4
- **0.2.45 未修复**：升级后 3 条通过，下一条又崩（12-28 17:54:50，13 s，0.5MP，acting -9.1；`tiles=1086, rows=54885 -> 69504 padded`）；这次是 `Fatal Python error: Aborted`（3/4 步，栈在 sample_er_sde），随后 4101 TDR、CUDA 设备失效 → 18:39 重启。已把复发补到 #450/#4 评论
- **VSA 依赖确认**：`nodes.py` 里 `with ck.use_backend("cuda"): out_t = ck.sol_attn(...)` 是硬编码；`ck.list_backends()` 里 cuda 缺 `sol_attn` 就直接 `RuntimeError`。之前删掉的是 SageAttention/LowVRAM/ChunkFF/ModelAttentionBackend 四个节点（VSA 确实不需要它们），**不是** comfy_kitchen 的 sol_attn；VSA 离不开它（只有 comfy_kitchen 的 eager 参考实现是纯 torch O(S²)，代码明确拒绝回退）
- 另：0.2.45 里 `comfy_kitchen` 还新增了 `vsa2_attn` 能力（未在 VSA 节点里使用）
- 排查报告：`C:\ComfyUI-portskill\故障排查_20261228_VSA_CUDA崩溃.md`
- 注意：升级后仍要观察是否复发（间歇性，约数百条一次）；复发时看 `test_8189.log` 的 `AcceleratorError` / `illegal memory access`
- 若复发：只能硬重启；可再考虑降压 `nvidia-smi -pl 300` / 换驱动

## 十三、300W 降压验证（2026-12-28 第一轮）

`nvidia-smi -pl 300`（需 UAC 提权：`Start-Process nvidia-smi -ArgumentList '-pl','300' -Verb RunAs`）后连跑 10 条 13 s i2v_ref：10/10 成功（284–313 s，峰值 298–304 W，75–77°C，显存 23.8 GB），无 TDR。遥测：`C:\ComfyUI-portskill\gpu_telemetry.csv`（5s 一条，脚本 gpu_telemetry.ps1）；验证日志 `ComfyUI_VSA\pl300_validate.log`。功耗上限重启后恢复 390W。

## 十四、本机 3090 功耗上限：350W（2026-12-31）


- 实测 300W→280s、370W→244s、默认 390W→262s 小样本。
- 2026-12-31 按用户要求只对本机 3090：
vidia-smi -pl 350，开机任务 GPU-PowerLimit-350（SYSTEM Highest，开机延迟30s+登录延迟20s）取代原 GPU-PowerLimit-370。
- 通用脚本 C:\ComfyUI-portskill\gpu_powerlimit_boot.ps1；NAS 共享副本已删（勿再给其它 PC 用）。
- 其它两台 PC：4070Ti SUPER = 192.168.0.107 (ComfyUI 8189/Ideogram 8199)；5070Ti = HALO_AHEEPC 现 192.168.0.106（曾 .102）。无管理员凭据，未改。
