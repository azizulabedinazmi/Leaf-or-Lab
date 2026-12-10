<div align="center">

# 🌿 Leaf or Lab?

### PlantVillage plant disease models tested on four field datasets: one field set is not enough

*Author: **Azizul Abedin Azmi***

[![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.x-EE4C2C?logo=pytorch&logoColor=white)](https://pytorch.org/)
[![timm](https://img.shields.io/badge/timm%20%2B%20open__clip-ResNet%20%7C%20DINOv2%20%7C%20SigLIP2%20%7C%20BioCLIP--2-FFB000)](https://github.com/huggingface/pytorch-image-models)
[![Kaggle notebooks](https://img.shields.io/badge/Kaggle-Notebooks%20(T4%20runs)-20BEFF?logo=kaggle&logoColor=white)](#6-notebooks)
[![Dataset](https://img.shields.io/badge/Dataset-PlantVillage-20BEFF?logo=kaggle&logoColor=white)](https://www.kaggle.com/datasets/abdallahalidev/plantvillage-dataset)
[![Paper draft](https://img.shields.io/badge/Paper-draft%20PDF-b31b1b)](paper/main.pdf)
[![Code: MIT](https://img.shields.io/badge/Code-MIT-yellow.svg)](LICENSE)
[![Docs: CC BY 4.0](https://img.shields.io/badge/Docs%20%26%20figures-CC%20BY%204.0-lightgrey.svg)](LICENSE-docs)
[![Independent research](https://img.shields.io/badge/Type-Independent%20research-8A2BE2)](#15-independent-research-and-disclaimer)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0003--5269--6900-A6CE39?logo=orcid&logoColor=white)](https://orcid.org/0009-0003-5269-6900)

<img src="paper/figures/fig_field_gains.png" alt="Gain of each method over a PlantVillage-trained ResNet-50 on PlantDoc, apple, tomato and potato field photos; several lines cross zero" width="92%">

<sub>Each line is one method: its gain over a ResNet-50 trained on PlantVillage, on PlantDoc and three other field sets. Lines that cross zero are conclusions that flip when the test set changes.</sub>

</div>

---

## Abstract

Plant disease classifiers trained on the **PlantVillage** lab photos report 99% accuracy, yet fail on real field
photos. Most papers measure that gap, and the fixes for it, on a single field set: **PlantDoc**. This project asks
whether conclusions drawn from PlantDoc hold on other field data.

A ResNet-50, ConvNeXt-T, EfficientNet-B0, a fine-tuned DINOv2-S, frozen DINOv2-L, CLIP, SigLIP2 and BioCLIP-2
encoders (linear probe, zero-shot, and both together) are all trained on the same **leak-free grouped split** of
PlantVillage. They are tested on **four field sets**: PlantDoc, Plant Pathology 2021 (apple orchards), a 2026 tomato
set from Pakistan and a potato set from Tanzania, with accuracy restricted to each field set's classes and 3 seeds.

Conclusions often **reverse** between field sets, beyond paired-bootstrap noise after Holm correction. A frozen
DINOv2-L probe gains **+23.5 points** on PlantDoc and loses **10.8** on apple; SigLIP2 zero-shot gains **+41.5** on
PlantDoc and loses **14.3** on potato; colour, background and scale augmentations together gain **+4.5** on PlantDoc and
lose **8.8** on tomato. Scored within each crop's own classes, the DINOv2-L PlantDoc gain is **−0.5**: it recognises
crops, not diseases. A near-copy audit (embeddings, filenames, perceptual hashes) finds that **350 of the 830** tomato
photos (42%), published in 2026, are copies of PlantDoc images. Moving each leaf onto another class's lab background
costs only **3.3 points**, so a class-specific lab background is not the main shortcut.

<div align="center">

<!-- AUTO:HEADLINE:START -->
| Lab → field (ResNet-50) | DINOv2-L probe | SigLIP2 zero-shot | 3 augmentations | DINOv2-L PlantDoc gain within crop | Tomato photos copying PlantDoc |
|:---:|:---:|:---:|:---:|:---:|:---:|
| **99.4% → 28.0%** | +23.5 PlantDoc<br>**−10.8 apple** | +41.5 PlantDoc<br>**−14.3 potato** | +4.5 PlantDoc<br>**−8.8 tomato** | **−0.5** | **350 of 830** |
<!-- AUTO:HEADLINE:END -->

</div>

> [!NOTE]
> **Independent research, draft under revision.** A simulated peer review and an LLM council
> ([`paper/reviews/round1`](paper/reviews/round1)) asked for crop-matched PlantDoc scores, bootstrap intervals and a
> stricter copy screen. Notebooks 13 and 14 add these, and the README and paper now use their numbers; a second review
> round is still to come. Not
> affiliated with the dataset owners, and **not an agronomic tool**. See
> [Independent research and disclaimer](#15-independent-research-and-disclaimer).

## Table of contents

1. [Introduction](#1-introduction)
2. [Datasets](#2-datasets)
3. [Method](#3-method)
4. [Experimental setup](#4-experimental-setup)
5. [Results](#5-results)
6. [Notebooks](#6-notebooks)
7. [Discussion](#7-discussion)
8. [Pitfalls and how the notebooks handle them](#8-pitfalls-and-how-the-notebooks-handle-them)
9. [Reproducing the results](#9-reproducing-the-results)
10. [Project structure](#10-project-structure)
11. [Limitations and future work](#11-limitations-and-future-work)
12. [Paper](#12-paper)
13. [Citation](#13-citation)
14. [License](#14-license)
15. [Independent research and disclaimer](#15-independent-research-and-disclaimer)

---

## 1. Introduction

PlantVillage (54,305 leaf photos, 38 classes, 14 crops) has been "solved" since 2016. Its photos are single leaves on
a plain table under even light, so a model that scores 99% on them can still fail on a phone photo taken in a field.
The usual story is that the model learns the background. PlantVillage gives a direct test of that story for free:
every photo also exists with the background removed, which is an exact leaf mask.

The project started with that test and with a leakage check, then followed the evidence:

- **Study 2, leakage** ([01](notebooks/01_leakage_splits.ipynb)): 22.1% of random-split test images have a near-duplicate
  in the training set, but the CNN scores the same on a leak-free grouped split (99.45% vs 99.24%). Every number in
  this repository uses the grouped split.
- **Study 1, background shortcut** ([02](notebooks/02_shortcut_gonogo.ipynb)): swapping the background costs only 3.3
  points. The study failed its go/no-go gate, and the project pivoted to the lab-to-field gap itself.
- **Main study** ([03](notebooks/03_field_gap.ipynb)–[12](notebooks/12_second_arch.ipynb)): what breaks the models in the field, which
  fixes work, and whether those answers depend on the field set.

## 2. Datasets

| Role | Dataset | Images used | Classes | Source |
|---|---|---|---|---|
| Training and lab test | PlantVillage (colour, grayscale, segmented) | 54,305 | 38 | [Kaggle](https://www.kaggle.com/datasets/abdallahalidev/plantvillage-dataset) |
| Field set 1 | PlantDoc, web photos | 2,578 in classes shared with PlantVillage | mapped | [GitHub](https://github.com/pratikkayal/PlantDoc-Dataset) |
| Field set 2 | Plant Pathology 2021, apple orchards | 500 per class | 4 | [Kaggle competition](https://www.kaggle.com/competitions/plant-pathology-2021-fgvc8) |
| Field set 3 | Tomato leaf disease, Pakistan (published 2026) | 830 original photos | 6 | [Mendeley Data, doi:10.17632/3mbnb82mxd](https://doi.org/10.17632/3mbnb82mxd) |
| Field set 4 | Potato leaf disease, Tanzania | 500 per class | 3 | [Zenodo, doi:10.5281/zenodo.8286529](https://doi.org/10.5281/zenodo.8286529) |

No images are redistributed here; the notebooks download them from the sources above.

<p align="center">
  <img src="results/09_field_examples.png" alt="Example photos from the apple, tomato and potato field sets" width="88%">
</p>
<p align="center"><sub><b>Figure 2.</b> Example photos from the apple (top), tomato (middle) and potato (bottom) field sets.</sub></p>

## 3. Method

### 3.1 Models

| Family | Models | How they use PlantVillage |
|---|---|---|
| Trained end to end | ResNet-50, ConvNeXt-T, EfficientNet-B0 (ImageNet init), DINOv2-S fine-tuned | 5 epochs on the grouped training split |
| Frozen encoder + linear probe | DINOv2-L, CLIP ViT-L/14 (DFN-2B), SigLIP2 SO400M, BioCLIP-2 | L-BFGS logistic regression on frozen features |
| Zero-shot | CLIP, SigLIP2, BioCLIP-2 | none: class prompts only |
| Probe + zero-shot | CLIP, SigLIP2, BioCLIP-2 | average of the two probability vectors |
| Probe + kNN | BioCLIP-2 | probe and a k = 10 nearest-neighbour vote, setting chosen on validation |

### 3.2 Training fixes tested

Strong colour augmentation, background randomisation with the exact leaf masks, scale and clutter augmentation, and
all three together ("ResNet-50 + 3 augs"), each against the plain ResNet-50.

### 3.3 Near-copy audit

Every field photo is embedded with DINOv2-L and compared with every PlantDoc photo and the PlantVillage training
split. Pairs above a cosine threshold were checked by eye ([10](notebooks/10_near_copy_check.ipynb)). The refined
rule counts a tomato photo as a PlantDoc copy at cosine ≥ 0.93, or ≥ 0.90 when both images have the same pixel size.

## 4. Experimental setup

- **Split:** leak-free `split_grouped` (near-duplicates kept in the same split); every reported number uses it.
- **Metric:** accuracy with predictions restricted to the classes present in each field set ("mapped accuracy").
- **Seeds:** 3. For trained models a seed is a training run; for a probe it is a random 90% subset of the training data.
- **Lab gate** (fixed in advance): a fix must gain at least 5 points on PlantDoc on every seed and lose at most 1 lab point.
- **Hardware:** Kaggle (CPU for notebook 00, Tesla T4 GPU for the rest); also runs on a laptop RTX 4060 (8 GB).

## 5. Results

### 5.1 Four field sets (mean of 3 seeds)

<!-- AUTO:FOURFIELDS:START -->
| Method | Lab | PlantDoc | Apple | Tomato (clean) | Potato | Ahead of ResNet-50 (mean / beyond noise) |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| **BioCLIP-2 probe + zero-shot** | 96.6 | 66.7 <sub>(+38.7 ↑)</sub> | 67.3 <sub>(+22.7 ↑)</sub> | 32.1 <sub>(+1.0)</sub> | 84.0 <sub>(+3.9 ↑)</sub> | 4 / 3 of 4 |
| SigLIP2 SO400M probe + zero-shot | 96.2 | 70.0 <sub>(+42.0 ↑)</sub> | 62.2 <sub>(+17.6 ↑)</sub> | 28.3 <sub>(−2.7)</sub> | 85.0 <sub>(+4.9 ↑)</sub> | 3 / 3 of 4 |
| **BioCLIP-2 probe + kNN (val C)** | 99.0 | 57.4 <sub>(+29.4 ↑)</sub> | 61.2 <sub>(+16.6 ↑)</sub> | 32.6 <sub>(+1.6)</sub> | 91.6 <sub>(+11.5 ↑)</sub> | 4 / 3 of 4 |
| **BioCLIP-2 probe** | 98.0 | 58.4 <sub>(+30.4 ↑)</sub> | 58.0 <sub>(+13.4 ↑)</sub> | 33.6 <sub>(+2.6)</sub> | 91.0 <sub>(+10.8 ↑)</sub> | 4 / 3 of 4 |
| SigLIP2 SO400M probe | 98.0 | 57.5 <sub>(+29.5 ↑)</sub> | 67.7 <sub>(+23.1 ↑)</sub> | 18.7 <sub>(−12.4 ↓)</sub> | 93.2 <sub>(+13.1 ↑)</sub> | 3 / 3 of 4 |
| SigLIP2 SO400M probe (val C) | 99.0 | 48.9 <sub>(+20.9 ↑)</sub> | 69.9 <sub>(+25.3 ↑)</sub> | 22.6 <sub>(−8.5 ↓)</sub> | 91.5 <sub>(+11.4 ↑)</sub> | 3 / 3 of 4 |
| SigLIP2 SO400M zero-shot | 53.2 | 69.5 <sub>(+41.5 ↑)</sub> | 54.4 <sub>(+9.8 ↑)</sub> | 42.1 <sub>(+11.0 ↑)</sub> | 65.8 <sub>(−14.3 ↓)</sub> | 3 / 3 of 4 |
| BioCLIP-2 probe (val C) | 98.9 | 52.2 <sub>(+24.2 ↑)</sub> | 54.4 <sub>(+9.8 ↑)</sub> | 30.0 <sub>(−1.0)</sub> | 93.1 <sub>(+13.0 ↑)</sub> | 3 / 3 of 4 |
| CLIP L/14 DFN zero-shot | 28.4 | 65.1 <sub>(+37.1 ↑)</sub> | 53.2 <sub>(+8.6 ↑)</sub> | 41.2 <sub>(+10.2 ↑)</sub> | 65.7 <sub>(−14.5 ↓)</sub> | 3 / 3 of 4 |
| CLIP L/14 DFN probe + zero-shot | 98.2 | 51.3 <sub>(+23.3 ↑)</sub> | 58.4 <sub>(+13.8 ↑)</sub> | 19.6 <sub>(−11.5 ↓)</sub> | 92.8 <sub>(+12.6 ↑)</sub> | 3 / 3 of 4 |
| CLIP L/14 DFN probe | 98.3 | 48.4 <sub>(+20.4 ↑)</sub> | 57.3 <sub>(+12.7 ↑)</sub> | 19.1 <sub>(−11.9 ↓)</sub> | 93.7 <sub>(+13.5 ↑)</sub> | 3 / 3 of 4 |
| CLIP L/14 DFN probe (val C) | 99.1 | 40.0 <sub>(+12.0 ↑)</sub> | 57.2 <sub>(+12.6 ↑)</sub> | 19.2 <sub>(−11.9 ↓)</sub> | 90.5 <sub>(+10.4 ↑)</sub> | 3 / 3 of 4 |
| DINOv2-L probe (val C) | 99.4 | 48.7 <sub>(+20.7 ↑)</sub> | 38.4 <sub>(−6.2 ↓)</sub> | 17.6 <sub>(−13.4 ↓)</sub> | 86.9 <sub>(+6.8 ↑)</sub> | 2 / 2 of 4 |
| DINOv2-L probe | 98.6 | 51.5 <sub>(+23.5 ↑)</sub> | 33.8 <sub>(−10.8 ↓)</sub> | 19.7 <sub>(−11.3 ↓)</sub> | 81.4 <sub>(+1.3)</sub> | 2 / 1 of 4 |
| ResNet-50 + 3 augs | 98.7 | 32.5 <sub>(+4.5 ↑)</sub> | 45.7 <sub>(+1.1)</sub> | 22.3 <sub>(−8.8 ↓)</sub> | 84.5 <sub>(+4.4 ↑)</sub> | 3 / 2 of 4 |
| ResNet-50 | 99.4 | 28.0 | 44.6 | 31.0 | 80.1 | — |
| ConvNeXt-T | 99.9 | 28.4 <sub>(+0.4)</sub> | 42.8 <sub>(−1.8 ↓)</sub> | 24.0 <sub>(−7.1 ↓)</sub> | 87.9 <sub>(+7.8 ↑)</sub> | 2 / 1 of 4 |
| DINOv2-S fine-tuned | 99.8 | 27.4 <sub>(−0.6)</sub> | 43.9 <sub>(−0.8)</sub> | 22.2 <sub>(−8.9 ↓)</sub> | 78.2 <sub>(−1.9)</sub> | 0 / 0 of 4 |
| BioCLIP-2 zero-shot | 24.5 | 49.5 <sub>(+21.5 ↑)</sub> | 40.2 <sub>(−4.4 ↓)</sub> | 17.9 <sub>(−13.1 ↓)</sub> | 53.9 <sub>(−26.2 ↓)</sub> | 1 / 1 of 4 |
| EfficientNet-B0 | 99.7 | 23.1 <sub>(−4.9 ↓)</sub> | 37.3 <sub>(−7.3 ↓)</sub> | 27.7 <sub>(−3.3 ↓)</sub> | 71.9 <sub>(−8.2 ↓)</sub> | 0 / 0 of 4 |

<sub>Mapped accuracy (%), mean of 3 seeds (zero-shot rows: one deterministic run); in brackets the gain over the ResNet-50 in points, ↑/↓ when its 95% paired-bootstrap interval is above/below zero. Probes use C = 10 unless marked val C (chosen on validation). Lab = 2,000 images of the grouped PlantVillage test split. Tomato: the 480 photos left after removing PlantDoc copies (embedding, filename and hash tests). Bold: ahead of the ResNet-50 on all four field sets in the mean. Source: [`results/14_long.csv`](results/14_long.csv), [`results/14_all_vs_baseline_bootstrap.csv`](results/14_all_vs_baseline_bootstrap.csv).</sub>
<!-- AUTO:FOURFIELDS:END -->

### 5.2 Tomato photos that copy PlantDoc

<p align="center">
  <img src="paper/figures/fig_tomato_copies.png" alt="Similarity of each tomato photo to its nearest PlantDoc image, with the copy threshold" width="70%">
</p>
<p align="center"><sub><b>Figure 3.</b> Each tomato photo's similarity to its nearest PlantDoc image. The refined embedding rule flags 288 of 830; filename and perceptual-hash tests raise this to 350 (42%). The tables use the 480 photos left.</sub></p>

### 5.3 Is the field gap specific to ResNet-50?

<!-- AUTO:ARCHS:START -->
| Model | Lab | PlantDoc | Apple | Tomato (clean) | Potato |
|---|:---:|:---:|:---:|:---:|:---:|
| ResNet-50 | 99.4 | 28.0 | 44.6 | 31.2 | 80.1 |
| ConvNeXt-T | 99.8 | 28.4 | 42.8 | 24.7 | 87.9 |
| EfficientNet-B0 | 99.7 | 23.0 | 37.3 | 27.4 | 71.9 |
| BioCLIP-2 probe | 98.0 | 58.4 | 58.0 | 35.2 | 90.9 |

<sub>Mapped accuracy (%), mean of 3 seeds. Tomato uses the refined copy rule. Source: [`results/12_summary.csv`](results/12_summary.csv).</sub>
<!-- AUTO:ARCHS:END -->

### 5.4 The lab gate

<p align="center">
  <img src="paper/figures/fig_gate_tradeoff.png" alt="PlantDoc gain against lab accuracy loss for BioCLIP-2 probe settings" width="70%">
</p>
<p align="center"><sub><b>Figure 4.</b> Stronger BioCLIP-2 probes win back lab accuracy and give up field accuracy. The setting chosen on validation (probe + kNN, C = 300) passes the gate.</sub></p>

<!-- AUTO:GATE:START -->
| Setting (chosen on validation) | Lab loss | PlantDoc | Apple | Tomato (clean) | Potato | Lab loss ≤ 1 point |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| BioCLIP-2 kNN, k = 10 | −3.2 | +29.1 | +17.0 | +4.3 | −3.2 | no |
| BioCLIP-2 probe, C = 300 | −0.7 | +25.8 | +10.7 | +0.5 | +12.7 | yes |
| BioCLIP-2 probe + kNN, C = 300 | −0.7 | +30.0 | +17.1 | +3.3 | +10.9 | yes |

<sub>Gain over the ResNet-50 in points, mean of 3 seeds. The full gate also needs ≥ +5 on PlantDoc on every seed; notebook 11 finds that probe + kNN passes it ([per seed](results/11_chosen_per_seed.csv)). Source: [`results/11_chosen_on_val.csv`](results/11_chosen_on_val.csv).</sub>
<!-- AUTO:GATE:END -->

### 5.5 Background test (Study 1, 1 seed, ResNet-50)

<!-- AUTO:BACKGROUND:START -->
| Test condition | Accuracy | n |
|---|:---:|:---:|
| Normal lab photo | 99.5% | 7,515 |
| Leaf on another class's background | 96.2% | 7,515 |
| Leaf on smooth noise | 92.7% | 7,515 |
| Leaf on black (segmented) | 88.0% | 7,515 |
| Background only, leaf removed | 7.3% | 7,515 |
| Grayscale | 57.1% | 7,515 |
| PlantDoc field photos (mapped) | 27.0% | 2,578 |

<sub>ResNet-50, grouped split, seed 0. Chance is 2.6% (38 classes). Source: [`results/02_shortcut_baseline.csv`](results/02_shortcut_baseline.csv).</sub>
<!-- AUTO:BACKGROUND:END -->

## 6. Notebooks

Every experiment is a Jupyter notebook that runs on Kaggle (free T4 GPU) and also runs locally.

| # | Notebook | What it does | Kaggle |
|---|---|---|---|
| 00 | [00_data](notebooks/00_data.ipynb) | Download PlantVillage and PlantDoc, align colour/grayscale/segmented versions, map PlantDoc classes | [open](https://www.kaggle.com/code/azizulabedinazmi/leaf-or-lab-00-data) |
| 01 | [01_leakage_splits](notebooks/01_leakage_splits.ipynb) | Near-duplicate groups; leaky random split vs leak-free grouped split | [open](https://www.kaggle.com/code/azizulabedinazmi/leaf-or-lab-01-leakage-splits) |
| 02 | [02_shortcut_gonogo](notebooks/02_shortcut_gonogo.ipynb) | Background-swap test with exact leaf masks (go/no-go: weak) | [open](https://www.kaggle.com/code/azizulabedinazmi/leaf-or-lab-02-shortcut-go-no-go) |
| 03 | [03_field_gap](notebooks/03_field_gap.ipynb) | What breaks lab models on field photos: blur, scale, colour, clutter; training fixes | [open](https://www.kaggle.com/code/azizulabedinazmi/leaf-or-lab-03-field-gap) |
| 06 | [06_vlm_zeroshot](notebooks/06_vlm_zeroshot.ipynb) | CLIP, SigLIP2 and BioCLIP zero-shot and linear probes | [open](https://www.kaggle.com/code/azizulabedinazmi/leaf-or-lab-06-vlm-zero-shot) |
| 07 | [07_confirm](notebooks/07_confirm.ipynb) | 3-seed confirmation: augmentations, DINOv2 S/B/L probes, fine-tuned DINOv2 | [open](https://www.kaggle.com/code/azizulabedinazmi/leaf-or-lab-07-confirm) |
| 08 | [08_contamination](notebooks/08_contamination.ipynb) | Second field set (Plant Pathology 2021 apple) and a memorisation probe | [open](https://www.kaggle.com/code/azizulabedinazmi/leaf-or-lab-08-contamination) |
| 09 | [09_four_field_sets](notebooks/09_four_field_sets.ipynb) | Four field sets and the near-duplicate check | [open](https://www.kaggle.com/code/azizulabedinazmi/leaf-or-lab-09-four-field-sets) |
| 10 | [10_near_copy_check](notebooks/10_near_copy_check.ipynb) | Visual check of tomato photos that copy PlantDoc images | [open](https://www.kaggle.com/code/azizulabedinazmi/leaf-or-lab-10-near-copy-check) |
| 11 | [11_bioclip2_gate](notebooks/11_bioclip2_gate.ipynb) | BioCLIP-2 probe strength and kNN, chosen on validation only | [open](https://www.kaggle.com/code/azizulabedinazmi/leaf-or-lab-11-bioclip2-gate) |
| 12 | [12_second_arch](notebooks/12_second_arch.ipynb) | ConvNeXt-T and EfficientNet-B0 baselines | [open](https://www.kaggle.com/code/azizulabedinazmi/leaf-or-lab-12-second-arch) |
| 13 | [13_full_probs](notebooks/13_full_probs.ipynb) | Full class probabilities for every model, seed and image; probe strength chosen on validation; pHash copy check | [open](https://www.kaggle.com/code/azizulabedinazmi/leaf-or-lab-13-full-probs) |
| 14 | [14_review_analyses](notebooks/14_review_analyses.ipynb) | Review analyses: stricter copy rule, paired bootstrap with Holm, within-crop PlantDoc, per-class recall, prompts | [open](https://www.kaggle.com/code/azizulabedinazmi/leaf-or-lab-14-review-analyses) |
| 15 | [15_field_background](notebooks/15_field_background.ipynb) | Field-side background test: lab leaves on real PlantDoc field backgrounds, PlantDoc box crops and context only, 3 seeds | [open](https://www.kaggle.com/code/azizulabedinazmi/leaf-or-lab-15-field-background) |
| 80 | [80_paper_exports](notebooks/80_paper_exports.ipynb) | Writes every number, table and figure of the paper from `results/` | local |
| 90–91 | [90_pp21_train](notebooks/90_pp21_train.ipynb), [91_pp21_submit](notebooks/91_pp21_submit.ipynb) | Side project: Plant Pathology 2021 late submission (0.818 private F1) | [90](https://www.kaggle.com/code/azizulabedinazmi/leaf-or-lab-90-pp21-train), [91](https://www.kaggle.com/code/azizulabedinazmi/leaf-or-lab-91-pp21-submit) |

Notebooks 04 (open-set) and 05 (severity) are outlines only.

## 7. Discussion

- **Report more than one field set.** A paper that tests one fix on PlantDoc alone can report the opposite of what
  happens on another farm's photos. How well the PlantDoc ranking predicts another set depends on the methods
  compared: for potato, Spearman ρ is 0.01 over the 13 rows of the first run but 0.68 over the 7 rows without any
  zero-shot component, and every interval is wide ([14](notebooks/14_review_analyses.ipynb)).
- **Check field sets against each other.** 42% of a tomato set published in 2026 copies PlantDoc, so a model tuned
  on PlantDoc would look better on it than it is.
- **A class-specific background is not the main shortcut.** Swapping the background between classes costs little;
  blur, resolution and leaf scale cost far more ([03](notebooks/03_field_gap.ipynb)). Unfamiliar backgrounds cost
  more than a swap (leaf on black: −11.5). A real field background, cut from PlantDoc photos with their leaf boxes,
  costs the ResNet-50 10.9 points, no more than black (11.1); a half-size leaf on it drops the model to 34.0%, and
  cropping PlantDoc photos to their leaves gains only 5.5 points ([15](notebooks/15_field_background.ipynb)).
- **Image-text encoders transfer best so far**, but not uniformly. Three BioCLIP-2 rows are ahead of the ResNet-50 on
  all four field sets in the mean, but **no method's 95% bootstrap interval is above the ResNet-50 on all four**:
  BioCLIP-2 probe vs ResNet-50 on clean tomato is +2.6 [−2.3, 7.5]. Against ConvNeXt-T and EfficientNet-B0 it is
  ahead beyond noise on every set.
- **A large PlantDoc gain can be crop recognition only.** Scored within each crop's own classes, the DINOv2-L probe's
  +23.5 PlantDoc gain becomes −0.5; SigLIP2 zero-shot keeps +15.4 ([14](notebooks/14_review_analyses.ipynb)).
- **The probe strength matters.** Chosen on validation, C is 1000–3000 for every probe, and PlantDoc accuracy falls
  (SigLIP2 57.5 → 48.9, BioCLIP-2 58.4 → 52.2). The C = 10 field numbers in the tables are the optimistic setting.

## 8. Pitfalls and how the notebooks handle them

<details open>
<summary><b>1. Near-duplicate leakage in PlantVillage</b></summary>

Many PlantVillage photos are near-identical shots of the same leaf. A random split puts copies in both train and
test. Notebook 01 links same-class pairs with DINOv2-S cosine ≥ 0.95 into groups and builds `split_grouped`, which
every other notebook uses.
</details>

<details>
<summary><b>2. A field set that copies another field set</b></summary>

The 2026 tomato set contains PlantDoc images. Notebook 09 flags them and notebook 10 checks samples by eye; tables use
the clean photos only.
</details>

<details>
<summary><b>3. Unfair accuracy on a 38-class model</b></summary>

A field set has fewer classes than PlantVillage. Predictions are restricted to the classes the field set contains
("mapped accuracy"), so every model is scored on the same question.
</details>

<details>
<summary><b>4. Choosing settings on the test set</b></summary>

Probe strength and the kNN mix are chosen on the PlantVillage validation split only (notebook 11), never on a field set.
</details>

<details>
<summary><b>5. HEIC files with a .jpg name</b></summary>

Some archive photos are HEIC images. The notebooks register `pillow-heif` and log every file they cannot read.
</details>

## 9. Reproducing the results

### Option A: Kaggle

Open a notebook link in [section 6](#6-notebooks), press **Copy & Edit**, then **Run all**. Notebooks 01 onward need a
T4 GPU and read earlier notebooks' outputs (attached as inputs). The Kaggle settings of each notebook are in
[`kaggle/kernels/`](kaggle/kernels).

### Option B: local GPU

Python 3.11, an NVIDIA GPU and a Kaggle API key in `~/.kaggle/kaggle.json`:

```powershell
python -m uv sync
.\.venv\Scripts\jupyter nbconvert --to notebook --execute --inplace notebooks/00_data.ipynb
```

Run the notebooks in order; each reads the previous one's outputs from `data/processed/`.

## 10. Project structure

```text
Leaf-or-Lab/
├── notebooks/            # every experiment, executed, with outputs
├── kaggle/kernels/       # Kaggle settings (kernel-metadata.json) for each notebook
├── results/              # result tables (CSV), figures and Kaggle logs
├── paper/                # LaTeX paper draft, generated numbers and tables, figures, reviews
├── docs/                 # related work and the discoverability plan
├── RESEARCH_PLAN.md      # studies, go/no-go gates and the running log of results
├── CITATION.cff          # "Cite this repository" metadata
├── LICENSE               # MIT, for the code and notebooks
├── LICENSE-docs          # CC BY 4.0, for docs and figures
└── pyproject.toml        # dependencies (python -m uv sync)
```

`data/` and `runs/` (checkpoints) are not committed.

## 11. Limitations and future work

**Limitations**
- Four field sets, three of them single-crop. PlantDoc mixes 13 crops, so part of its score is telling crops apart.
- The copy audit uses one embedding model and a sample checked by eye; a filename and perceptual-hash screen is in
  progress (notebook 13).
- No confidence intervals yet beyond the seed spread; a paired bootstrap is in progress (notebook 14).
- The models are research baselines and have not been tested in the field by farmers or agronomists.

**Future work** (proposed, not implemented)
- Score PlantDoc within each crop and compare it with each matching field set.
- Add more field sets from other countries and crops.
- Open-set detection of unseen diseases (notebook 04) and label-free severity (notebook 05).

## 12. Paper

*One Field Set Is Not Enough: Lab-to-Field Conclusions for PlantVillage Models Change with the Test Set.* Draft in
[`paper/`](paper) (LaTeX, [PDF](paper/main.pdf)). Every number in it is written by
[notebook 80](notebooks/80_paper_exports.ipynb) from the result tables; none is typed by hand.

## 13. Citation

If you use this work, please credit it (see [License](#14-license)). GitHub's **"Cite this repository"** button
(from [`CITATION.cff`](CITATION.cff)) gives the same citation in APA and BibTeX.

```bibtex
@misc{azmi2026leaforlab,
  author       = {Azizul Abedin Azmi},
  title        = {One Field Set Is Not Enough: Lab-to-Field Conclusions for PlantVillage Models Change with the Test Set},
  year         = {2026},
  howpublished = {\url{https://github.com/azizulabedinazmi/Leaf-or-Lab}},
  note         = {ORCID: 0009-0003-5269-6900. Code: MIT License; documentation and figures: CC BY 4.0}
}
```

**References**
1. Hughes DP, Salathé M. An open access repository of images on plant health to enable the development of mobile disease diagnostics. *arXiv:1511.08060*, 2015.
2. Singh D, Jain N, Jain P, Kayal P, Kumawat S, Batra N. PlantDoc: A dataset for visual plant disease detection. *CoDS-COMAD*, 2020. doi:10.1145/3371158.3371196
3. Plant Pathology 2021 – FGVC8. Kaggle competition, 2021. See also Thapa R, et al. The Plant Pathology Challenge 2020 data set to classify foliar disease of apples. *Applications in Plant Sciences* 8, 2020.
4. Malik MN, Ali SH, Ali H. Tomato Leaf Disease Classification Dataset in Pakistan. Mendeley Data, 2026. doi:10.17632/3mbnb82mxd.1
5. Laizer H, Mduma N, Machuve D, et al. Irish Potato Imagery Dataset for Early Detection of Crop Diseases. Zenodo, 2023. doi:10.5281/zenodo.8286529
6. Oquab M, Darcet T, Moutakanni T, et al. DINOv2: Learning robust visual features without supervision. *arXiv:2304.07193*, 2023.
7. Tschannen M, Gritsenko A, Wang X, et al. SigLIP 2: Multilingual vision-language encoders with improved semantic understanding, localization, and dense features. *arXiv:2502.14786*, 2025.
8. Gu J, Stevens S, Campolongo EG, et al. BioCLIP 2: Emergent properties from scaling hierarchical contrastive learning. *arXiv:2505.23883*, 2025.

The full, verified reference list is in [`paper/references.bib`](paper/references.bib).

## 14. License

| Part | License | What you must do |
|---|---|---|
| **Code and notebooks** | [MIT](LICENSE) | Keep the copyright notice *"Copyright (c) 2026 Azizul Abedin Azmi"* and the license text in every copy |
| **Documentation, paper text and figures** | [CC BY 4.0](LICENSE-docs) | Give appropriate credit, link to the license, and indicate if changes were made |

For the documentation and figures, the credit must include the name **"Azizul Abedin Azmi"**. Example:

> "Leaf or Lab?" by Azizul Abedin Azmi, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Changes were made.

**Data:** none of the five datasets is covered by either license, and no images are redistributed here. Use them under
the terms on their own pages (section 2). Some figures show example photos from them for illustration only. The Kaggle
copies of the notebooks are published by Kaggle under Apache 2.0.

## 15. Independent research and disclaimer

- **Purpose.** Independent research by Azizul Abedin Azmi, not a commercial product or service.
- **No affiliation.** Not affiliated with, sponsored or endorsed by the creators of PlantVillage, PlantDoc, Plant
  Pathology 2021, the Pakistan tomato or Tanzania potato datasets, or by Kaggle.
- **Data.** No dataset images are redistributed here. The example figures are for illustration only.
- **Not an agronomic tool.** The models have not been validated in the field. Do not use them to make decisions about
  crops or treatments.
- **No warranty.** Everything here is provided "as is", without warranty of any kind (see [LICENSE](LICENSE)).
- **Takedown requests.** If you are a rights holder and want any material removed, please
  [open an issue](https://github.com/azizulabedinazmi/Leaf-or-Lab/issues) and it will be removed promptly.

---

<div align="center">
<sub>Made by <b>Azizul Abedin Azmi</b> · <a href="https://orcid.org/0009-0003-5269-6900">ORCID 0009-0003-5269-6900</a></sub>
<br>
<sub>Keywords: plant disease detection · plant disease classification · PlantVillage · PlantDoc · domain shift · out-of-distribution generalisation · lab-to-field gap · data leakage · near-duplicate detection · dataset contamination · foundation models · DINOv2 · CLIP · SigLIP2 · BioCLIP-2 · linear probe · zero-shot · precision agriculture · Kaggle</sub>
</div>
