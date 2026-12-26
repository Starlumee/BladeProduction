---
name: anime-subtitle-workflow
description: Transcribe Japanese anime audio, translate to Indonesian or English, align word-level timestamps, and style/burn-in cinematic ASS/SRT subtitles using open-source GitHub tools (faster-whisper, whisperX, VideoCaptioner, VideoLingo, pyvideotrans) and FFmpeg. Use when the user wants automatic anime subtitles, bilingual JP+ID/EN captions, or hardsubbed video exports.
---

# Anime Subtitle & Translation Workflow

Generate accurate, well-timed, cinematic subtitles (SRT/ASS) from Japanese anime dialogue and render them cleanly onto video.

## Recommended Open-Source Stack (GitHub)

| Stage | Primary Tool | Alternatives |
| :--- | :--- | :--- |
| **Speech-to-Text (Japanese ASR)** | [SYSTRAN/faster-whisper](https://github.com/SYSTRAN/faster-whisper) (`large-v3`) | [m-bain/whisperX](https://github.com/m-bain/whisperX) (word-level timestamps + diarization) |
| **All-in-One LLM Subtitling & Translation** | [WEIFENG2333/VideoCaptioner](https://github.com/WEIFENG2333/VideoCaptioner) | [Huanshere/VideoLingo](https://github.com/Huanshere/VideoLingo), [jianchang512/pyvideotrans](https://github.com/jianchang512/pyvideotrans) |
| **Subtitle Styling & Hardsub Burn-in** | `ffmpeg` (`subtitles` / `ass` filter via `libass`) | — |

## Workflow

### 1. Transcribe Japanese Audio with Accurate Timestamps

#### Option A: `whisperX` (Best for Tight Sync)
```bash
whisperx anime_voiced.mp4 \
  --model large-v3 \
  --language ja \
  --output_format srt \
  --output_dir ./subs
```

#### Option B: `faster-whisper` (Python Script)
```python
from faster_whisper import WhisperModel

model = WhisperModel("large-v3", device="auto", compute_type="float16")
segments, _ = model.transcribe("anime_voiced.mp4", language="ja", vad_filter=True)
for i, seg in enumerate(segments, 1):
    print(f"{i}\n{seg.start:.3f} --> {seg.end:.3f}\n{seg.text.strip()}\n")
```

*(If you already have the exact Japanese script from the TTS step, prefer forced alignment with `whisperX` or direct timestamp generation from the dialogue JSON for 100% text accuracy.)*

### 2. Translate & Segment for Anime Readability
Follow Netflix/anime subtitle standards when translating Japanese → Indonesian or English:
- **Max 2 lines** per subtitle event, **~38–42 characters per line**.
- **Reading speed:** ~15–20 characters/second; minimum display duration `1.0s`, maximum `6.0s`.
- **Natural tone:** Translate anime idioms and dramatic pauses naturally (preserve emotional weight, avoid stiff literal translation).
- **Bilingual option:** Place translated text (ID/EN) as the primary bottom style and smaller Japanese text above or in a secondary ASS style if requested.

### 3. Style as Cinematic ASS Subtitle
Convert SRT to ASS or generate an `.ass` file with clean anime typography (bold sans-serif, crisp black outline, soft drop shadow):
```ini
[Script Info]
ScriptType: v4.00+
PlayResX: 1080
PlayResY: 1920

[V4+ Styles]
Format: Name, Fontname, Fontsize, PrimaryColour, SecondaryColour, OutlineColour, BackColour, Bold, Italic, Underline, StrikeOut, ScaleX, ScaleY, Spacing, Angle, BorderStyle, Outline, Shadow, Alignment, MarginL, MarginR, MarginV, Encoding
Style: Default,Noto Sans,62,&H00FFFFFF,&H000000FF,&H00000000,&H80000000,-1,0,0,0,100,100,0,0,1,3.5,1.5,2,60,60,140,1
Style: Japanese,Noto Sans CJK JP,40,&H00DCDCDC,&H000000FF,&H00000000,&H80000000,0,0,0,0,100,100,0,0,1,2.5,1.0,2,60,60,215,1
```
*(Adjust `PlayResX`/`PlayResY` to `1920x1080` for landscape or `1080x1920` for Reels/Shorts/TikTok, and raise `MarginV` for vertical video so platform UI icons do not cover the captions.)*

### 4. Burn-in (Hardsub) or Mux (Softsub) with FFmpeg

#### Hardsub (For Instagram Reels / TikTok / YouTube Shorts)
```bash
ffmpeg -i anime_voiced.mp4 \
  -vf "ass=subs/final.ass" \
  -c:v libx264 -crf 17 -preset slow -pix_fmt yuv420p \
  -c:a copy anime_final_subbed.mp4
```

#### Softsub (MKV / MP4 Toggleable Track)
```bash
ffmpeg -i anime_voiced.mp4 -i subs/final.srt \
  -c copy -c:s mov_text -metadata:s:s:0 language=ind \
  anime_final_softsub.mp4
```

## Quality Verification Checklist
- Confirm no overlapping timestamps or clipped text outside safe margins (especially bottom 20% on 9:16 vertical Reels).
- Verify Japanese/CJK fonts are installed on the machine before burning in bilingual ASS (`fc-list :lang=ja`).
- Spot-check 2–3 frames with `ffmpeg -ss <sec> -i anime_final_subbed.mp4 -frames:v 1 check.png` to verify legibility against bright and dark scenes.
