# Anime AI Production Skills

Kumpulan **Agent Skills (`SKILL.md`)** dan daftar **repositori open-source GitHub** untuk membangun pipeline produksi film pendek anime AI secara end-to-end:

1. **Alur & Prompt Video Anime (Gaya Studio MAPPA)** — Pengembangan premis menjadi alur adegan (*scene-by-scene*) dan prompt video anime bergaya *Jujutsu Kaisen × Dorohedoro*.
2. **Animasi Anime Smooth** — AI video generation, RIFE frame interpolation, dan anime upscaling.
3. **Pengisi Suara Jepang (Japanese Voiceover)** — Anime TTS, voice cloning, kontrol emosi, dan audio mastering.
4. **Subtitle Sinematik** — Transkripsi audio Jepang, terjemahan otomatis, styling `.ass`, dan burn-in untuk format landscape (16:9) maupun vertikal Reels/Shorts (9:16).

---

## Alur Pipeline

```mermaid
flowchart LR
    A["Premis Ide"] --> B["Alur & Prompt (MAPPA Style)"]
    B --> C["ComfyUI + Wan2.2 / Wan2.1"]
    C --> D["RIFE Interpolation + Real-ESRGAN"]
    D --> E["GPT-SoVITS / VOICEVOX / Style-Bert-VITS2"]
    E --> F["WhisperX / VideoCaptioner / VideoLingo"]
    F --> G["Final Anime Video (Smooth + JP Voice + Subtitles)"]
```

---

## Daftar Agent Skills (`SKILL.md`)

| Skill | Lokasi | Fungsi |
| :--- | :--- | :--- |
| **`anime-mappa-prompt-generator`** | [`skills/anime-mappa-prompt-generator/SKILL.md`](./skills/anime-mappa-prompt-generator/SKILL.md) | Mengembangkan ide singkat menjadi alur cerita (*scene-by-scene*) dan prompt video anime bergaya Studio MAPPA (*Jujutsu Kaisen × Dorohedoro*). |
| **`anime-smooth-pipeline`** | [`skills/anime-smooth-pipeline/SKILL.md`](./skills/anime-smooth-pipeline/SKILL.md) | Menghaluskan gerakan animasi anime (RIFE frame interpolation), upscaling line-art (Real-ESRGAN / Anime4K / video2x), dan encoding FFmpeg. |
| **`japanese-anime-voiceover`** | [`skills/japanese-anime-voiceover/SKILL.md`](./skills/japanese-anime-voiceover/SKILL.md) | Membuat dubbing/voiceover karakter anime berbahasa Jepang (GPT-SoVITS, VOICEVOX, Style-Bert-VITS2, Fish Speech, CosyVoice) + mastering `-14 LUFS`. |
| **`anime-subtitle-workflow`** | [`skills/anime-subtitle-workflow/SKILL.md`](./skills/anime-subtitle-workflow/SKILL.md) | Transkripsi audio Jepang (faster-whisper / whisperX), terjemahan ID/EN, template `.ass` sinematik (termasuk bilingual), dan hardsub/softsub FFmpeg. |

---

## Kumpulan Repositori Open-Source GitHub

### 1. Animasi Anime Smooth (Video Gen, Frame Interpolation & Upscaling)
- **[Comfy-Org/ComfyUI](https://github.com/Comfy-Org/ComfyUI)** — Workflow berbasis node untuk merangkai seluruh pipeline video AI & anime secara lokal.
- **[Wan-Video/Wan2.2](https://github.com/Wan-Video/Wan2.2)** & **[Wan-Video/Wan2.1](https://github.com/Wan-Video/Wan2.1)** — Model video generatif open-source (Text-to-Video & Image-to-Video).
- **[k4yt3x/video2x](https://github.com/k4yt3x/video2x)** — Framework all-in-one khusus anime upscaling dan frame interpolation.
- **[Fannovel16/ComfyUI-Frame-Interpolation](https://github.com/Fannovel16/ComfyUI-Frame-Interpolation)** & **[hzwer/Practical-RIFE](https://github.com/hzwer/Practical-RIFE)** — Implementasi RIFE untuk menghaluskan transisi frame anime.
- **[xinntao/Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN)** & **[bloc97/Anime4K](https://github.com/bloc97/Anime4K)** — Upscaler khusus anime agar line-art tetap tajam.

### 2. Pengisi Suara Jepang (Japanese Voiceover / Anime TTS)
- **[bilibili/GPT-SoVITS](https://github.com/bilibili/GPT-SoVITS)** — Voice cloning & TTS ekspresif untuk karakter anime (butuh sampel suara singkat 5 detik–1 menit).
- **[fishaudio/fish-speech](https://github.com/fishaudio/fish-speech)** — Model TTS open-source multibahasa yang natural untuk dialog bahasa Jepang.
- **[QwenAudio/CosyVoice](https://github.com/QwenAudio/CosyVoice)** — TTS multibahasa dengan kontrol emosi & intonasi.
- **[VOICEVOX/voicevox](https://github.com/VOICEVOX/voicevox)** — Software TTS Jepang gratis dengan banyak preset karakter bergaya anime.
- **[litagin02/Style-Bert-VITS2](https://github.com/litagin02/Style-Bert-VITS2)** — TTS Jepang populer di komunitas anime/VTuber dengan kontrol emosi detail.
- **[shino369/japanese-tts-asmr](https://github.com/shino369/japanese-tts-asmr)** — Agent Skill + CLI lokal untuk Japanese TTS (termasuk gaya bisikan/horor).

### 3. Subtitle (Transkripsi, Terjemahan & Styling)
- **[SYSTRAN/faster-whisper](https://github.com/SYSTRAN/faster-whisper)** — Transkripsi audio bahasa Jepang cepat dan akurat.
- **[m-bain/whisperX](https://github.com/m-bain/whisperX)** — Whisper dengan word-level timestamps agar subtitle sinkron presisi.
- **[WEIFENG2333/VideoCaptioner](https://github.com/WEIFENG2333/VideoCaptioner)** — Asisten subtitle berbasis LLM (transkripsi, pemenggalan kalimat, koreksi, terjemahan, & styling).
- **[Huanshere/VideoLingo](https://github.com/Huanshere/VideoLingo)** — Pemotongan kalimat, terjemahan, dan penyelarasan subtitle bergaya Netflix secara otomatis.
- **[jianchang512/pyvideotrans](https://github.com/jianchang512/pyvideotrans)** — Tool lengkap untuk terjemahan video, subtitle otomatis, dan dubbing.

---

## Cara Menggunakan Skills di Proyek

Salin folder `skills/` ke direktori `.agents/skills/` di proyek kamu:

```bash
git clone https://github.com/Starlumee/anime-ai-production-skills.git
mkdir -p /path/to/your-project/.agents/skills
cp -r anime-ai-production-skills/skills/* /path/to/your-project/.agents/skills/
```

Atau pasang secara global untuk semua proyek di `~/.gemini/config/skills/`:

```bash
mkdir -p ~/.gemini/config/skills
cp -r anime-ai-production-skills/skills/* ~/.gemini/config/skills/
```
