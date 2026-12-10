# LLM council, round 1: merged required changes

Draft: commit bdcb67c. Chair: the orchestrating AI-assistant session. Date: 2026-12-10.

## How the council ran
| Step | Done | Notes |
|---|---|---|
| Independent reviews | yes | **A** = five-seat LLM panel (one model, synthesised in 06_editorial_decision.md). **B** = a second, smaller model from the same family as A (council_reviewer_b.md). **C** = Gemini (gemini-4-hydrogen via Antigravity; council_gemini.md). No GPT model was available on this machine. |
| Anonymous cross-ranking | partly | Model B ranked anonymized copies (council_anon/, 10_ranking.md): **C > B > A**. The ranker found no serious factual errors in any review; its spot-checks confirmed C's filename-copy finding and the Spearman recomputation. The Gemini ranking did not run (the account ran out of credits). One ranker from one family is a weak cross-check. |
| Chair merge | yes | This file. The chair is the same session that drafted the paper, so its decisions to reject items are marked and need the author's agreement. |

Verdicts: A major revision; B 5/10, borderline; C 4/10, weak reject.

## Required changes

The labels in brackets give where each item came from. Type: **N** = new analysis from saved predictions (a CPU notebook); **G** = new GPU experiment; **T** = text only; **U** = author's own action.

### Validity (must fix before release)
1. **[A: DA-1 critical] Separate crop identification from disease recognition.** Score PlantDoc within each crop, then compare the PlantDoc apple, tomato and potato subsets with the matching field sets. Report whether each reversal survives on matched crops. If it does not, rewrite the main claim. (N)
2. **[A C1, B, C] Add uncertainty to every comparison.** Report per-seed SD, plus a paired bootstrap over images and seeds for each claimed reversal and for BioCLIP-2's gains. Apply Holm correction across the reversal claims. Show ↓ only where the difference is beyond noise. (N)
3. **[A C2, B, C] Rework the rank analysis.** Report ρ for all rows, without the zero-shot rows, and for the PlantVillage-trained rows only (C reports 0.37 and 0.68). Use "model/method rows" and name the test. Replace "carries no information about potato" with wording that depends on which rows are included. (N, T)
4. **[A C5, C, ranker] One clean tomato set everywhere.** Re-score every row and seed on a single subset, the refined rule or better. The 341 vs 342 count comes from cosine = 0.9000 at the threshold: fix the comparison (≥) and the text. (N)
5. **[C, confirmed by ranker] Strengthen the copy screen.** Add exact-filename and perceptual-hash matching that is invariant to flips and rotations. C found 46 photos with PlantDoc filenames below cosine 0.90, and unflagged files with mirror, rotate or `.rf.` names. Also run the screen with a non-DINOv2 embedding (A DA-4). Report counts per class (A 04 W7). Also check the 13 potato photos at cosine ≥ 0.90 (A DA-13) and tomato against PlantVillage. (N)
6. **[A C3, B, C] Human confirmation of the copy judgments.** The author judges the 48 sampled pairs, plus a larger sample in the 0.90–0.93 band where the same-size clause flags photos the AI judged different. Report agreement. Then make the abstract, §8 and the AI disclosure say the same thing, and give the timeline (the rule was refined after notebook 09 scored the models, though not by optimising scores). (U, T)
7. **[A C4, B, C] Correct the BioCLIP-2 claims.** Three rows, including the two probe + zero-shot ensembles, beat ResNet-50 on all four sets. Say which BioCLIP-2 configuration holds where, and give the seed-1 tomato loss in §6.4. Report "9 comparisons per set" with the minimum, not "35 of 36". State that C = 300 is at the edge of the grid, or extend the grid. (T, N)
8. **[A C6, B, C] Narrow or extend the background claim.** Minimum: rewrite it as "class-specific lab background is not the main cue", and report the leaf-on-black (−11.5) and noise (−6.8) drops next to the swap result. Better: test the field side, with PlantDoc bounding-box leaf crops and segmented leaves pasted on real field backgrounds, and rerun the counterfactuals on three seeds. (T minimum; N/G for the better version)
9. **[A C7, B] Match the abstract and title to the evidence.** Say "two clear reversals and one weaker case": augmentation already failed the gate on PlantDoc, and it keeps its sign on apple and potato. Reversals happen on one or two sets each, not "on the other sets". (T)

### Method completeness
10. **[A 03 W2, C] Document the class mapping and sampling** (an appendix table). This covers PlantDoc's 28 classes, Plant Pathology multi-label handling and which label maps to `Apple___Black_rot`, the 500-per-class sampling, the 7,515 vs 7,680 mask count, and the 2,000-image lab subset. (T)
11. **[A 02 W8, B, C] Report chance-normalised or balanced accuracy** next to mapped top-1, because chance and headroom differ across sets. (N)
12. **[C, ranker] Fix the probe protocol inconsistency.** Tables 2 and 5 use an untuned C = 10, but §5 says every setting is chosen on validation. Either tune C on validation for every probe or say plainly that C = 10 was fixed in advance. Explain why a "seed" means something different for probes and for CNNs. (N or T)
13. **[C] Add a model table** with parameters, pretraining data and input resolution. Limit the fine-tuning claim to "DINOv2-S with our 5-epoch recipe". An LP-FT or low-learning-rate fine-tune of one ViT is optional. (T; G optional)
14. **[A 03 W4] Fuller field-set descriptions**: capture conditions, devices, labellers and licences. Use one consistent description of potato ("field" vs "close-up"). (T)
15. **[A DA-15, C] Zero-shot prompts:** list them in an appendix, and report the names-only variant. (T, N)

### Fairness and framing
16. **[A 04 W1, DA-14] Report the copy finding neutrally.** Make no claim about how the copies arose. Check what the Mendeley record says about its sources, and contact the dataset authors before release. Report the class-disagreement rate among copies (26%) as a label-quality finding. (U, T)
17. **[A 04 W5/W6] Add a deployment caveat and representation statement.** Say which crops and regions are absent, that no model here is fit to advise growers, and give per-class recall for high-cost classes such as late blight. (T, N)
18. **[A 01 W1] Compare directly with Khalil et al.** on the two shared sets (PlantDoc and Plant Pathology): do our model ranks agree with theirs? (T)
19. Minor: remove the §7 memorisation sentence or give its number (01 W8); "BioCLIP~2" vs "BioCLIP-2"; the year in the `stevens2024bioclip` key; make the Fig. 2 bins match the inspected bands. (T)

## Considered and not required (chair; the author may overrule)
- Moving Table 4 and Fig. 3 to an appendix (01 W9): optional once an appendix exists anyway (item 10).
- Bootstrap or Kendall CIs on ρ: item 3's subset analysis makes the point. A CI costs little, so add one if convenient.
- 38-way unmapped accuracy for every model: one line for the baseline is enough.
- Fine-tuning SigLIP2 and BioCLIP-2 end to end: out of scope. Narrowing the claim (item 13) is enough.
- Extra domain-generalisation citations: add the verified ones from 03_domain.md only where the text uses them.

## Suggested order
- **Notebook work first:** 1, 2, 3, 4, 5, 11 and 12. They all run on saved predictions plus the tomato files, as one new CPU notebook.
- **Then text and author tasks:** 6 and 16, which the author must do, then the text items.
- **Item 8's field-side test** is the only real new experiment, and it needs a GPU.
