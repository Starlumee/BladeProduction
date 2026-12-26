---
name: anime-mappa-prompt-generator
description: Generate anime story flows (alur & kembangan) and cinematic AI video prompts in Studio MAPPA style (blending Jujutsu Kaisen's dynamic sakuga cinematography with Dorohedoro's gritty, painterly dark-urban textures). Strictly focused on expanding the user's premise into scene-by-scene beats and ready-to-use video prompts (compatible with Wan2.2/Wan2.1, Veo, Kling, Runway, Sora). Use when the user wants to develop an anime concept into a storyline and generate MAPPA-style anime video prompts.
---

# Anime MAPPA Prompt Generator (Jujutsu Kaisen × Dorohedoro)

Expand short user premises into tight, cinematic anime story flows (**Alur & Kembangan**) and production-ready AI video prompts in **Studio MAPPA** style.

## Strict Scope Rule

- **ONLY generate story flow/expansion (*alur & kembangan*) and anime video prompts** based on what the user says.
- Do **not** generate unrelated code, tutorials, or extra assets unless explicitly requested.
- Keep responses focused, punchy, and immediately usable in AI video generators (such as **Wan2.2 / Wan2.1**, **Veo**, **Kling**, **Runway**, or **Sora**).

## Visual Style DNA (Studio MAPPA)

Blend two signature MAPPA aesthetics into every prompt:

1. **Jujutsu Kaisen (Action & Cinematography)**
   - Sharp, modern 2D anime linework with expressive, intense character acting.
   - Fluid *sakuga*-style motion, high-speed choreography, smear frames, and brief black-and-white impact frames.
   - Aggressive camera work: dynamic 3D-like tracking shots, whip pans, extreme low-angle/high-angle perspectives, Dutch angles, and subtle handheld camera shake.
   - High-contrast lighting with glowing energy VFX, rim lights, lens flares, and subtle chromatic aberration.

2. **Dorohedoro (Texture & Atmosphere)**
   - Gritty, tactile, painterly backgrounds with distressed concrete, grime, rust, peeling paint, and cluttered urban alleys.
   - Heavy shadows, volumetric smoke, floating dust/ash, damp surfaces, and dark surrealist mood.
   - Muted, raw color palettes (charcoal, rust, sickly greens, dirty ochre) violently contrasted by vivid accent lights or glowing energy.

## Workflow

### 1. Parse the User's Input
Extract the core premise, character(s), setting, mood, and any constraints (aspect ratio, target tool, duration, or number of scenes) from what the user says.
- **Default aspect ratio:** `9:16` vertical (Reels / TikTok / Shorts), unless the user specifies `16:9` or another ratio.
- **Default scene count:** `3–6` tightly paced scenes (~4–6 seconds per clip) with a clear hook, escalation, and climax/cliffhanger.

### 2. Define Consistency Anchors
Before writing individual prompts, lock in brief visual anchors so all scenes stay consistent:
- **Character Anchor:** concise physical traits, hair, outfit, and expression (reused verbatim across scenes).
- **World & Palette Anchor:** lighting condition, weather/atmosphere, and color grading.

### 3. Output Format

Always present the output in two clean sections:

#### Section A: Alur & Kembangan (Story Flow)
Write a concise scene-by-scene breakdown in the user's language (e.g., Indonesian) covering:
- **Premis & Atmosfer**: 1–2 sentences summarizing the expanded vibe.
- **Scene 1 .. N**: Beat title, timing (e.g., `0–5s`), what happens visually, and transition/pacing cue.

#### Section B: Video Prompts (Per Scene)
Write each scene's prompt in **English** (for maximum AI video model accuracy) using this structure:

```text
[Style Anchor] + [Subject & Action] + [Environment & Texture] + [Camera & Motion] + [Lighting, Color & VFX] + [Technical Specs]
```

Include a short **Negative Prompt** at the end for models that support it (e.g., ComfyUI + Wan2.2/Wan2.1).

## Prompt Building Blocks (Reusable Keywords)

| Category | MAPPA (JJK × Dorohedoro) Keywords |
| :--- | :--- |
| **Style Anchor** | `Studio MAPPA anime style, blend of Jujutsu Kaisen sharp linework and Dorohedoro gritty painterly background, dark urban fantasy anime, high-budget sakuga animation` |
| **Texture & Environment** | `grimy wet asphalt, weathered concrete walls, volumetric smoke, drifting ash and dust particles, cluttered neon-lit back alley, distressed painterly textures, heavy ink shadows` |
| **Camera & Motion** | `dynamic low-angle tracking shot, fast whip pan, dramatic Dutch angle, handheld camera shake on impact, fluid sakuga movement, dramatic cloth and hair physics, push-in close-up` |
| **Lighting & VFX** | `harsh rim lighting, deep noir shadows, glowing cursed energy aura, crackling electric sparks, subtle chromatic aberration, high contrast cinematic color grading` |
| **Technical Specs** | `9:16 vertical frame, 24fps anime cinema look, crisp 2D linework, rich depth of field` |
| **Negative Prompt** | `3D plastic render, overly glossy, chibi, cute pastel, flat static shot, blurry linework, deformed anatomy, watermark, text overlay` |

## Quality Checklist

- Every scene directly expands the user's stated idea without drifting off-topic.
- Character appearance and environment cues remain consistent across all scenes.
- Motion and camera verbs are concrete and filmable by AI video models (avoid abstract non-visual prose).
- Pacing fits short-form vertical anime Reels (strong visual hook in Scene 1, escalating tension, memorable final beat).
