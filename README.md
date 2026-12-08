# Experiment 8 — Reproducing Images Using AI Prompts

<p align="center">
  <strong>AI Image Generation • Prompt Engineering • Visual Comparison</strong><br/>
  <em>Analyse a reference image, write prompts, generate, compare, and refine</em>
</p>

## Aim
To demonstrate how text-to-image tools can reproduce key visual characteristics of a reference image through basic and detailed prompts.

## Objectives
- Analyse objects, colours, textures, lighting, background, composition, and style.
- Create basic and refined prompts from visual observations.
- Compare reference images with generated outputs.
- Identify differences and improve prompts through iteration.

## Tools
| Tool | Purpose |
|---|---|
| ChatGPT | Image analysis and prompt refinement |
| Text-to-image generator | Generate images from prompts |
| GitHub | Document prompts, images, and observations |
| Image viewer | Compare reference and generated images |



---

# Example 1 — Coastal Cliffside with Crashing Waves

## 1. Reference image analysis
The reference depicts a dramatic seascape with a powerful turquoise-blue wave crashing against dark, jagged coastal cliffs. The water has a smooth, silky appearance from a long-exposure effect, contrasting with the rough rock texture. The low-angle composition emphasizes the height and force of the wave.

| Visual element | Observation |
|---|---|
| Main subject | Large crashing ocean wave |
| Secondary subject | Dark, jagged coastal cliffs |
| Colours | Turquoise blue, white foam, dark grey and black |
| Lighting | Bright natural daylight with strong contrast |
| Texture | Smooth motion-blurred water and rough rock |
| Composition | Low-angle view close to the water |
| Style | Dramatic long-exposure seascape photography |

## 2. Basic prompt
```text
A wave crashing against a cliff.
```

### Reference image
![Coastal cliffside reference image](https://github.com/user-attachments/assets/72ccd9d3-b212-4590-8ce7-b91182744e6f)

## 3. Refined and final prompt
```text
Dramatic seascape photography, long exposure. A massive turquoise-blue
wave violently crashing against dark, jagged coastal cliffs. The water
is rendered with smooth, white motion blur, creating a silky-water
effect against the rough, high-detail rock texture. Use a low-angle
perspective to emphasize the scale of the foam and spray. Bright
sunlight, high contrast, realistic details, and natural ocean colours.
```

### Generated/example image from the source repository
![Coastal wave generated example](https://github.com/user-attachments/assets/c9e542a3-aa20-43af-adf1-5fdfe8c18160)

## 4. Comparison report
**Similarities to examine**
- Turquoise water and bright white foam are visible.
- The wave is shown crashing against dark coastal rocks.
- The image uses a dramatic seascape composition.
- Smooth water contrasts with the rough cliff texture.

**Differences to examine**
- The wave scale and shape may vary.
- The generated water blur may be stronger or weaker.
- The camera angle may not be as low as the reference.
- Rock formations and foam patterns may differ.

## 5. Prompt adjustment
```text
Use an extreme low-angle view from water level. Increase the apparent
scale of the wave and spray, preserve dark jagged cliffs, and create
a clear contrast between silky white water and sharp rock textures.
```

---

# Example 2 — Misty Forest with Sunbeams

## 1. Reference image analysis
The reference shows a dense forest with tall trees and lush green foliage. Thick mist covers the forest floor, while golden sunbeams pass through the canopy and become visible in the fog. The atmosphere is mystical, calm, and cinematic.

| Visual element | Observation |
|---|---|
| Main subject | Dense, ancient forest |
| Secondary elements | Tall trees, moss, and green foliage |
| Colours | Deep green, muted brown, golden yellow, and grey-white mist |
| Lighting | Golden sunlight filtering through the canopy |
| Texture | Mossy tree trunks, leaves, and soft mist |
| Composition | Tall vertical tree trunks with depth into the forest |
| Style | Atmospheric nature photography |

## 2. Basic prompt
```text
A misty forest with sunbeams.
```

### Reference image
![Misty forest reference image](https://github.com/user-attachments/assets/99e7849b-6682-4ac6-bdce-ed42ff384aee)

## 3. Refined and final prompt
```text
Atmospheric nature photograph of a dense, ancient forest shrouded in
thick ground mist. Tall, moss-covered trees with lush green foliage.
Golden sunbeams pierce through the tree canopy, creating dramatic,
visible shafts of light in the ethereal fog. Use a mystical and serene
mood, natural colours, high dynamic range, realistic textures, and
high detail.
```

### Generated/example image from the source repository
![Misty forest generated example](https://github.com/user-attachments/assets/fcb62108-a6fe-4e1a-8a13-2f005a0a7f23)

## 4. Comparison report
**Similarities to examine**
- Tall trees and dense green foliage create a forest environment.
- Mist gives the scene a soft, atmospheric appearance.
- Golden sunbeams are visible between the trees.
- The image has a calm and mystical mood.

**Differences to examine**
- Fog density and distribution may vary.
- Sunbeams may appear too faint or too strong.
- Tree height, spacing, and species may differ.
- The generated image may have less depth than the reference.

## 5. Prompt adjustment
```text
Add dense, swirling ground mist with subtle visible particles. Use
tall ancient redwood or pine trees with strong vertical trunks.
Make distinct golden sunbeams pass through the canopy and remain
visible inside the fog. Preserve a deep, layered forest background.
```

---

## Comparison and evaluation
Evaluate each generated image against its matching reference.

| Criterion | What to evaluate |
|---|---|
| Subject similarity | Does the image contain the same main subject? |
| Colour similarity | Are the dominant colours and contrast similar? |
| Composition | Are the viewpoint and object positions comparable? |
| Lighting | Are highlights, shadows, and light direction similar? |
| Texture | Do water, rock, trees, leaves, and mist look realistic? |
| Style | Does the output match the photographic style? |

**Suggested rating scale:** 1 = Poor, 2 = Fair, 3 = Good, 4 = Very good, 5 = Excellent. Assign scores only after inspecting the actual outputs.

## Prompt refinement workflow
```text
Reference image
      ↓
Analyse visual features
      ↓
Write a basic prompt
      ↓
Add colour, lighting, texture, composition, and style
      ↓
Generate an image
      ↓
Compare with the reference
      ↓
Identify differences
      ↓
Refine the prompt and generate again
```

## Advantages
1. Converts written descriptions into visual content.
2. Helps explore creative ideas quickly.
3. Allows users to control style and visual details through prompts.
4. Supports iterative improvement.

## Limitations
1. Generated images may not exactly match the reference.
2. Object positions and proportions can change.
3. Small details may be distorted or omitted.
4. Several prompt iterations may be required.

## Result
The experiment demonstrates image analysis and prompt refinement using two concepts: a coastal cliffside with crashing waves and a misty forest with sunbeams. Basic prompts are expanded with details about colour, lighting, texture, composition, and photographic style.

## Conclusion
A clear and detailed prompt helps an AI image-generation model understand the intended scene. Analysing a reference image, refining the prompt, and comparing the result are important steps in improving visual similarity. Exact reproduction is not guaranteed, so each generated output should be reviewed and documented.

---
<p align="center">
  <strong>Experiment 8 — AI Image Generation Using Prompt Engineering</strong><br/>
  <sub>Visual Analysis • Prompt Refinement • Image Comparison</sub>
</p>
