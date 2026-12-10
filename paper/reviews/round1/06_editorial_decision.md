# Editorial decision, round 1 (panel synthesis)

Draft reviewed: commit bdcb67c (7 pages). Reports: 01_journal_fit, 02_methodology, 03_domain, 04_perspective, 05_devils_advocate.

**Decision: Major revision.**

## Panel provenance (honest disclosure)
- Five seats, each a separate Claude subagent (claude-opus-5-5) with a fresh context. No seat saw another seat's report.
- All seats share one model family, so their errors may be correlated. Persona separation is not independence.
- The two-call sprint contract (paper-blind Phase 1, then paper-visible Phase 2) was **not** run. Each seat did one paper-visible pass. The advisory script checks (acronym, suggested references, claim audit) were not run.
- Synthesis written by the orchestrating session (Claude), the same session that drafted the paper. Treat it as the author's assistant summarising, not as an external editor.

## Recommendations

| Seat | Recommendation |
|---|---|
| Journal-fit (01) | Major revision |
| Methodology (02) | Major revision |
| Domain (03) | Major revision |
| Practical perspective (04) | Minor revision; major if W1 and W2 stay unaddressed |
| Devil's advocate (05) | 1 CRITICAL, 8 MAJOR, 6 MINOR |

## Devil's advocate CRITICAL issue, adjudicated
**DA-1: the four sets may measure different tasks.**
- Mapped PlantDoc spans 28 classes and 13 crops, so it partly measures crop identification. The other three sets are single-crop disease tasks.
- **Adjudication: validated and unresolved.** The paper has no within-crop or crop-matched analysis, so this alternative explanation of the "reversals" cannot be ruled out from what is reported. It blocks acceptance until it is resolved.
- Remedy: score PlantDoc within each crop, and compare the PlantDoc apple, tomato and potato subsets with the matching field sets. This can be done from the saved predictions.

## Consensus issues (three or more seats)
| # | Issue | Seats |
|---|---|---|
| C1 | No uncertainty: no intervals, no test-set error, ↓ markers inside noise, multiple comparisons ignored | 02 W1–W3, 05 DA-9, 01 W2 |
| C2 | "PlantDoc carries no information about potato" (ρ = 0.01) is over-read. The 13 rows are dependent, and the result depends on the three zero-shot rows: ρ ≈ 0.37 without them, 0.68 over the PlantVillage-trained rows only | 01 W4, 02 W4, 03 W3, 05 DA-2 |
| C3 | Who judged the copies is inconsistent. The abstract says "checked by eye", §8 says an AI assistant, the disclosure says the author reviewed them, and a hidden note is unresolved. Also: 12 pairs per band, and the rule was refined after notebook 09 had scored the models | 01 W5, 02 W5, 04 W2, 05 DA-8 |
| C4 | "Only BioCLIP-2 holds on all four" is contradicted by `\NBeatAllFour` = 3 (the probe + zero-shot ensembles). The gate model's tomato gain is negative on one seed. "35 of 36" pairs seeds arbitrarily | 01 W6, 02 W6, 05 DA-9 |
| C5 | Two clean-tomato subsets (489 vs 542) across tables, plus the 341 vs 342 count mismatch | 01 W7, 02 W7, 04 W4, 05 DA-12 |
| C6 | The background claim is too broad. Swap tests only class-specific lab cues; leaf-on-black drops 11.5 points; one seed, one model; field backgrounds are never tested | 03 W1, 05 DA-5/6/7, 02 W9 |
| C7 | Abstract and title overclaim relative to Table 2: reversals happen on one or two sets, and augmentation had already failed the gate on PlantDoc | 01 W2/W3/W10, 05 DA-3 |

## Issues from one or two seats, kept
- Class mapping, multi-label handling and subsampling are undocumented (03 W2). Cross-set gains ignore chance and headroom (03 W3, 02 W8).
- Field-set descriptions are thin, with no capture conditions or labeller, and potato is described as both "field" and "close-up" (03 W4).
- The copy finding is worded like an accusation. The record's stated sources are not checked and the creators are not contacted. Per-class removal rates are not shown (04 W1, W7, W10; 05 DA-14).
- Representation and deployment framing: which crops and regions are missing, no statement that no model is fit for advice, no per-class recall for costly errors (04 W5, W6).
- The clean subset is filtered with DINOv2-L, the same embedding as a tested model (05 DA-4).
- C = 300 sits at the edge of the grid (05 DA-10). The gate is defined on PlantDoc only and against ResNet-50 (05 DA-11). Zero-shot uses one prompt set (05 DA-15). 13 potato photos have cosine ≥ 0.90 to PlantDoc (05 DA-13).
- Novelty against Khalil et al. is not shown directly (01 W1). Table 4 and Fig. 3 could move to an appendix (01 W9). The §7 memorisation claim has no number behind it (01 W8).

## Strengths the panel agreed on
- A leak-free grouped split.
- Decision rules fixed in advance, with failures stated plainly.
- Four field sets from four countries.
- The copy audit itself, run before any scoring.
- Every number generated from released results.
- Two extra CNN baselines.
- Per-seed checks (02, 05) show that the DINOv2-L, SigLIP2 zero-shot and augmentation reversals are not seed noise, and that they hold against ConvNeXt-T and EfficientNet-B0 too.

## Revision roadmap
The final, merged list of required changes is in `paper/reviews/round1/09_council_merged.md`, which combines this synthesis with the two council reviews.
