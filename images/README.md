# Image assets

## Prompt examples and matching visuals

The [prompt examples page](outputs/README.md) displays a matching photograph directly under each refined prompt, with source and photographer credits.

## Reference images

The original reference photographs used for visual analysis are embedded in the main [Experiment 8 README](../README.md).

## Folder guide

- `reference/` — original images used for visual analysis.
- `outputs/` — prompt stages, matching photographs, and source credits.
- `generated/` — actual files returned by the selected image-generation model.
- `comparison/` — side-by-side comparisons prepared from the saved images.

## Required generated-image filenames

```text
images/
├── outputs/
│   └── README.md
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

Use consistent filenames and keep the source credits with the web photographs. Only put actual model-generated files in `generated/`.
