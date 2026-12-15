# Flatness Diagnostics, Pitfalls & Before/After Rewrites

Use this reference in Mode B to diagnose why an AI image or prompt looks flat, cramped, or amateurish, and apply targeted fixes.

---

## 1. Six Root Causes of Flat AI Images (平面化病灶诊断表)

| Symptom (画面问题) | Root Cause in Prompt (提示词病因) | Exact Fix (修正策略) |
| :--- | :--- | :--- |
| **像平面立面图 / 贴纸拼接** | Static positional phrasing (`on both sides`, `in front`, `in back`) with no convergence vectors. | Inject directional verbs (`stretching`, `converging`, `leading towards`) + `vanishing point` + `wide angle`. |
| **背景杂乱糊成一块平面** | Listing too many concrete background objects (`trees, bushes, grass, rocks, mountains`). | Delete excess nouns; describe the **air/medium** (`layered fog`, `haze`, `atmospheric depth`, `misty background`) + `foreground bokeh`. |
| **像普通游客照 / 证件照** | Default `35–50mm` eye-level framing with balanced subject/object ratios (e.g., person 1/3, building 2/3). | Force extreme scale polarity (`tiny silhouette` vs. `gigantic monolithic`) + `extreme low angle` / `worm's-eye view`. |
| **画面发灰、没有立体浮凸感** | `uniform lighting`, `even lighting`, or unspecified lighting. | Delete uniform light; add `chiaroscuro`, `high contrast`, `dramatic shadows`, or `silhouette + rim light`. |
| **透视施展不开、拥挤窒息** | Too many competing elements + no breathing room. | Prune secondary subjects and add `minimalism` or `negative space` to leave depth runway. |
| **空间逻辑被强行压扁或装饰化** | Wrong aspect ratio (`1:1`) or Midjourney `--s` set too high (e.g., `--s 1000`). | Switch to `16:9`/`21:9` (horizontal depth) or `9:16` (vertical scale); lower Midjourney `--s` to `100–250`. |

---

## 2. Parameter & Canvas Guardrails (画幅与参数规范)

### Aspect Ratio (`--ar`) Selection
- **`1:1` (Avoid for strong perspective)**: Most constrained canvas; hardest for AI to stretch vanishing points or convey monumental drop. Only keep if user explicitly requires a square deliverable—and compensate with strong `chiaroscuro` + `foreground bokeh` + `negative space`.
- **`16:9` / `21:9` (or wider)**: Best for cinematic horizontal extension, wide-angle streets/corridors, layered atmospheric landscapes, and telephoto panoramas.
- **`9:16`**: Best for vertical scale oppression (`worm's-eye view`, towering skyscrapers, megalophobia, giant creatures, falling/soaring depth).

### Stylize Parameter (`--s`, Midjourney)
- **Trap (`--s 750–1000`)**: Pushes the model toward ornate, illustrative, decorative patterns that often ignore physical depth and flatten spatial planes.
- **Target (`--s 100–250`)**: Preserves believable optical geometry, natural atmospheric falloff, and grounded physical space.

---

## 3. Canonical Before → After Rewrites (核心改造对照)

### Case 1: Flat Elevation → Linear Extension (街道纵深改造)
- **Before (Flat)**:
  `A street, buildings on both sides, blue sky.`
  - *Diagnosis*: Static object list; AI renders a flat architectural elevation with no depth vector.
- **After (Canonical Pseudo-Perspective)**:
  `A street stretching into the infinite horizon, buildings on both sides, converging lines, leading towards a distant point, strong perspective, wide angle, deep depth.`
  - *Recommended params*: `--ar 16:9 --s 150`
  - *Why it works*: `stretching`, `converging lines`, and `leading towards a distant point` force a clear vanishing point; `wide angle` and `16:9` open horizontal runway.

### Case 2: Cluttered Collage → Atmospheric Depth (森林层次改造)
- **Before (Flat)**:
  `A forest with many trees, bushes, grass, rocks, mountains in the back.`
  - *Diagnosis*: Overstuffed object list leaves no room for contrast decay; AI packs everything onto one visual plane.
- **After (Canonical Pseudo-Perspective)**:
  `A forest, layered fog, volumetric lighting, atmospheric depth, foreground bokeh, misty background.`
  - *Optional enhancer / params*: Add a concrete foreground occluder (e.g., `blurred foliage in foreground`) if needed; `--ar 16:9 --s 150`.
  - *Why it works*: Replaces cluttered nouns with air density and focal separation (sharp midground vs. blurred foreground and mist-faded background).

### Case 3: Tourist Snapshot → Forced Scale Contrast (巨物压迫改造)
- **Before (Flat)**:
  `A man standing in front of a tall building.`
  - *Diagnosis*: Triggers default 50mm eye-level tourist photo ratio (1/3 human, 2/3 building).
- **After (Canonical Pseudo-Perspective)**:
  `A tiny silhouette of a man looking up at a gigantic monolithic skyscraper, extreme low angle, worm's-eye view, overwhelming scale, dramatic contrast.`
  - *Optional enhancer / params*: Add `rim light` for stronger silhouette pop; `--ar 9:16 --s 150`.
  - *Why it works*: Extreme scale polarity (`tiny silhouette` vs. `gigantic monolithic`) + `worm's-eye view` + `9:16` vertical drop manufactures visceral megalophobia.

### Case 4: Generic Portrait / Subject → Chiaroscuro + Rim Light Separation (光影雕刻改造)
- **Before (Flat)**:
  `A woman in a coat standing in a hallway, uniform lighting, clear details.`
  - *Diagnosis*: `uniform lighting` kills figure-ground separation and collapses hallway depth.
- **After (Pseudo-Perspective)**:
  `A woman in a dark coat standing in a dimly lit infinite corridor, dramatic chiaroscuro lighting, bright rim light from behind, shafts of light through dusty atmosphere, deep shadows, shallow depth of field --ar 21:9 --s 150`
  - *Why it works*: Dark receding background + bright rim light pops the figure off the plane; light shafts act as physical leading lines.
