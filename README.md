# Experiment 8 — Reproducing Images Using AI Prompts

<p align="center">
  <strong>AI Image Generation • Prompt Engineering • Visual Comparison</strong><br/>
  <em>From visual observation to prompt refinement and evaluation</em>
</p>

---

## Aim
To analyse reference images, create basic and detailed text prompts, generate images with an AI image-generation tool, and iteratively refine prompts by comparing generated outputs with the references.

## Objectives
- Identify subject, background, colours, lighting, composition, textures, and visual style.
- Build prompts progressively from basic descriptions to detailed instructions.
- Select and document an image-generation model.
- Compare generated images with reference images using consistent criteria.
- Record prompt changes, observations, and final outputs.

## Tools
| Tool | Use |
|---|---|
| ChatGPT | Visual analysis and prompt refinement |
| ChatGPT Image Generation / DALL·E or another selected text-to-image model | Generate images from prompts |
| GitHub | Store prompts, outputs, and experiment observations |
| Markdown | Maintain the experiment record |

**Reproducibility note:** The prompts and evaluation guidance below are prepared for this experiment. A prompt description is not proof that an image was generated. Save the actual reference and generated image files in the `images/` folders and update the generation log with the model and observed results after running the prompts. Do not label an expected result as an observed result.

---

# Experiment 1 — Red Fox in a Snowy Forest

## 1. Examine the reference image

| Visual feature | Details to look for |
|---|---|
| Main subject | A red fox standing in snow |
| Environment | Snow-covered woodland and evergreen trees |
| Main colours | Russet-orange fur, white snow, grey background, muted green trees |
| Lighting | Soft, diffused winter daylight |
| Composition | Full-body fox, preferably near the centre and facing the viewer |
| Texture | Individual fur strands, snowflakes, snow-covered branches |
| Style and mood | Photorealistic wildlife photography; quiet, natural, wintry |

### Reference image

![Red fox reference photograph](https://commons.wikimedia.org/wiki/Special:FilePath/Red_Fox_Portrait.jpg?width=1200)

*Reference photo: “Red Fox Portrait” by Chuck Homler / FocusOnWildlife.Me, Wikimedia Commons, CC BY-SA 4.0. [Source and licence](https://commons.wikimedia.org/wiki/File:Red_Fox_Portrait.jpg).*



## 2. Basic prompt

```text
A red fox standing in a snowy forest.
```

## 3. Refined prompt

```text
A realistic red fox standing in a snow-covered forest, facing the
camera. The fox has vivid russet-orange fur, a creamy white chest,
dark lower legs, pointed ears, amber eyes, and a large bushy tail.
Snow-covered evergreen branches frame the scene. Soft winter daylight
and a blurred woodland background create a calm atmosphere.
```

## 4. Final prompt

```text
Create a high-resolution, photorealistic wildlife photograph of a
single red fox standing naturally in fresh snow in a dense winter
forest. Show the complete fox, including its large bushy tail. Give
the fox rich russet-orange fur, a creamy white throat and chest,
dark lower legs, alert pointed ears, and clear amber eyes. The fox
looks directly toward the camera. Add softly falling snow, snow-laden
evergreen branches in the foreground, and a softly blurred grey-green
forest background. Use natural diffused winter daylight, realistic
fur detail, balanced exposure, crisp focus on the fox, and a
professional wildlife-photography composition. Keep the scene
natural and avoid illustration or cartoon styling.
```

## 5. Generation and iteration plan

| Version | Prompt change | What to evaluate |
|---|---|---|
| Basic | Subject and setting only | Does the result contain a fox and snowy forest? |
| Refined | Added fur colour, eyes, tail, trees, and lighting | Are the fox's features and environment clearer? |
| Final | Added camera framing, focus, atmosphere, and realism constraints | Is the subject complete, well-lit, and photograph-like? |

**Expected visual checks (not a claim of a generated result):**
- The fox should be the clear focal point.
- Orange fur should contrast with the cool snow and forest.
- The full body and bushy tail should remain inside the frame.
- The background should support the subject without distracting from it.

Save the actual outputs as:
- `images/generated/fox-basic.png`
- `images/generated/fox-refined.png`
- `images/generated/fox-final.png`

## 6. Iteration notes
If the fox is cropped, add: `full body visible, entire tail inside the frame, wider composition`.
If the fur looks illustrated, add: `natural wildlife photography, realistic individual fur strands, no illustration`.
If the background is too busy, add: `softly blurred distant forest, uncluttered background`.

Record the actual differences and chosen revision in `observations/generation-log.md`.

---

# Experiment 2 — Sunset Over the Sea

## 1. Examine the reference image

| Visual feature | Details to look for |
|---|---|
| Main subject | Sun setting over the ocean |
| Environment | Open sea and rocky shoreline |
| Main colours | Gold, orange, coral, pink, violet, and cooler blue tones |
| Lighting | Low-angle sunset light and reflection on the water |
| Composition | Wide landscape, visible horizon, sun near the centre |
| Texture | Rippling water, wet rocks, layered clouds |
| Style and mood | Photorealistic landscape photography; peaceful and cinematic |

### Reference image

![Mountain sunset over a lake reference photograph](https://commons.wikimedia.org/wiki/Special:FilePath/Mountain_sunset_over_lake.jpg?width=1200)

*Reference photo: “Mountain sunset over lake” by FUBARMAXUSMC, Wikimedia Commons, CC BY-SA 4.0. [Source and licence](https://commons.wikimedia.org/wiki/File:Mountain_sunset_over_lake.jpg).*



## 2. Basic prompt

```text
A beautiful sunset over the ocean with rocks on the beach.
```

## 3. Refined prompt

```text
A vivid sunset over a calm ocean, with a glowing golden sun near
the horizon. Orange, pink, and purple clouds fill the sky. The
sunlight creates a bright reflection across the water, while dark
rocks in the foreground add depth to the beach scene.
```

## 4. Final prompt

```text
Create a photorealistic coastal landscape photograph at sunset.
Place a bright golden sun just above the ocean horizon, with a
long shimmering reflection extending toward the viewer. Fill the
sky with layered orange, coral, pink, and violet clouds that
transition naturally into cooler blue tones. Include dark,
naturally shaped rocks along the wet shoreline in the foreground,
with gentle ocean waves moving around them. Use a balanced wide
composition, realistic water texture, detailed clouds, natural
sunlight, rich but believable colours, and crisp landscape detail.
Preserve a peaceful cinematic atmosphere without adding people,
buildings, or text.
```

## 5. Generation and iteration plan

| Version | Prompt change | What to evaluate |
|---|---|---|
| Basic | Sunset, ocean, and beach rocks | Are the main scene elements present? |
| Refined | Added sky colours, sun, and reflection | Are colour and lighting more controlled? |
| Final | Added foreground placement, wave texture, wide framing, and style | Does the result have depth and a coherent photographic look? |

**Expected visual checks (not a claim of a generated result):**
- The sun should be near the ocean horizon.
- A visible reflection should lead from the sun toward the foreground.
- Warm sky colours should transition naturally into cooler tones.
- Foreground rocks should add depth without hiding the sea.

Save the actual outputs as:
- `images/generated/sunset-basic.png`
- `images/generated/sunset-refined.png`
- `images/generated/sunset-final.png`

## 6. Iteration notes
If the sun is too high, add: `sun just above the ocean horizon`.
If colours are oversaturated, add: `natural sunset colours, realistic exposure, subtle colour transitions`.
If the reflection is missing, add: `long, clearly visible golden reflection extending from the sun toward the viewer`.

Record the actual differences and chosen revision in `observations/generation-log.md`.

---

## Selected image-generation tool and execution procedure

**Selected tool:** ChatGPT Image Generation. The refined prompts above are ready to submit to the tool. Keep the same tool and aspect ratio for all prompt versions so the comparison is fair.

1. Open ChatGPT Image Generation.
2. Submit the basic prompt for the red fox and save the returned image.
3. Submit the refined prompt for the same subject and save the returned image.
4. Compare the two outputs with the reference image. Note missing details such as the fox's full tail, snow-covered branches, or soft winter lighting.
5. Add only the missing visual details to the prompt, submit the final prompt, and save the result.
6. Repeat the same procedure for the sunset scene.
7. Add the actual saved image files and record the model, date, and observations in `observations/generation-log.md`.

**Image files to save:** `images/generated/fox-basic.png`, `fox-refined.png`, `fox-final.png`, `sunset-basic.png`, `sunset-refined.png`, and `sunset-final.png`.

The photographs displayed in the visual-results page are prompt-matched examples from photo sources. They illustrate the requested visual details; they are not a substitute for saving the outputs returned by the selected generation tool.

## Iteration and adjustment procedure

Use this repeatable correction cycle for each subject:

| What you notice when comparing | Prompt adjustment to try |
|---|---|
| Main subject is missing or unclear | State the subject clearly and specify that it is the single main focal point. |
| Important parts are cropped | Add `full subject visible, wider framing, keep all important elements inside the frame`. |
| Colours do not match | Name the exact dominant colours and describe how they transition. |
| Lighting looks wrong | Specify the light source, direction, softness, and time of day. |
| Background is distracting | Add `simple uncluttered background, shallow depth of field, subject in sharp focus`. |
| Image looks like an illustration | Add `photorealistic professional photography, natural texture, realistic details`. |

After each new generation, record the difference you actually see, the exact prompt change, and whether the next result improved. Do not fill in an observation until you have viewed the generated file.

## Comparison and evaluation

Compare each generated image with its own reference image. Use the same criteria for both experiments.

| Criterion | Questions to ask |
|---|---|
| Subject accuracy | Is the main subject correct and clearly visible? |
| Colour similarity | Are the main colours and their balance similar? |
| Lighting | Does the light direction, softness, and intensity match? |
| Composition | Are subject position, scale, viewpoint, and framing similar? |
| Background | Are the setting and background elements represented? |
| Texture and style | Do fur, water, snow, clouds, and photographic style look convincing? |

Suggested rating scale: **1 = poor, 2 = fair, 3 = good, 4 = very good, 5 = excellent.** Give ratings only after viewing the actual reference and generated output. The comparison log includes a table for recording these scores.

## Prompt refinement workflow

```text
Reference image
      ↓
Visual analysis
      ↓
Basic prompt
      ↓
Refined prompt
      ↓
Generate image with selected model
      ↓
Compare output with reference
      ↓
Identify mismatches
      ↓
Improve prompt and generate again
      ↓
Save final image and observations
```

## Key learning outcomes
- A prompt that names only the subject gives the model less visual guidance.
- Details about colour, lighting, composition, texture, and style make the instruction more specific.
- The generated result may capture the overall idea without matching the reference exactly.
- Iteration should address visible mismatches rather than adding random descriptive words.
- Recording the model, prompts, outputs, and evaluation makes the experiment easier to reproduce.

## Save and document checklist

- [ ] Save the basic-prompt output for the fox.
- [ ] Save the refined-prompt output for the fox.
- [ ] Save the final fox output after one or more prompt corrections.
- [ ] Save the basic-prompt output for the sunset.
- [ ] Save the refined-prompt output for the sunset.
- [ ] Save the final sunset output after one or more prompt corrections.
- [ ] Record the selected model, generation date, and settings.
- [ ] Complete the comparison observations and ratings using the saved outputs.
- [ ] Include the final images and observations in this GitHub repository.

## Conclusion
This experiment provides a structured method for recreating visual characteristics through AI image prompting. The red fox and coastal sunset examples show how prompts progress from simple subject descriptions to detailed visual instructions. The practical comparison is complete when the generated files, actual prompt corrections, and observations have been saved and reviewed. Prompt refinement can improve visual similarity, but exact reproduction is not guaranteed.

---

<p align="center">
  <strong>Experiment 8 — Prompt Engineering and Image Reproduction</strong><br/>
  <sub>Visual Analysis • Text-to-Image Generation • Iterative Evaluation</sub>
</p>


## Refined prompt — visual results

The two reference photographs are embedded directly in this README under their matching experiments. They are sourced examples for visual analysis, not AI-generated outputs.



---

## Repository visual guide

![Prompt progression storyboard](images/prompt-progression.svg)

The storyboard summarizes how each experiment moves from a short subject description to a more detailed prompt. It is a planning graphic, not evidence of generated outputs.

## Generated-image evidence status

No AI-generated output image is currently verified as committed in this repository. The reference photographs and prompt-progression storyboard are supporting material only; they are not generated experiment results. The six output filenames are listed below. Add each generated image directly to this README under the matching prompt after it has actually been generated; do not describe a reference photograph as an AI-generated result.

| Output | Filename to use |
|---|---|
| Fox — basic | `images/generated/fox-basic.png` |
| Fox — refined | `images/generated/fox-refined.png` |
| Fox — final | `images/generated/fox-final.png` |
| Sunset — basic | `images/generated/sunset-basic.png` |
| Sunset — refined | `images/generated/sunset-refined.png` |
| Sunset — final | `images/generated/sunset-final.png` |

Complete the comparison log using the actual generated results.
