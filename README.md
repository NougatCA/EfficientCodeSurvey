# Efficiency-Aware Code Generation and Refinement with LLMs: A Survey

This replication package documents the search, screening, and evidence base of the survey. It preserves the 78 studies in the archived synthesis and adds a retrospective audit of study eligibility, quality, exclusion reasons, and publication versions. The survey author confirmed the 78-study corpus and the publication-channel scoring rule on 2026-12-12. Each available terminal screening decision now has a study-specific explanation. Paper assessments and explanations were reconstructed with AI assistance.

## Scope and Timeframe

The survey covers efficiency-aware generation of code and refinement of existing code with LLMs. Eligible investigations include methods, benchmarks, and empirical studies with an explicit efficiency objective or evaluation. Efficiency can include execution time, resource usage, computational cost, throughput, or energy consumption. The publication window is **2022-01-01 through 2026-02-01**, inclusive.

## Sources Queried

The archived search covers ACM Digital Library, IEEE Xplore, SpringerLink, ScienceDirect, Wiley Online Library, arXiv, dblp, and Google Scholar.

## Search Approach

The original search combined LLM, efficiency, and code terms and adapted the queries to each source. The [search guide](search/README.md) preserves the term lists, documented query examples and limits, and the available search records. The study-level audit uses bibliographic and paper evidence for the frozen corpus. The available archive starts at the title-retained list.

## Publication Consolidation

A study is the unit of synthesis. Search records that point to the same publication and preprints that report the same study share one study ID. The formally published report is the preferred bibliographic reference when available within the publication window. An extension is distinct when it adds substantive methods, data, or experiments that support a separate contribution. For a formal publication outside the window, the earlier eligible version remains the analytic reference when the earlier version can be identified. The mapping records matched versions and the evidence for their relationship. [Publication mapping](papers/publication_mapping.csv)

One exact DOI match spans the two discovery routes. The database record R0001 was originally excluded at detailed screening, and the snowball record R0166 was originally included. Both point to S0001. The route-level decisions are preserved and the synthesis counts the study once. For this revision the database occurrence is accounted for on the snowball route (ROUTE). The author abstract proposes using LLM agents and platform feedback to optimize serverless functions. This scope supports retaining the symposium contribution as a proposal. The available abstract and program do not establish a completed evaluation. The original reason the two routes differed is unavailable. [Doctoral symposium program](https://middleware-conf.github.io/2025/program/full-program/)

## Screening and Labeling

### Screening Procedure

The review team reports that two authors independently screened papers using titles, abstracts, and full text, then discussed disagreements to reach consensus. The authors cross-checked the original quality assessments and used the same criteria for snowballing. The supplied records contain the final decisions. The individual screening votes, disagreements and original item scores were unavailable for this revision. The reviewer fields are blank and agreement statistics require the original paired judgments.

The screening table gives a paper-specific explanation for every recorded inclusion and exclusion. An E-code states an exclusion criterion supported by the retrospective assessment. ARCH records the author's decision to preserve a historical exclusion when its substantive basis could not be reconstructed. ROUTE accounts for a repeated publication across discovery paths. Neither administrative label identifies a historical reviewer judgment. [Screening decisions](papers/screening_results.csv) · [Data dictionary](papers/README.md)

### Inclusion

Include primary studies that investigate efficiency-aware code generation or refinement with LLMs. Methods, benchmarks, evaluation frameworks, applications, and empirical investigations are eligible if code efficiency is an explicit objective or assessed outcome. For S0052 the survey author explicitly confirmed inclusion and classified the study as using an LLM. The published pipeline embeds Solidity opcodes with Word2Vec and retrieves functions by cosine similarity. The quality assessment reports the paper-based QAC2 and the author classification in separate fields. [Published paper, sections 3.3–4](https://d-nb.info/1382648774/34)

### Exclusion

Use one primary reason per excluded record when the evidence supports a code. If a paper is primarily secondary, classify it as E5. When other scope failures co-occur, select the best-documented criterion that directly explains the mismatch. Publication identity is handled in the version mapping.

| Code | Primary exclusion reason |
|---|---|
| E1 | Functional correctness or code quality without a code-efficiency objective or assessment |
| E2 | Efficiency of the LLM itself, such as compression or inference acceleration |
| E3 | Lexical or stylistic edits with no intended or demonstrated code-efficiency impact |
| E4 | No use of an LLM in the relevant task |
| E5 | Secondary study, such as a survey or literature review |
| E6 | Other research outside the survey scope |
| E7 | Complete retrospective rubric score below 14 out of 21 |
| E8 | Documented other reason, specified in the record |

### Quality Assessment

QAC1–QAC3 establish eligibility. QAC4–QAC10 use a 0–3 scale and are summed for eligible studies. Inclusion under the rubric requires three `Yes` answers and a complete score of at least 14 out of 21. The [scoring guide](qac.md) defines the rating anchors and the author-adopted publication-venue rule. The [assessment table](papers/quality_assessment.csv) gives evidence-based retrospective ratings, including eligible and excluded candidates. It flags discrepancies between what the rubric supports now and the archived decision.

## Snowballing

The original review used backward reference checks and forward citation checks. The archive identifies six included records from snowballing. The candidate denominator, rejected records, seed links, and per-study discovery direction were unavailable. Five of the six recorded additions have no matching title or DOI in the title-retained list. The sixth is the re-entry described under Publication Consolidation.

## Overall Process

| Stage | Records considered | Records retained or included | Records excluded |
|---|---:|---:|---:|
| Database search | ~1,300 originally reported | Unavailable after deduplication | Unavailable |
| Title screening | Exact denominator unavailable | 160 | Unavailable |
| Detailed screening (abstract and full text) | 160 | 72 | 88 |
| Snowballing | Exact denominator unavailable | 6 | Unavailable |
| Final synthesis | | 78 distinct studies | |

The two archived routes contain 166 candidate records representing 165 study IDs after the confirmed duplicate is linked. The six snowballing inclusions account for the difference between 72 and 78 in the archived synthesis. The archived search estimate does not support an exact count of title exclusions. The table counts each archived detailed-screening exclusion once, using a criterion code or a documented disposition for this revision. This reporting follows the study-selection and exclusion principles of [PRISMA 2020](https://www.bmj.com/content/372/bmj.n160).

| Primary reason or disposition | Detailed screening |
|---|---:|
| E1 | 20 |
| E2 | 24 |
| E3 | 0 |
| E4 | 0 |
| E5 | 4 |
| E6 | 30 |
| E7 | 1 |
| E8 | 0 |
| ARCH | 8 |
| ROUTE | 1 |
| **Total archived exclusions** | **88** |

## Replication Package Contents

| File | Contents |
|---|---|
| [Search guide and term lists](search/) | Sources, query documentation, reported filters, and missing search records |
| [Paper-list guide](papers/README.md) | Stage lists, data dictionary, join keys, and provenance |
| [Screening decisions](papers/screening_results.csv) | Recorded route-level decisions and primary reasons with evidence |
| [Quality assessments](papers/quality_assessment.csv) | Item ratings, totals when evaluable, and archived and retrospective decisions |
| [Publication mapping](papers/publication_mapping.csv) | Study identity, preprint and published reports, and cutoff information |
| [Quality assessment criteria](qac.md) | Eligibility rules, scoring anchors, and final decision rule |
