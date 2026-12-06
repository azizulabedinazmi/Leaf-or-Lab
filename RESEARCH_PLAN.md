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

## Notebook 03 results (2026-12-06, Kaggle T4, ~4 h, 1 seed)

**Diagnosis (3,000 grouped-test images, lab accuracy 99.2%; drop in points at severity 1 / 2 / 3):**

| Factor | Drop (pts) |
|---|---|
| blur | 6.3 / 43.7 / 67.8 |
| low resolution | 3.2 / 28.7 / 67.2 |
| clutter (other leaves pasted around) | 23.9 / 45.8 / 60.7 |
| small leaf in frame | 6.2 / 24.2 / 51.7 |
| occlusion | 1.5 / 7.4 / 25.9 |
| JPEG | 0.3 / 2.6 / 24.9 |
| noise | 0.7 / 5.9 / 22.1 |
| white balance | 2.0 / 9.7 / 19.1 |
| contrast | 0.1 / 0.7 / 7.1 |
| exposure | 0.3 / 0.7 / 1.6 |

Diagnosis gate met. Loss of fine detail (blur, low resolution) and leaf scale or clutter break the model. Colour
shifts hurt less than grayscale suggested, and exposure barely matters. **Caveats from the example figure:**
- Severity levels are not matched across factors.
- `clutter` pastes leaves from other classes and can cover most of the target leaf, so part of that drop is
  conflicting labels, not clutter.
- `small_leaf` leaves visible inpainting artefacts.

Both need fixing before any paper claim.

**Fixes (PlantDoc mapped, baseline 27.0%; lab test baseline 99.45%):**

| Fix | Lab | PlantDoc | Gain | Gate |
|---|---|---|---|---|
| strong colour aug | 98.8 | 28.9 | +1.9 | fail |
| background randomization | 99.1 | 29.6 | +2.6 | fail |
| scale + clutter aug | 99.3 | 29.9 | +2.9 | fail |
| all three | 98.7 | 31.9 | +4.8 | fail (just under +5) |
| test-time centre crop (field only) | – | 32.7 | +5.7 | needs seeds |
| test-time gray-world white balance | – | 23.1 | −3.9 | fail |
| **frozen DINOv2 ViT-S/14 + logistic regression** | 98.5 | **43.3** | **+16.3** | **pass (1 seed)** |

- The augmentations each fix their own synthetic factor: strong colour raises grayscale accuracy from 57.8% to
  95.5%, and scale/clutter raises small-leaf accuracy from 47.5% to 93.7%. They barely move PlantDoc, so the field gap
  is not one of these synthetic factors on its own.
- A frozen foundation model transfers far better than a fine-tuned CNN.
- Per-class field accuracy ranges from 0% (cherry healthy, tomato bacterial spot) to 69%. Note: the `top_wrong`
  column in `03_field_per_class.csv` shows the top prediction, which is sometimes the correct class.

## Notebook 07 results: confirmation (2026-12-06, Kaggle T4, 3 seeds)

PlantDoc accuracy is mapped and shown as mean ± std over 3 seeds. For the frozen probes, a "seed" is a random 90%
subset of the training split. The 95% interval is a bootstrap over PlantDoc images for seed 0.

| Model | Lab test | PlantDoc | 95% CI (seed 0) | + centre crop | Gain vs baseline (min seed) | Gate |
|---|---|---|---|---|---|---|
| ResNet-50 baseline | 99.36 ± 0.10 | 28.0 ± 0.9 | 25.5–28.7 | 33.1 | – | – |
| ResNet-50 + all three augs | 98.69 ± 0.02 | 32.5 ± 0.6 | 30.1–33.7 | 36.6 | +4.5 (+3.8) | fail |
| DINOv2-S fine-tuned | 99.76 ± 0.03 | 27.4 ± 0.9 | 25.0–28.4 | 31.9 | −0.6 (−1.4) | fail |
| DINOv2-S frozen probe | 98.50 ± 0.03 | 45.2 ± 0.2 | 43.6–47.3 | 44.2 | +17.1 (+17.0) | PASS |
| DINOv2-B frozen probe | 98.74 ± 0.08 | 47.6 ± 0.1 | 45.9–49.5 | 48.1 | +19.6 (+19.5) | PASS |
| **DINOv2-L frozen probe** | 98.70 ± 0.06 | **51.5 ± 0.2** | 49.7–53.6 | 52.0 | **+23.5 (+23.2)** | **PASS** |

**What holds up:**
1. **Frozen foundation features are the fix.**
   - PlantDoc accuracy rises with model size: S 45.2, B 47.6, L 51.5%.
   - Every seed passes the gate, and the lab test costs only 0.6–0.9 points.
2. **Fine-tuning erases the benefit.**
   - Fine-tuned DINOv2-S gets the best lab score (99.8%), but on PlantDoc it falls back to the ResNet level (27.4%).
   - Training end to end on PlantVillage throws away what transfers.
   - This may be the paper's central result.
3. **Augmentations are real but small.** All three together add +4.5 ± 0.6 points, which fails the gate on every
   seed.
4. **Centre crop helps only the CNNs:** +5.1 for the baseline, +4.1 for all three augmentations, and about 0 for the
   frozen probes.
   - So part of the CNNs' field loss is leaf scale in the frame.
   - It fails the gate on its own: the per-seed gains for the baseline are +5.7, +5.1 and +4.6.

**Diagnosis with the fixed generators (2,000 images, drop in points: baseline / all three / DINOv2-S probe /
DINOv2-S fine-tuned):**

| Condition | Baseline | All three | DINOv2-S probe | DINOv2-S fine-tuned |
|---|---|---|---|---|
| blur 2 | 44.0 | 57.6 | **2.4** | 14.5 |
| low resolution 2 | 29.1 | 35.5 | **3.9** | 12.1 |
| small leaf (v2) 3 | 46.0 | **13.2** | 42.4 | 41.5 |
| clutter (v2) 3 | 2.7 | 3.2 | 6.8 | 4.4 |
| white balance 3 | 18.9 | **1.7** | 5.1 | 35.2 |
| occlusion 3 | 26.1 | 7.0 | 6.6 | **1.9** |
| JPEG 3 | 25.5 | 20.6 | 15.4 | 17.4 |
| noise 3 | 22.7 | 13.2 | 6.0 | 4.7 |

- **Clutter was an artefact of notebook 03.** With distractor leaves behind the target, the drop is ≤ 7 points for
  every model. The 61-point drop in notebook 03 came from covering the target with leaves of other classes, so it is
  withdrawn.
- **Small leaf is real:** 46 points for the baseline, even on a clean background. Only scale augmentation fixes it.
  DINOv2 does not.
- **DINOv2's frozen features are almost immune to blur and low resolution,** while the CNNs rely on fine texture.
  Fine-tuning brings back part of that weakness, and it adds strong colour dependence (white balance −35).
- **Per class (DINOv2-L):** the probe is strong on healthy leaves and late blight. It is near 0% on tomato bacterial
  spot and mosaic virus, and it collapses on corn common rust (47% → 3%). These are the failure cases to discuss.

**Next:**
1. Notebook 06: CLIP/SigLIP zero-shot.
2. A DINOv2 probe trained with scale augmentation, or applied to multi-scale crops: does it fix the small-leaf
   weakness?
3. Partial fine-tuning (only the last blocks, or LoRA) to find where transfer is lost.
4. Novelty check (`deep-research`).

## Gates for the pivot

- **Diagnosis is a result** if one or two factors explain most of the drop (e.g. a colour/white-balance shift alone
  drops lab accuracy by ≥ 20 points).
- **A fix is a result** if it improves PlantDoc (mapped) accuracy by ≥ 5 points over the 27.0% baseline without
  losing > 1 point on the PlantVillage test, and the gain holds over 3 seeds.
- Before any paper claim: 3 seeds and a second architecture (e.g. ConvNeXt-T or EfficientNet-B0).

## Order of work

1. Notebook 03: diagnosis + 4 training fixes + DINOv2 linear probe (1 seed) → pick the promising directions. (done)
2. Repeat the best 1–2 fixes over 3 seeds and a second architecture. (done: notebook 07)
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
