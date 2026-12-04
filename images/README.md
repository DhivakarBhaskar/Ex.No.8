# Image assets

The two reference photographs are embedded directly in the main [README](../README.md) from Wikimedia Commons. They are externally hosted images, not files uploaded into this repository.

## Reference image sources

1. **Red fox in snow** — [Wikimedia Commons file page](https://commons.wikimedia.org/wiki/File:Vulpes_vulpes_standing_in_snow.jpg). Public-domain U.S. Fish & Wildlife Service image.
2. **Waves crashing on rocks at sunset** — [Wikimedia Commons file page](https://commons.wikimedia.org/wiki/File:Waves_crashing_on_rocks_at_bay_shore_at_sunset_%287611313822%29.jpg). CC0 1.0 public-domain dedication.

## Folder guide

- `reference/` — original/reference images used for visual analysis. The current two reference images are embedded from the sources above.
- `generated/` — actual outputs generated from the basic, refined, and final prompts.
- `comparison/` — side-by-side comparison images, if created.

## Suggested filenames for generated evidence

```text
images/
├── generated/
│   ├── fox-basic.png
│   ├── fox-refined.png
│   ├── fox-final.png
│   ├── sunset-basic.png
│   ├── sunset-refined.png
│   └── sunset-final.png
└── comparison/
    ├── fox-comparison.png
    └── sunset-comparison.png
```

Use PNG or JPG files and keep filenames consistent with the generation log. Do not present reference photographs sourced from the web as AI-generated outputs. Add actual generated files only after running the prompts, and record the model and observations honestly.


## Prompt-matched web examples

For visual reference only, two separately sourced photographs are displayed in [outputs/README.md](outputs/README.md). They are **not AI-generated outputs**. Please retain the source credits and license links when reusing them.
