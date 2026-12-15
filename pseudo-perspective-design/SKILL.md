---
name: pseudo-perspective-design
description: >-
  Translate visual and spatial design intent into high-depth AI image-generation
  prompts using "pseudo-perspective" (伪透视) triggers across direction,
  atmospheric density, extreme scale, optical lens physics, and light sculpting.
  Use when crafting or revising prompts for Midjourney, Flux, Stable Diffusion,
  Nano Banana, or other image generators—especially when the user wants cinema-
  grade depth, epic scale/megalophobia, atmospheric layering, telephoto
  compression, tilt-shift miniature look, or complains that AI images look flat,
  sticker-like, cramped, or like "tourist snapshots" (画面太平、缺乏纵深、像贴图、
  游客照、没有空间感/电影感/压迫感). Also use when translating vague visual
  design intent into structured camera, lighting, composition, and aspect-ratio
  instructions. Not for 3D CAD/Blender modeling or technical UI wireframing.
---

# Pseudo-Perspective Design (AI 空间设计意图转译协议)

## Core Mental Model: Why AI Misreads Spatial Intent

Image-generation models do **not** compute 3D geometry—they act as **"blind painters" (盲人画师)** imitating statistical 2D pixel arrangements learned from photography and cinema.

- **Role mindset shift (从“写词人”升级为“空间架构师 + 导演”)**: Do not act like a word-writer pasting pretty stickers onto a 2D canvas. Act like an **architect** building spatial depth and a **director** staging the camera, treating the image as a window into a deep 3D world.
- **Why literal spatial descriptions fail**: Writing static positions (`flower in foreground, mountain in background`) or leaving default framing (`~35–50mm` eye-level, uniform light) yields flat, sticker-like collages or mundane "ID-photo / tourist-snapshot" proportions.
- **How to translate design intent**: Convert the user's emotional or aesthetic goal into **perceptual depth proxies ("pseudo-perspective" / 伪透视)** built on three pillars plus two optical-physical amplifiers:
  1. **Direction (线性延伸)** — Converging vectors and vanishing points reshape the horizon.
  2. **Density (空气透视)** — Air has density: nearer objects show crisp texture, high contrast, and dense detail; farther objects grow blurred, lower in contrast, and **faded/desaturated in color (色彩越淡)** (**"don't pile up background objects—write the air"**).
  3. **Scale (强制透视)** — Extreme contrast between tiny and colossal elements shatters mundane 50mm proportions.
  4. **Optics (镜头代码)** — Explicit focal lengths override AI's flat default lens (`14–24mm` stretch vs. `85–800mm` compression vs. `macro` close-up scale vs. `tilt-shift` miniature).
  5. **Light Sculpting (光影雕刻)** — Luminance contrast, rim-lit silhouettes, and Tyndall light shafts physically carve foreground, midground, and background.

---

## Step 1: Decode Design Intent (设计意图 → 空间策略路由)

Never dump perspective buzzwords blindly. First infer the **dominant emotional/visual intent** from the user's request, then lock in **1 Primary Mechanism** and at most **1–2 Compatible Amplifiers**:

| User Design Intent / Feeling (设计意图) | Primary Spatial Mechanism | Lens & Angle | Light Sculpting | Ideal Aspect Ratio |
| :--- | :--- | :--- | :--- | :--- |
| **电影纵深 / 走廊穿越 / 宏大街道** | Linear Extension (线性延伸) | `14mm–24mm`, `ultra-wide angle`, `low angle` | Volumetric / neon reflections / Tyndall shafts | `16:9` or `21:9` |
| **史诗压迫 / 巨物恐惧 / 敬畏感** | Forced Scale Contrast (巨物与微尘) | `extreme low angle`, `worm's-eye view`, `16mm` | Backlit silhouette + rim light / dramatic shadows | `9:16` (vertical drop) or `21:9` |
| **神秘悬疑 / 森林层次 / 呼吸感** | Atmospheric Density (不写环境写空气) | `shallow depth of field`, `foreground bokeh` | `volumetric lighting`, `god rays`, `layered fog` | `16:9` or `3:2` |
| **高级杂志感 / 孤独极简 / 悬日压迫** | Telephoto Compression (主动消除近大远小) | `telephoto lens`, `200mm` / `800mm`, `compressed perspective` | `silhouette against bright background`, `rim light` | `16:9` or `4:5` |
| **微缩模型 / 上帝视角 / 玩具精致感** | Tilt-Shift Optics (移轴虚化骗局) | `tilt-shift`, `high angle` / `bird's-eye view`, `miniature faking` | Crisp directional sun + selective focus band | `16:9` or `3:2` |
| **冲出屏幕 / 极限运动 / 速度张力** | Wide-Angle Barrel Distortion + Action | `fisheye lens` / `GoPro footage`, `14mm`, `action shot` | High-contrast chiaroscuro, dynamic rim light | `16:9` or `9:16` |
| **人物/主体突出 / 戏剧化立体感** | Light Sculpting (明暗切分空间) | Moderate depth of field (`bokeh`) | `chiaroscuro`, `high contrast`, `dramatic shadows` | Match subject framing |

> **Ambiguity rule**: If the user only names a subject (e.g., "画一个赛博朋克街道" or "画一个孤独的旅人") without specifying mood, default to the strongest cinematic fit for that subject—or briefly offer 2 contrasting spatial interpretations (e.g., *14mm wide-angle deep stretch* vs. *200mm telephoto compressed giant sun*).

---

## Step 2: Execute by Mode

### Mode A: Draft Prompts from Design Intent
1. **Extract Core Subject & Story** (keep the subject count lean so depth has runway).
2. **Select Formula & Tokens** using [lexicon-and-formulas.md](./references/lexicon-and-formulas.md):
   - **Infinite Extension (无限延伸流)**: `[Subject] + [Linear guiding terms] + [Vanishing point] + [Wide-angle lens]`
   - **Colossal Oppression (巨物压迫流)**: `[Tiny subject] + [Colossal counterpart] + [Worm's-eye / upward angle] + [Scale contrast terms]`
   - **Atmospheric Depth (空气纵深流)**: `[Blurred foreground occluder] + [Midground subject] + [Layered fog/atmosphere] + [Misty/bokeh background]`
   - *(See reference file for Telephoto Compression, Tilt-Shift Diorama, and Silhouette Separation formulas.)*
3. **Replace Object Clutter with Medium & Space**: Instead of listing 5 background objects, specify air density (`haze`, `mist`, `dust particles`), foreground framing (`blurred foreground`), and breathing room (`negative space`).
4. **Attach Framing & Generator Parameters**:
   - Aspect ratio (`--ar` / canvas ratio): Avoid `1:1` for strong perspective; use `16:9`/`21:9` for horizontal depth and `9:16` for vertical scale oppression.
   - Midjourney stylize (`--s`): Recommend `--s 100` to `--s 250` when realistic spatial physics is critical (avoid `--s 1000`, which flattens space into decorative illustration).

### Mode B: Diagnose & Upgrade a Flat Prompt (or Flat Output)
When the user supplies an existing prompt or complains an image looks flat, audit it against [diagnostics-and-rewrites.md](./references/diagnostics-and-rewrites.md):
1. **Identify Flatness Killers** (static positional phrasing, cluttered object list, default 50mm balance, `uniform lighting`, cramped `1:1` ratio, excessive `--s`).
2. **Rewrite Incrementally**: Preserve the user's original subject and theme while swapping static nouns for vector verbs, background clutter for atmospheric layers, balanced sizing for extreme scale contrast, and flat light for chiaroscuro/rim light.
3. **Explain the Delta**: Briefly state what made the original flat and which spatial lever fixes it.

---

## Step 3: Pre-Delivery Verification (Physical Consistency Gate)

Before outputting the final prompt, verify every item below:

- [ ] **No Optical Contradictions**: Never combine wide-angle stretch (`14mm`, `fisheye`, `deep perspective`) with telephoto flattening (`200mm`, `telephoto`, `flattened image`) in the same prompt.
- [ ] **No Lighting Contradictions**: Never include `uniform lighting`, `even lighting`, or `flat lighting` when asking for 3D depth; use `chiaroscuro`, `dramatic shadows`, `rim light`, or `volumetric lighting`.
- [ ] **No Balanced "Tourist Snapshot" Proportions**: If the intent is grandeur or epic scale, explicitly contrast a tiny anchor (`tiny silhouette`, `miniature`) against a colossal structure (`gigantic`, `monolithic`, `overwhelming scale`).
- [ ] **Breathing Room Preserved**: Background objects are pruned so `negative space`, `layered fog`, or `vanishing point` has visual runway.
- [ ] **Canvas Matches Depth Axis**: Aspect ratio supports the direction of perspective (`16:9`/`21:9` horizontal, `9:16` vertical; never `1:1` unless explicitly requested).
- [ ] **Intent Alignment**: Every added technical token serves the user's *design intent* rather than bloating the prompt with redundant synonyms.

---

## Output Contract

Structure responses concisely so both the user and downstream image generators can act immediately:

1. **设计意图解码 (Spatial Strategy)**: 1–2 sentences naming the chosen spatial mechanism, lens, lighting, and why it matches the user's desired mood.
2. **可直接使用的英文提示词 (Prompt)**: Clean, natural, comma-separated English prompt ready to paste (append `--ar` and `--s` if Midjourney or parameter-aware tools are used; otherwise list recommended aspect ratio separately).
3. **关键转译说明 (Intent → Cue Mapping)**: 3–4 short bullets mapping *what visual effect is wanted → which tokens trigger it*, so the user can iteratively tweak direction, density, scale, or lens with precision.

---

## References (Progressive Disclosure)

- Full categorized bilingual keyword bank, all 6 reusable prompt formulas, and mechanism compatibility matrix: [references/lexicon-and-formulas.md](./references/lexicon-and-formulas.md)
- Flatness diagnostic checklist, pitfall fixes (`--ar`, `--s`, clutter), and before/after rewrite examples: [references/diagnostics-and-rewrites.md](./references/diagnostics-and-rewrites.md)
