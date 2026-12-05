# Leaf or Lab? — Research Plan

Working title: **"Leaf or Lab? Shortcut Learning, Leakage and Field Failure in PlantVillage-trained Disease Classifiers"**

## Why this project exists

PlantVillage (54,305 leaf images, 38 classes, 14 crops, 26 diseases + healthy; `color`, `grayscale`, `segmented` versions)
has been "solved" since 2016: CNNs report 99%+ accuracy. Yet the same models drop to roughly 30–50% on field images
(e.g. PlantDoc). Plain "model X gets 99.x% on PlantVillage" is not a contribution. This project studies **why** the
99% is misleading and **how** to fix it, using a property of the dataset that is under-used: every photo exists both
with and without its background, which gives a free, exact leaf mask.

## The five studies

| # | Study | Question | Main output |
|---|-------|----------|-------------|
| 1 | Counterfactual background test ("Leaf or Lab?") | How much do models rely on background/lighting instead of the leaf? Can mask-guided background randomization fix it? | PlantVillage-CF test set, shortcut score, fix evaluated zero-shot on PlantDoc |
| 2 | Leakage audit ("How much of 99% is real?") | Do near-duplicate photos of the same leaf inflate random-split accuracy? | Group-aware splits, inflation numbers for standard models |
| 3 | Open-set disease detection | When shown a disease never seen in training, does the model say "unknown" or confidently mislabel it? | Held-out-disease protocol, AUROC/FPR95 for several OOD scores |
| 4 | Label-free severity estimation | Can lesion area % be estimated from masks + colour clustering with no severity labels? | Severity pipeline, validation against ~300 hand-labelled images |
| 5 | Vision-language models | Do zero-shot CLIP/SigLIP with symptom-text prompts know plant diseases, and do they transfer to the field better than fine-tuned CNNs? | Zero-shot vs fine-tuned table on PlantVillage and PlantDoc |

Studies 1 and 2 are the core of the main paper. 3, 4 and 5 can become sections of the same paper or short
companion papers, depending on how strong the results are.

## Order of work and go/no-go gates

1. **Gate 0 — data + leakage clusters (Study 2 first).** Every later number must use leak-free splits, so this comes first.
   - Download PlantVillage; verify the three versions align file-for-file.
   - Embed all images, cluster near-duplicates, build group-aware train/val/test splits.
2. **Gate 1 — go/no-go for Study 1 (one weekend).** Train a baseline (ResNet-50 / EfficientNet-B0) on `color`.
   Evaluate on (a) normal test, (b) background-swapped test, (c) black-background (`segmented`) test.
   - **GO** if accuracy on swapped backgrounds drops by ≥ 10 points vs normal test. That gap is the paper's story.
   - **NO-GO** if the gap is < 3 points: the shortcut claim is weak; pivot the main paper to Studies 2 + 3.
3. **Study 1 fix.** Mask-guided background randomization (+ optional attention-in-mask loss). Success = ≥ 5 point gain on
   PlantDoc zero-shot without losing > 1 point on PlantVillage test.
4. **Studies 3, 5** (cheap — reuse trained models).
5. **Study 4** (needs ~300 hand labels — schedule last).
6. **Paper** in the author's preprint LaTeX format; repo release with notebooks that regenerate every table.
7. **Kaggle release (after everything is finished):** every notebook as a public Kaggle notebook with a capitalized
   title, plus a public Kaggle dataset of the derived data. A `kaggle/` folder in the repo holds the Kaggle metadata and
   maps each GitHub notebook to its Kaggle notebook; the README links to Kaggle and Kaggle links back to GitHub.

## Before committing weeks: novelty check

Search recent (2022–2026) literature for: PlantVillage background bias, counterfactual background test sets for plant
disease, PlantVillage duplicate/leakage, open-set plant disease, CLIP plant disease zero-shot. Record what exists in
`docs/related_work.md` and state precisely what is new relative to it.

## Datasets

- PlantVillage (Kaggle: `abdallahalidev/plantvillage-dataset`) — color / grayscale / segmented.
- PlantDoc (field images, 2,598 images, 13 crops / 17 diseases) — external test only, never trained on.
  Class mapping PlantVillage → PlantDoc lives in `configs/plantdoc_mapping.yaml` (to be written; only overlapping classes are scored).

## Hardware budget

RTX 4060 Laptop (8 GB). Use 224 px, mixed precision, batch 64, small/medium backbones. Bigger runs on Kaggle free GPU if needed.
