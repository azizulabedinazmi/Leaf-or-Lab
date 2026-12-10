# Round 1: response to the merged required changes

Revision of 2026-12-10. Numbers come from notebooks 13 (Kaggle T4) and 14 (CPU), exported by notebook 80.
Status: **done**, **partly** (what remains is listed), **open** (not yet done), **rejected** (with the reason).

| # | Item | Status | What changed |
|---|---|---|---|
| 1 | Separate crop identification from disease recognition | done | New §6.2 and §4 "Crop and disease on PlantDoc": crop accuracy, within-crop accuracy (1,882 photos) and PlantDoc same-crop subsets. The DINOv2-L probe's +23.5 PlantDoc gain is −0.5 within crop; SigLIP2 zero-shot keeps +15.4. The same-crop PlantDoc gain has the sign of the field-set gain in 8 of 9 cells. Main claim and abstract rewritten accordingly. |
| 2 | Uncertainty for every comparison | done | §5 "Statistics": paired bootstrap over images (seed-averaged correctness), 10,000 resamples, Holm over the 12 claims (Table 3). Table 2 marks only differences whose interval excludes zero, and gives the SD over seeds. Figure 1 has intervals. |
| 3 | Rework the rank analysis | done | Table 4 gives ρ with intervals for four row subsets. The potato ρ is 0.01 with the zero-shot rows and 0.37–0.68 without; the text now says the result depends on the rows compared. The "carries no information" sentence is gone. |
| 4 | One clean tomato set everywhere | done | All rows and seeds re-scored on one set: 480 photos (phone: 210). The 341/342 threshold issue no longer applies; the old 489-photo count is mentioned once as history. Table 7 (CNNs, notebook 12) keeps its 542-photo numbers and says so; Table 2 has the same models on the 480 set. |
| 5 | Strengthen the copy screen | done | Filename test (273) and 8-orientation pHash ≤ 6 (321) added to the refined embedding rule (288): 350 copies. Embedding test repeated with CLIP, SigLIP2 and BioCLIP-2 (strict variant: 641, not used). Per-class copy shares (13–67%), tomato vs PlantVillage (max cos 0.89), potato vs PlantDoc (no pHash match; 620 photos above cos 0.90, so cosine alone is unusable there). |
| 6 | Human confirmation of the copy judgments | **open (author)** | The 48 judgments are still the AI assistant's. §8 and the AI-use disclosure now say the same thing, and §5/§8 give the timeline of the rules. Hidden draft notes mark both places to update once the author has confirmed them. |
| 7 | Correct the BioCLIP-2 claims | done | §6.6 rewritten: three BioCLIP-2 rows are ahead in the mean on all four sets, none beyond noise on tomato (probe +2.6 [−2.3, 7.5]); ahead of ConvNeXt-T and EfficientNet-B0 beyond noise in 11 of 12 comparisons. The C grid now reaches 3,000, and validation picks 1,000–3,000. Verdict table split into claims 6 and 7. |
| 8 | Narrow or extend the background claim | partly | Narrowed to "a class-specific lab background is not the main cue", with the leaf-on-black (−11.5) and noise (−6.7) drops next to the swap. **Open:** the field-side test (PlantDoc leaf crops on field backgrounds, three seeds), which needs a GPU run. |
| 9 | Match abstract and title to the evidence | done | Abstract: two large reversals plus the smaller augmentation case; reversals named by set; within-crop result; ρ range; 1,667 characters. Title unchanged (still accurate). |
| 10 | Class mapping and sampling appendix | open | Text-only; planned for the next revision. |
| 11 | Balanced or chance-normalised accuracy | done | Appendix A, Table 9, every row. |
| 12 | Probe protocol inconsistency | done | §4 says C = 10 was fixed in advance; val-C rows added for every probe; §5 explains the seed definition for probes; new limitation "Probe strength". |
| 13 | Model table; narrow the fine-tuning claim | partly | Fine-tuning claim narrowed to "DINOv2-S with our five-epoch recipe" (§6.1, §7, §8). **Open:** the model table (parameters, pretraining data, resolution) needs a notebook cell that reads these from the model cards, so no number is typed by hand. |
| 14 | Fuller field-set descriptions | open | Text-only; planned with item 10. |
| 15 | Zero-shot prompts | partly | Appendix B reports the names-only variant for all three models. The prompts themselves are in notebook 06, not yet printed in the paper. |
| 16 | Report the copy finding neutrally | partly | No claim about how the copies arose; the 17% class disagreement among copies is reported as a label disagreement. **Open (author):** check the Mendeley record and contact the tomato dataset authors before release. |
| 17 | Deployment caveat and per-class recall | done | Limitation "Coverage and use"; per-class recall for tomato early blight (BioCLIP-2 0.01 vs ResNet-50 0.49) and potato early blight (SigLIP2 zero-shot 0.03). |
| 18 | Compare with Khalil et al. | open | Needs their per-model numbers in a results file first. |
| 19 | Minor items | partly | Memorisation sentence removed from §7. "BioCLIP-2" spelling and Figure 2 bins unchanged; `stevens2024bioclip` key kept (the year is right in the entry, only the key differs). |

Not changed on purpose: Holm's method is named but not cited, because no citation has been verified against Crossref yet.
