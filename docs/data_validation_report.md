# Data Validation Report (PlantVillage color, official split)

Checked on 2026-12-08 with notebooks/04_data_validation.ipynb. Dataset version: 9e97599868962bd0079b8db4b7f1efa9185fa1e7.

| Check | Result | Decision |
|---|---|---|
| Readable files | 54,305 of 54,305 decode without error | none needed |
| Format | 54,303 .jpg, 1 .png, 1 .jpeg; 54,304 RGB, 1 RGBA; all 256x256 | always convert to RGB when loading |
| Non-leaf image | 1 screenshot-style photo of a damaged orange pepper fruit, filed as healthy bell pepper (RGBA) | (proposed) exclude, log in manifest |
| Different-style image | 1 .jpeg tomato late blight with a lighter background and closer crop | (proposed) keep, note as a style outlier |
| Exact duplicates | 21 groups (42 files); 5 groups span train and test; 0 label conflicts | (proposed) keep one copy; drop the test-side copy of cross-split pairs |
| Class balance | 5,507 (orange, huanglongbing) vs 152 (potato, healthy): 36.2x, matches the paper | macro-F1 as main metric; imbalance handling in Phase 7 |
| Smallest test class | 32 images (potato, healthy) | report per-class results with uncertainty |
| "copy" in file names | 1,366 files; 1,140 of 1,162 healthy corn images | flag; test in Phase 4 |
| Leaf IDs | 40,490 images (74.6%) have one same-class leaf; 13,815 (25.4%) have none; none ambiguous | build a diagnostic for the unknown part in Phase 4 |
