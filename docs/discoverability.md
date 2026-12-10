# Discoverability plan (paper, repo, sharing)

Goal: people searching for PlantVillage, PlantDoc, plant disease field accuracy or dataset leakage find this work, and one figure plus one sentence carries the finding when shared. Claims stay as plain as the paper's (the council flagged overclaiming); nothing here is published until the author says so.

## Paper (arXiv)
- **Title:** keep the searched terms in it: "PlantVillage", "PlantDoc", "field". Candidate after revision: *PlantVillage Models in the Field: Conclusions From PlantDoc Do Not Transfer to Other Field Sets* (final wording depends on council item 1).
- **Abstract, first two sentences:** must contain plant disease recognition, PlantVillage, PlantDoc, field images, domain shift. arXiv and Google Scholar index the abstract, not the PDF body.
- **Categories:** primary cs.CV; cross-list cs.LG. q-bio is optional.
- **Keywords / metadata:** plant disease recognition; PlantVillage; PlantDoc; domain shift; out-of-distribution evaluation; dataset contamination; near-duplicate detection; foundation models; BioCLIP. Put the same terms in the PDF metadata (`\hypersetup`, already set).
- **Comments field:** "Code, per-image predictions and the list of tomato/PlantDoc copies: github.com/azizulabedinazmi/Leaf-or-Lab".
- **Companion listings after arXiv:** Papers with Code (link the repo, add PlantDoc, Plant Pathology 2021 and the tomato and potato sets as evaluated datasets), Hugging Face Papers page, ORCID works list.

## Repository (GitHub)
- **Description (≤ 350 chars):** "Do PlantVillage models work in the field? Four field test sets (PlantDoc, Plant Pathology 2021, Pakistan tomato, Tanzania potato), a leak-free split, and a near-copy audit. Notebooks, results and paper."
- **Topics:** plant-disease-detection, plantvillage, plantdoc, domain-shift, out-of-distribution, dataset-bias, data-leakage, near-duplicate-detection, foundation-models, bioclip, computer-vision, agriculture, kaggle.
- **README top:** one-sentence finding, the field-gains figure (Fig. 1) as a PNG, badges for arXiv, Kaggle notebooks and licence, and a "Cite this" block with a `CITATION.cff` file so GitHub shows "Cite this repository".
- **Social preview image** (Settings → Social preview, 1280×640): Fig. 1 with the title, so link previews on X, LinkedIn and Slack show the result.
- **Release + Zenodo DOI** at the arXiv version, so the code is citable.

## Sharing ("viral" without hype)
- One self-contained figure: Fig. 1, where lines crossing zero show how one field set misleads. Make a 1200×675 version with a one-line caption.
- Three hooks, all true and checkable:
  1. "A model that gains 23 points on PlantDoc loses 11 on apple photos."
  2. "35% of a 2026 field dataset are copies of PlantDoc images." Run this only after the author confirms the copy judgments and the dataset authors have been contacted.
  3. "Moving a leaf onto another class's background barely matters."
- A short thread or LinkedIn post (the li-post skill can draft it) linking the arXiv and repo; Kaggle notebooks go public at release with the same keywords in titles.

## Order
Do the council revisions first: the hooks above depend on items 1, 2 and 6 surviving. Then title, abstract and README, then the arXiv submission (author submits), then the repo release, topics and post. Every public step needs the author's go-ahead.
