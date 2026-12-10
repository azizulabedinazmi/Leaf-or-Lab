# Round 1 — Reviewer #1 (Journal-Fit Reviewer)

Manuscript: `paper/main.tex`, sections 01–09, generated numbers and tables (commit bdcb67c). Numbers were read from `paper/generated/numbers.tex`, `tab_four_fields.tex` and `tab_archs.tex`.

## Summary

The paper trains or probes 13 model/method rows on PlantVillage and tests them on four field sets (PlantDoc, Plant Pathology 2021 apple, a 2026 Pakistani tomato set, a Tanzanian potato set). It argues that three PlantDoc gains over a ResNet-50 (frozen DINOv2-L probe, SigLIP2 zero-shot, training-time augmentation) reverse on at least one other set. It also reports that PlantDoc rank does not predict potato rank, that 35% of the 2026 tomato set are PlantDoc copies, and that an exact-mask background swap costs only 3.3 points. A frozen BioCLIP-2 probe is the only Table 2 row ahead of the ResNet-50 on all four sets. The paper credits that last result to concurrent work (Khalil et al. 2026). Once the BioCLIP-2 result is credited, three contributions are left: (i) the cross-set non-transfer claim, (ii) the tomato/PlantDoc overlap audit, and (iii) the background test. Of these, (ii) is the clearest new finding. Claim (i) is new in framing but rests on thinner evidence than the title and abstract imply.

## Strengths

- **The near-copy audit is a concrete, checkable finding about a released 2026 dataset.** It uses an embedding search, a sampled visual check by cosine band (12/12, 10/12, 0/12 and 0/12 same-photo), a pixel-size cue (84% vs 10%) and a published list of flagged files. I found no prior report of this overlap in the related-work notes, and dataset curators can act on it.
- **The concurrent work is credited honestly.** §1(iv) and §2 "Concurrent work" say plainly that Khalil et al. found BioCLIP-2 best, and the paper presents its own BioCLIP-2 result as supporting, not headline. Few submissions do this.
- **Leakage is controlled at two levels.** The grouped PlantVillage split (22.1% vs 0.0% near-duplicate test images) and the check that apple and potato have no near-copies in PlantVillage (maximum cosine 0.89) close off a common objection to lab-to-field numbers.
- **Negative outcomes are reported under rules fixed in advance.** Table 6 and §5 state the rules, and the paper reports that augmentation misses the gate and the background hypothesis fails.
- **Every number is traceable** to a CSV through a generated macro. I spot-checked the Table 2 and Table 5 values against `numbers.tex`, and the abstract, key box and text agree with the tables.

## Weaknesses

**W1 — MAJOR — Novelty of the main claim relative to Khalil et al. 2026 is not established (§2 "Concurrent work"; title).**
Khalil et al. already test on three field sets (PlantDoc, Plant Pathology, wheat), report that lab accuracy does not predict field accuracy, and, according to `docs/related_work.md`, use bootstrap CIs and permutation tests. The paper's line "Our question differs: we ask whether one field set predicts another" leaves open whether Khalil et al.'s own PlantDoc and Plant Pathology columns already show (or contradict) cross-set rank disagreement. If their 13-encoder table shows PlantDoc rank does not predict Plant Pathology rank, the title claim is partly anticipated. If their table shows the two agree, that is evidence against the generality of this paper's claim. In addition, the source is a GitHub code release of a paper under review, which limits what readers can check.
*Fix:* Compute the PlantDoc vs Plant Pathology rank correlation from Khalil et al.'s reported numbers, if available, and state it in §2. Say precisely what this paper adds (two new crops/regions, per-row reversal with seeds, overlap audit). Note that the citation is to an unreviewed code release.

**W2 — MAJOR — The abstract overstates the reversal claim (abstract: "Three conclusions that hold on PlantDoc do not hold on the other sets").**
Table 2 shows that each effect reverses on one or two sets, not on "the other sets":
- DINOv2-L probe: below the baseline on apple (−10.8) and tomato (−6.4), above it on potato (+1.3).
- SigLIP2 zero-shot: below only on potato (−14.3), above on apple (+9.8) and tomato (+12.9).
- Augmentation: below only on tomato (−9.2), above on apple (+1.1) and potato (+4.4).

The key-result box ("below the ResNet-50 on at least one of the three other field sets") and §9 ("reverse on at least one") are accurate, so the abstract is out of line with the paper's own key box. The augmentation effect is also not a "conclusion that holds on PlantDoc": the paper says it "misses the gate" there (+4.5, minimum seed +3.8).
*Fix:* Change the abstract sentence to "each reverses on at least one of the three other sets". Either drop augmentation from the list of PlantDoc "conclusions" or describe it as a small PlantDoc gain.

**W3 — MAJOR — Two of the three reversals rest on the tomato set, which is the weakest of the four test sets (§6.1, §7 "Tomato is the hardest and least stable set", Table 2).**
- The tomato set is the one found to overlap PlantDoc.
- The clean subset is 489 photos (phone: 194).
- No model reaches 50% on it.
- §7 itself reports that the gate model's per-seed tomato gain ranges from +5.9 to −3.3, because the baseline varies "by several points across seeds".

The DINOv2-L reversal on apple (−10.8 on 2,000 photos) is solid. The augmentation reversal is tomato-only, and the SigLIP2 zero-shot reversal is potato-only, on a 3-class set where the baseline is already 80%. The paper reports no interval for any Table 2 gain. From a fit perspective, a benchmark-critique paper whose central claim is "conclusions change" must show the changes exceed noise. Concurrent work (W1) sets a bar with bootstrap CIs.
*Fix:* Report per-seed spread or a bootstrap CI for each Table 2 gain, at minimum for the three headline reversals, and mark which reversals survive. If the augmentation reversal does not survive, say so in the abstract.

**W4 — MAJOR — The rank-correlation sentence overclaims (§6.1 "Rank agreement": "it carries no information about potato"; abstract: "does not predict").**
ρ = 0.01 over 13 rows that are not independent: three ensembles reuse probe and zero-shot rows, and DINOv2-S/B/L are related. With n = 13, a 95% interval on ρ is very wide, so a near-zero estimate cannot support "no information". The sentence "a reasonable guide to tomato" (ρ = 0.75) is computed on the set that contains PlantDoc copies. It is unclear whether the cosine-rule clean subset fully removes the shared signal, given that the refined rule finds a different set of copies.
*Fix:* Give a bootstrap CI for each ρ, say which rows enter, and soften the wording to "we find no evidence that PlantDoc rank predicts potato rank (ρ = 0.01, CI …)".

**W5 — MAJOR — The copy check is described as done "by eye", but the text elsewhere says an AI assistant made the judgments (abstract: "a rule we checked by eye on sampled pairs"; §8 "Visual judgments"; AI-use disclosure).**
§8 says the judgments "were made by an AI assistant from side-by-side montages". The hidden draft note asks the author to "confirm the 48 judgments" before saying so. Yet the AI-use disclosure already states that "the author reviewed … the image-pair judgments". The abstract and the disclosure therefore claim a human check that, according to the source's own note, has not yet been confirmed. This is the paper's strongest new contribution, so its provenance must be exact.
*Fix:* Have the author confirm the 48 pairs before release. Then state in the abstract and §6.2 who judged them: for example "checked visually by the author on 48 sampled pairs". If the author does not confirm them, remove "by eye" and the disclosure's claim.

**W6 — MINOR — The "only model" claim does not match the 13-row analysis (§1(iv), key box, abstract: "One model holds on all four sets").**
`numbers.tex` defines `\NBeatAllFour = 3`, so three of the 13 rows (BioCLIP-2 probe and, apparently, two ensembles) beat the ResNet-50 on all four sets. The text is correct only for the 10 rows of Table 2.
*Fix:* Say "the only single model in Table 2", or "the BioCLIP-2 probe and two ensembles built on it".

**W7 — MINOR — Two different clean-tomato subsets appear across tables (Table 2 vs Table 5; §3 Tomato bullet).**
- Table 2 uses the cosine rule: 489 photos, baseline 31.3, BioCLIP-2 37.3.
- Table 5 and the gate numbers use the refined rule: 542 photos, baseline 31.2, BioCLIP-2 35.2.
- The abstract's 288 copies come from the refined rule, while the Table 2 subset implies 341 removed. This does not equal `\NCopiesOld = 342`, an off-by-one to explain.

The tables are internally consistent, but a reader comparing Tables 2 and 5 sees two BioCLIP-2 tomato numbers (37.3 vs 35.2) for "clean tomato".
*Fix:* Use the refined rule throughout, keeping the pre-registered cosine rule as a robustness row. If that is not possible, label the column in each table with its rule and photo count, and reconcile 341 vs 342.

**W8 — MINOR — An Analysis claim has no reported number (§7: "Re-cropping and mirroring the PlantDoc images in an earlier notebook did not lower zero-shot accuracy more than on the other sets, which rules out exact memorisation").**
No number or table supports this sentence, which conflicts with the project rule that every claim be backed by a reported number. "Rules out" is also too strong for a crop/flip test.
*Fix:* Report the numbers, or cut the sentence to a hedged remark.

**W9 — MINOR — Structure: the synthetic-factor study (Table 4) and the BioCLIP-2 gate sweep (Fig. 3) add length without serving the title claim (§6.3 second half, §6.4 second half, §7 "lab-field trade-off").**
For a 7-page critique with no appendix, these are the two items that most dilute the message. The project-internal word "gate" also appears in the abstract-adjacent contribution list (§1(iv)) before §5 defines it.
*Fix:* Move Table 4 and Fig. 3 to a short appendix (arXiv imposes no page limit), and define the gate where it is first used. The main text can then give the space to intervals (W3, W4) and the Khalil et al. comparison (W1).

**W10 — MINOR — The title promises more than the evidence base supports ("Lab-to-Field Conclusions for PlantVillage Models Change with the Test Set").**
The title holds for the three effects tested against one baseline (ResNet-50), but those three effects were chosen from the experiments run, not sampled. A narrower subtitle-level claim would be safer.
*Fix:* Consider "…Can Change with the Test Set", or name the three effects in the subtitle.

## Questions for the author

1. Do Khalil et al.'s reported per-encoder PlantDoc and Plant Pathology accuracies agree or disagree in rank? If you can compute this, what is ρ?
2. Which 13 rows enter the Spearman analysis, and what are the bootstrap intervals?
3. Do the augmentation (tomato) and SigLIP2 zero-shot (potato) reversals hold on every seed? Do they hold under a bootstrap over images?
4. Has the author personally reviewed the 48 pair judgments? The draft note and the disclosure disagree.
5. Why does the Table 2 clean subset (489) imply 341 removed photos when the first rule is reported as flagging 342?
6. Were the three "PlantDoc conclusions" chosen before seeing the other three sets, or after? If after, the reversal count is post hoc and the paper should say so.

## Recommendation

**Major revision.** With the BioCLIP-2 result credited to Khalil et al., the paper still has a real contribution: the tomato/PlantDoc overlap audit is new and actionable, and the multi-set reversal framing is useful for the field. The exact-mask background test is a modest but clean addition. The headline claim, however, is stated more strongly in the title and abstract than Table 2 supports: "do not hold on the other sets" versus "reverse on at least one". It is also untested against seed and sample noise on small sets, and it is not compared with what Khalil et al.'s own three-set results already show. The copy audit's provenance ("by eye" vs AI judgments not yet confirmed) must be settled before release. None of these needs new large experiments. They need intervals from saved predictions, a careful comparison with the concurrent work, wording fixes, and a consistent clean-tomato definition. The 7-page format suits a benchmark critique once Table 4 and the gate sweep move to an appendix.
