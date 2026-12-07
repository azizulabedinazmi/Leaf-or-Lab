# Leaf or Lab?

**Shortcut learning, leakage and field failure in PlantVillage-trained plant disease classifiers.**

Models trained on PlantVillage report 99%+ accuracy but often collapse on real field photos. This repo tests *why*, using
something the dataset gives for free: every photo exists with and without its background, so every image has an exact
leaf mask. Full plan and go/no-go rules: [RESEARCH_PLAN.md](RESEARCH_PLAN.md).

## Studies

| Notebook | Study | Status |
|---|---|---|
| [00_data](notebooks/00_data.ipynb) | Download PlantVillage + PlantDoc, align color/grayscale/segmented, map PlantDoc classes | runnable |
| [01_leakage_splits](notebooks/01_leakage_splits.ipynb) | **Study 2** — near-duplicate groups, leaky vs leak-free splits | runnable |
| [02_shortcut_gonogo](notebooks/02_shortcut_gonogo.ipynb) | **Study 1** — counterfactual background test, go/no-go | done: WEAK (background swap −3.3 pts) |
| [03_field_gap](notebooks/03_field_gap.ipynb) | **Main study** — what breaks models in the field: diagnosis, training fixes, DINOv2 | done (1 seed): blur/scale hurt most; augmentations +≤4.8 pts; DINOv2 probe 43.3% on PlantDoc |
| [07_confirm](notebooks/07_confirm.ipynb) | 3-seed confirmation: augmentations, centre crop, DINOv2 S/B/L probes, fine-tuned DINOv2, fixed diagnosis | done: DINOv2-L probe 51.5 ± 0.2% on PlantDoc (+23.5 pts); fine-tuned DINOv2 27.4% |
| [08_contamination](notebooks/08_contamination.ipynb) | Contamination check: second field set (Plant Pathology 2021) + re-crop memorisation probe | done: probe result holds on both field sets; zero-shot and DINOv2 advantages are PlantDoc-specific |
| [09_four_field_sets](notebooks/09_four_field_sets.ipynb) | Adds Pakistan tomato (2026) and Tanzania potato field sets, near-duplicate check | done: only the BioCLIP-2 probe beats the ResNet-50 on all four field sets, also with the 342 tomato photos that copy PlantDoc removed |
| [10_near_copy_check](notebooks/10_near_copy_check.ipynb) | Visual check of the tomato photos flagged as PlantDoc copies | done: ≥ 0.95 all copies, 0.90–0.92 none; ~35% of the tomato set are PlantDoc copies; BioCLIP-2 result holds |
| [11_bioclip2_gate](notebooks/11_bioclip2_gate.ipynb) | BioCLIP-2 probe strength and kNN, chosen on PlantVillage validation only | done: probe + kNN (C = 300) loses 0.7 lab points and passes the gate; tomato gain not robust per seed |
| [12_second_arch](notebooks/12_second_arch.ipynb) | ConvNeXt-T and EfficientNet-B0 trained like the ResNet-50 (3 seeds) | done: all three CNNs reach 99.4–99.8% in the lab and 23–28% on PlantDoc; BioCLIP-2 beats each of them in the field |
| [90_pp21_train](notebooks/90_pp21_train.ipynb), [91_pp21_submit](notebooks/91_pp21_submit.ipynb) | Side project, not in the paper: Plant Pathology 2021 Kaggle late submission | done: 0.807 public / 0.818 private mean F1 |
| [04_openset](notebooks/04_openset.ipynb) | Unseen-disease detection | outline |
| [05_severity](notebooks/05_severity.ipynb) | Label-free lesion-area severity | outline |
| [06_vlm_zeroshot](notebooks/06_vlm_zeroshot.ipynb) | CLIP / SigLIP2 / BioCLIP zero-shot and probes vs DINOv2 | done: SigLIP2 SO400M zero-shot 69.5% on PlantDoc with no PlantVillage training (contamination check pending) |

**First results (1 seed):** a ResNet-50 reaches 99.5% on the leak-free lab test but only 27.0% on PlantDoc field
photos. Swapping the lab background costs just 3.3 points, so the background is not the main cause; see
[RESEARCH_PLAN.md](RESEARCH_PLAN.md) for the full table and the pivot. Notebook 03 found that blur, low resolution and
leaf scale hurt the lab model far more than colour or lighting. Training augmentations add at most 4.8 points on
PlantDoc, while a frozen DINOv2 ViT-S/14 with a linear classifier reaches 43.3% (+16.3 points). Notebook 07 confirmed
this over 3 seeds and corrected it:
- Frozen DINOv2 probes reach 45.2% (S), 47.6% (B) and 51.5% (L) on PlantDoc, against 28.0% for the ResNet-50
  baseline.
- Fine-tuning DINOv2-S end to end brings it back to 27.4%.
- The large clutter effect in notebook 03 was an artefact of the test and is withdrawn.

Notebook 06 went further:
- Zero-shot vision-language models, with no PlantVillage training, reach up to 69.5% on PlantDoc (SigLIP2 SO400M).
- Training a linear classifier on PlantVillage lowers that to 57.5%.
- PlantDoc comes from the web, so pretraining contamination still had to be ruled out.

Notebook 08 tested this on a second field set, Plant Pathology 2021 (apple-orchard photos with no captions):
- **Holds:** the SigLIP2 SO400M linear probe beats the ResNet-50 on both field sets: +29.5 points on PlantDoc and
  +23.1 on Plant Pathology, at a lab cost of 1.3 points.
- **Withdrawn:** the zero-shot advantage and the DINOv2 advantage are specific to PlantDoc. On Plant Pathology,
  SigLIP2 zero-shot scores 54.2% against 67.8% for its probe, and the DINOv2-L probe falls below the ResNet-50 (33.7%
  vs 44.7%).
- **Memorisation probe:** it finds no exact memorisation, but it cannot rule out near-duplicate contamination.

Notebook 09 added tomato (Pakistan, 2026) and potato (Tanzania) field sets:
- **About a third of the 830 tomato photos are copies of PlantDoc images**, although the set was published in 2026.
  Notebook 09 flagged 342 (DINOv2-L cosine ≥ 0.90). Notebook 10 checked a sample by eye: every pair at ≥ 0.95 is the
  same photo, but none at 0.90–0.92 is, so the refined count is 288 copies. The tomato numbers below use the 489
  photos left after the stricter 0.90 cut.
- **Only the BioCLIP-2 linear probe beats the ResNet-50 on all four field sets:** +30.4 points on PlantDoc, +13.4 on
  apple, +6.0 on clean tomato (+10.5 on its phone-resolution photos) and +10.8 on potato, at a lab cost of 1.4 points.
  The tomato gain varies by seed (+0.8 to +9.8) because the baseline itself varies.
- **The SigLIP2 probe falls below the ResNet-50** on clean tomato (25.6% vs 31.3%).
- With the refined copy rule (542 clean photos, seed 0) the BioCLIP-2 probe still leads the ResNet-50 by +5.7 points
  (+7.6 on phone-resolution photos).
- Notebook 11: with the probe setting chosen on PlantVillage validation (probe + kNN, C = 300), BioCLIP-2 loses only
  0.7 lab points and **passes the gate** (≥ +5 on PlantDoc on every seed, ≤ 1 lab point lost): +30.0 on PlantDoc,
  +17.1 on apple, +3.3 on clean tomato and +10.8 on potato. Stronger probes trade field accuracy for lab accuracy, and
  the tomato gain is negative on one of three seeds.
- Notebook 12: the field gap is not specific to ResNet-50. ConvNeXt-T and EfficientNet-B0, trained the same way, reach
  99.8% and 99.7% in the lab but 28.4% and 23.0% on PlantDoc. The BioCLIP-2 probe beats all three CNNs on every field
  set, on every seed except one (clean tomato vs ResNet-50, seed 1: −1.3).

All experiments live in notebooks. They run on Kaggle (00 on CPU, 01–02 on a T4 GPU); Kaggle settings are in
[`kaggle/kernels/`](kaggle/kernels) and pulled result files land in `kaggle/outputs/`. The same notebooks also run
locally.

## Setup

Needs a Kaggle API key at `~/.kaggle/kaggle.json` and an NVIDIA GPU (developed on an RTX 4060 Laptop, 8 GB).

```powershell
python -m uv sync
```

Run the notebooks in order (each one reads the previous one's output from `data/processed/`):

```powershell
.\.venv\Scripts\jupyter nbconvert --to notebook --execute --inplace notebooks/00_data.ipynb
```

## Data

- **PlantVillage** — Kaggle `abdallahalidev/plantvillage-dataset` (54k images, 38 classes). Training and in-lab testing.
- **PlantDoc** — github.com/pratikkayal/PlantDoc-Dataset. Field photos, used only as an external test set.

`data/` and `runs/` (checkpoints) are not committed.
