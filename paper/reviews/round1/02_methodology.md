# Round 1 — Peer Reviewer 1 (Methodology)

Reviewer: ML evaluation methodologist (seeds, confidence intervals, multiple comparisons, rank correlation).
Material checked: `paper/main.tex`, `sections/03–08`, `generated/numbers.tex`, `generated/tab_*.tex`, `results/09_long.csv`, `09_four_field_sets_std.csv`, `09_datasets.csv`, `10_pair_judgments.csv`, `10_pair_judgment_summary.csv`, `11_chosen_per_seed.csv`, `12_bioclip2_vs_cnns_per_seed.csv`, `12_summary_std.csv`, `RESEARCH_PLAN.md` (lines on bootstrap, Spearman, judging).

## Summary

The paper trains or probes 13 model/method rows on a leak-free PlantVillage split and scores them on four field sets. It claims that three PlantDoc gains (DINOv2-L probe, SigLIP2 zero-shot, augmentation) reverse on at least one other set, that PlantDoc rank does not predict potato rank, that a 2026 tomato set holds PlantDoc copies, and that a BioCLIP-2 probe beats three CNNs almost everywhere. From the per-seed files, the three headline reversals hold up against seed noise. All three seeds of the losing model sit below all three ResNet-50 seeds, and the gaps are 9–14 points. The statistics behind them are thin, though. The paper gives no intervals and no test-set (sampling) uncertainty. The ↓ markers in Table 2 flag differences well inside seed noise. The Spearman analysis runs on 13 rows that are not independent, and a null result there is reported as "carries no information". The copy rule rests on 12 pairs per band, judged by an AI assistant, and it was refined after the models had been scored on tomato. None of this overturns the main message, but each point needs a concrete fix before the claims can be stated as firmly as they are now.

## Strengths

- **Leakage is measured, not assumed.** §3 gives the near-duplicate rate under random and grouped splits (22.1% vs 0.0%). Every lab number uses the grouped split.
- **Three seeds for every trained model and probe.** Probe seeds resample 90% of the training data (§5), so the spread covers more than optimiser noise. The per-seed numbers are released (`09_long.csv`, `11_chosen_per_seed.csv`, `12_bioclip2_vs_cnns_per_seed.csv`), which made it possible to check this review's main question.
- **The headline reversals survive seed variation.** From `09_long.csv`:
  - DINOv2-L probe on apple: 33.7–34.0% against ResNet-50 43.7–45.9%.
  - Augmentation on clean tomato: 18.6/25.2/22.5% against 29.2/36.4/28.2%.
  - SigLIP2 zero-shot on potato: 65.8% against 77.1–84.8%.
  In each case the ranges do not overlap.
- **Decision rules were declared in advance.** Selection used PlantVillage validation only (§5), and the gate is stated per seed, not as a mean. §7 says plainly that tomato results should be reported per seed.
- **Gate per-seed reporting.** §6.4 reports the minimum and maximum lab loss (0.67–0.83) and the PlantDoc gain range (+28.9 to +30.7). This is the right form for a threshold claim.

## Weaknesses

### W1 — MAJOR — No intervals or test-set uncertainty anywhere [§5 "Seeds"; Table 2; Table 5; Fig. 1]
**Problem.** Tables 2 and 5 report only seed means. §5 says per-seed results "are in the repository". Seed SD is not test-set uncertainty. On clean tomato (n=489) a binomial SE at p≈0.3 is about 2.1 points; on phone-clean tomato (n=194) it is about 3.3 points. Zero-shot rows are called "deterministic", but they carry the same sampling error. The seed spread is also large where the reversals are claimed: the ResNet-50 seed SD is 4.5 points on clean tomato, 6.5 on phone-clean and 4.1 on potato (`09_four_field_sets_std.csv`). Table 5 has the same pattern: ConvNeXt-T phone SD 5.1, EfficientNet-B0 potato SD 5.8 (`12_summary_std.csv`). `RESEARCH_PLAN.md` (line 90) mentions a bootstrap 95% interval over PlantDoc images for seed 0, but the paper does not report it.
**Fix.**
1. Add ± seed SD, or the per-seed min–max, to every cell of Tables 2 and 5.
2. For each gain over ResNet-50 that a claim depends on, report a paired bootstrap 95% CI. Resample test images together with seeds (a hierarchical bootstrap: images within the set, crossed with the three seeds), using the saved predictions (`*_predictions_seed0.npz`; save the other seeds as well).
3. Add error bars to Fig. 1.

### W2 — MAJOR — The ↓ markers in Table 2 mark differences inside noise [Table 2; key-result box]
**Problem.** "↓ below the ResNet-50" is applied to any negative mean difference. Examples:
- DINOv2-S fine-tuned on PlantDoc: −0.6 against a ResNet-50 SD of 0.9.
- DINOv2-S fine-tuned on apple: −0.8, where its own SD is 4.4.
- DINOv2-S fine-tuned on potato: −1.9 against a baseline SD of 4.1.
§6.1 then says fine-tuned DINOv2-S "returns to the ResNet-50 level", which is the correct reading. The markers, however, make these look like the same kind of result as the −10.8 apple reversal. Readers will count arrows.
**Fix.** Mark only differences whose paired CI from W1 excludes zero, or whose seed ranges do not overlap. Use a second symbol for "within noise". State the criterion in the caption.

### W3 — MAJOR — Multiple comparisons are not acknowledged [§6.1; Table 2; Table 6 (2)]
**Problem.** Table 2 holds 10 rows × 5 field columns. The PlantDoc-only conclusions were selected for reversal checking after the results were visible. Claim (2) in Table 6, "PlantDoc gains … hold on other field sets: no", needs only one losing cell among three or four. With about 40 cells compared against a baseline whose tomato SD is 4–6 points, some sign flips will happen by chance.
**Fix.**
- State that the three effects tested were fixed before the other sets were scored, if they were. `RESEARCH_PLAN.md` should show this; cite the entry.
- For each of the three reversal claims, report the paired CI from W1. State a family-wise correction, Holm over the three claims × three non-PlantDoc sets. The three headline reversals should survive it. Say so explicitly, because that is the paper's strongest defence.

### W4 — MAJOR — The Spearman analysis: dependent rows, small n, and a null result read as "no information" [§6.1 "Rank agreement"; Abstract]
**Problem.**
1. Of the 13 rows, 3 are probe + zero-shot ensembles. Each is the average of two other rows in the same set, so the rows are not independent and ρ is inflated or deflated in ways that cannot be checked. Several rows share an encoder (three SigLIP2 rows, three CLIP rows, three BioCLIP-2 rows), so the effective n is closer to 5–7 encoders.
2. With n=13, the 95% CI for ρ=0.01 runs roughly from −0.54 to 0.56. "Carries no information about potato", in §6.1 and in the abstract ("does not predict"), treats a non-significant result as evidence of absence.
3. The p-values are reported as "p ≤ value, rounded up". The test is not named (exact permutation or t-approximation), and the "≤" wording is non-standard.
4. Seed means enter the analysis, so the seed variance (W1) is ignored.
5. `RESEARCH_PLAN.md` line 205 records "ρ = 0.58 (p = 0.039)" over the same 13 rows. The paper gives 0.56 / 0.75 / 0.01 for three pairs. It is not clear which pair 0.58 refers to, or whether rows changed.
**Fix.**
- Report ρ with a bootstrap CI over rows, and over seeds and images if possible.
- Repeat the analysis on the 10 non-ensemble rows, and on one row per encoder family, as a sensitivity check.
- Use an exact permutation p-value and report it as p = x.
- Rephrase the potato claim as "PlantDoc rank is a poor predictor of potato rank (ρ = 0.01, 95% CI […])".
- Consider Kendall's τ, which behaves better with ties at small n.
- Reconcile with the RESEARCH_PLAN value.

### W5 — MAJOR — Near-copy rule: tiny per-band samples, AI judge, and a post-hoc refinement [§6.2; §5 "Rules fixed in advance"; §8 "Visual judgments"]
**Problem.**
1. **Sample size.** 12 pairs per band. Clopper–Pearson 95% intervals:
   - 0/12 gives 0–26%. The 0.90–0.92 band (56 photos) could still hold about 15 copies, and the control band (217 photos) up to about 57.
   - 10/12 in 0.92–0.95 gives 52–98%.
   The threshold of 0.93 sits inside a band in which no sub-band data were collected. Nothing shows whether the 2 "different" pairs lie below 0.93.
2. **Judge.** §8 and `RESEARCH_PLAN.md` line 315 say an AI assistant made the judgments. The draft note in §8 shows that a human has not yet confirmed them. There is a single rater and no agreement statistic.
3. **Timing.** §5 says the refined rule was set "without looking at model accuracy". Notebook 09 had already scored every model on tomato under the cosine rule before notebook 10 refined it. The rule was therefore set after the scores existed, and the paper should say so rather than imply it was blind in time.
4. **The size clause.** The "≥ 0.90 with same pixel size" clause is justified by the size statistics (84% vs 10%). The paper does not report how many same-size pairs in 0.90–0.93 were actually inspected.
5. **Rescoring.** The robustness check under the refined rule (§6.2) uses seed 0 only, and only two models plus SigLIP2 zero-shot.
**Fix.**
- Have at least two humans judge all pairs in 0.90–0.95 (104 photos), plus a random 50 from the control band. Report Cohen's κ against the AI judgments.
- Report Clopper–Pearson intervals per band, and the implied range for the number of copies.
- Reword §5 to state that the refined rule was set after the models were scored, but without consulting those scores.
- Re-score all 13 rows on all three seeds under the refined rule, and show that Table 2's tomato column and the Spearman values do not change in sign.

### W6 — MAJOR — The tomato "reversals" and BioCLIP-2 tomato claims sit at the noise floor [§6.4; §7; Table 6 (5)]
**Problem.**
- The BioCLIP-2 probe's clean-tomato gain over ResNet-50 is +6.0 in Table 2. Per seed it is +5.7, −1.3 and +7.6 (`12_bioclip2_vs_cnns_per_seed.csv`).
- The gate model's gains are +5.9, −3.3 and +7.4.
- The "all but 1 of 36" count in Table 6 pairs seed i of the probe with seed i of each CNN. Seed indices are arbitrary labels across the two model types. The 9 possible pairings per set would give a different count, and the 36 comparisons are not independent: they share test images and the probe seed.
- The phone-clean column is left out of the 36 without explanation. Its gains are all positive, so including it would not hurt.
- The CNN-vs-probe phone comparisons use n=194 or fewer photos, where one image is 0.5 points.
**Fix.**
- Replace the "35/36" count with a per-set paired bootstrap CI of the BioCLIP-2 − CNN difference, pooling seeds and resampling images.
- Alternatively, report all 9 cross-seed pairings per set.
- Describe the tomato BioCLIP-2 advantage as "positive on 2 of 3 seeds, CI [...]" rather than as a holding claim.

### W7 — MINOR — Inconsistent definitions of the lab subset and of mapped accuracy across tables [§3; §4; Table 1; Tables 2–5]
**Problem.**
- Table 1 lists "Lab test (subset) 2,000 / 38", but nowhere does the paper say how the 2,000 images were drawn (stratified? which seed? the same for all models?).
- Table 3 uses 7,515 grouped test images with a usable mask, while §3 gives the grouped test split as 7,680.
- Table 5's Lab column does not say whether it is the 2,000 subset or the full split.
- The gate ("lose at most 1 lab point", §5) does not say which lab set it uses.
- "Mapped accuracy" is used for the lab column, where no mapping happens (all 38 classes).
- ResNet-50 PlantDoc mapped accuracy is 27.0 in Table 3 and §4 (run 02) but 28.0 in Table 2 (mean of the run-07 seeds). Both are called the ResNet-50.
- Tomato numbers differ between Table 2 (cosine rule, 489; ResNet 31.3, BioCLIP 37.3) and Table 5 (refined rule, 542; 31.2, 35.2). The refined-rule phone-clean count is missing from Table 1, which lists 194 only under the cosine rule.
**Fix.**
- Define the 2,000 subset (sampling procedure, stratification, fixed seed) in §3.
- Label every Lab column with n.
- State which lab set the gate uses.
- Give the refined-rule phone count in Table 1.
- Add a footnote that the 27.0 and 28.0 values are separate runs.
- Restrict "mapped accuracy" to field sets.

### W8 — MINOR — Class imbalance and chance level differ by set; only top-1 accuracy is reported [§4 "Mapped accuracy"; Table 2]
**Problem.** Chance varies from 3.6% to 33.3%, and gains in points are not comparable across sets: +13 points on potato (chance 33%) is not +13 on PlantDoc (chance 3.6%). The tomato and PlantDoc class counts are unbalanced, so top-1 can be driven by one large class.
**Fix.** Report balanced accuracy, or macro-F1, alongside top-1 for each set, at least in the appendix. Check whether any reversal changes sign under it.

### W9 — MINOR — The background test and synthetic diagnosis use one seed and no intervals [Table 3; Table 4; §8]
**Problem.** The go/no-go verdict is a 3.3-point swap drop against a 10-point threshold. Because the gap is wide, one seed is probably enough here, but Table 4's "smallest drop" bolding (e.g. 1.9 vs 4.7 vs 6.6 on 2,000 images) has no uncertainty. §8 acknowledges the single seed.
**Fix.** Add a binomial or bootstrap CI to the swap drop. In Table 4, bold only differences that are separated beyond the CI, or run the remaining two seeds.

## Questions

1. Were the three PlantDoc effects to be checked (DINOv2-L, SigLIP2 zero-shot, augmentation) chosen before apple, tomato and potato were scored? Where is this logged?
2. Which pair of sets does `RESEARCH_PLAN.md`'s ρ = 0.58 (p = 0.039) refer to, and why does it differ from the 0.56 in the paper?
3. How was the Spearman p-value computed, and what does "rounded up" mean in the macro comments?
4. Do any of the 2 "different" pairs in the 0.92–0.95 band fall above 0.93? How many same-size pairs between 0.90 and 0.93 were inspected?
5. Were the saved predictions kept for seeds 1–2, so that a hierarchical bootstrap is possible without re-running?
6. Is the 2,000-image lab subset the same for every model and seed?

## Recommendation

**Major revision.** The core empirical observation survives the check this panel asked for. The three headline reversals are larger than the seed spread, and no seed of the losing model overlaps any ResNet-50 seed. The statistical presentation is still not adequate for a benchmark-comparison paper:
- No intervals or test-set uncertainty (W1).
- Reversal markers inside noise (W2).
- No multiplicity handling (W3).
- A Spearman null on 13 dependent rows that is overstated in the abstract (W4).
- A copy rule based on 12 AI-judged pairs per band, refined after the models were scored (W5).
- Tomato-level BioCLIP-2 claims that rest on seed-index pairing (W6).

All of these can be fixed with analyses on outputs the authors already have, plus a human judging pass. If the fixes come back as expected, the paper would move to Minor.
