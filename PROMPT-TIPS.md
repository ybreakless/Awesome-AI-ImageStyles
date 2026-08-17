# 🧠 Prompt Engineering Tips

How to get the most out of every prompt in this repo — and build your own.

---

## 1. The Universal Formula

Every prompt here follows this structure:

```
[SUBJECT] + [MEDIUM/STYLE] + [DETAILS] + [LIGHTING & MOOD] + [QUALITY]
```

**Example breakdown:**

> "An oil painting of **a red fox in the snow**, **rich impasto brushstrokes**, **warm golden light**, **classical realism**, **highly detailed**"

| Part | Words used |
|---|---|
| Subject | a red fox in the snow |
| Medium/Style | oil painting |
| Details | rich impasto brushstrokes, classical realism |
| Lighting/Mood | warm golden light |
| Quality | highly detailed |

**Rule of thumb:** 20–60 words is the sweet spot. More words = more control, but too many = diluted results.

---

## 2. Mixing Styles

**Don't** just copy one style — **combine them** for unique looks:

- *"watercolor painting of [subject], cyberpunk neon colors"* → dreamy tech
- *"pixel art of [subject], impressionist color palette"* → retro Monet
- *"3D render of [subject], claymation texture, art deco style"* → glossy retro

Style prompts layer on top of each other. The first style word sets the medium; the rest refine it.

---

## 3. Camera & Lens Words (Photography Prompts)

Add real photography terms for more realistic results:

| Term | Effect |
|---|---|
| `85mm lens` | Flattering portrait compression |
| `wide angle lens` | Grand landscapes, distortion |
| `macro lens` | Extreme close-up detail |
| `shallow depth of field` | Blurred background, subject pops |
| `f/1.8 aperture` | Very creamy bokeh |
| `golden hour` | Warm, low-angle sunlight |
| `blue hour` | Cool twilight tones |
| `long exposure` | Silky water / light trails |

---

## 4. Negative Prompts (Stable Diffusion & Midjourney v6+)

Tell the model what you **don't** want:

```
[your prompt], --no blurry, low quality, watermark, text, deformed hands
```

Common negatives:

- `blurry, out of focus` — fix soft images
- `watermark, signature, text` — remove branding artifacts
- `deformed hands, extra fingers, bad anatomy` — fix body issues
- `low quality, jpeg artifacts, noise` — general cleanup
- `oversaturated, cartoon` — when you want realism

---

## 5. Quality Boosters (append to any prompt)

```
highly detailed, ultra detailed, 8k, masterpiece, sharp focus, intricate details
```

> ⚠️ **Caveat:** "8k" doesn't actually increase resolution — it just nudges the model toward more detail. The real resolution is set by the tool's settings.

---

## 6. Aspect Ratios per Platform

| Platform | Syntax | Use for |
|---|---|---|
| **Midjourney** | `--ar 16:9` | Wide cinematic |
| | `--ar 9:16` | Phone wallpapers, portraits |
| | `--ar 1:1` | Square, social posts |
| **DALL·E 3** | Mention in words: *"wide 16:9 composition"* | Add to the prompt text |
| **Stable Diffusion** | Set in the UI (width × height) | 512×512, 768×512, etc. |
| **Leonardo / Firefly** | Aspect ratio dropdown | Pick in settings |

---

## 7. Style Weights (Midjourney)

| Parameter | Effect |
|---|---|
| `--stylize 0` | Literal, follows prompt exactly |
| `--stylize 100` | Default balance |
| `--stylize 1000` | Very artistic, less literal |
| `--chaos 50` | More variety between images |
| `--seed 1234` | Same seed = more consistent characters |

---

## 8. Fixing Common Problems

| Problem | Fix |
|---|---|
| Too many fingers / bad hands | Add `--no deformed hands, extra fingers` |
| Text looks garbled | Say "no text" or keep text out of prompts |
| Subject looks wrong | Put the subject **first** in the prompt |
| Too busy / chaotic | Remove detail words, lower `--stylize` |
| Not realistic enough | Add `photo of`, lens words, `ultra realistic` |
| Character keeps changing | Same `--seed`, reuse the same base prompt |

---

## 9. Character Consistency Hack

When you need the **same character** across images:

1. Start with: `[name]: [full description], [art style], --seed 1234`
2. Keep the **seed** and the **character description** identical
3. Change only the scene/pose words each time

This works best in Midjourney (v6+) and Leonardo. For Stable Diffusion, train a LoRA instead.

---

## 10. One-Click Personalization

Take any prompt and drop in your own subject by editing only the first bracket:

```
An oil painting of [MY SUBJECT HERE], rich impasto brushstrokes, warm golden light, classical realism, highly detailed
```

Works for **any** prompt in this repo. That's the whole point — happy generating! 🎨

---

⬅️ [Back to README](README.md)
