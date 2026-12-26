---
name: japanese-anime-voiceover
description: Generate expressive Japanese anime voiceovers and character dubbing using open-source GitHub TTS engines (GPT-SoVITS, VOICEVOX, Style-Bert-VITS2, Fish Speech, CosyVoice) and FFmpeg audio mastering. Use when the user wants Japanese voice acting, anime character TTS, voice cloning, dialogue pacing, or audio mixing for anime videos.
---

# Japanese Anime Voiceover & TTS Pipeline

Create natural, expressive Japanese character voiceovers for anime shorts using open-source GitHub TTS tools, then master and sync them to video.

## Recommended Open-Source Stack (GitHub)

| Use Case | Primary Tool | Best For |
| :--- | :--- | :--- |
| **Voice Cloning (5s–1m sample)** | [bilibili/GPT-SoVITS](https://github.com/bilibili/GPT-SoVITS) | Cloning a specific anime voice actor tone/emotion with minimal reference audio |
| **Ready-to-Use Anime Characters** | [VOICEVOX/voicevox](https://github.com/VOICEVOX/voicevox) / [voicevox_engine](https://github.com/VOICEVOX/voicevox_engine) | Free anime-style Japanese presets with fine-grained pitch & mora timing control |
| **Expressive Japanese / VTuber Style** | [litagin02/Style-Bert-VITS2](https://github.com/litagin02/Style-Bert-VITS2) | High-control Japanese emotion styles (angry, whisper, happy, sad, tense) |
| **SOTA Multilingual / Dramatic** | [fishaudio/fish-speech](https://github.com/fishaudio/fish-speech) / [QwenAudio/CosyVoice](https://github.com/QwenAudio/CosyVoice) | Natural prosody, breathing, and emotional acting across scenes |
| **Lightweight Local / Whispered ASMR** | [shino369/japanese-tts-asmr](https://github.com/shino369/japanese-tts-asmr) | CPU-friendly local Japanese TTS, whispered/horror narration |

## Workflow

### 1. Prepare the Japanese Dialogue Script
Format lines with clear speaker IDs, emotions, and timing targets (in seconds) so each take fits its anime cut:
```json
[
  {
    "id": "line_01",
    "speaker": "protagonist",
    "emotion": "whisper_tense",
    "start_sec": 1.2,
    "jp_text": "もし俺が気を失ったら……すぐに起こしてくれ。",
    "reading_notes": "Pause slightly at ……; urgent tone on すぐに"
  }
]
```
**Japanese TTS Tips:**
- Use `、` for short breaths and `……` or `。` for dramatic pauses.
- Spell ambiguous kanji in hiragana/katakana if a TTS engine mispronounces a name or archaic word.
- Split long monologues into 1-sentence takes for consistent emotion and easier lip-sync.

### 2. Synthesize Speech

#### Option A: VOICEVOX Engine API (Local HTTP)
Start `voicevox_engine` (default `http://127.0.0.1:50021`), then synthesize per line:
```bash
# 1. Generate accent/intonation query
curl -s -X POST "http://127.0.0.1:50021/audio_query?speaker=3" \
  --get --data-urlencode "text=もし俺が気を失ったら、すぐに起こしてくれ。" > query.json

# 2. Optional: tweak speedScale / pitchScale / intonationScale in query.json
# 3. Synthesize WAV
curl -s -H "Content-Type: application/json" -X POST \
  -d @query.json "http://127.0.0.1:50021/synthesis?speaker=3" -o line_01.wav
```

#### Option B: GPT-SoVITS / Style-Bert-VITS2 / Fish Speech
1. Choose a 5–10s clean reference clip matching the target emotion (e.g., tense whisper vs. shouting).
2. Run batch inference over the JSON dialogue script to generate `line_01.wav`, `line_02.wav`, etc.
3. Generate 2–3 takes per critical emotional line and pick the most natural delivery.

### 3. Audio Mastering & Anime Mix (FFmpeg)
Normalize dialogue loudness and clean up harsh frequencies so voices sit cleanly over BGM/SFX:
```bash
# Clean high-pass + broadcast loudness normalization (-14 LUFS)
ffmpeg -i line_01.wav \
  -af "highpass=f=80,loudnorm=I=-14:TP=-1.5:LRA=9" \
  -ar 48000 -ac 2 line_01_master.wav
```

Optional subtle ambient/train-car reverb for atmospheric or horror scenes:
```bash
ffmpeg -i line_01_master.wav \
  -af "aecho=0.8:0.88:45:0.18" \
  line_01_atmos.wav
```

### 4. Place Lines on Timeline & Mux with Video
Use `adelay` + `amix` to place each dialogue line at its exact timestamp, optionally ducking background music:
```bash
ffmpeg -i final_smooth.mp4 -i line_01_master.wav -i bgm.wav \
  -filter_complex "\
    [1:a]adelay=1200|1200[v1]; \
    [2:a]volume=0.25[bg]; \
    [v1][bg]amix=inputs=2:duration=first:normalize=0[aout]" \
  -map 0:v -map "[aout]" -c:v copy -c:a aac -b:a 192k anime_voiced.mp4
```

## Quality Verification Checklist
- Confirm sample rate is `48000 Hz` across all clips to avoid sync drift.
- Check Japanese pronunciation of character names and rare kanji.
- Ensure dialogue peaks do not clip (`TP <= -1.0 dBTP`) and remain clearly audible above BGM/SFX.
