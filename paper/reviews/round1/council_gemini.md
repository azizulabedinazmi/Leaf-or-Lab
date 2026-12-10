# Council review: Gemini (gemini-4-hydrogen via Antigravity, thought level high)

Run 2026-12-07, read-only "ask" mode, workspace D:\GitHub\Leaf-or-Lab, draft commit bdcb67c. Text below is the model's reply, saved unchanged except that file links were shortened to plain paths.

## 1. Summary of claims

The manuscript evaluates whether lab-to-field transfer findings obtained on PlantVillage → PlantDoc generalize to three other field benchmarks: Plant Pathology 2021 (apple, 2,000 images, 4 classes), a 2026 tomato dataset from Pakistan (830 raw images, 6 classes), and a potato dataset from Tanzania (1,500 images, 3 classes). Using a near-duplicate-grouped PlantVillage split (38,536 train / 8,089 val / 7,680 test) and three seeds, the author makes five central claims (summarized in `tab:verdicts`):

1. **Field sets disagree on model rankings and interventions:** Gains over ResNet-50 on PlantDoc from a frozen DINOv2-L linear probe (+23.5), SigLIP2 zero-shot (+41.5) and combined augmentations (+4.5) each reverse sign on at least one other field set (−10.8 apple, −14.3 potato, −9.2 clean tomato). Across 13 rows, PlantDoc accuracy correlates with clean tomato (ρ = 0.75), weakly with apple (ρ = 0.56), and not with potato (ρ = 0.01).
2. **A 2026 field dataset is contaminated by PlantDoc:** 288 of 830 photos (35%) flagged as copies.
3. **Lab background is not the main cause:** swap costs 3.3 points; background-only 7.3%; blur (−44.0) and small leaf (−46.0) hurt the CNN more.
4. **BioCLIP-2 linear probe is the only approach holding across all four field sets**, and beats three CNNs in 35 of 36 seed-matched comparisons.
5. **Validation-selected BioCLIP-2 probe + kNN passes the pre-specified gate** (C = 300; +30.0 PlantDoc at −0.7 lab).

## 2. Strengths

- Important, timely empirical message: rank reversals across four distinct field sets address over-reliance on PlantDoc as the sole OOD proxy.
- High-value dataset audit: ~35% of the "raw" images of a 2026 field set are recycled PlantDoc images; concrete and actionable for dataset hygiene.
- Disciplined evaluation infrastructure: grouped split (22.1% → 0.0% leakage), gates fixed before evaluation, all numbers exported programmatically, per-seed CSVs and predictions released.
- Appropriate scope on concurrent work: credits Khalil et al. while distinguishing its own contributions.

## 3. Major issues

### 1. Overstated and internally inconsistent exclusivity claim for BioCLIP-2
- **Location:** abstract ("One model holds on all four sets"); §1 contribution (iv) ("the only model that beats the ResNet-50 on all four field sets"); §6 key-result box ("Only the BioCLIP-2 probe is ahead on all four").
- **Issue:** The Spearman analysis uses 13 rows (10 in Table 2 + 3 probe + zero-shot ensembles). In `results/09_four_field_sets.csv` (and the unused macro `\NBeatAllFour` = 3), three of the 13 methods beat ResNet-50 on all four main field sets: `bioclip2 probe+zeroshot` (+38.7, +22.7, +4.2, +3.9), `siglip2_so400m probe+zeroshot` (+42.0, +17.6, +4.0, +4.9; but −10.1 on phone-clean tomato and −3.15 lab) and `bioclip2 probe`. Omitting the ensembles from Table 2 while using them in the Spearman makes the "only model" claim false as stated. Even for BioCLIP-2 the clean-tomato gain is unstable: probe + kNN (C = 300) loses −3.32 on seed 1 (`11_chosen_per_seed.csv`), the probe (C = 10) −1.29 on seed 1 (`12_bioclip2_vs_cnns_per_seed.csv`).
- **Fix:** include all 13 rows in Table 2; state that 3 of 13 beat ResNet-50 on all four sets (BioCLIP-2 probe the only single-head method also ahead on phone-clean tomato); report the seed-1 loss in §6.4.

### 2. Two different "Tomato (clean)" sets across tables, incomplete rescoring, missed copies
- **Location:** §3, `tab_four_fields.tex`, `tab_archs.tex`, §6.2, §8.
- **Issue:**
  1. Table 2, Fig. 1 and the Spearman use the 489-photo cosine-rule subset; Table 5 and the gate sweep use the 542-photo refined subset; `tab_archs.tex` drops "(clean)" from the header. Only seed 0 was rescored on the 542 subset.
  2. In `results/10_tomato_copies.csv`, **46 tomato images have the exact same filename as their nearest PlantDoc match** (e.g. `early_blight1-150x150.jpg`, `spotonleaf1.jpg`, `DSC_3019_320x209.jpg`, `TYLCV1.jpg`), yet cosine < 0.90 (as low as 0.386) and are not flagged. The set also contains 45 rotated/mirrored/Roboflow-named files (`_mirror_vertical`, `_change_90`, `_change_270`, `.rf.`), 31 unflagged.
  3. §8 keeps a draft note asking the author to confirm the 48 judgments and says they "were made by an AI assistant", which conflicts with the AI-use disclosure ("The author reviewed ... the image-pair judgments").
- **Fix:** rescore all models and seeds on one canonical clean subset; add rotation/flip-invariant matching and filename/perceptual-hash checks; author confirms the 48 judgments and removes the note.

### 3. Under-tuned fine-tuning and CNN baselines; missing resolution and capacity controls
- **Location:** §4, §5, §7 ("Fine-tuning any encoder end to end, as for DINOv2-S, raises lab accuracy and removes the field advantage.")
- **Issue:** one 5-epoch CNN recipe for all trained models including DINOv2-S; no layer-wise LR decay or LP-FT; no fine-tuning of DINOv2-L, SigLIP2 or BioCLIP-2, so "any encoder" is unsupported. 25M-parameter ImageNet CNNs are compared with 300–400M foundation models without parameter counts, pretraining data or input resolutions.
- **Fix:** add a model table (params, pretraining data, input resolution); add a ViT-appropriate fine-tuning baseline (LP-FT or low backbone LR with layer-wise decay) before generalising.

### 4. Over-interpretation of the background counterfactual
- **Location:** §4, §6.3, Table 3.
- **Issue:** swapping onto another PlantVillage class's background only tests class-specific background cues, not reliance on shared studio properties (flat surfaces, no foliage/soil, uniform lighting). Leaf on black drops 11.5 points (above the 10-point threshold); noise 6.8. One seed; the diagnosis omits BioCLIP-2 and SigLIP2.
- **Fix:** narrow the claim to "class-specific lab background cues do not explain the gap"; investigate the leaf-on-black drop; paste segmented leaves on real field backgrounds across seeds, including BioCLIP-2.

### 5. Metrics, class imbalance and cross-set comparability
- **Issue:** only micro-averaged accuracy despite heavy imbalance (PlantDoc classes from n = 2 to 192; phone-clean tomato 66 healthy vs 11 late blight); DINOv2-L probe at 0% on three PlantDoc classes. Raw point gains are compressed by headroom (ResNet-50 at 28% on PlantDoc vs 80% on potato) and chance. Restricting logits to the field set's classes assumes crop identity is known. Missing curation details: PlantDoc 28 classes / 2,578 vs original 27 / 2,598; Plant Pathology multi-label handling and which label maps to `Apple___Black_rot`; handling of the one damaged potato JPEG.
- **Fix:** add balanced accuracy and per-seed std; chance-normalised or relative error reduction across sets; 38-way unmapped accuracy; class-mapping tables and subsampling protocol in an appendix.

### 6. Probe regularisation (C = 10) and probe-vs-CNN seed asymmetry
- **Issue:** §5 says settings are chosen on validation only, yet Tables 2 and 5 use C = 10 for all probes untuned; tuning on validation in §6.4 picks C = 300, which lowers the plain BioCLIP-2 probe on PlantDoc from 58.4 to 53.8 and clean tomato from 35.3 to 31.7. A "seed" means different init for CNNs but a 90% subsample for probes.
- **Fix:** apply the validation rule consistently (or report both); explain the seed asymmetry.

## 4. Minor issues

1. Draft note left in §8 source.
2. Count and rounding mismatches: 489 clean (341 removed) vs 342 `copy_old` in `10_tomato_copies.csv` (tom_0011 at 0.9000); 98.6 vs 99.4 printed but "−0.7" (computed before rounding: say so in captions); Table 3 uses 7,515 images vs 7,680 in the split, explain the 165 without usable masks.
3. No uncertainty in Table 2, Table 5, Fig. 1 despite large seed spread on small sets (ResNet-50 std 4.4–6.5 on tomato, 4.1 on potato). Fig. 2 bins differ from the four inspection bands in the text.
4. Prompts not shown; `06_summary.csv` suggests some models did better with names-only prompts.
5. "BioCLIP~2" vs "BioCLIP-2"; `khalil2026` uses "and others"; `stevens2024bioclip` has year 2023.

## 5. Questions for the author

1. Exact PlantDoc class mapping and Plant Pathology curation (multi-label filtering; which label maps to `Apple___Black_rot`)?
2. How many of the 542 "clean" and 210/194 "phone" tomato images are genuinely new field photos, given unflagged filename matches and augmented files?
3. Have you verified the 48 pair judgments yourself?
4. Spearman across the 10 PlantVillage-trained/probed models only? (A quick check gives ρ ≈ 0.70 on apple and 0.37, p = 0.29 on potato.)
5. Exact input resolution and crop for each backbone at train and test time?

## 6. Score and recommendation

- **Score:** 4 / 10
- **Recommendation:** Weak reject
- **Rationale:** The right questions and genuinely valuable facts (PlantDoc rankings fail to predict other sets, especially potato; a 2026 tomato set contains many PlantDoc copies). Not ready because of: (1) the "only model" claim while omitting ensembles that also beat ResNet-50 on all four sets; (2) two different clean-tomato subsets, 46 missed filename-identical copies, and an unresolved note on AI-made pair judgments; (3) overgeneralising about fine-tuning from one 5-epoch recipe on DINOv2-S; (4) concluding the background is minor from an intra-PlantVillage swap while leaf-on-black drops 11.5 points and real field backgrounds are never tested. Fixing these would make a strong paper.
