---
name: anime-smooth-pipeline
description: Smooth and enhance anime animations using open-source GitHub tools for AI video generation (ComfyUI, Wan2.2/Wan2.1), RIFE frame interpolation (video2x, Practical-RIFE, ComfyUI-Frame-Interpolation), anime upscaling (Real-ESRGAN, Anime4K), and FFmpeg post-processing. Use when the user wants to make anime video motion smoother, interpolate FPS (e.g. 12/24fps to 48/60fps), upscale anime footage, or build a smooth AI anime generation workflow.
---

# Anime Smooth Animation Pipeline

Guide and execute end-to-end anime video smoothing, frame interpolation, upscaling, and clean encoding using proven open-source GitHub tools.

## Recommended Open-Source Stack (GitHub)

| Stage | Primary Tool | Alternatives |
| :--- | :--- | :--- |
| **AI Video Generation** | [Comfy-Org/ComfyUI](https://github.com/Comfy-Org/ComfyUI) + [Wan-Video/Wan2.2](https://github.com/Wan-Video/Wan2.2) | [Wan-Video/Wan2.1](https://github.com/Wan-Video/Wan2.1) |
| **Frame Interpolation (Smooth Motion)** | [k4yt3x/video2x](https://github.com/k4yt3x/video2x) (RIFE) | [hzwer/Practical-RIFE](https://github.com/hzwer/Practical-RIFE), [Fannovel16/ComfyUI-Frame-Interpolation](https://github.com/Fannovel16/ComfyUI-Frame-Interpolation) |
| **Anime Upscaling & Line-Art Sharpness** | [xinntao/Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN) (`realesr-animevideov3`) | [bloc97/Anime4K](https://github.com/bloc97/Anime4K), [k4yt3x/video2x](https://github.com/k4yt3x/video2x) |
| **Fallback / Post-Processing & Encoding** | `ffmpeg` (`minterpolate`, `hqdn3d`, `libx264`/`libx265`) | — |

## Workflow

### 1. Inspect Input Video
Always inspect resolution, frame rate, codec, and pixel format before processing:
```bash
ffprobe -v error -select_streams v:0 \
  -show_entries stream=width,height,r_frame_rate,nb_frames,pix_fmt,codec_name \
  -of default=noprint_wrappers=1 input.mp4
```

### 2. Choose the Right Smoothing Strategy
- **Preserve anime aesthetics:** Traditional anime is animated on 2s/3s (8–12 unique drawings/sec inside a 24fps container). Blindly interpolating to 60fps can cause warping on fast cuts unless scene-change detection is enabled.
- **For AI-generated anime clips (Wan2.2 / ComfyUI):**
  - Generate at 16–24fps, then run **RIFE v4.x** (`2x` multiplier) with scene-change detection enabled (`--sc` or ComfyUI `RIFE VFI` with `clear_cache_after_n_frames` and scene threshold `0.15–0.25`).
- **For existing anime footage:**
  - Use `video2x` or `Practical-RIFE` with scene detection so hard cuts are never blended together.

### 3. Execute Frame Interpolation & Upscaling

#### Option A: `video2x` (All-in-One CLI — Recommended on GPU)
```bash
# Interpolate 2x with RIFE + upscale with Real-ESRGAN anime model
video2x -i input.mp4 -o output_smooth.mp4 -p rife --rife-multiplier 2
```

#### Option B: `Practical-RIFE` (Python CLI)
```bash
git clone https://github.com/hzwer/Practical-RIFE.git
cd Practical-RIFE && pip install -r requirements.txt
python3 inference_video.py --exp=1 --video=input.mp4 --output=output_smooth.mp4
```
*(Use `--exp=1` for 2x FPS, `--exp=2` for 4x FPS.)*

#### Option C: `Real-ESRGAN` Anime Upscaling
```bash
python inference_realesrgan_video.py -i output_smooth.mp4 \
  -n realesr-animevideov3 -s 2 -o output_upscaled/
```

#### Option D: `ComfyUI` Node Pipeline
1. Load keyframe image(s) → `Wan2.2` / `Wan2.1` Image-to-Video sampler.
2. Connect output frames to `RIFE VFI` node (`ComfyUI-Frame-Interpolation`) with `multiplier=2` and `fast_mode=True`.
3. Optionally pass through `Upscale Image (using Model)` with `RealESRGAN_x2plus` or `realesr-animevideov3`.
4. Export via `VHS_VideoCombine` at `crf=16–18`.

#### Option E: CPU-Only FFmpeg Fallback (No GPU Available)
When no GPU is present, use FFmpeg optical-flow interpolation with scene-change protection:
```bash
ffmpeg -i input.mp4 \
  -vf "minterpolate=fps=48:mi_mode=mci:mc_mode=aobmc:me_mode=bidir:vsbmc=1:scd=fdiff" \
  -c:v libx264 -crf 17 -preset slow -pix_fmt yuv420p -c:a copy output_smooth.mp4
```

### 4. Final Anime-Safe Export
Encode with high quality to avoid line-art ringing and dark-scene banding (especially important for horror/night anime):
```bash
ffmpeg -i output_smooth.mp4 \
  -c:v libx264 -profile:v high -crf 16 -preset slow \
  -pix_fmt yuv420p -movflags +faststart \
  -c:a aac -b:a 192k final_smooth.mp4
```

## Quality Verification Checklist
- Verify output FPS and duration match expectations via `ffprobe`.
- Check hard scene cuts for ghosting/blending artifacts (adjust scene-change threshold if present).
- Verify audio stays in sync with the interpolated video stream.
