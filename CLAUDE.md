# Leaf-or-Lab — instructions for Claude

## Code
- Experiments are **Jupyter notebooks only** (`notebooks/NN_name.ipynb`). Do not create `.py` modules or scripts.
- **Notebooks run on Kaggle**, not on this PC. Each notebook has a folder in `kaggle/kernels/` with its
  `kernel-metadata.json`: CPU when no GPU is needed (00), T4 GPU (`--accelerator NvidiaTeslaT4`) otherwise.
  Push in order (later notebooks read earlier notebooks' outputs via `kernel_sources`), wait for each to finish,
  watch for long queues, and pull result files into `kaggle/outputs/`. GPU notebooks start with
  `assert torch.cuda.is_available()` so they fail fast instead of silently running on CPU.
- Kernels are **public** (released 2026-12-10) and belong in the Kaggle collection https://www.kaggle.com/work/collections/19767487.
- The same notebooks also run locally (VS Code, kernel `.venv`): a shared first cell detects Kaggle vs local.
  Manifests store paths relative to each dataset root.
- Use `python -m uv` (the bare `uv` command is broken on this machine).
- Every reported number uses the leak-free `split_grouped` split unless a cell explicitly compares against `split_random`.
- Result tables go to `results/*.csv`; checkpoints to `runs/` (not committed).

## Paper (LaTeX) and README writing
Use the **academic-research-skills** suite (https://github.com/imbad0202/academic-research-skills) for all
paper and README prose:
- `deep-research`: literature search and novelty check (`docs/related_work.md`).
- `academic-paper`: drafting the LaTeX paper in `paper/`, combined with the `preprint-paper-format` skill for the
  author's own two-column preprint layout.
- `academic-paper-reviewer`: simulated peer review of every full draft.
- `academic-pipeline`: the end-to-end research → write → review → revise flow once Studies 1–2 pass their go/no-go gates.
- Citation checks with `academic-paper` (citation-check mode) before any release.

## LLM council review
Before a paper draft or the README is considered final, run an **LLM council**:
1. Several different models (e.g. Claude, GPT, Gemini) each review the same draft independently.
2. Each model then reads and ranks the other reviews anonymously.
3. A chair model merges them into one list of required changes.
Record the merged review in `paper/reviews/` and address every item, or note why it was rejected.

## Claims
- Never write a number in the paper or README that is not produced by an executed notebook cell.
- State plainly when a study failed its go/no-go gate.
