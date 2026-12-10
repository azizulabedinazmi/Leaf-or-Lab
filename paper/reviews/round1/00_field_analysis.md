# Field Analysis Report (Phase 0, round 1)

Manuscript: `paper/main.tex` + `paper/sections/01–09`, compiled `paper/main.pdf` (commit bdcb67c, 7 pages).

## Paper Basic Information
- **Title**: One Field Set Is Not Enough: Lab-to-Field Conclusions for PlantVillage Models Change with the Test Set
- **Abstract length**: about 250 words (1,652 characters rendered)
- **Full text length**: about 5,000 words
- **Number of references**: 23

## Field Analysis

| Dimension | Analysis Result |
|-----------|----------------|
| Primary Discipline | Computer vision: evaluation of image classifiers under domain shift |
| Secondary Disciplines | Agricultural informatics / plant pathology; dataset auditing and contamination; foundation-model transfer |
| Research Paradigm | Quantitative, empirical benchmark study with pre-fixed decision rules (gates) |
| Methodology Type | Comparative evaluation (13 model/method rows × 4 field sets, 3 seeds), counterfactual image tests, near-duplicate audit with visual check |
| Target Journal Tier | `criteria_binding_unavailable`; arXiv preprint (cs.CV). Field-general: evaluation/dataset-critique paper of workshop-to-journal scope |
| Paper Maturity | First full draft: complete sections and generated numbers, no prior review |

## Target Journal
`criteria_binding_unavailable` (arXiv preprint; no venue chosen).

## Coverage

| Part | Status |
|------|--------|
| Body sections 1–9, abstract, AI disclosure, data availability | read |
| Table 1 (field sets) [§3] | read |
| Table 2 (four field sets, generated) [§6.1] | read |
| Table 3 (background test) [§6.3] | read |
| Table 4 (synthetic factors, generated) [§6.3] | read |
| Table 5 (CNN architectures, generated) [§6.4] | read |
| Table 6 (claims and outcomes) [§6.4] | read |
| Figure 1 (gains per field set) [§6.1] | read (rendered PNG) |
| Figure 2 (tomato copies by cosine band) [§6.2] | read (rendered PNG) |
| Figure 3 (gate trade-off) [§6.4] | read (rendered PNG) |
| Appendix | none |

Source result files (`results/*.csv`) are available to reviewers for checking numbers.

## Reviewer Configuration Cards

### Reviewer Configuration Card #1
**Role**: EIC
**Display role**: Journal-Fit Reviewer
**Identity Description**: Senior computer-vision researcher with editorial experience on dataset and benchmark papers, especially distribution-shift evaluations.
**Review Focus**:
  1. Check whether the main claim (PlantDoc-only conclusions do not transfer) is new relative to the concurrent work it cites [§2 "Concurrent work"].
  2. Check whether the title, abstract and key-result box claim no more than Tables 2, 5 and 6 show [abstract; §6 key box; Table 6].
  3. Check whether the paper's length and structure fit a benchmark-critique preprint (no appendix; 7 pages) [whole manuscript].
**Will particularly care about**: Whether the contribution stands on its own once the BioCLIP-2 result is credited to concurrent work.
**Possible blind spots**: Statistical detail of seeds and small test sets.

### Reviewer Configuration Card #2
**Role**: Peer Reviewer 1
**Display role**: Peer Reviewer 1
**Identity Description**: Machine-learning evaluation methodologist (statistics of benchmark comparisons, seeds, confidence intervals, multiple comparisons, rank correlation).
**Review Focus**:
  1. Check how seed variance and test-set size are reported and whether differences in Tables 2 and 5 are tested or given intervals [§5 "Seeds"; Table 2; Table 5].
  2. Check the Spearman analysis: which rows enter, whether they are independent, and how p-values are reported [§6.1 "Rank agreement"].
  3. Check the near-copy rule: sample size per band, who judged, whether the rule was set before or after model scores [§6.2; §5 "Rules fixed in advance"; §8].
  4. Check whether "mapped accuracy" and the 2,000-image lab subset are defined consistently across tables [§4 "Mapped accuracy"; Table 1; Table 2].
**Will particularly care about**: Whether the "reversal" claims survive seed noise on sets of a few hundred images.
**Possible blind spots**: Agronomic meaning of the classes.

### Reviewer Configuration Card #3
**Role**: Peer Reviewer 2
**Display role**: Peer Reviewer 2
**Identity Description**: Researcher in image-based plant disease recognition, familiar with PlantVillage, PlantDoc, Plant Pathology and lab-to-field transfer literature.
**Review Focus**:
  1. Check coverage of related work on PlantVillage bias, field benchmarks and domain generalisation [§2].
  2. Check the class mapping between PlantVillage and each field set and how class count/chance differences are handled [§3; §4 "Mapped accuracy"; §8].
  3. Check the background-shortcut test design and whether its conclusion follows from Table 3 [§4 "Background test"; §6.3; Table 3].
  4. Check whether the description of each field set (source, licence, capture conditions) is sufficient [§3 "Field sets"; Table 1] [unverified for capture conditions].
**Will particularly care about**: Whether the disagreement with background-bias explanations in prior work is fair.
**Possible blind spots**: Formal statistics.

### Reviewer Configuration Card #4
**Role**: Peer Reviewer 3
**Display role**: Peer Reviewer 3
**Identity Description**: Practitioner-researcher in agricultural extension and digital advisory tools for smallholder farmers, with data-governance experience.
**Review Focus**:
  1. Check what the recommendations imply for people building and deploying diagnosis tools [§9 conclusion].
  2. Check who the evaluation assumes will benefit and who bears the cost of errors, and which crops/regions/growers the four field sets do or do not represent [§3; §8; §9].
  3. Check the data-provenance and attribution discussion around the tomato set's overlap with PlantDoc [§6.2; §9 "Code and data availability"].
**Will particularly care about**: Whether the copy finding is reported fairly to the dataset's creators and is actionable for dataset curators.
**Possible blind spots**: Model architecture details.

## Stakeholder Coverage

Seat: Card #4 (Peer Reviewer 3), Review Focus item 2
Check: who the evaluation assumes will benefit, who bears the cost of misdiagnosis, and which crops, regions and growers the field sets cover [§3; §8; §9]
Competence basis: agricultural extension and digital-advisory practice with smallholder farmers

## Review Strategy Recommendations
- The paper rests on comparisons among a few hundred to a few thousand images per set with 3 seeds; Reviewer 1 and the Devil's Advocate should test whether the "reversal" claims are robust.
- The visual copy judgments were made by an AI assistant (§8); reviewers should weigh that.
- Tension to expect: Reviewer 2 (domain) may value the BioCLIP-2 result; the Journal-Fit Reviewer may see it as already reported.
