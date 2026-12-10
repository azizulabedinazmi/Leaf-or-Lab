# Leaf or Lab? PlantVillage plant disease models tested on four field datasets

**One field set is not enough.** Plant disease classifiers trained on PlantVillage reach 99% in the lab and about
28% on real field photos. Which fix "works" depends on which field set you test on: a method that gains 23 points on
PlantDoc can lose 11 points on apple orchard photos.

[![Kaggle notebooks](https://img.shields.io/badge/Kaggle-notebooks-20BEFF?logo=kaggle&logoColor=white)](https://www.kaggle.com/work/collections/19767487)
[![Paper draft](https://img.shields.io/badge/paper-draft%20PDF-b31b1b)](paper/main.pdf)
[![License: MIT](https://img.shields.io/badge/code-MIT-green)](LICENSE)
[![Cite](https://img.shields.io/badge/cite-CITATION.cff-blue)](CITATION.cff)

![Gain over a PlantVillage-trained ResNet-50 on four field test sets](paper/figures/fig_field_gains.png)

*Each line is one method. Its gain over a ResNet-50 trained on PlantVillage, measured on PlantDoc and on three other
field sets. Lines that cross zero are conclusions that flip when the test set changes.*

## Key findings

All numbers come from the executed notebooks below (leak-free grouped split, 3 seeds unless noted).

| Finding | Number | Notebook |
|---|---|---|
| Lab vs field gap of a ResNet-50 | 99.4% on the PlantVillage test split, 28.0% on PlantDoc | [09](notebooks/09_four_field_sets.ipynb) |
| A frozen DINOv2-L linear probe | +23.5 points on PlantDoc, **−10.8 on apple** (Plant Pathology 2021) | [09](notebooks/09_four_field_sets.ipynb) |
| SigLIP2 SO400M zero-shot, no PlantVillage training | +41.5 points on PlantDoc, **−14.3 on potato** (Tanzania) | [09](notebooks/09_four_field_sets.ipynb) |
| Blur, scale and colour augmentations together | +4.5 points on PlantDoc, **−9.2 on clean tomato** (Pakistan) | [09](notebooks/09_four_field_sets.ipynb) |
| PlantDoc rank vs potato rank over 13 methods | Spearman ρ = 0.01 | [09](notebooks/09_four_field_sets.ipynb) |
| Tomato field photos (published 2026) that copy PlantDoc images | 288 of 830 (35%) | [10](notebooks/10_near_copy_check.ipynb) |
| Moving each leaf onto another class's lab background | −3.3 points (1 seed): the background is not the main shortcut | [02](notebooks/02_shortcut_gonogo.ipynb) |
| Methods ahead of the ResNet-50 on all four field sets | 3 of 12: the BioCLIP-2 probe, BioCLIP-2 probe + zero-shot, SigLIP2 probe + zero-shot | [09](notebooks/09_four_field_sets.ipynb) |

**Status:** the paper is a draft under revision. A simulated peer review and an LLM council
([paper/reviews/round1](paper/reviews/round1)) asked for crop-matched PlantDoc scores, bootstrap intervals and a
stricter copy screen. Notebooks 13 and 14 add these; the numbers above may change once they run.

## Notebooks

Every experiment is a Jupyter notebook that runs on Kaggle (free T4 GPU) and also runs locally.

| # | Notebook | What it does | Kaggle |
|---|---|---|---|
| 00 | [00_data](notebooks/00_data.ipynb) | Download PlantVillage and PlantDoc, align colour/grayscale/segmented versions, map PlantDoc classes | [open](https://www.kaggle.com/code/azizulabedinazmi/leaf-or-lab-00-data) |
| 01 | [01_leakage_splits](notebooks/01_leakage_splits.ipynb) | Near-duplicate groups in PlantVillage; leaky random split vs leak-free grouped split | [open](https://www.kaggle.com/code/azizulabedinazmi/leaf-or-lab-01-leakage-splits) |
| 02 | [02_shortcut_gonogo](notebooks/02_shortcut_gonogo.ipynb) | Background-swap test with exact leaf masks (go/no-go: weak, −3.3 points) | [open](https://www.kaggle.com/code/azizulabedinazmi/leaf-or-lab-02-shortcut-go-no-go) |
| 03 | [03_field_gap](notebooks/03_field_gap.ipynb) | What breaks lab models on field photos: blur, scale, colour, clutter; training fixes | [open](https://www.kaggle.com/code/azizulabedinazmi/leaf-or-lab-03-field-gap) |
| 06 | [06_vlm_zeroshot](notebooks/06_vlm_zeroshot.ipynb) | CLIP, SigLIP2 and BioCLIP zero-shot and linear probes | [open](https://www.kaggle.com/code/azizulabedinazmi/leaf-or-lab-06-vlm-zero-shot) |
| 07 | [07_confirm](notebooks/07_confirm.ipynb) | 3-seed confirmation: augmentations, DINOv2 S/B/L probes, fine-tuned DINOv2 | [open](https://www.kaggle.com/code/azizulabedinazmi/leaf-or-lab-07-confirm) |
| 08 | [08_contamination](notebooks/08_contamination.ipynb) | Second field set (Plant Pathology 2021 apple) and a memorisation probe | [open](https://www.kaggle.com/code/azizulabedinazmi/leaf-or-lab-08-contamination) |
| 09 | [09_four_field_sets](notebooks/09_four_field_sets.ipynb) | Four field sets: PlantDoc, apple, Pakistan tomato, Tanzania potato; near-duplicate check | [open](https://www.kaggle.com/code/azizulabedinazmi/leaf-or-lab-09-four-field-sets) |
| 10 | [10_near_copy_check](notebooks/10_near_copy_check.ipynb) | Visual check of tomato photos that copy PlantDoc images | [open](https://www.kaggle.com/code/azizulabedinazmi/leaf-or-lab-10-near-copy-check) |
| 11 | [11_bioclip2_gate](notebooks/11_bioclip2_gate.ipynb) | BioCLIP-2 probe strength and kNN, chosen on validation only (passes the lab gate) | [open](https://www.kaggle.com/code/azizulabedinazmi/leaf-or-lab-11-bioclip2-gate) |
| 12 | [12_second_arch](notebooks/12_second_arch.ipynb) | ConvNeXt-T and EfficientNet-B0 baselines: the field gap is not ResNet-specific | [open](https://www.kaggle.com/code/azizulabedinazmi/leaf-or-lab-12-second-arch) |
| 80 | [80_paper_exports](notebooks/80_paper_exports.ipynb) | Writes every number, table and figure of the paper from `results/` | local |
| 90–91 | [90_pp21_train](notebooks/90_pp21_train.ipynb), [91_pp21_submit](notebooks/91_pp21_submit.ipynb) | Side project: Plant Pathology 2021 late submission (0.818 private F1) | [90](https://www.kaggle.com/code/azizulabedinazmi/leaf-or-lab-90-pp21-train), [91](https://www.kaggle.com/code/azizulabedinazmi/leaf-or-lab-91-pp21-submit) |

Notebooks 04 (open-set) and 05 (severity) are outlines only. Kaggle settings for each notebook are in
[`kaggle/kernels/`](kaggle/kernels); result tables are in [`results/`](results); the research plan and go/no-go rules
are in [RESEARCH_PLAN.md](RESEARCH_PLAN.md).

## Datasets

| Role | Dataset | Source |
|---|---|---|
| Training, lab test | PlantVillage (54k images, 38 classes) | Kaggle `abdallahalidev/plantvillage-dataset` |
| Field test 1 | PlantDoc (web photos, 27 classes mapped to PlantVillage) | github.com/pratikkayal/PlantDoc-Dataset |
| Field test 2 | Plant Pathology 2021, apple orchard photos | Kaggle competition `plant-pathology-2021-fgvc8` |
| Field test 3 | Tomato leaf disease, Pakistan (2026), 830 original photos | Mendeley Data doi:10.17632/3mbnb82mxd |
| Field test 4 | Potato leaf disease, Tanzania (2025) | Zenodo doi:10.5281/zenodo.8286529 |

No images are redistributed here; the notebooks download them from the sources above.

## Run it

On Kaggle: open a notebook link above and press *Copy & Edit*, then *Run all*. Notebooks 01 onward need a T4 GPU and
read earlier notebooks' outputs.

Locally (Python 3.11, NVIDIA GPU, Kaggle API key in `~/.kaggle/kaggle.json`):

```powershell
python -m uv sync
.\.venv\Scripts\jupyter nbconvert --to notebook --execute --inplace notebooks/00_data.ipynb
```

## Paper

*One Field Set Is Not Enough: Lab-to-Field Conclusions for PlantVillage Models Change with the Test Set.* Draft in
[`paper/`](paper) (LaTeX, [PDF](paper/main.pdf)); every number in it is generated by
[notebook 80](notebooks/80_paper_exports.ipynb).

## Cite

```bibtex
@misc{azmi2026leaforlab,
  author = {Azmi, Azizul Abedin},
  title  = {One Field Set Is Not Enough: Lab-to-Field Conclusions for PlantVillage Models Change with the Test Set},
  year   = {2026},
  url    = {https://github.com/azizulabedinazmi/Leaf-or-Lab}
}
```

**Keywords:** plant disease detection, plant disease classification, PlantVillage, PlantDoc, domain shift,
out-of-distribution generalisation, lab-to-field gap, data leakage, near-duplicate detection, dataset contamination,
foundation models, DINOv2, CLIP, SigLIP2, BioCLIP-2, linear probe, zero-shot, precision agriculture, Kaggle.
