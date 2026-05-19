---
name: video-generator
description: Generate video files (MP4, GIF, WEBM) from natural language descriptions. Handles slideshows, text animations, data visualizations, subtitles, TTS voiceover, picture-in-picture, and video compositing.
---

# Video Generator Skill

Generate video files from the user's natural language description. Write Python code using the libraries below, then run it. Always verify the output file exists and report its size.

## Required dependencies

```bash
pip install moviepy pillow numpy opencv-python gTTS pydub
```

Note: `moviepy` bundles `imageio_ffmpeg` which provides a built-in ffmpeg binary. System ffmpeg is optional but recommended.

## Core imports (moviepy v2)

```python
from moviepy import *
# or specific:
from moviepy import (
    VideoFileClip, AudioFileClip, ImageClip, TextClip,
    ColorClip, CompositeVideoClip, CompositeAudioClip,
    concatenate_videoclips, concatenate_audioclips,
    vfx, afx
)
```

## Core libraries

| Library | Use for |
|---------|---------|
| `moviepy` (v2.x) | Clip composition, transitions, text overlays, concatenation, audio overlay |
| `PIL` (Pillow) | Creating frame images, drawing shapes, rendering styled text (use for Chinese text) |
| `numpy` | Frame arrays, mathematical animations |
| `opencv-python` | Low-level frame manipulation, reading/writing video |
| `gTTS` | Google Text-to-Speech for voiceover (online, requires internet) |
| `pydub` | Audio trimming, volume, crossfade |

## Workflow

1. **Understand requirements** — Ask clarifying questions if the request is vague (duration, resolution, style, text content, audio preference).
2. **Plan the script** — Explain the approach in 1-2 sentences, then write the code.
3. **Generate** — Run the Python script.
4. **Verify** — Confirm the output file exists, report its size and duration.

## Common recipes

### Simple text clip
```python
from moviepy import *

txt = TextClip(
    text="Hello World", font_size=80, color='white',
    font='Arial', size=(1920, 1080), method='caption'
)
txt = txt.with_position('center').with_duration(5)
txt = txt.with_effects([vfx.FadeIn(0.5), vfx.FadeOut(0.5)])
txt.write_videofile("text.mp4", fps=24)
```

### Slideshow from PIL-generated frames (good for Chinese text)
```python
from moviepy import *
from PIL import Image, ImageDraw, ImageFont
import numpy as np, os

def make_slide(text, bg_color="#1a1a2e", size=(1920, 1080), duration=3, font_path=None):
    img = Image.new('RGB', size, bg_color)
    draw = ImageDraw.Draw(img)
    font = ImageFont.truetype(font_path, 72) if font_path else ImageFont.load_default()
    bbox = draw.textbbox((0, 0), text, font=font)
    tw, th = bbox[2] - bbox[0], bbox[3] - bbox[1]
    draw.text(((size[0] - tw) / 2, (size[1] - th) / 2), text, fill='white', font=font)
    return ImageClip(np.array(img)).with_duration(duration)

slides = [
    make_slide("标题页面"),
    make_slide("内容页面"),
]
concatenate_videoclips(slides, method="compose").write_videofile("slideshow.mp4", fps=24)
```

### TTS voiceover
```python
from gtts import gTTS
tts = gTTS("你好，欢迎观看这个视频", lang="zh-cn")
tts.save("voiceover.mp3")
```

### Add audio to video
```python
from moviepy import *
video = VideoFileClip("silent.mp4")
audio = AudioFileClip("voiceover.mp3")
video.with_audio(audio).write_videofile("final.mp4")
```

### Concatenate clips with crossfade
```python
from moviepy import *
clip1 = VideoFileClip("part1.mp4")
clip2 = VideoFileClip("part2.mp4").with_effects([vfx.CrossFadeIn(1.0)])
concatenate_videoclips([clip1, clip2], method="compose").write_videofile("merged.mp4")
```

### Color background clip
```python
from moviepy import *
bg = ColorClip(size=(1920, 1080), color=(30, 30, 60), duration=10)
bg.write_videofile("background.mp4", fps=24)
```

### Subtitles via PIL rendering (since v2 dropped SubtitlesClip)
```python
from PIL import Image, ImageDraw, ImageFont
from moviepy import *
import numpy as np

def make_subtitle_frame(text, size=(1920, 1080), font_path=None):
    img = Image.new('RGBA', size, (0, 0, 0, 0))
    draw = ImageDraw.Draw(img)
    font = ImageFont.truetype(font_path, 48) if font_path else ImageFont.load_default()
    bbox = draw.textbbox((0, 0), text, font=font)
    tw, th = bbox[2] - bbox[0], bbox[3] - bbox[1]
    x, y = (size[0] - tw) / 2, size[1] - th - 80
    # Shadow
    draw.text((x + 2, y + 2), text, font=font, fill=(0, 0, 0, 200))
    draw.text((x, y), text, font=font, fill=(255, 255, 255, 255))
    return np.array(img)

# Usage: create a subtitle clip and composite over video
sub_frame = make_subtitle_frame("这是字幕文本")
sub_clip = ImageClip(sub_frame).with_duration(3).with_position('center')
final = CompositeVideoClip([video, sub_clip])
```

## Resolution presets

- **Shorts / Reels**: 1080x1920 (9:16)
- **YouTube**: 1920x1080 (16:9)
- **Square**: 1080x1080 (1:1)

## Reverse workflow: analyze user's video → editable prompts → generate new video

When a user sends a video file for analysis, follow this exact flow. Do NOT jump straight to generating a new video.

### Phase 1 — Analyze the source video

Run this analysis script (adjust the input path):

```python
from moviepy import *
from PIL import Image
import os, json

INPUT = "user_provided_video.mp4"

v = VideoFileClip(INPUT)
meta = {
    "file": INPUT,
    "file_size_mb": round(os.path.getsize(INPUT) / 1024 / 1024, 2),
    "duration_sec": round(v.duration, 2),
    "resolution": f"{v.w}x{v.h}",
    "fps": v.fps,
    "has_audio": v.audio is not None,
    "audio_duration": round(v.audio.duration, 2) if v.audio else None,
}
v.close()
print("=== META ===")
print(json.dumps(meta, indent=2, ensure_ascii=False))
```

### Phase 2 — Extract key frames and read them

Extract frames at 2–3 second intervals (or at every major scene change if using opencv). Save to temp PNGs, then use the Read tool to view each frame and understand the visual content:

```python
from moviepy import *
import os

FRAME_DIR = "temp_frames"
os.makedirs(FRAME_DIR, exist_ok=True)

v = VideoFileClip(INPUT)
interval = max(1, int(v.duration / 8))  # ~8 frames total
for t in range(0, int(v.duration), interval):
    frame = v.get_frame(t)
    Image.fromarray(frame).save(f"{FRAME_DIR}/frame_{t:04d}.png")
v.close()
print(f"Frames saved to {FRAME_DIR}/")
```

Read each extracted frame image to describe what happens in that scene.

### Phase 3 — Present the outline to the user

Based on the metadata + frame analysis, present a structured summary:

```
=== 视频分析结果 ===

格式信息：
  分辨率：1920x1080 (16:9)
  时长：12.5 秒
  帧率：24 fps
  音频：有（12.3 秒）
  文件大小：5.2 MB

内容大纲（场景分段）：
  [0.0s - 3.0s] 片头：黑底白字标题 "xxx"
  [3.0s - 8.0s] 正文：蓝色背景 + 三行要点文字，淡入效果
  [8.0s - 12.5s] 片尾：logo + 联系方式，淡出

=== 可编辑提示词 ===
（修改以下任意部分后告诉我，我会按照你的改动重新生成）
```

### Phase 4 — Generate editable prompts

Output a structured "prompt template" that the user can edit. Each scene should be a separate block so the user can modify individually:

```
[场景1]
类型：标题文字
文字内容："xxx"
背景颜色：#1a1a2e
字体大小：72
时长：3 秒
动画：淡入 0.5s

[场景2]
类型：内容列表
文字内容："要点1 / 要点2 / 要点3"
背景颜色：#16213e
字体大小：48
时长：5 秒
动画：无

[场景3]
...
```

User can reply with edits like:
- "把场景1的背景改成红色"
- "场景2的文字改成..."
- "把所有时长翻倍"
- "加一个场景4，内容是..."

### Phase 5 — Generate

After the user confirms or edits the prompts, write and run the generation script matching the final prompts. Same rules as the forward workflow apply (PIL for Chinese text, 24fps default, H.264).

---

## Rules

- Write output to current working directory unless specified otherwise.
- Use forward slashes in paths (e.g., `C:/Users/...`).
- Clean up temp files (including temp_frames/) after final video is built, unless user asks to keep them.
- For Chinese text, always use PIL-based rendering with a proper font. On Windows, fonts are at `C:/Windows/Fonts/`. Common Chinese fonts: `msyh.ttc` (微软雅黑), `simhei.ttf` (黑体).
- Default to 24fps and H.264 codec unless user specifies otherwise.
- If a library or method is missing, adapt — don't fail silently.
- Generate the script and run it. If error, fix and re-run, max 3 attempts.
