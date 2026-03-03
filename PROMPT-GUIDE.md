# 📝 Prompt Engineering Guide
## Master the Art of AI Image Prompts

---

## PART 1: PROMPT ANATOMY

### The Perfect Prompt Structure

```
[Subject] + [Action/Context] + [Environment] + [Lighting] + [Style] + [Mood] + [Parameters]

Example:
Elegant woman portrait, reading book, modern library, warm window light, editorial photography, peaceful, --ar 4:5 --v 6 --s 300 --q 2
```

---

## PART 2: SUBJECT DEFINITION

### Starting Your Prompt

| Element | Examples | Importance |
|--------|----------|------------|
| Main Subject | woman, robot, dragon, building | Required |
| Subject Type | portrait, full body, close-up | High |
| Key Features | detailed armor, glowing eyes | Medium |
| Quantity | group of, crowd, single | Medium |

### Subject Examples
```
✅ "elegant woman" (clear)
✅ "medieval knight in polished armor" (detailed)
✅ "three friends laughing at outdoor cafe" (specific)
❌ "someone" (too vague)
❌ "thing" (bad)
```

---

## PART 3: CONTEXT & ENVIRONMENT

### Setting the Scene

| Environment | Keywords | Best For |
|-------------|----------|----------|
| Indoor | studio, library, room | Portraits, products |
| Outdoor | forest, beach, city | Nature, lifestyle |
| Fantasy | castle, dimension, realm | Creative |
| Sci-Fi | space station, future | Futuristic |

### Environment Examples
```
✅ "in a cozy coffee shop with warm lighting"
✅ "standing atop snowy mountain peak"
✅ "floating in zero gravity space station"
✅ "hidden within ancient enchanted forest"
```

---

## PART 4: LIGHTING

### Lighting Keywords

| Type | Keywords | Effect |
|------|----------|--------|
| Natural | golden hour, soft light, window light | Warm, realistic |
| Studio | studio lighting, professional, softbox | Clean, commercial |
| Dramatic | rim lighting, spotlight, shadows | Cinematic, moody |
| Neon | neon lights, colorful, RGB | Cyberpunk, modern |
| Golden | golden hour, sunset, warm | Romantic, dreamy |

### Lighting Examples
```
✅ "soft natural window light from the left"
✅ "dramatic rim lighting creating silhouette"
✅ "cinematic lighting with strong shadows"
✅ "bright studio lighting like product photography"
```

---

## PART 5: ART STYLE

### Style References

| Style | Keywords | Use For |
|-------|----------|---------|
| Photography | editorial, portrait, documentary | Realistic |
| Illustration | digital painting, vector, comic | Creative |
| Art Movement | impressionism, art deco, pop art | Artistic |
| 3D | 3D render, octane, Pixar | Modern |
| Film | cinema, movie still, cinematic | Cinematic |

### Style Combinations
```
✅ "cinematic photography, film noir style"
✅ "digital painting in surrealist style"
✅ "3D render in pixar animation style"
✅ "vintage poster in art deco style"
```

---

## PART 6: MOOD & ATMOSPHERE

### Mood Keywords

| Mood | Keywords |
|------|----------|
| Peaceful | calm, serene, tranquil |
| Dramatic | intense, powerful, dynamic |
| Romantic | intimate, soft, loving |
| Mysterious | dark, mysterious, hidden |
| Joyful | bright, happy, energetic |
| Melancholic | sad, reflective, moody |

---

## PART 7: PARAMETERS

### Midjourney Parameters

| Parameter | Function | Example |
|-----------|----------|---------|
| --ar | Aspect ratio | --ar 16:9 |
| --v | Version | --v 6 |
| --s | Stylize | --s 400 |
| --q | Quality | --q 2 |
| --no | Negative | --no text |
| --iw | Image weight | --iw 0.5 |
| --seed | Random seed | --seed 12345 |
| --repeat | Multiple runs | --repeat 3 |

### Aspect Ratio Guide

| Ratio | Use Case |
|-------|----------|
| 1:1 | Instagram, products |
| 4:5 | Portraits, social |
| 3:2 | Photography |
| 16:9 | Landscapes, banners |
| 9:16 | Stories, mobile |
| 2:3 | Posters, prints |

---

## PART 8: ADVANCED TECHNIQUES

### Weighting

```
# Using :: for weight
red::2 rose::1 flower  (emphasizes red)

# Using --iw
[image] prompt --iw 0.8  (image weight)

# Using ()
(prompt) - 1.1x weight
((prompt)) - 1.21x weight
```

### Negative Prompting

```
# Midjourney --no
--no text, watermark, blurry

# What to avoid
❌ Poor lighting
❌ Distorted hands
❌ Extra fingers
❌ Blurry
❌ Low quality
❌ Watermark
❌ Text
```

### Prompt Blending

```
# Image prompts
[image1]::0.5 [image2]::0.5 prompt

# Style mixing
photo of [subject], in style of [artist]::0.3 + [art style]::0.7
```

---

## PART 9: PROMPT FORMULAS

### Portrait Formula
```
[Subject] + [Clothing] + [Pose] + [Setting] + [Lighting] + [Style] + [Mood] + [Parameters]

Example:
beautiful woman, elegant evening gown, confident pose, 
grand ballroom, dramatic spotlight, editorial photography, 
confident, --ar 4:5 --v 6 --s 400 --q 2
```

### Product Formula
```
[Product] + [Type] + [Setting] + [Lighting] + [Style] + [Parameters]

Example:
luxury watch, premium, white studio background, 
professional product photography, elegant, --ar 1:1 --v 6 --s 450 --q 2
```

### Landscape Formula
```
[Location] + [Time] + [Weather] + [Mood] + [Style] + [Parameters]

Example:
ancient castle, golden hour, clear sky, mystical, 
cinematic landscape, epic, --ar 16:9 --v 6 --s 300 --q 2
```

### Character Formula
```
[Character Type] + [Features] + [Outfit] + [Pose] + [Setting] + [Style] + [Parameters]

Example:
fantasy wizard, long flowing robes, holding staff, 
casting spell, mystical library, digital concept art, 
epic, --ar 3:4 --v 6 --s 450 --q 2
```

---

## PART 10: COMMON MISTAKES

### Mistakes to Avoid

| Mistake | Problem | Fix |
|---------|---------|-----|
| Too short | Vague results | Add details |
| Too long | Confused AI | Keep focused |
| Contradictory | Conflicting styles | Choose one style |
| Missing subject | Random images | Start with subject |
| No parameters | Default settings | Add --ar, --v, --s |
| Bad grammar | Unclear instructions | Use clear keywords |

### Tips for Better Results

✅ Start with the subject
✅ Add specific details
✅ Use descriptive adjectives
✅ Include lighting keywords
✅ Choose one art style
✅ End with parameters
✅ Use commas, not sentences
✅ Test and iterate

---

## PART 11: PROMPT LIBRARY TEMPLATES

### Photography Templates
```
Portrait: [subject], [pose], [lighting], [background], [style] --ar [ratio] --v 6 --s [stylize] --q 2

Product: [product], [type], [background], [lighting], [style] --ar 1:1 --v 6 --s [stylize] --q 2

Landscape: [location], [time], [weather], [mood], [style] --ar 16:9 --v 6 --s [stylize] --q 2
```

### Illustration Templates
```
Character: [character type], [features], [outfit], [pose], [setting], [style] --ar [ratio] --v 6 --s [stylize] --q 2

Scene: [setting], [subjects], [action], [mood], [style] --ar [ratio] --v 6 --s [stylize] --q 2

Concept: [subject], [type], [details], [style] --ar [ratio] --v 6 --s [stylize] --q 2
```

---

*Master prompt engineering for perfect AI art! 📝*
