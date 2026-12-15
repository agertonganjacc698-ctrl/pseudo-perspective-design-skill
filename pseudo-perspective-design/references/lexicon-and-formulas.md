# Pseudo-Perspective Lexicon & Prompt Formulas

Use this reference when assembling prompts in Mode A or replacing flat keywords in Mode B. Pick **2–4 targeted triggers** per chosen mechanism instead of stuffing every word from a category.

---

## 1. Categorized Bilingual Trigger Bank (五大维度词库)

### A. Linear Extension & Vector Direction (线性延伸 · 方向词)
*Goal: Force AI to establish a vanishing point and directional flow rather than a flat front elevation.*

- **Directional Verbs (动态趋向动词)**: `stretching`, `leading to`, `converging`, `extending`, `flowing into`, `vanishing`
- **Geometric Structure Nouns (结构引导名词)**: `vanishing point`, `leading lines`, `perspective grid`, `tunnel vision`, `infinite corridor`, `converging lines`
- **Depth Adjectives (纵深形容词)**: `deep`, `endless`, `bottomless`, `strong perspective`, `deep depth`

### B. Atmospheric Perspective & Density Layering (空气透视 · 密度词)
*Goal: Apply Da Vinci's atmospheric density law — **near**: sharp texture, high contrast, dense detail; **far**: blurred texture, low contrast, sparse detail, and **faded/desaturated color (色彩越淡)**. Rule: **"Don't list background objects—describe the air."***

- **Light & Volumetric Cues (光影介质)**: `volumetric lighting`, `god rays`, `raytracing`, `shadows`, `dramatic shadows`
- **Atmospheric Medium (空气密度)**: `haze`, `mist`, `fog`, `layered fog`, `dust particles`, `atmospheric perspective`, `atmospheric depth`, `fading into white mist`
- **Optical Focus Layering (景深虚实)**: `depth of field`, `shallow depth of field`, `bokeh`, `blur`, `focus`, `foreground bokeh`, `soft bokeh`, `blurred foreground`, `selective focus`

### C. Forced Perspective & Extreme Scale (强制透视 · 尺度与机位词)
*Goal: Break AI's mundane 50mm "tourist snapshot" balance via extreme size collision ("巨物与微尘").*

- **Scale Adjectives (尺度极差词)**: `gigantic`, `colossal`, `massive`, `monolithic`, `mountain-sized`, `tiny`, `miniature`, `overwhelming scale`, `insane proportion`, `megalophobia`, `dramatic contrast`
- **Camera Elevation Angles (极端机位词)**: `extreme low angle`, `low angle`, `worm's-eye view`, `looking up`, `high angle`, `bird's-eye view`, `drone view`

### D. Optical Lens Codes (镜头代码 · 物理焦段插件)
*Goal: Override AI's default 35–50mm neutral perspective with distinct photographic physics.*

1. **Wide-Angle Tension (广角张力 · 14mm–24mm)**
   - *Effect*: Barrel distortion stretches foreground edges and pushes background deep away; `fisheye lens` adds extreme spherical-space distortion (`类似球形空间`).
   - *Best for*: Cyberpunk streets, grand palace interiors (`宏伟的宫殿内部`), monumental halls, giant creatures, kinetic pop-out action.
   - *Triggers*: `ultra-wide angle`, `wide angle`, `fisheye lens`, `14mm lens`, `16mm lens`, `GoPro footage`, `distorted perspective`.
   - *Combo tip*: Pair with `action shot` to make subjects feel like they are lunging out of the screen.

2. **Telephoto Compression (长焦压缩 · 85mm–200mm / 800mm)**
   - *Effect*: Intentionally eliminates near-big/far-small distortion, pulling distant mountains, buildings, or a giant sun right behind the subject like stacked paper cutouts.
   - *Best for*: Lonely silhouettes, giant-sun cityscapes (悬日), high-fashion editorial minimalism.
   - *Triggers*: `telephoto lens`, `200mm lens`, `800mm lens`, `compressed perspective`, `flattened image`.

3. **Tilt-Shift Miniature Faking (移轴微缩)**
   - *Effect*: Ultra-shallow horizontal focus band blurs top and bottom edges, tricking perception into viewing real scenes as miniature dioramas.
   - *Best for*: Overhead city views, harbors, crowds, whimsical architectural overviews.
   - *Triggers*: `tilt-shift`, `miniature faking`, `diorama`, `selective focus`.

4. **Macro Extreme Scale (微距镜头 · 极近景深)**
   - *Effect*: Exaggerates tiny foreground subjects into monumental close-ups while melting the background into razor-thin optical blur.
   - *Best for*: Insects, dew drops, micro-worlds, product textures with dramatic foreground-to-background falloff.
   - *Triggers*: `macro`, `macro lens`, `shallow depth of field`, `bokeh`.

### E. Light & Shadow Sculpting (光影雕刻 · 明暗切分空间)
*Goal: Separate foreground, midground, and background purely through luminance contrast.*

- **Chiaroscuro (明暗对照法 — Caravaggio / Rembrandt oil-painting technique)**: `chiaroscuro`, `high contrast`, `dramatic shadows`, `deep shadows` *(Dark backgrounds recede infinitely; lit subjects pop forward. **NEVER** use `uniform lighting`.)*
- **Backlighting & Silhouette (逆光剪影 — Lowest-Cost Layer Separation)**: `silhouette of [Subject] against a bright [Background]`, `backlighting`, `rim light` *(Strips interior detail so AI focuses 100% on distance separation.)*
- **Tyndall Effect (丁达尔效应 — Physicalized Leading Lines)**: `god rays`, `volumetric lighting`, `shafts of light`, `dusty atmosphere`, `sunbeams cutting through fog`

---

## 2. Battle-Tested Prompt Formulas (实战公式库)

### Formula 1: Infinite Extension (无限延伸流)
*Use for: Streets, corridors, tunnels, bridges, cyberpunk cities, sci-fi interiors.*
```text
[Subject] + [Linear guiding terms] + [Vanishing point description] + [Wide-angle lens & low angle]
```
**Reference Example**:
> `A futuristic cyberpunk street, stretching endlessly into the void, neon lines converging, leading towards a massive digital sunset, ultra-wide angle 14mm lens, low angle view.`

### Formula 2: Colossal Oppression (巨物压迫流)
*Use for: Fantasy epics, sci-fi megastructures, awe, megalophobia, heroic vulnerability.*
```text
[Tiny human/anchor subject] + [Colossal counterpart] + [Extreme upward / worm's-eye angle] + [Scale contrast terms]
```
**Reference Example**:
> `A tiny lone knight standing before a colossal, mountain-sized ancient dragon, extreme worm's-eye view, looking up, overwhelming scale, insane proportion, megalophobia.`

### Formula 3: Atmospheric Depth (空气纵深流)
*Use for: Forests, mountains, architecture in mist, mystery, suspense, serene depth. Works without relying on linear geometry by enforcing a **"sharp → blurred → vanished" (`清晰—模糊—消失`)** depth gradient.*
```text
[Blurred foreground occluder] + [Midground subject] + [Layered fog/atmosphere] + [Misty / bokeh background]
```
**Reference Example**:
> `Blurred fern leaves in foreground, a mysterious cabin in the woods, thick layered fog, atmospheric depth, fading into white mist, soft bokeh.`

### Formula 4: Telephoto Editorial Compression (长焦压缩高级感流)
*Use for: Giant sun/moon behind city or traveler, minimalist loneliness, stacked architectural layers.*
```text
[Subject / silhouette] + [Distant monumental backdrop pulled close] + [Telephoto focal length & compression] + [Rim light / minimal negative space]
```
**Reference Example**:
> `A lone silhouette of a traveler walking along a ridge against a gigantic glowing setting sun, telephoto 800mm lens, compressed perspective, layered hazy silhouettes, rim light, minimalism, negative space.`

### Formula 5: Tilt-Shift Diorama (移轴微缩奇观流)
*Use for: Playful toy-like cities, trains, harbors, architectural models.*
```text
[Real-world scene from elevated angle] + [Tilt-shift & miniature faking cues] + [Crisp sunlight & narrow focus band]
```
**Reference Example**:
> `A bustling coastal harbor with tiny fishing boats and colorful houses, high bird's-eye view, tilt-shift photography, miniature faking, diorama aesthetic, shallow focus band, crisp directional sunlight.`

### Formula 6: High-Contrast Silhouette Separation (逆光剪影极简分层流)
*Use for: Instant foreground-background pop with minimal prompt bloat.*
```text
Silhouette of [Subject] + against a bright [Background/Light source] + [Rim light] + [Atmospheric haze / god rays]
```
**Reference Example**:
> `Silhouette of a lone swordsman standing in a temple doorway against a bright misty courtyard, strong rim light, shafts of light cutting through dusty atmosphere, chiaroscuro, high contrast.`

---

## 3. Mechanism Compatibility Matrix (组合避冲表)

| Primary Mechanism | Best Compatible Amplifiers | Avoid Combining With |
| :--- | :--- | :--- |
| **Linear Extension** | `14mm–24mm` wide angle, Tyndall `god rays`, `low angle`, `16:9`/`21:9` | `telephoto`, `200mm`, `flattened image`, `1:1` |
| **Atmospheric Density** | `blurred foreground`, `volumetric lighting`, `silhouette + rim light`, `negative space` | Dense list of sharp background objects, `uniform lighting` |
| **Forced Scale Contrast** | `worm's-eye view`, `16mm` wide angle, `silhouette`, `9:16` vertical canvas | Eye-level `50mm` framing, balanced proportions, cluttered foreground |
| **Telephoto Compression** | `silhouette`, `rim light`, `layered haze`, `minimalism`, `negative space` | `14mm`, `fisheye`, `ultra-wide angle`, `distorted perspective` |
| **Tilt-Shift Miniature** | `high angle` / `bird's-eye view`, crisp directional light | `worm's-eye view`, `fisheye lens` |
