# Paper Lists and Screening Records

The three archived lists carry their original row order, index, BibTeX key, discovery source, inclusion flag where present, and generation/refinement flags where present. Bibliographic annotations and revision identifiers are appended. The original bibliography is [all.bib](all.bib).

| File | Data coverage |
|---|---|
| [search_list.csv](search_list.csv) | 160 database records retained at title screening |
| [included_list.csv](included_list.csv) | 78 included studies, with the 6 archived snowball inclusions in the final six rows |
| [all_list.csv](all_list.csv) | 166 candidate records, including the six observed snowball inclusions |
| [screening_results.csv](screening_results.csv) | One row per observed stage and record. The 160 title retentions, their 160 detailed decisions, and 6 observed snowball decisions |
| [quality_assessment.csv](quality_assessment.csv) | One assessment per candidate record, with its archived decision and the retrospective QAC verdict |
| [publication_mapping.csv](publication_mapping.csv) | Verified multi-report relationships and the exact DOI alias between the two discovery routes |

## Identifiers and paper metadata

- `index` is the original list row identifier. `record_id` is its zero-padded form with an R prefix. Join tables by `record_id` when comparing route-level decisions.
- `study_id` identifies a distinct study. The first archived index typically determines the ID. S0001 occurs in two archived records from different routes. Use `study_id` to count distinct studies.
- `title`, `venue`, `year`, and `bibtex_key` are the archival catalog fields. `authors`, `doi`, and `url` give standardized bibliographic information and link to the cataloged report where available. `evidence_url` can point to another verified report of the same study when it supplies the evidence used in the audit.
- `source` is the source recorded by the survey. A database source denotes the recorded discovery route, which can differ from the publication venue or the website hosting the paper. `snowball` is the source label present in the archive.
- `included`, `is_generation`, and `is_refinement` are original binary flags where present. In the combined list, `-1` indicates the survey did not assign a generation or refinement label.
- `category` derives from the two archived flags and is Generation, Refinement, or Both. The field is empty when a category was not assigned.
- `study_type` is the primary contribution of an included study. Methodology denotes a technique or system, Benchmark denotes an evaluation suite or dataset for comparison, and Empirical Study denotes comparative or observational evidence as the main contribution.
- `publication_type` is the cataloged publication pathway. Journal, Conference, Workshop, and Preprint are the common values. Book Chapter identifies a chapter outside conference proceedings. Demonstration and symposium contributions carry their parent event type with more detail in the venue or assessment notes.

## Decisions, ratings, and evidence

- `stage` is Title, Full-text, or Snowballing. Title rows represent retentions inferred from the archived title-retained list. The Full-text stage covers the combined abstract and full-text screening decisions in the archive.
- `reviewer_a` and `reviewer_b` are blank because the independent judgments are unavailable. `final_decision` is the archived route decision. `rubric_decision` is the retrospective verdict under the ten QAC items (Include, Exclude, or Unresolved). Use the bibliographic evidence and version timing alongside this verdict when checking the publication window.
- `exclusion_reason` records one retrospective E-code, ARCH for an archived exclusion confirmed without an established criterion failure, or ROUTE for cross-route accounting. `reason_status` identifies the source of that code. `rubric_exclusion_reason` applies to a retrospective exclusion even when the archived decision is inclusion.
- `qac1`–`qac3` use Yes, No, or Unknown. `qac4`–`qac10` use 0–3 when rated. `N.A.` indicates that quality rating does not apply or is pending eligibility. `Unknown` on a quality item indicates that eligibility passed and the evidence was insufficient to rate the item.
- `total_score` is numeric when all seven quality items are rated. It is `Unknown` with incomplete quality evidence and `N.A.` when quality assessment does not apply or eligibility is unresolved. `qac4_basis` gives the adopted venue anchor and `venue_evidence_url` identifies its source. The publication pathway proxy and all other anchors are in [qac.md](../qac.md).
- `evidence_level` is the strongest material consulted (Title, Metadata, Abstract, or Full text). `evidence_url` identifies the paper or source used. Where the BibTeX abstract was used, the URL identifies the underlying paper and the notes describe the assessment. `notes` gives a short justification and any unresolved or cutoff-sensitive issues.
- For the two records belonging to S0001, the same quality assessment applies to the publication. `comparison` records whether the two decisions agree, differ, or the audit verdict is unresolved. Version and timing issues are in the notes.

## Decision rationales in this release

Every terminal screening row and its corresponding assessment have the same `decision_rationale` and `rationale_basis`. Paper evidence indicates a substantive reason supported by the consulted text. Scope and corpus decision denotes a relevant contribution retained with incomplete eligibility or quality evidence. Corpus decision denotes an author-confirmed historical disposition whose underlying exclusion criterion could not be established.

## Publication mapping

The mapping identifies reports of the same study, exact duplicates, and substantively distinct extensions. `decision` is Merge or Separate. `record_ids` lists the corresponding catalog record or records. `selected_version` gives the assessment reference edition used by this revision. Some evaluations consult an accessible matching manuscript, identified by the evidence URL in the quality table. The original citation is preserved in the paper lists. `version_timing` records the known relation of the formal report to the cutoff. `evidence_url` supports the relationship or timing. Actual historical extraction versions are unavailable wherever the archive listed only a bibliographic reference. A blank preprint URL is expected for an exact same-publication duplicate or an extension without a documented preprint relationship.
