# 刘少康的录音室

**让克隆的声音，一开口就说人话。**（基于开源项目「开口 Kaikou」深度定制的专属本地免费配音棚 Skill）

## 在线体验录音棚界面

直接点击打开（无需安装，支持电脑/手机浏览器直接体验测底噪、试录与本地下载 WAV，录音仅保留在本地浏览器，绝不上传云端）：

👉 **[打开「刘少康的录音室」在线录音页](https://lsk040708.github.io/liushaokang-studio/)**

## 核心特色

- **黑金胡桃木录音棚界面**：暖光吸音板背景、待机/录音动态灯牌（「等待您的好声音」⇄「正在倾听您的好声音」）、按需弹出/测完自动收起的 3 秒测噪声与实时电平槽、支持一键开麦/关麦、上一条/下一条快捷切换、全大白话引导。
- **精简高效的 13 条必录清单**：R1 房间安静度 1 条 + 5 种常用语气（讲解 / 聊天 / 讲故事 / 中英数字 / 有劲的开场）各 2 遍 + 2 句对照句，约 6 分钟录完；「随便说」设为可选。
- **全程本地免费运行（0 付费 API 费用）**：支持在 Apple Silicon Mac 上运行开源本地模型（Qwen3-TTS / VoxCPM1.5 / LongCat-AudioDiT），每句自动配 4 遍并回听挑出最好的一遍。
- **口播去 AI 味 + 专属纠音小本本**：自带 `pronunciation.json` 与 `lint_script.py`，一键排查书面腔、多音字与专有名词怪读。
- **一键出片 + 同款黑金盲听页**：支持停顿规整、逐句响度拉平、清澈提亮，以及空谷回响 / 老式录音机 / 水下说话等人声音效。

## 安装给你的 AI 助手使用

把这个仓库链接发给你的 AI 助手（Antigravity / Claude Code / Codex 等），跟它说“帮我安装这个 skill”，或手动安装：

```bash
git clone https://github.com/lsk040708/liushaokang-studio ~/.agents/skills/liushaokang-studio
ln -sfn ~/.agents/skills/liushaokang-studio ~/.gemini/config/skills/liushaokang-studio
ln -sfn ~/.agents/skills/liushaokang-studio ~/.claude/skills/liushaokang-studio
```

安装 Python 依赖后即可在本地启动完整版录音室：

```bash
python tools/recorder/server.py --list tools/recorder/list_zh.json --out ./ref/raw --port 8766
```

## 致谢与许可

基于开源项目 [syydaniel/kaikou](https://github.com/syydaniel/kaikou)（MIT 许可）定制改造。克隆任何人的声音前，请务必取得本人明确同意。
