# Cross-ranking of anonymous reviews A, B, C (model B)

## 1. Ranking (most to least useful)

1. **C**: the most accurate on the files, and the only review that found a new, checkable defect (46 tomato photos whose filename equals their nearest PlantDoc match but fall below the 0.90 cosine rule). Its issues are specific, with locations and fixes.
2. **B**: the broadest and deepest on statistics (CIs, ensembles outside Table 1, colour confound, model-family confound in rho, copy-rule logic, probe tuning). Every claim I spot-checked is correct. It ranks below C only because several issues are repeated elsewhere, and its length dilutes priority. Its "required fixes" list (1, 2, 5, 6, 7) is a good triage.
3. **A**: a synthesis, so it is accurate but shallow and gives few numbers. Its main value is the DA-1 point (PlantDoc spans 13 crops, so part of the "reversal" could be crop identification) and the consensus mapping. It also admits that the planned two-call protocol and script checks were not run.

## 2. Spot-checks against the files

- **"BioCLIP-2 only" claim (A C4, B 1, C 1).** `results/09_four_field_sets.csv` has `n_field_sets_beating_baseline`=4 for bioclip2 probe+zeroshot and siglip2 probe+zeroshot. BioCLIP-2 probe has gains on all four main sets, though its count is also 4 when the phone-clean set is included. `\NBeatAllFour`=3 in numbers.tex. The abstract and key box say "one model" and "only". Confirmed by A, B and C.
- **Spearman (A C2, B 4, C Q4).** I recomputed rho(PlantDoc, potato) = 0.011 over 13 rows, 0.370 over the 10 non-zero-shot rows, and 0.679 over the 7 probe/trained rows. A's "0.37 and 0.68" and C's "0.37" are exact.
- **Copy rule (B 6, C 2).** `10_pair_judgment_summary.csv` gives same-photo counts of 12/10/0/0 for the four bands. `10_same_size_by_band.csv` shows 9 of 56 photos in the 0.90-0.92 band have the same size, and the refined rule flags those 9 even though 0 of 12 sampled photos in that band were judged the same photo. This supports B's inconsistency point, but only about 9 photos are affected. In `10_tomato_copies.csv`, 255 photos have the same filename as their nearest PlantDoc match, and 46 of them have cosine below 0.90. 209 are flagged. 44 files have mirror/change/.rf. names, and 31 of those are unflagged. C's figures (46, ~45, 31) are confirmed.
- **Clean subsets (A C5, B 7, C 2).** `\NTomatoClean`=489 and `\NTomatoCleanNew`=542. `copy_old` sums to 342, which is the source of the 341 vs 342 mismatch. 288 are flagged, so 542 remain. Confirmed.
- **Table 1 arrows and margins (B 2).** CSV values: DINOv2-S fine-tuned -0.57 PlantDoc, -0.75 apple, -1.93 potato. DINOv2-L potato +1.27. All-three apple +1.05. All match B.
- **Copies helping trained models more (B Q3).** ResNet-50 tomato all 37.3 and clean 31.3 (about -6). SigLIP2 zero-shot 45.5 and 44.2 (about -1.4). The direction B describes is correct.
- **AI judging inconsistency (A C3, B 6, C 2).** `08_limitations.tex` says an AI assistant judged the pairs. The abstract says "by eye". `09_conclusion.tex` lists the AI assistant as helping judge the pairs. The draft note is still in the source. Confirmed. A's description of the disclosure wording ("the author reviewed them") was not checked in detail.

## 3. Factual errors found

None serious.
- **A**: it states "five seats" and per-seat codes it cannot show. I could not verify the seat-level claims (for example 05 DA-13, "13 potato photos ≥ 0.90"). These are unverified, not wrong. It also says the rule was refined after notebook 09 scored the models. That is plausible (§5 only says the refinement did not use accuracy) but not checkable from the files I read.
- **B**: "Table 1 shows only 10 rows... the three ensembles appear nowhere" is correct for the table. The one imprecision is that B lists only BioCLIP-2 and SigLIP2 probe+zero-shot as ensembles beating the baseline on all four sets, then treats the gate model (probe+kNN) as a third, which comes from the notebook 11 files rather than `09_four_field_sets.csv`. B says "(see 3)" for a criterion issue that is in item 3 as "ConvNeXt-T beats it on potato by 7.8", which I did not verify. B's statement that BioCLIP-2 probe+zero-shot has "gains +38.7/+22.6/+4.2/+10.7/+3.9" is right, but the 10.7 is the phone-clean set, so it lists five sets, not four. Minor.
- **C**: it calls the SigLIP2 probe+zero-shot loss on phone-clean tomato "-10.1", which matches the CSV (-10.14). It says "three of 13 beat ResNet on all four main sets", which matches `\NBeatAllFour`. It says "45 rotated/mirrored/Roboflow-named files", and my regex found 44. This is a trivial difference. C's list of rounding/count mismatches is correct.

## 4. Important issues raised by only one review, judged correct

- **C only**: 46 filename-identical copies and 31 augmented-name files not flagged (verified). This is the most actionable finding in the set and affects the 35% headline and the "clean" subset.
- **C only**: a single 5-epoch recipe for all trained models, so "fine-tuning any encoder removes the advantage" (§7) is unsupported from DINOv2-S alone. No model table with parameters, pretraining data or resolution.
- **C only**: probe C = 10 versus the validation rule used elsewhere, and that C = 300 lowers plain-probe scores.
- **B only**: grayscale drops 42.4 points and colour is a competing lab cue; background randomisation is never ablated on its own. Table 1 uses ResNet-only seeds against bootstrap-style probe seeds (also in C 6).
- **B only**: the grouped split's 0.0% duplicate rate is true by construction, because the same embedding and threshold define both groups and check. Also, the lab split result shows grouped accuracy above random accuracy, and the paper's findings do not depend on the split.
- **B only**: tomato versus PlantVillage training images was not audited, and the 12 pairs per band give wide bounds (0 of 12 allows up to about 26%).
- **A only (DA-1)**: PlantDoc (13 crops, 28 classes) partly measures crop identity, and a within-crop analysis from saved predictions is cheap. I consider this the most important conceptual point missing from B and C.
- **A only**: the clean subset is filtered with DINOv2-L, which is also a tested model, and per-class copy removal rates are not shown. Wording of the copy finding as an accusation. These are worth a sentence each.

## 5. Issues wrong or not worth acting on

- **Replace PlantDoc/Spearman with Kendall or CIs (B 4)**: fine, but with n = 13 and dependent rows, a within-family report (probe/trained only, rho 0.68) already makes the point. A bootstrap CI adds little.
- **Novelty vs Khalil (A 01 W1, B 11)**: the paper already credits the concurrent work and says its four-set test agrees. Demoting contribution (iv) to a supporting result is enough.
- **Move Table 4 and Fig. 3 to an appendix (A 01 W9)**: cosmetic, not worth a revision round.
- **Add more DG benchmark citations and "2026 preprints cannot be verified" (B minor)**: low value. The references were already checked (`references_check.md` exists).
- **Parameter counts, 38-way unmapped accuracy and balanced accuracy (B 8, C 5)**: balanced accuracy and the mapping appendix are worth doing. Reporting 38-way unmapped results for every model is not, because the field sets are explicitly class-mapped.
- **Trivial typos (C minor 5, "BioCLIP~2", `stevens2024bioclip` year)**: fix in passing.
- **Treat leaf-on-black (−11.5) as exceeding the 10-point threshold (C 4)**: it does, but the pre-registered test was the swap, so the right response is to narrow the claim, as C and A both say, not to re-run the study.
- **Fix 7-point score differences between reviewers**: B's 5/10 versus C's 4/10 differ only in tone. Both agree on the same four or five required fixes.

## Suggested priority for the author

1. Reword "only BioCLIP-2" in the abstract, key box and contribution (iv), and show all 13 rows. (A, B, C)
2. Add CIs, drop arrows inside noise, and soften the "no information about potato" sentence. (A, B)
3. Use one clean tomato subset. Re-run the copy search with filename, flip and rotation checks and report the range. Have the author re-judge the 48 pairs and clear the draft note. (A, B, C)
4. Narrow the background claim to class-specific lab cues. (A, B, C)
5. Add a within-crop PlantDoc analysis and the class-mapping appendix. (A, C, B)
