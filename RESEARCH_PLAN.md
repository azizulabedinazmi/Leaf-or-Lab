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

## Notebook 06 results: vision-language models (2026-12-06, Kaggle T4)

PlantDoc accuracy is mapped. Zero-shot is shown with the prompt **ensemble** (class names + symptom descriptions),
which was fixed in advance. The probe and probe + zero-shot columns are means over 3 seeds; the std is ≤ 0.4 points
everywhere.

| Model | Zero-shot lab | Zero-shot PlantDoc | Probe lab | Probe PlantDoc | Probe + zero-shot lab | Probe + zero-shot PlantDoc |
|---|---|---|---|---|---|---|
| CLIP B/16 (OpenAI) | 19.8 | 39.4 | 97.1 | 32.1 | 97.0 | 42.7 |
| CLIP L/14 (OpenAI) | 23.0 | 50.2 | 97.9 | 35.0 | 96.6 | 52.5 |
| CLIP L/14 (DFN-2B) | 28.1 | 65.1 | 98.3 | 48.4 | 98.2 | 51.3 |
| SigLIP2 B/16 | 34.0 | 66.9 | 97.7 | 50.2 | 96.9 | 65.5 |
| **SigLIP2 SO400M** | 51.4 | **69.5** | 98.1 | 57.5 | 96.6 | **70.0** |
| BioCLIP | 21.6 | 40.7 | 98.9 | 42.9 | 95.0 | 50.8 |
| BioCLIP-2 | 25.1 | 49.5 | 98.0 | 58.4 | 96.6 | 66.7 |
| *ref: ResNet-50 (07)* | – | – | 99.4 | 28.0 | – | – |
| *ref: DINOv2-L probe (07)* | – | – | 98.7 | 51.5 | – | – |

**Findings:**
1. **Zero-shot VLMs beat every PlantVillage-trained model on the field.**
   - SigLIP2 SO400M reaches 69.5% on PlantDoc with no PlantVillage training at all (+41.5 points over the ResNet-50).
   - It gets only 51.4% on the lab test.
   - So the lab images are the unusual domain, not the field photos.
2. **Training on PlantVillage hurts field transfer, even for a linear head.**
   - For all five general web-trained VLMs (CLIP and SigLIP2), the probe scores *lower* on PlantDoc than zero-shot. For example,
     SigLIP2 SO400M drops from 69.5 to 57.5.
   - The two biology models are the exception: BioCLIP and BioCLIP-2 gain from the probe.
   - This is the same pattern as fine-tuned vs frozen DINOv2 in notebook 07, so it supports the paper's central claim.
3. **Probe + zero-shot gives the best field accuracy (70.0%) and high lab accuracy (96.6%).**
   - It still fails the lab condition of the gate, which allows a loss of at most 1 point (baseline 99.4%).
   - Under the full gate, the best passing model is still DINOv2-L (51.5%, lab −0.7).
   - SigLIP2 SO400M probe alone: 57.5% on PlantDoc, lab −1.3, which just misses.
4. **Symptom prompts help CLIP-L/DFN, but not BioCLIP.** For BioCLIP, the names-only prompts work better.
5. **Weak classes remain the tomato diseases:** bacterial spot 0%, early blight 17%, leaf mold 18%.

**Important caveat (contamination):**
- PlantDoc images were collected from the web.
- WebLI and DFN-2B are web-scale training sets.
- So the VLMs may have seen PlantDoc images or near copies during pretraining.
- Before the paper claims zero-shot superiority, run a contamination check: near-duplicate search of PlantDoc
  against public subsets of LAION/DataComp where possible. Otherwise, add a second field test set collected after the
  models' training cut-off, or one that is not on the web.

## Notebook 08 results: contamination check with a second field set (2026-12-06, Kaggle T4)

The second field set is Plant Pathology 2021: Cornell apple-orchard photos, 500 per class, with 4 classes mapped to
PlantVillage apple classes, so chance is 25%. The images were released as bare JPEGs with no captions, so they are
much less likely than PlantDoc to appear in web image-text training data. The trained-model and probe numbers are means
over 3 seeds.

| Model / method | PlantDoc (28 cl.) | Plant Pathology 21 (4 cl.) | Lab test |
|---|---|---|---|
| ResNet-50 baseline | 28.0 | 44.7 | 99.4 |
| ResNet-50 + all three augs | 32.5 | 45.9 | 98.7 |
| DINOv2-S fine-tuned | 27.4 | 44.0 | 99.8 |
| DINOv2-L probe | 51.5 | **33.7** | 98.6 |
| CLIP L/14 DFN zero-shot | 65.1 | 52.5 | 28.5 |
| CLIP L/14 DFN probe | 48.4 | 57.3 | 98.3 |
| BioCLIP-2 zero-shot | 49.5 | 40.5 | 24.5 |
| BioCLIP-2 probe | 58.4 | 58.3 | 98.0 |
| BioCLIP-2 probe + zero-shot | 66.7 | 67.4 | 96.6 |
| SigLIP2 SO400M zero-shot | 69.5 | 54.2 | 53.2 |
| **SigLIP2 SO400M probe** | **57.5** | **67.8** | 98.1 |
| SigLIP2 SO400M probe + zero-shot | 70.0 | 62.3 | 96.2 |

The rank agreement across the 13 model/method rows is Spearman ρ = 0.58 (p = 0.039).

**What survives and what does not:**
1. **Survives: frozen vision-language features plus a linear probe beat every PlantVillage-trained model on both field
   sets.**
   - SigLIP2 SO400M probe: +29.5 points on PlantDoc and +23.1 on Plant Pathology over the ResNet-50, at a lab cost of
     1.3 points.
   - BioCLIP-2 probe: +30.4 and +13.6.
   - This is now the most robust result in the project.
2. **Does not survive: zero-shot superiority.**
   - On PlantDoc, SigLIP2 zero-shot beats its own probe (69.5 vs 57.5). On Plant Pathology the order reverses
     (54.2 vs 67.8).
   - The zero-shot gain over the ResNet-50 shrinks from +41.5 to +9.6 points.
   - The claim in notebook 06 that "PlantVillage training hurts VLMs" is **withdrawn**: it holds only on PlantDoc.
3. **Does not survive: DINOv2 as the fix.**
   - DINOv2-L probe scores 33.7% on Plant Pathology, *below* the ResNet-50 (44.7%).
   - Its PlantDoc gain (+23.5) does not transfer.
   - The notebook 07 finding that "fine-tuning erases the DINOv2 benefit" is therefore specific to PlantDoc too.
4. **No sign of exact memorisation.**
   - Re-crop + mirror changes accuracy by < 4 points for every model on every set, and the drop on PlantDoc is not
     larger than on the other sets.
   - This rules out only *exact* image memorisation. It cannot separate near-duplicate contamination from PlantDoc
     simply looking more like web photos.

**Interpretation for the paper:**
- PlantDoc-only conclusions are fragile: two of our headline effects reversed on a second field set.
- The defensible claim is narrower: image-text-pretrained encoders with a linear probe trained on PlantVillage transfer
  to two independent field sets far better than PlantVillage-trained CNNs.
- The PlantDoc-specific zero-shot advantage is consistent with web contamination or domain similarity, and our tests
  cannot tell them apart.
- Limitation: Plant Pathology covers 4 apple classes only. A third field set covering other crops would strengthen
  the claim.

## Notebook 09 results: four field sets (2026-12-07, Kaggle T4, re-run with near-copies removed)

Two field sets are added to PlantDoc and the Plant Pathology apple photos:
- **Tomato, Pakistan:** Mendeley 2026, CC BY 4.0. Only the 830 original photos are used; its "7,200 images" are
  augmented copies of these. The 300 photos with a short side ≥ 1000 px are also reported separately.
  - **Clean subsets:** before any model is scored, each tomato photo is compared with every PlantDoc photo (DINOv2-L
    cosine). The 342 photos with cosine ≥ 0.90 are removed, leaving **489 clean photos**, 194 of them at phone
    resolution. The clean set is the one used for the headline tomato numbers.
- **Potato, Tanzania:** Zenodo 2023, CC BY 4.0. 500 photos per class.

All numbers are mapped accuracy (%). Trained models and probes are means over 3 seeds.

| Model / method | PlantDoc | Apple | Tomato all (830) | **Tomato clean (489)** | Tomato phone (300) | **Phone clean (194)** | Potato | Lab |
|---|---|---|---|---|---|---|---|---|
| ResNet-50 baseline | 28.0 | 44.6 | 37.3 | 31.3 | 39.4 | 36.9 | 80.1 | 99.4 |
| ResNet-50 + all three augs | 32.5 | 45.7 | 29.1 | 22.1 | 29.7 | 24.7 | 84.5 | 98.7 |
| DINOv2-S fine-tuned | 27.4 | 43.9 | 30.4 | 22.9 | 23.7 | 16.8 | 78.2 | 99.8 |
| DINOv2-L probe | 51.5 | 33.8 | 33.3 | 24.9 | 23.9 | 13.9 | 81.4 | 98.6 |
| CLIP L/14 DFN probe | 48.4 | 57.3 | 35.2 | 24.9 | 30.9 | 18.4 | 93.7 | 98.3 |
| SigLIP2 SO400M probe | 57.5 | 67.7 | 40.0 | 25.6 | 28.3 | 16.8 | 93.2 | 98.0 |
| **BioCLIP-2 probe** | **58.4** | **58.0** | **45.0** | **37.3** | **49.7** | **47.4** | **91.0** | 98.0 |
| SigLIP2 SO400M zero-shot | 69.5 | 54.4 | 45.5 | 44.2 | 45.7 | 47.9 | 65.8 | 53.2 |
| CLIP L/14 DFN zero-shot | 65.1 | 53.2 | 39.9 | 42.3 | 40.0 | 43.8 | 65.7 | 28.4 |
| BioCLIP-2 probe + zero-shot | 66.7 | 67.3 | 43.3 | 35.5 | 49.1 | 47.6 | 84.0 | 96.6 |

Chance is 3.6% for PlantDoc, 25% for apple, 16.7% for tomato and 33.3% for potato. The re-run reproduced the first
run's numbers to within 0.1 point. Per-image seed-0 predictions are in `results/09_predictions_seed0.npz`; the
per-photo similarity to PlantDoc is in `results/09_tomato_near_copies.csv`.

**Data-quality findings, which belong in the paper:**
- **The 2026 tomato set contains PlantDoc images.**
  - 238 of its 830 "original" photos have a DINOv2-L cosine ≥ 0.95 to a PlantDoc image (maximum 0.9997), and 342
    are ≥ 0.90.
  - Notebook 10 checked a sample by eye and refined this to 288 copies (35%); see below. So about a third of this
    "post-cutoff field set" overlaps a 2019 web-scraped set, and the claim that every tomato
    photo is new does not hold.
  - For 74% of the near-copies, the closest PlantDoc image has the same class.
  - Septoria leaf spot is the most affected class (113 of 195 photos); healthy the least (21 of 137).
- **Potato:** the 1,487 files that PIL could not open are not photos. 1,486 start with the AppleDouble header
  (`00 05 16 07`): they are macOS `._` metadata files inside the zips, with a `.jpg` name. One is a damaged JPEG. So
  the sample is not biased by camera or format.
  - The potato photos are close-ups of single leaves, close to the PlantVillage framing, which explains why every model
    scores high on them.
- No apple or potato image is a near-duplicate of a PlantVillage training image (all max cos < 0.92 to PlantVillage).

**What holds across all four field sets (tomato = clean set):**
1. **Only the BioCLIP-2 probe beats the ResNet-50 on every field set, and it still does without the PlantDoc
   near-copies.** The gains are +30.4 (PlantDoc), +13.4 (apple), +6.0 (clean tomato), +10.5 (clean phone tomato) and
   +10.8 (potato), at a lab cost of 1.4 points.
   - Removing the near-copies lowers the tomato gain from +7.8 to +6.0. It does not remove it.
   - The tomato gain is not uniform across seeds: +7.4, +0.8 and +9.8 on seeds 0–2 (36.6/37.2/38.0 vs
     29.2/36.4/28.2). The BioCLIP-2 probe is stable (±0.7); the baseline is not (±4.5). On clean phone tomato it
     is ahead on every seed (46.9–47.9 vs 30.4–43.3).
2. **SigLIP2 SO400M probe is not robust.** It is best on apple but well below the ResNet-50 on clean tomato (25.6 vs
   31.3) and clean phone tomato (16.8 vs 36.9). The "SigLIP2 holds on both field sets" conclusion from notebook 08 is
   narrowed accordingly.
3. **Zero-shot does well on clean tomato:** SigLIP2 44.2% and CLIP DFN 42.3%, against 31.3% for the baseline. This is
   the opposite of apple (notebook 08) and potato, where zero-shot is far below the probes, so it is not a general
   advantage.
4. **Training-time augmentation and fine-tuning hurt on tomato:** −9.2 and −8.4 points on the clean set.
5. **The gate is still not passed.** Every foundation-model probe except DINOv2-L loses 1.1–1.4 lab points (2.8–3.2 for
   probe + zero-shot), so none meets the strict lab condition (≤ 1 point). The DINOv2-L probe meets the lab condition (−0.8) but falls below the baseline on
   apple and tomato.

**Next:**
1. A DINOv2 probe trained with scale augmentation, or applied to multi-scale crops: does it fix the small-leaf
   weakness?
2. Partial fine-tuning (only the last blocks, or LoRA) to find where transfer is lost; a BioCLIP-2 probe with a small
   lab-accuracy fix (e.g. probe + kNN) to meet the ≤ 1 point gate.
3. Novelty check (`deep-research`): done, see [docs/related_work.md](docs/related_work.md). Concurrent work (Khalil et
   al. 2026, under review) already reports BioCLIP 2 as the best lab-to-field encoder on PlantDoc and Plant Pathology,
   so the paper's contributions shift to: PlantDoc-only conclusions reverse on other field sets; cross-dataset
   contamination of a 2026 field set; the background is not the main cause.
4. ~~Visually check a sample of the flagged tomato/PlantDoc pairs~~ (done, notebook 10).

## Notebook 10 results: are the flagged tomato photos really PlantDoc copies? (2026-12-07, local CPU)

12 random pairs per cosine band (seed 0), tomato photo next to its nearest PlantDoc image, judged by eye (by the AI
assistant; to be confirmed by the author) as same photo / same scene / different:

| Cosine band | Photos in band | Same photo | Different | Same pixel size as the PlantDoc image |
|---|---|---|---|---|
| ≥ 0.95 | 238 | 12 / 12 | 0 | 84.0% |
| 0.92–0.95 | 48 | 10 / 12 | 2 | 36–62% |
| 0.90–0.92 | 56 | 0 / 12 | 12 | 16.1% |
| 0.85–0.90 (control) | 217 | 0 / 12 | 12 | 10.1% |

- **Contamination confirmed.** Every sampled pair at ≥ 0.95 is the same photo, mostly at the identical pixel size,
  some cropped (one crop removes a Bugwood watermark). Among them are 2448 × 3264 and 2592 × 1944 photos, so even
  "phone-resolution" tomato photos can be PlantDoc copies.
- **The 0.90 threshold over-flagged.** No pair at 0.90–0.92 is a copy; many of those tomato photos carry a 2024 camera
  date stamp, i.e. they are the authors' own field photos. Both mismatches at 0.92–0.95 were at 0.920–0.922.
- **Refined rule:** a copy is cosine ≥ 0.93, or cosine ≥ 0.90 with the exact same pixel size. This flags **288 of 830
  (35%)** photos, against 342 for the old rule. Sample-based estimate: 238 + 48 × 10/12 ≈ 278.
- In one sampled copy the tomato label (Septoria) disagrees with the PlantDoc file name (early blight).

**Re-scored tomato accuracy (seed 0 only, from notebook 09's saved predictions)**, refined rule, 542 clean photos
(210 at phone resolution):

| Model / method | Clean | Gain vs ResNet-50 | Phone clean | Gain |
|---|---|---|---|---|
| ResNet-50 baseline | 29.0 | 0 | 37.1 | 0 |
| BioCLIP-2 probe | 34.7 | +5.7 | 44.8 | +7.6 |
| SigLIP2 SO400M probe | 23.6 | −5.4 | 15.2 | −21.9 |
| DINOv2-L probe | 24.2 | −4.8 | 14.3 | −22.9 |
| SigLIP2 SO400M zero-shot | 42.6 | +13.7 | 46.7 | +9.5 |

The conclusions of notebook 09 do not change with the refined rule. (The old rule gives 488 clean photos here vs 489
in notebook 09, because the saved cosine values are rounded to 4 decimals.)

## Notebook 11 results: closing BioCLIP-2's lab gap (2026-12-07, Kaggle T4)

Probe strength C (0.3–300), kNN (k = 10) and probe + kNN on frozen BioCLIP-2 features; every setting chosen on the
PlantVillage validation split only. Mean of 3 seeds; gains in points against the ResNet-50 baseline evaluated in the
same notebook (lab = full PlantVillage test split, 7,680 images).

| Setting | Val | Lab | Lab gain | PlantDoc | Apple | Tomato clean | Potato |
|---|---|---|---|---|---|---|---|
| ResNet-50 baseline | 99.4 | 99.4 | 0 | 28.0 | 44.6 | 31.2 | 80.1 |
| Probe C = 10 (as before) | 98.3 | 98.0 | −1.4 | 58.4 | 58.0 | 35.3 | 91.0 |
| **Probe + kNN C = 300 (chosen on val)** | 99.1 | 98.6 | **−0.7** | 58.0 | 61.7 | 34.5 | 91.1 |
| Probe C = 300 (best probe on val) | 98.9 | 98.6 | −0.7 | 53.8 | 55.4 | 31.7 | 92.9 |
| kNN k = 10 | 97.4 | 96.2 | −3.2 | 57.1 | 61.6 | 35.5 | 76.9 |

- **The gate passes** for probe + kNN at C = 300: on every seed the lab loss is 0.67–0.83 points and the PlantDoc gain
  is +28.9 to +30.7.
- **Trade-off:** raising C buys lab accuracy and costs field accuracy (PlantDoc 59.3 → 53.8 for the probe from C = 1 to
  300). The kNN vote recovers most of that field loss without hurting the lab score.
- **Tomato is fragile:** per seed the clean-tomato gain is +5.9, −3.3 and +7.4; the ResNet-50 itself varies ±4.7 on
  this set. Apple and potato gains hold on every seed.
- C = 300 is the edge of the grid; a larger C might be chosen on validation, likely with smaller field gains.

## Notebook 12 results: second and third CNN architecture (2026-12-07, Kaggle T4)

ConvNeXt-T and EfficientNet-B0 trained with the notebook 07 baseline recipe (5 epochs, AdamW, 3 seeds); BioCLIP-2
probe as in notebook 09 (C = 10). Mean of 3 seeds:

| Model | Lab | PlantDoc | Apple | Tomato clean | Tomato phone clean | Potato |
|---|---|---|---|---|---|---|
| ResNet-50 | 99.4 | 28.0 | 44.6 | 31.2 | 36.5 | 80.1 |
| ConvNeXt-T | 99.8 | 28.4 | 42.8 | 24.7 | 22.7 | 87.9 |
| EfficientNet-B0 | 99.7 | 23.0 | 37.3 | 27.4 | 31.9 | 71.9 |
| BioCLIP-2 probe | 98.0 | 58.4 | 58.0 | 35.2 | 45.2 | 90.9 |

- **The field gap is architecture-independent:** three CNNs within 0.4 lab points all score 23–28% on PlantDoc.
- **BioCLIP-2 beats every CNN on every field set and seed** (9 seed-matched comparisons per set: 3 CNNs × 3 seeds), except one: clean
  tomato against ResNet-50 seed 1 (−1.3). Against ConvNeXt-T it is +10.0 to +10.7 on clean tomato.
- With C = 10 its lab loss is 1.3–1.9 points against these CNNs; notebook 11's C = 300 setting would be needed to stay
  within 1 point of ResNet-50, and it was not tested against ConvNeXt-T (99.8%).
- The project rule "3 seeds and a second architecture" is now met for the CNN baseline.

## Notebooks 13–14 results: analyses asked for by the round-1 council review (2026-12-10)

Notebook 13 (Kaggle T4) re-ran every trained model and foundation-model head and saved the 38-class probabilities
of every image (`13_probs.npz`). Notebook 14 (local CPU) computed every analysis below from those probabilities.
Seeds: 3 trained models per row, or 3 random 90% training subsets for probes.

**Copy rule (council item 1).** A tomato photo counts as a PlantDoc copy if any of three tests flags it: the refined
cosine rule (288 photos), the filename test (273) or pHash ≤ 6 of 64 bits in any of 8 orientations (321). Together
these flag 350 of 830, leaving **480 clean** (210 phone photos). The pHash and filename tests add 62 photos the cosine
rule missed. A strict variant (any encoder cos ≥ 0.90) flags 641 and leaves 189. Copies by class range from 13%
(healthy) to 67% (Septoria leaf spot). No tomato photo is close to the PlantVillage training split (max DINOv2-L
cos 0.891). Potato has no pHash copy of PlantDoc. However, 620 of 1,500 potato photos reach cos ≥ 0.90 on some
encoder, so the cosine test alone is too loose for potato.

**All-seed table, 480 clean tomato photos** (`14_table_acc.csv`; balanced and chance-normalised versions are in
`14_table_balanced.csv` and `14_table_chance_norm.csv`). With the stricter copy rule, ResNet-50 scores 31.0 on clean
tomato. BioCLIP-2 probe scores 33.6, SigLIP2 probe + zero-shot 28.3 and BioCLIP-2 probe + zero-shot 32.1.
**The README claim "three rows beat ResNet-50 on all four sets" does not hold on the 480-photo set.**

**Paired bootstrap with Holm correction over 12 claims** (`14_claims_bootstrap.csv`, 10,000 resamples):

| Effect vs ResNet-50 | PlantDoc | Apple | Tomato clean | Potato |
|---|---|---|---|---|
| DINOv2-L probe | +23.5 [21.5, 25.6] | −10.8 [−12.9, −8.8] | −11.3 [−15.6, −6.9] | +1.3 n.s. |
| SigLIP2 SO400M zero-shot | +41.5 [39.3, 43.8] | +9.8 [7.2, 12.5] | +11.0 [4.9, 17.1] | −14.3 [−17.6, −11.0] |
| ResNet-50 + 3 augs | +4.5 [3.2, 5.8] | +1.1 n.s. | −8.8 [−11.5, −6.0] | +4.4 [2.9, 6.0] |

- **No row's 95% interval is above ResNet-50 on all four field sets** (`14_rows_ahead_on_all_four_ci.csv` is empty).
  BioCLIP-2 probe vs ResNet-50 on clean tomato is +2.6 [−2.6, 7.5]. It is clearly ahead of ConvNeXt-T (+9.7 [4.7, 14.4])
  and EfficientNet-B0 (+5.9 [1.2, 11.0]) there (`14_bioclip2_vs_cnns_bootstrap.csv`).
- **Rank agreement** (Spearman with PlantDoc, 13 rows of notebook 09; `14_rank_agreement.csv`): apple 0.56
  [0.13, 0.82], tomato clean 0.49 [−0.06, 0.79], potato 0.01 [−0.50, 0.58]. Without the zero-shot rows, potato rises to 0.37 (10 rows) and 0.68 (7 PlantVillage-trained rows), with wide intervals: the potato result depends on including the zero-shot rows.

**Crop identification vs disease (council item 3)** (`14_plantdoc_within_crop*.csv`, `14_matched_crop_claims.csv`).
Within-crop accuracy keeps only PlantDoc crops with at least two classes (1,882 images) and counts a prediction
correct only among that crop's classes. The DINOv2-L probe's +23.5 PlantDoc gain becomes **−0.5 within crop**: its
gain is crop recognition, not disease recognition. SigLIP2 zero-shot keeps +15.4 within crop, the three augmentations
+0.7. On PlantDoc images of the matching crop, the DINOv2-L probe is −7.3 on apple (field set −10.8). SigLIP2
zero-shot is −2.6 on potato (field set −14.3). The sign agrees with the field set in 8 of the 9 effect × crop cells; the exception is the DINOv2-L probe on tomato (+1.3 on PlantDoc tomato, −11.3 on the field set).

**C chosen on validation (council item 4)** (`14_chosen_C.csv`). The validation sweep picks C = 1000–3000 for every
probe, far above the C = 10 used in notebook 09. With the chosen C, PlantDoc accuracy falls for every probe: DINOv2-L
51.5 → 48.7, CLIP 48.4 → 40.0, SigLIP2 57.5 → 48.9, BioCLIP-2 58.4 → 52.2. Lab accuracy rises by about 1 point. The
C = 10 field numbers are therefore an optimistic choice that no validation set would make; the paper must report both.

**Per-class recall** (`14_per_class_recall.csv`): BioCLIP-2's clean-tomato score hides a near-total miss on early
blight (recall 0.01 vs ResNet-50 0.49). SigLIP2 zero-shot misses potato early blight (0.03), which accounts for most
of its potato loss.

**Zero-shot prompts** (`14_zeroshot_prompts.csv`): the prompt ensemble beats class names alone on PlantDoc for all
three models (SigLIP2 69.5 vs 66.1, CLIP 65.1 vs 58.0, BioCLIP-2 49.5 vs 45.8).

**What changes in the paper and README:** replace the 542-photo clean tomato set with the 480-photo set; drop "beats
ResNet-50 on all four sets" for every row; report the within-crop decomposition next to every PlantDoc gain; report
the validation-chosen C alongside C = 10. The main claim (PlantDoc gains do not predict gains on other field sets)
is unchanged and is stronger: the biggest PlantDoc gain (DINOv2-L) is crop recognition only.

## Notebook 15 results: field-side background test (2026-12-11, Kaggle T4, 3 seeds)

Review item 8. PlantDoc's detection release gives leaf boxes for 2,562 of our 2,578 PlantDoc photos. Field
backgrounds are the largest box-free rectangle of a PlantDoc photo (381 qualify); 2,000 lab leaves; 2,523 PlantDoc
photos whose boxes all carry the photo's class; 8,733 box crops. Rules were fixed before the run (10-point threshold,
as in notebook 02). Numbers from `results/15_changes.csv` and `results/15_rules.csv`:

| Rule (ResNet-50, mean of 3 seeds) | Value | Holds |
|---|---|---|
| 1 Field background costs >= 10 lab points | 10.9 (interval 9.7 to 12.1) | yes, at the threshold |
| 2 Box crops gain >= 10 PlantDoc points | +5.5 | no |
| 3 Context alone >= 2x chance | 0.64x chance (2.3% vs 3.6%) | no |

- A black background costs the same ResNet-50 11.1 points, so a field background is no worse than any unfamiliar one.
  With the 3 augmentations the field-background cost is 2.6 points.
- Leaf size is what breaks it: a half-size leaf on a field background gives 34.0% (-65.2), against -26.9 at half
  size on its own lab background (augs model: -21.2 vs -3.9).
- Frozen probes lose far more on field backgrounds than on black (DINOv2-L -40.8 vs -5.9; BioCLIP-2 -22.7 vs -10.3).
- PlantDoc context alone gives 2.3% for the ResNet-50 (below chance) but 20.7-36.6% for the frozen and zero-shot
  models: the surroundings name the crop for them, in line with the within-crop result of notebook 14.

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
