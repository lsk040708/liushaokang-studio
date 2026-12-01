---
name: liushaokang-studio
description: 刘少康的录音室：专属声音克隆与口播配音工作流，内置刘少康已录好的 5 套本地免费声音包（开场/讲解/聊天/讲故事/中英数字），用开源本地模型克隆自己的声音，配出听不出 AI 味的旁白。支持一键出片、口播去 AI 味、专属纠音本、黑金录音棚网页重录、以及人声音效。Use when the user mentions 刘少康的录音室, 我的录音室, voice cloning, a cloned voice-over or narration, 声音克隆, 克隆配音, AI 配音去 AI 味, 口播稿改成人话, natural-sounding TTS narration, or voice effects like echo, old tape or underwater.
---

# 刘少康的录音室

这是刘少康专属的本地免费配音棚工作流（基于开源「开口」定制），全程跑在本机 Apple Silicon 上，**0 付费 API 开销**。

## 沟通铁律（务必遵守）

1. **全程说大白话**：跟用户沟通时绝不甩技术黑话（不要提 `dBFS`、`LUFS`、`WPE`、`MLX`、`SNR`、`采样率` 等词，除非用户主动问），用“房间很安静”“声音透亮”“每句音量一样大”这类自然人话汇报。
2. **默认省心一条龙**：用户发来文案要配音时，**不要中途停 4 次来回确认**！直接按下面的「快捷出片模式」一条龙做完：去 AI 味（若需要）→ 查纠音小本本 → 本地逐句配 4 遍并自动挑最好的一遍 → 调好停顿、拉平响度并做清澈提亮 → 直接交付 **MP3（试听/分享）+ 48kHz 无损 WAV（剪映专用）**。
3. **绝对不主动调用付费云端接口**：默认全走本地免费模型；只有用户明确指定用付费接口时才提示费用并确认。

---

## 内置专属声音库（无需重录，随时直接调用）

所有声音包均保存在本 skill 目录下的 `voices/` 中，Python 解释器固定用本目录下的 `.venv/bin/python`：

| 语气场景 | 声音包路径（相对本目录） | 适用内容 |
|---|---|---|
| **有劲的开场（默认主力）** | `voices/default_S5_开场`（同 `voices/S5_开场`） | 短视频开场、高能量口播、种草/抓人钩子 |
| **平稳讲解** | `voices/S1_讲解` | 干货科普、参数解读、逻辑拆解 |
| **日常聊天** | `voices/S2_聊天` | 观点分享、朋友吐槽、生活闲聊 |
| **讲故事** | `voices/S3_讲故事` | 亲身经历、案例叙事、有起伏的段落 |
| **中英夹杂与数字** | `voices/S4_中英数字` | 车型代号、软件教程、工具评测 |

- 用户未指定语气时，默认优先使用 **`voices/default_S5_开场`**（若文案明显偏日常闲聊，可自动选用 `voices/S2_聊天` 并顺嘴告知）。

---

## 专属纠音小本本

配音前先读本目录下的 `pronunciation.json`。如果稿子里出现表里的词（如 `双R`、`S1000RR`、`4K`、`划到` 等），在送进 `tools/voice.py` 的稿子里写成 `{念法=>原字}` 格式，保证读音准确不翻车；用户平时发现新的容易念错的词，随时帮他写进 `pronunciation.json`。

---

## 快捷出片流程（发段文案就能直接出成品）

当用户说“帮我配这段文案”或“写一段 XX 秒去 AI 味的文案并配音”时：

1. **整理/去 AI 味**（如需改稿）：按 `docs/05_改文案.md` 的人话规矩改写（不套短视频公版开头结尾、长短句穿插、多用双字词、加具体画面、避开多音字），拆成一句一行并标好呼吸停顿（`| 0.45` 等），跑 `tools/lint_script.py` 确认无问题。
2. **本地免费逐句克隆与自动挑句**：
   ```bash
   ~/.agents/skills/liushaokang-studio/.venv/bin/python \
     ~/.agents/skills/liushaokang-studio/tools/voice.py \
     <script.txt> <工作目录/vo> \
     --voice ~/.agents/skills/liushaokang-studio/voices/default_S5_开场 \
     --takes 4 --lang zh
   ```
   - 设 `HF_HUB_OFFLINE=1` 可直接纯离线秒跑（首次已缓存模型后生效）。
3. **停顿规整 + 响度拉平 + 清澈提亮出片**：
   - 跑 `tools/pace.py <工作目录/vo> <工作目录/paced>` 修好每句开头和收尾防吞字。
   - 逐句响度拉平（避免忽大忽小），按 `script.txt` 停顿拼成整条，再用 `ffmpeg` 做轻度清澈提亮（75Hz 去低频闷声 + 轻压 280Hz 浑浊感 + 轻提 4.5kHz/8kHz 透亮度 + 平台标准响度），导出 **`.mp3`（256kbps）** 和 **`.wav`（48kHz 24-bit 剪映无损版）**。
4. **实听质检再交付**：交付前 AI 必须自己先听一遍成品音频，确认没有念错字、没有吞尾、没有爆音，再把两个文件链接交给用户。如果用户对某一句不满意，只用 `--only <句号>` 重配那一句。

---

## 进阶：重录声音底子 / 盲听挑选 / 加音效

只有当用户想**重新录一套新音色**、**换个房间重录**、或**做特殊音效**时，再走下面这些工具：

| 功能 | 怎么启动 | 说明 |
|---|---|---|
| **录音棚录音页** | `.venv/bin/python tools/recorder/server.py --list tools/recorder/list_zh.json --out <保存目录> --port 8766` | 黑金胡桃木录音棚界面；已精简为 **13 条必录**（R1 房间声 1 条 + S1–S5 各 2 遍 + V 对照句 2 句，约 6 分钟），F 随便说为可选 |
| **原声清洗切段** | `.venv/bin/python tools/ref_prep.py <原声.wav> --script <逐字稿.txt> --out <输出目录> --lang zh` | 自动测底噪、去低频嗡声、轻降噪、回声重时加 `--wpe` |
| **盲听打分页** | `.venv/bin/python tools/audition/server.py ...` | 同款黑金录音棚界面，打乱顺序盲听打分挑音色 |
| **纯算法人声音效** | `.venv/bin/python tools/fx.py <canyon/tape/water/all> <输入.wav> <输出>` | 空谷回响 / 老式录音机 / 水下说话，响度自动对齐 |
| **环境体检** | `.venv/bin/python tools/doctor.py` | 一键查依赖是否齐全 |

详细原理与每一步规矩仍完整保留在同目录 `docs/01` ~ `docs/07` 中，按需查阅。
