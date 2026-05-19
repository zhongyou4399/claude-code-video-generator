# 🎬 Video Generator Skill for Claude Code

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)

> 一个强大的 Claude Code 技能，让你用自然语言描述即可生成视频文件（MP4、GIF、WEBM）。支持幻灯片、文字动画、数据可视化、字幕、TTS 语音旁白、画中画和视频合成。

A powerful Claude Code skill that generates video files (MP4, GIF, WEBM) from natural language descriptions. Handles slideshows, text animations, data visualizations, subtitles, TTS voiceover, picture-in-picture, and video compositing.

---

## ✨ 功能特性 / Features

- **🎥 视频生成** — 从文字描述直接生成 MP4 / GIF / WEBM 视频
- **📊 幻灯片制作** — 支持中英文文字渲染，适合制作知识分享、课程视频
- **🎨 文字动画** — 淡入淡出、缩放、滑动等多种转场效果
- **🗣️ TTS 语音旁白** — 集成 Google TTS，支持多语言（中文、英文等）
- **💬 字幕渲染** — 基于 PIL 的高质量字幕生成，支持中文字体
- **🖼️ 画中画** — 多视频/图片合成，灵活的位置和大小控制
- **🔍 视频分析** — 反向工作流：分析现有视频 → 提取可编辑提示词 → 重新生成
- **📐 多分辨率** — 预设支持 Shorts/Reels (9:16)、YouTube (16:9)、Square (1:1)

---

## 📦 依赖安装 / Dependencies

```bash
pip install moviepy pillow numpy opencv-python gTTS pydub
```

> `moviepy` 内置 `imageio_ffmpeg`，提供 ffmpeg 二进制文件。建议额外安装系统级 ffmpeg 以获得更好性能。

---

## 🚀 快速开始 / Quick Start

### 1. 安装到 Claude Code

将 `SKILL.md` 复制到你的 Claude Code skills 目录：

```bash
# Windows
mkdir -p "$HOME/.claude/skills/video-generator"
cp SKILL.md "$HOME/.claude/skills/video-generator/"

# macOS / Linux
mkdir -p ~/.claude/skills/video-generator
cp SKILL.md ~/.claude/skills/video-generator/
```

### 2. 在 Claude Code 中使用

安装后，直接在对话中用自然语言描述你的视频需求：

> "帮我生成一个10秒的产品介绍视频，蓝色背景，白色中文标题，带淡入效果"

Claude Code 会自动识别并调用此技能来生成视频。

---

## 📂 文件结构 / File Structure

```
video-generator-skill/
├── README.md          ← 本文件（项目说明）
└── SKILL.md           ← 技能定义文件（Claude Code 加载入口）
```

---

## 🔧 技术栈 / Tech Stack

| 库 | 用途 |
|---|---|
| **MoviePy** (v2.x) | 视频合成、转场、文字叠加、音频合成 |
| **Pillow** (PIL) | 创建帧图像、绘制图形、中文字体渲染 |
| **NumPy** | 帧数组处理、数学动画 |
| **OpenCV** | 低级帧操作、视频读写 |
| **gTTS** | Google 文字转语音（在线） |
| **pydub** | 音频剪辑、音量控制、交叉淡化 |

---

## 📐 分辨率预设 / Resolution Presets

| 格式 | 分辨率 | 比例 |
|---|---|---|
| Shorts / Reels | 1080×1920 | 9:16 |
| YouTube | 1920×1080 | 16:9 |
| Square | 1080×1080 | 1:1 |

---

## 🔄 反向工作流 / Reverse Workflow

这个技能不仅可以从文字生成视频，还可以**分析已有视频**并提取可编辑的提示词：

1. **📊 分析** — 提取视频元数据（分辨率、时长、帧率、音频信息）
2. **🖼️ 关键帧** — 每隔 2-3 秒提取关键帧并分析场景内容
3. **📝 生成大纲** — 输出结构化的场景分段描述
4. **✏️ 可编辑提示词** — 每个场景独立输出，用户可单独修改后重新生成

---

## 💡 使用示例 / Examples

### 生成中文标题幻灯片

```
> 帮我做一个5页幻灯片视频，内容是关于Python入门教程的目录
```

### 生成带语音的产品介绍

```
> 生成一个30秒的产品介绍短视频（竖屏9:16），
> 背景用渐变蓝色，配上TTS中文语音解说
```

### 分析并修改现有视频

```
> 分析这个视频 @video.mp4，把标题改成红色，时长翻倍，重新生成
```

---

## 📄 许可 / License

MIT © 2024

---

## 🙋 常见问题 / FAQ

**Q: 中文文字显示为方框怎么办？**
A: 确保系统有中文字体。Windows 下字体位于 `C:/Windows/Fonts/`，常用的有 `msyh.ttc`（微软雅黑）、`simhei.ttf`（黑体）。SKILL.md 已配置默认使用这些字体。

**Q: gTTS 调用失败？**
A: gTTS 需要网络连接访问 Google TTS 服务。如果无法访问，可以使用离线 TTS 引擎（如 pyttsx3）替代。

**Q: 生成的视频文件很大？**
A: 可以调整 fps（默认 24）和编码参数来减小文件大小。在生成指令中说明即可。
