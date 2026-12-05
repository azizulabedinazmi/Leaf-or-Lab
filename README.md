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
| [02_shortcut_gonogo](notebooks/02_shortcut_gonogo.ipynb) | **Study 1** — counterfactual background test, go/no-go | runnable |
| [03_openset](notebooks/03_openset.ipynb) | **Study 3** — unseen-disease detection | outline |
| [04_severity](notebooks/04_severity.ipynb) | **Study 4** — label-free lesion-area severity | outline |
| [05_vlm_zeroshot](notebooks/05_vlm_zeroshot.ipynb) | **Study 5** — CLIP/SigLIP zero-shot vs fine-tuned | outline |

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
