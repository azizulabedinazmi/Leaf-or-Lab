# Peer Reviewer 3 (Card #4): Cross-disciplinary / Practical perspective

Reviewer identity: practitioner-researcher in agricultural extension and digital advisory tools for smallholder farmers, with data-governance experience. I did not assess architecture details and leave them to other seats.

Material read: main.tex (abstract), sections 01–09, generated/numbers.tex and tab_*.tex, and the result files results/09_datasets.csv, 10_tomato_copies.csv, 10_pair_judgment_summary.csv, 10_pair_judgments.csv, 10_same_size_by_band.csv and 09_tomato_near_copies.csv. I ran one read-only pandas summary over 10_tomato_copies.csv to get copy counts by class and by rule. Its outputs are quoted below as "my tally". They are not paper numbers.

## Summary

The paper trains or probes 13 model/method rows on PlantVillage and tests them on four field sets: PlantDoc, Plant Pathology 2021 apple (USA), a 2026 tomato set from Pakistan, and a 2023 potato set from Tanzania. It reports three things. Conclusions drawn from PlantDoc change sign on the other sets. 288 of the 830 tomato photos (35%) are copies of PlantDoc images. The lab background explains little of the gap. A frozen BioCLIP-2 linear probe is the only model ahead of ResNet-50 on all four sets.

From a deployment and data-governance angle, the main message (one field set is not enough, and new sets should be screened for copies) is useful and well supported. Two of the three closing recommendations can be adopted cheaply by people who build advisory tools. My concerns are about wording and framing, not about the core result:
- How the copy finding is attributed and worded toward the tomato set's creators.
- Whether the copy rule, as published, is ready to be used by curators.
- The paper says little about who the field sets represent, or about what the accuracy levels mean for a grower who acts on a wrong diagnosis.

## Strengths

S1. **The recommendations are actionable for tool builders** (§9). "Test on at least two field sets from different sources", "screen new field sets for near-copies with an image embedding before scoring" and "report per-seed results on small sets" are cheap, concrete and easy to check. They apply directly to anyone validating an app before a regional rollout.

S2. **The copy audit was done before scoring and its file is released** (§4 near-copy audit; §5 "Copies"; §9 availability). Publishing `results/10_tomato_copies.csv` with the nearest PlantDoc filename, cosine, sizes and both rule flags gives curators and the dataset authors what they need to check each case. This is good data-governance practice.

S3. **The copy finding is reported without overreach.** §6.2 shows that removing copies lowers every tomato score but keeps the model order. The paper does not claim the set is unusable. Table 1 keeps the "all" and "clean" counts side by side.

S4. **Field sets beyond Western/web sources** (§3). Including a smallholder-relevant crop from East Africa (potato, Tanzania) and a South Asian phone-photo set (tomato, Pakistan) is a real step beyond PlantDoc-only evaluation. The potato result (Spearman ρ = 0.01 against PlantDoc) is the strongest practical warning in the paper: a PlantDoc leaderboard says nothing about performance for those growers.

S5. **Licensing and non-redistribution are stated** (§9), with CC BY 4.0 noted for tomato and potato. The note that 1,486 potato "jpg" files are AppleDouble metadata (§3) is a helpful, neutral curator-level observation.

## Weaknesses

**W1. MAJOR: The copy finding needs neutral wording and an explicit statement of what is and is not claimed about the dataset creators.** Locations: abstract; §1 contribution (ii); §6.2 heading; Table 6 claim (3); §9 first paragraph.

Problem: Several sentences read as an accusation rather than a measurement:
- §6.2 heading: "A 2026 field set contains PlantDoc images".
- §9: "35% of a 2026 tomato set are PlantDoc images".
- Table 6: "independent of PlantDoc — no".

The paper never says how the copies may have entered the set. They could have been deliberate supplementation from public sources, a curation error, or a mixed-source design described in the dataset's documentation. It does not say whether the dataset's Mendeley description mentions web sources. It also does not say whether the authors (Malik, Ali, Ali) were contacted.

My tally shows that 90 of the 288 flagged photos have a short side of at least 1000 px. That is unusual for web-collected PlantDoc images. It suggests some flagged photos may be upscaled or re-photographed, or that the size rule behaves differently than §6.2 implies. Either way, mechanism and intent are unknown, and the text should say so.

Fix:
1. Use neutral, measurement-based phrasing: "288 of 830 photos (35%) match a PlantDoc image under our rule".
2. Add one sentence stating that the paper makes no claim about how or why the matches arose.
3. Report whether the dataset's own documentation mentions external sources.
4. State whether the creators were notified before release, and if they were not, do so. Mendeley Data supports versioning, and a corrected v2 would help every later user.
5. Change Table 6 claim (3) to "The 2026 tomato set has no overlap with PlantDoc".

**W2. MAJOR: There is a contradiction about who judged the pairs, and the validation is not yet ready to publish.** Locations: abstract ("a rule we checked by eye on sampled pairs"); §8 "Visual judgments"; hidden draft note; AI-use disclosure.

Problem: The abstract implies human visual checking. §8 says the judgments "were made by an AI assistant from side-by-side montages". A hidden draft note still asks the author to confirm the 48 judgments. A public statement that a named third-party dataset contains a third of another dataset's images should rest on a human check that is actually finished. A curator or the dataset's creators would reasonably ask who looked.

Fix:
- Complete the author's own review of all 48 pairs, or better, of every flagged pair in the 0.90–0.95 range.
- State the result in §8 and remove the draft note.
- Make the abstract match: "checked by the author on 48 sampled pairs, with an AI assistant's first pass".
- Consider a second human rater on the 0.92–0.95 band and report agreement.

**W3. MAJOR: As written, the refined copy rule is not validated in the region where it relies on pixel size.** Location: §6.2, refined rule; results/10_pair_judgment_summary.csv.

Problem: The refined rule flags photos at cosine ≥ 0.90 that also share the PlantDoc match's pixel size. But visual inspection found 0 of 12 copies in the 0.90–0.92 band (all 12 judged "different"). My tally finds 13 photos flagged only through the size criterion (cosine 0.90–0.93). Those flags conflict with the only visual evidence for that band, and no sampled pair checks them directly. For curators, a rule they cannot defend case by case is hard to act on.

Fix (pick one):
- Inspect those 13 photos directly and report the result.
- Drop the size clause and use cosine ≥ 0.93 alone, then report the resulting count.
- Explain why matching size should override a visual "different" verdict.

Also publish the montages for all 288 flags, not only the 48 samples, so the dataset creators can review them.

**W4. MINOR: The count at cosine ≥ 0.90 is inconsistent.** Locations: §6.2 (`TomGeNinety` = 341) versus `NCopiesOld` = 342; Table 1 clean count 489 = 830 − 341.

Problem: My tally of `10_tomato_copies.csv` gives 342 photos with cosine ≥ 0.90 and 342 with `copy_old`. The paper says 341 have cosine ≥ 0.90 and that the first rule flags 342. This is probably a rounding or boundary (≥ versus >) issue, but in a copy audit the counts should reconcile.

Fix: Regenerate both macros from one file using one comparison, and confirm that the clean subset size matches.

**W5. MAJOR: Who the four field sets represent, and who they leave out, is not discussed.** Locations: §3; §8 (no such paragraph); §9.

Neutral check from the paper's own tables:
- PlantDoc is web-scraped with no stated geography.
- Apple is a US orchard set (Cornell), with 4 classes.
- Tomato is from Pakistan, with 6 classes and 830 originals, of which 35% are flagged copies.
- Potato is from Tanzania, with 3 classes and close-up single leaves (§7).

What is not covered:
- Staple crops of many smallholder systems: maize, cassava, rice, beans, banana.
- Any set from West Africa, Latin America or Southeast Asia.
- Photos taken by farmers themselves, as opposed to researchers or collectors. The paper does not state who took the photos in each set.
- Low-end phone cameras. The "phone" subset is defined by short side ≥ 1000 px, which favours better cameras.
- Multiple co-occurring diseases, nutrient deficiencies and pest damage, all of which a real advisory tool meets.

The three non-PlantDoc sets have 3–6 classes each, far fewer than the 28 a deployed tool would choose among. §8 acknowledges the class counts but not the geographic, crop or photographer coverage.

Fix: Add a short "Coverage of field sets" paragraph to §8 listing these gaps, and soften "lab-to-field" generalisations to "on these four sets". The paper's own thesis (one set is not enough) implies that four sets from three continents are also not enough to support claims about deployment in general.

**W6. MAJOR: There is no discussion of error cost or of what these accuracies mean for a grower.** Locations: §6.4; §7; §9.

Problem: The best clean-tomato accuracy is below 50% (§7 says no model reaches 50%), and every model scores 37.3% or less on the six-class clean tomato set except the zero-shot rows. That level is unusable for advice. Yet the paper frames BioCLIP-2 as "what survives every test" (§9) and as passing a "field-fix gate". Someone building a tool could read this as a recommendation to deploy.

Mapped accuracy also hides an important property: predictions are restricted to the classes present in each set. A deployed tool does not know which classes are possible, so its errors will be larger. §4 shows the PlantDoc ResNet-50 falling from 27.0% mapped to 22.1% over all 38 classes.

Errors are not symmetric for farmers:
- A missed late blight (Tomato___Late_blight) can mean crop loss within days.
- A false disease call can lead to unnecessary fungicide spending and exposure.

The paper reports top-1 accuracy only.

Fix:
1. Add one paragraph to §9 or §8 stating that none of the models is fit for unsupervised advisory use at these accuracies.
2. State that mapped accuracy is optimistic for deployment, and report unmapped (38-class) accuracy for the recommended model on all four sets.
3. If feasible from the saved predictions, report per-class recall for the most consequential classes, such as late blight and Yellow Leaf Curl Virus, or a confusion matrix in the repository.
4. Clarify that the "gate" is a research criterion, not a deployment threshold.

**W7. MINOR: The copies are unevenly spread across classes, which affects the clean subset and should be reported.** Location: §6.2.

Problem: My tally of flagged copies by class:

| Class | Flagged / total | Share |
|---|---|---|
| Septoria leaf spot | 108 / 195 | 55% |
| Late blight | 65 / 113 | 58% |
| Yellow Leaf Curl Virus | 32 / 80 | 40% |
| Early blight | 33 / 119 | 28% |
| Leaf mold | 33 / 186 | 18% |
| Healthy | 17 / 137 | 12% |

Removing the copies therefore changes the class balance of the clean subset, as well as its size. That matters both for how the tomato results are read and for curators deciding which classes need re-collection.

Fix: Add a per-class copy count (one small table or one sentence) and note the effect on class balance.

**W8. MINOR: The curator recommendation lacks an operating procedure.** Location: §9 second paragraph.

Problem: "Screen new field sets for near-copies … with an image embedding" is the right advice, but a curator needs four things:
- which embedding to use;
- what threshold to start from, given that the paper's own threshold moved from 0.90 to 0.93 plus size;
- which reference sets to screen against, at minimum PlantDoc and PlantVillage;
- what to publish alongside the dataset (a list of flagged items).

Fix: Turn the recommendation into a 3–4 step procedure, citing the released CSV and notebook as a reusable tool. Also suggest that dataset hosts (Mendeley, Zenodo, Kaggle) record provenance per image: "photographed by collector" versus "external source".

**W9. MINOR: The cross-dataset leakage checks are asymmetric.** Location: §3, last sentence.

Problem: Apple and potato were checked against the PlantVillage training split (max cosine 0.89), and tomato was checked against PlantDoc. The paper does not say whether tomato was checked against PlantVillage, or whether apple and potato were checked against PlantDoc or against each other.

Fix: State the full check matrix in one sentence, even if every other cell is empty.

**W10. MINOR: The availability statement does not give a channel for corrections.** Location: §9 "Code and data availability".

Fix: Invite the dataset creators to correct the record, and commit to updating the copy list if a flagged pair is shown to be a false positive. For example: "If you are an author of one of these sets and disagree with a flag, please open an issue". This makes the finding fair and keeps it maintainable.

## Questions

Q1. Were the tomato set's creators contacted about the overlap? If so, what was their response? Does the Mendeley record describe any images as externally sourced?

Q2. Who will make, or has made, the final human check of the 48 sampled pairs, and of the 13 size-only flags in the 0.90–0.93 band?

Q3. How do 90 flagged photos have a short side of at least 1000 px if they are copies of PlantDoc web images? Are they upscaled copies, re-photographs of screens or prints, or false positives? If any are re-photographs, the "phone" subset definition needs revisiting.

Q4. What is the 38-class (unmapped) accuracy of the recommended BioCLIP-2 model on apple, tomato and potato?

Q5. Who took the photos in the tomato and potato sets (farmers, extension staff, researchers), and with what devices? This decides how far the results transfer to farmer-facing apps.

Q6. Would the paper's conclusions change if the clean tomato set were re-balanced by class, given the uneven removal reported in W7?

## Recommendation

**Minor revision**, from the practical and data-governance perspective. This is a borderline case: it moves to major revision if W1 and W2 are not addressed.

Rationale: The central evaluation message is sound, supported by released per-image evidence, and useful to people who build and validate advisory tools. The copy audit is a real service to the field.

However, the paper makes a public claim about a named, recently released third-party dataset:
- The wording reads as an accusation.
- The visual validation was done by an AI assistant and is still marked as awaiting the author's confirmation.
- One clause of the rule (the size criterion in 0.90–0.93) conflicts with the only visual evidence for that band.
- No contact with the dataset's creators is reported.

These points concern fairness to the creators and whether curators can act on the finding, and all can be fixed without new experiments. Separately, the paper should say plainly that the accuracies it reports, especially under mapped evaluation on 3–6-class sets from three countries, are not evidence that any model is ready to advise growers. It should also say which crops, regions and photographers the four sets leave out.
