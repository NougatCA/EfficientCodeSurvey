# Quality Assessment

QAC1–QAC3 establish eligibility. QAC4–QAC10 assess the quality of eligible studies across methodologies, benchmarks, and empirical investigations. The ten questions and the threshold of 14 out of 21 come from the original package. The anchors below operationalize them for the retrospective revision.

| ID | QAC question |
|---|---|
| QAC1 | Is the study relevant to efficiency-aware code generation or refinement? |
| QAC2 | Does the study utilize LLMs? |
| QAC3 | Is the research a primary study? |
| QAC4 | Is the paper published in a high-quality venue? |
| QAC5 | Is there a clear research question or objective/motivation? |
| QAC6 | Is the methodology clearly described? |
| QAC7 | Are the experiments or evaluations clearly described? |
| QAC8 | Does the study clearly report results and findings? |
| QAC9 | Does the study discuss implications, limitations, or future work? |
| QAC10 | Does the study make a clear contribution to the field? |

## Eligibility assessment

| ID | Yes | No |
|---|---|---|
| QAC1 | The study explicitly investigates efficiency of the generated or refined code. An efficiency objective or assessment may concern runtime, memory, throughput, computational cost, energy, or a justified proxy. Benchmarks and empirical comparisons are eligible. | Its scope covers other outcomes, such as correctness, readability, developer productivity, or the LLM's own inference cost, without studying efficiency of the produced or existing code. |
| QAC2 | The study uses a pretrained language model for the relevant code generation, refinement, or empirical assessment, or evaluates the efficiency of code produced with one. | The relevant task uses approaches outside that definition, such as conventional compilation, static analysis, manual optimization, or a task-specific network trained from scratch. |
| QAC3 | The study reports original methods, data, benchmarks, evaluations, or empirical findings. A hybrid paper can qualify on the strength of original evidence within scope. | Its contribution is a secondary synthesis of prior work. |

Mark an eligibility item `Unknown` when the available evidence leaves it open. Apply a `No` only where evidence establishes the mismatch. Efficiency of the generated artifact may include hardware timing or resource consumption when a study uses LLMs to generate or refine the underlying design code and explicitly evaluates those outcomes.

## Quality anchors

| QAC | 0 — Poor | 1 — Fair | 2 — Good | 3 — Excellent |
|---|---|---|---|---|
| QAC4. Publication venue | Preprint or documented unreviewed venue | Workshop or demo pathway | Archival conference or proceedings where the main research track is unverified or the paper is in a separate refereed track | Archival research journal article or confirmed main research track paper |
| QAC5. Research objective | Absent | Implicit or vague | Clearly stated | Clear and well motivated for the problem studied |
| QAC6. Methodology | Absent | Limited description | Main procedures, inputs, and outputs are clear | Procedures, key settings and relevant data or artifacts are specified in sufficient detail for reproduction |
| QAC7. Evaluation | No supporting evaluation | Limited setting, baseline, or reporting for the claim | Appropriate tasks, metrics, comparisons, and settings for the study design | Appropriate controls, clear execution settings, and checks on reliability or robustness commensurate with the claims |
| QAC8. Findings | Absent | Partial or unclear | Findings clearly reported for the main questions | Detailed findings tied to evidence, with analysis of variation, trade-offs, or failure cases |
| QAC9. Discussion | Absent | Brief or superficial treatment | Meaningful implications, limitations, or future work | In-depth treatment of relevant implications and limitations, including how they affect interpretation |
| QAC10. Contribution | No identifiable contribution | Limited original contribution | Clear original method, benchmark, dataset, or evidence | Substantial original contribution with supporting evidence appropriate to its type |

### Venue scoring for this revision

The source package does not identify a venue ranking or preserve original item scores. On 2026-12-12 the survey author adopted publication pathway as the QAC4 proxy for this revision. The publication label and source are recorded beside the score. Workshop status takes precedence for records such as the ACL Student Research Workshop. Findings, datasets and benchmarks tracks, early research tracks, and archival proceedings with an unverified track use the level-2 anchor. A documented system demonstration uses level 1. A preprint uses level 0 and can meet the 14-point threshold with the other six items. A venue or publication status that cannot be identified is `Unknown`. Interpret the proxy in light of differing review practices across fields and tracks.

Use the version in the historical catalog and, where available, a versioned copy within the publication window. A later formal publication can be linked in the version mapping. Its venue and new experiments do not raise the score of the earlier preprint. If an assessment uses a contemporaneous preprint to access a formally cataloged study, the evidence URL identifies the text used. Exact historical extraction versions require author confirmation.

## Decision and missing evidence

1. Any `No` on QAC1–QAC3 makes the study ineligible. QAC4–QAC10 and the total are `N.A.` for that assessment.
2. If eligibility remains open, the quality items are `N.A.` pending its resolution. No total or rubric verdict is computed.
3. If all three eligibility items are `Yes`, score each of QAC4–QAC10 from 0 to 3 using the strongest level supported by the evidence reviewed. Use `Unknown` for an item that cannot be rated on that evidence. Use 0 only when the corresponding zero anchor has been established.
4. Compute the total when all seven quality items are numeric. A total of at least 14 satisfies the quality criterion. A complete score below 14 supports a provisional E7 in this revision. A range derived from unresolved items can identify clear passes or failures for follow-up, with the total held open.
5. Record the confirmed corpus decision alongside the paper-based rubric outcome. A study-specific decision rationale explains the basis for the corpus disposition, including exceptions and version limitations.

The review team cross-checked the original quality assessment and discussed discrepancies as described in the supplied process. The 2026-12-12 corpus decision confirms the archived membership. The retrospective QAC ratings describe the available reports. S0052 has an explicit author classification of Yes on QAC2 and a paper-based rating of No. The study is included in the corpus by author decision. Its values are in [quality_assessment.csv](papers/quality_assessment.csv) and its evidence convention is in the [paper-list guide](papers/README.md).
