# Related work and novelty check

Quick novelty scan (deep-research, three-way-scan style), 2026-12-07. Search: web search over arXiv, PMC, MDPI,
Frontiers, ScienceDirect, Research Square, GitHub and Mendeley, with queries for each claim below. This is not a
systematic review. "Read" says how much of each source was actually seen; most entries are known only from their
abstract or a search summary, so their numbers must be checked against the full text before they are cited in the
paper.

## Verdict per claim

| # | Our claim | Closest prior work | Novelty |
|---|---|---|---|
| 1 | PlantVillage CNNs collapse in the field (99.4% → 28.0% on PlantDoc) | Mohanty et al. 2016; many later papers | **None.** Well known; report only as the baseline. |
| 1b | The background explains little: swapping it with PlantVillage's own exact leaf masks costs 3.3 points | Noyan 2022 (capture bias beyond the background); "From laboratory to field" 2026 (says the gap is *mainly* background bias) | **Moderate.** The exact-mask counterfactual test is a distinct method, and the result disagrees with a 2026 paper. Worth keeping as a direct contrast. |
| 2 | Near-duplicate leakage in random PlantVillage splits does not inflate accuracy | PlantVillage leaf-ID split on Hugging Face; measurement-validity preprint 2026 (< 1 point change) | **Low.** Same conclusion already reported. Use as a confirmation, not a contribution. |
| 3 | Blur, resolution and leaf scale hurt far more than colour or lighting | Small corruption tests (potato HOG+SVM; TinyCNN; mango CNN robustness) | **Moderate.** No systematic factor decomposition for the lab-to-field gap was found, but the search for it was short. |
| 4 | Frozen foundation-model probes trained on PlantVillage beat CNNs in the field; BioCLIP-2 is best | **Khalil et al. 2026 (under review)**: 13 encoders, BioCLIP 2 best lab-to-field on PlantDoc (57.6%) and Plant Pathology (65.9%). "From laboratory to field" 2026: DINOv2 linear probe 51.1% on PlantDoc. | **Low for the headline.** Concurrent work reports the same main result. What remains new: two further crops (tomato, potato), and that the DINOv2, SigLIP2 and zero-shot advantages do **not** carry over from PlantDoc to the other field sets. |
| 5 | A 2026 "field" tomato set contains PlantDoc copies: 288 of 830 photos (35%), confirmed by eye on a sample | 2 of 33 PlantDoc papers audit near-duplicates (Research Square 2026); PlantDoc/TLD overlap; PlantVillage grape fully inside New Plant Diseases | **High, but narrow.** No report of this specific contamination was found. Visual check done (notebook 10). |

**Bottom line:** the paper cannot claim "foundation models close the lab-to-field gap" or "BioCLIP-2 transfers best"
as new; Khalil et al. (2026) and the 2026 frozen-feature paper got there first. The defensible contributions are:
1. **PlantDoc alone misleads.** Conclusions drawn on PlantDoc (DINOv2 probe, SigLIP2, zero-shot) reverse on apple,
   tomato or potato. Only one model (BioCLIP-2) holds on all four.
2. **Benchmark contamination.** A new, supposedly post-cutoff field set overlaps PlantDoc by ~35% (confirmed by
   eye); per-image audits change the tomato numbers.
3. **The background is not the main cause** (exact-mask counterfactual), against the 2026 frozen-feature paper's
   explanation.
4. Supporting: the factor diagnosis (blur/scale) and the leak-free split check.

Khalil et al. must be cited as concurrent work, and the BioCLIP-2 numbers compared with theirs.

## Sources (three-way scan)

### Khalil et al. 2026 — Laboratory Accuracy Is Not Field Accuracy
Source: GitHub code release (paper under review) | Year: 2026 | Link: https://github.com/Sarfarazk2/plant-disease-fm

- WHY: lab accuracy is used to choose models, but it may not predict field accuracy.
- HOW: 13 encoders (BioCLIP, BioCLIP 2, CLIP, SigLIP, DINOv2, ImageNet CNNs frozen and fine-tuned), trained on
  PlantVillage, tested on PlantDoc, Plant Pathology and a wheat set; zero-shot, lab-trained probes, few-shot, text +
  image fusion; bootstrap CIs and permutation tests; PlantDoc label audit.
- WHAT: BioCLIP 2 best lab-to-field (57.6% PlantDoc, 65.9% Plant Pathology), ≥ 22 points above fine-tuned CNNs; gain
  attributed to biology training, not size; 13 models within 3.5 lab points spread 33–47 field points; ≥ 10 of 236
  PlantDoc test labels are wrong.
  - **Method weaknesses** (empirical; read: README only)
    - not assessed (read scope: README; paper not public)

### From laboratory to field: Frozen foundation-model features toward robust plant disease recognition (2026)
Source: ScienceDirect (journal article; page blocked by a CAPTCHA, known from search summaries) | Year: 2026 |
Link: https://www.sciencedirect.com/science/article/pii/S2772375526007562

- WHY: PlantVillage classifiers drop from > 99% to about 26–30% on PlantDoc.
- HOW: frozen foundation features (DINOv2) with a linear probe vs trained CNNs; distillation into a 4 M-parameter CNN.
- WHAT: DINOv2 probe 51.1 ± 0.7% on PlantDoc; the authors attribute the gap mainly to background bias and say
  foundation features win by keeping the leaf in the crop, not by recognising disease better.
  - **Method weaknesses**: not assessed (read scope: abstract via search summary)

### Noyan 2022 — Uncovering bias in the PlantVillage dataset
Source: arXiv 2206.04374 | Year: 2022 | Link: https://arxiv.org/abs/2206.04374

- WHY: PlantVillage may contain bias a model can exploit.
- HOW: a classifier trained on only 8 background pixels per image.
- WHAT: 49.0% accuracy vs 2.6% chance; argues capture bias is also in the foreground, so removing the background is not
  enough.
  - **Method weaknesses**: not assessed (read scope: abstract via search summary)

### Mohanty, Hughes & Salathé 2016 — Using deep learning for image-based plant disease detection
Source: Frontiers in Plant Science (known via secondary summaries) | Year: 2016 | Link: https://doi.org/10.3389/fpls.2016.01419

- WHY / HOW / WHAT: the original PlantVillage CNN study; removing the background cost < 1 point in-lab, and accuracy on
  field images was just above 31% (per secondary summary; check the original).
  - **Method weaknesses**: not assessed (read scope: secondary summary)

### Leakage and evaluation audits
- **Measurement-validity protocol** (Research Square preprint, 2026): random 70/15/15 PlantVillage splits put 74.87%
  of test images in leaf groups seen in training, yet removing those siblings changes macro-F1 by < 1 point.
  https://www.researchsquare.com/article/rs-11809096/v1
- **Leakage-audited cross-dataset evaluation, apple and maize** (Research Square preprint): five CNNs trained on
  PlantVillage, macro-F1 0.949–1.000 in-lab vs 0.472–0.723 on Plant Pathology 2020 apple; one seed per model.
  https://www.researchsquare.com/article/rs-11242039
- **Data leakage in agricultural studies** (Research Square preprint): only 2 of 33 PlantDoc papers audit
  near-duplicates, one across datasets. https://www.researchsquare.com/article/rs-11368884/v1
- **PlantVillage leaf-ID split**: the Hugging Face card warns that images of one leaf must stay on one side of a
  split. https://huggingface.co/datasets/mohanty/PlantVillage
- **Grape benchmark** (arXiv 2608.20608): the PlantVillage grape subset is entirely contained in New Plant Diseases.
  https://arxiv.org/pdf/2608.20608
- **Cross-dataset tomato study** (bioRxiv 2024): PlantDoc and TLD share sources and overlap, so they were merged.
  https://www.biorxiv.org/content/10.1101/2024.10.07.617111v2.full.pdf

### Foundation models and vision-language models in plant disease
- **BioCLIP** (Stevens et al., CVPR 2024): https://arxiv.org/abs/2311.18803
- **BioCLIP 2** (NeurIPS 2025): https://arxiv.org/abs/2505.23883
- **Fusion and feature selection of frozen foundation models, in the wild** (MDPI Applied Sciences 2026): DINOv2-L/14
  best single backbone on PlantWild, PlantDoc and TPPD. https://www.mdpi.com/2076-3417/16/20/10427
- **Backbone diversity beats text supervision** (Frontiers in Plant Science 2026): self-supervised features stronger
  than contrastive ones for disease recognition. Our apple/tomato results contradict this outside PlantDoc.
  https://www.frontiersin.org/journals/plant-science/articles/10.3389/fpls.2026.1860665/full
- **Quantifying the reliability gap** (PMC 2026): PlantDoc accuracy 32.05%, a 67.7-point drop; standard mitigations
  help little. https://pmc.ncbi.nlm.nih.gov/articles/PMC13236948/
- **TinyCNN** (arXiv 2609.20290): Grad-CAM attention moves off the leaf in the field.
  https://arxiv.org/pdf/2609.20290
- **Zero-shot VLM evaluations:** LeafNet / LeafBench (CLIP, SigLIP2 baselines),
  https://www.researchgate.net/publication/400855263_LeafNet_A_Large-Scale_Dataset_and_Comprehensive_Benchmark_for_Foundational_Vision-Language_Understanding_of_Plant_Diseases; Rethinking plant disease diagnosis with ViTs and zero-shot
  learning, https://arxiv.org/abs/2511.18989; AgriPath, https://arxiv.org/abs/2603.13354

### Field data sets used
- Tomato Leaf Disease Classification Dataset in Pakistan, Mendeley 2026: https://data.mendeley.com/datasets/3mbnb82mxd
- PlantDoc (Singh et al. 2019): https://arxiv.org/abs/1911.10317

## Cross-paper synthesis
- **Common WHY:** lab accuracy on PlantVillage says little about field accuracy.
- **Divergent HOW:** most papers test one field set (usually PlantDoc), one seed, and do not audit cross-dataset
  duplicates. Khalil et al. use three field sets; we use four, three seeds, and an embedding-based near-copy audit.
- **Disagreements:** cause of the gap (background bias vs capture and scale factors); which representation transfers
  (self-supervised DINOv2 vs biology vision-language models). Our multi-set results side with biology VLMs and show
  the DINOv2 advantage is PlantDoc-specific.
- **Unresolved gap:** whether field benchmarks are independent of each other and of pretraining data. Our tomato
  finding is a concrete case.

## Before the paper
1. Read Khalil et al. when it is public, and the 2026 frozen-feature paper's full text; compare numbers and protocols.
2. ~~Visually check the flagged tomato/PlantDoc pairs~~ — done in notebook 10: confirmed for cosine ≥ 0.93; about
   288 of 830 photos (35%) are PlantDoc copies.
3. Check Mohanty et al. (2016) directly for the field-accuracy figure.
4. Run `academic-paper` citation-check before release.

AI disclosure: this scan was produced with AI-assisted search and summarisation; entries marked "search summary" were
not read in full.
