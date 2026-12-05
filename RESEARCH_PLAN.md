# Leaf or Lab? — Research Plan

Working title (after the pivot): **"Not the Background: What Actually Breaks PlantVillage Models in the Field"**

## Why this project exists

PlantVillage (54,305 leaf images, 38 classes, 14 crops; `color`, `grayscale`, `segmented` versions) has been
"solved" since 2016: CNNs report 99%+ accuracy. Yet the same models collapse on field images (PlantDoc). The usual
explanation is that models learn the lab background. Every PlantVillage photo exists with and without its background,
which gives an exact leaf mask for free, so that explanation can be tested directly.

## What the first experiments showed (2026-12-05, Kaggle T4, ResNet-50, 5 epochs, 1 seed)

| Test condition (leak-free test set, n = 7,515) | Accuracy |
|---|---|
| normal | 99.5% |
| leaf on a different-class background (`swap`) | 96.2% |
| leaf on smooth noise | 92.7% |
| leaf on black (`segmented`) | 88.0% |
| background only, leaf removed and inpainted | 7.3% (chance 2.6%) |
| grayscale | 57.1% |
| PlantDoc field, mapped classes only | 27.0% |

- **Study 1 (background shortcut): WEAK.** Background swap costs 3.3 points; background alone is 2.8× chance.
- **Study 2 (leakage): no CNN inflation.** 22.1% of random-split test images have a DINOv2 near-duplicate (cos ≥ 0.95)
  in train, yet random-split accuracy (99.24%) ≈ grouped (99.45%).
- **The real problem is the lab→field gap (99.5% → 27.0%)**, and the background does not explain it. The grayscale
  collapse points to colour reliance.

## Pivot: the main paper asks "what does break these models in the field?"

| # | Study | Question | Notebook |
|---|-------|----------|----------|
| A | Field-gap diagnosis | Which single factor (colour/white balance, lighting, blur, resolution, leaf scale in frame, clutter, occlusion) costs the most accuracy when applied to lab images? | 03 |
| B | Fixes measured on PlantDoc | Which training-time fix (colour aug, background randomization, scale/clutter aug, all) and which test-time fix (white-balance normalization) closes the gap? | 03 |
| C | Foundation models | Do frozen DINOv2 features (03) and zero-shot CLIP/SigLIP (06) transfer to the field better than a fine-tuned CNN? | 03, 06 |
| 1 | Background shortcut (negative result) | Reported honestly: the background is *not* the main cause | 02 |
| 2 | Leakage (negative result) | Reported honestly, plus a threshold sanity check | 01 |
| 3 | Open-set disease detection | Unseen disease → "unknown"? | 04 (outline) |
| 4 | Label-free severity | Lesion area % from masks + colour | 05 (outline) |

## Gates for the pivot

- **Diagnosis is a result** if one or two factors explain most of the drop (e.g. a colour/white-balance shift alone
  drops lab accuracy by ≥ 20 points).
- **A fix is a result** if it improves PlantDoc (mapped) accuracy by ≥ 5 points over the 27.0% baseline without
  losing > 1 point on the PlantVillage test, and the gain holds over 3 seeds.
- Before any paper claim: 3 seeds and a second architecture (e.g. ConvNeXt-T or EfficientNet-B0).

## Order of work

1. Notebook 03: diagnosis + 4 training fixes + DINOv2 linear probe (1 seed) → pick the promising directions.
2. Repeat the best 1–2 fixes over 3 seeds and a second architecture.
3. Notebook 06: CLIP/SigLIP zero-shot vs fine-tuned on PlantVillage and PlantDoc.
4. Leakage threshold sanity check (visual pairs) for the Study 2 negative result.
5. Novelty check (`deep-research`) → `docs/related_work.md`.
6. Notebooks 04, 05 if time allows (can become companion papers).
7. **Paper** in the author's preprint LaTeX format; LLM-council review (see paper/reviews/).
8. **Kaggle release (after everything is finished):** every notebook as a public Kaggle notebook with a capitalized
   title, plus a public Kaggle dataset of the derived data. A `kaggle/` folder in the repo holds the Kaggle metadata and
   maps each GitHub notebook to its Kaggle notebook; the README links to Kaggle and Kaggle links back to GitHub.

## Datasets

- PlantVillage (Kaggle: `abdallahalidev/plantvillage-dataset`) — color / grayscale / segmented.
- PlantDoc (github.com/pratikkayal/PlantDoc-Dataset; 2,578 images, 28 classes, all mapped to PlantVillage classes)
  — external test only, never trained on and never used as augmentation source.

## Compute

Kaggle: notebooks without a GPU need run on CPU; training/embedding notebooks on a T4. ~3 min per ResNet-50 epoch.
