# Search Approaches

This file preserves the archived search approaches for the eight reported sources. The publication window was **2022-01-01 through 2026-02-01**, inclusive. The cutoff describes eligible publication dates. Exact query execution dates, literal executed strings for individual runs, per-source hit counts, and raw exports were unavailable in the supplied snapshot. The current package does not record a supplementary search. Bibliographic and paper lookups for the revision were limited to the frozen candidate records.

## Search record audit

| Source | Archived field or subject limits | Interface date filter or screening window | Search date / raw results |
|---|---|---|---|
| ACM Digital Library | Title, abstract, keywords | Monthly filter, Jan 2022–Feb 2026 | Unavailable |
| IEEE Xplore | Title, abstract, IEEE terms | 2022-01-01–2026-02-01 | Unavailable |
| SpringerLink | Title and keywords | Year filter, 2022–2026 | Unavailable |
| ScienceDirect | Title, abstract or author keywords, Computer Science subject | Year filter, 2022–2026 | Unavailable |
| Wiley Online Library | Title, abstract, keywords, Computer Science subject | Monthly filter, Jan 2022–Feb 2026 | Unavailable |
| arXiv | Title and abstract, Computer Science subject | 2022-01-01–2026-02-01 | Unavailable |
| dblp | Title | Results by year, archive describes screening within the publication window | Unavailable |
| Google Scholar | Full-text indexing | Since 2022, archive gives 2026-02-01 as cutoff | Unavailable |

Monthly and year filters can admit records beyond the exact cutoff. For records with timing differences, consult the archived publication metadata, any version mapping, and the review notes. The counts by discovery source in [search_list.csv](../papers/search_list.csv) describe the 160 title-retained records and give one reported source per record. Raw retrieval counts by source, overlap across sources, and records omitted after title screening cannot be recovered from that file.

The original terminology files and interface examples below support approximate replication. They do not capture every constructed field query or wildcard expansion. PRISMA-S describes the fuller record needed to reproduce each original search, including the executed strategies, limits, dates, and source-level counts. [PRISMA-S](https://doi.org/10.1186/s13643-020-01542-z)

## Boolean Template and Term Lists
(LLM_TERMS) AND (EFFICIENCY_TERMS) AND (CODE_TERMS)

LLM_TERMS, EFFICIENCY_TERMS, and CODE_TERMS are presented in [`llm_terms.txt`](llm_terms.txt), [`efficiency_terms.txt`](efficiency_terms.txt), and [`code_terms.txt`](code_terms.txt) respectively. Each line in those files is a separate term, if multi-word it is quoted, and we used OR to combine them within each category.

The archived examples below illustrate the source-specific syntax with a subset of terms. The original guide records that the searches used the full term lists, with adaptations for each interface.

## ACM Digital Library
- Use [advanced search](https://dl.acm.org/search/advanced).
- Fields: title, abstract, keywords.
- Publication date filter: 2022-01 to 2026-02.
- Query example for each field:
  `("Large Language Model" OR LLM) AND Efficien* AND Code`

## IEEE Xplore
- Use [advanced search](https://ieeexplore.ieee.org/search/advanced).
- Fields: title, abstract, IEEE terms.
- Publication date filter: 2022-01-01 to 2026-02-01
- Query example for each field:
  `"Large Language Model" OR LLM` AND `Efficien*` AND `Code`
- Note: IEEE Xplore may not support brackets for grouping, so we use "AND" operators provided by the interface to connect three sets of terms.

## SpringerLink
- Use [advanced search](https://link.springer.com/advanced-search).
- Fields: title, keywords. Abstract search is not supported.
- Publication date filter: 2022 to date (2026-02-01). SpringerLink only support year-based filtering.
- Query example for each field:
  `("Large Language Model" OR LLM) AND Efficien* AND Code`

## ScienceDirect (Elsevier)
- Use [advanced search](https://www.sciencedirect.com/search/entry).
- Fields: "Title, abstract or author-specified keywords" (this is one field).
- Publication date filter: 2022 to 2026
- Subject: Computer Science
- Query example:
  `("Large Language Model" OR LLM) AND Efficiency AND Code`
- Note that ScienceDirect does not support wildcards (\*), so we remove wildcards and enumerate the possible variations, e.g., Efficien\* becomes Efficiency OR Efficient OR Efficiencies, \*GPT\* becomes "GPT-3" OR "GPT-4" OR "CodeGPT", etc.

## Wiley Online Library
- Use [advanced search](https://onlinelibrary.wiley.com/action/doSearch?AllField=).
- Fields: title, abstract, keywords.
- Publication date filter: 2022-01 to 2026-02
- Subject: Computer Science
- Query example for each field:
  `("Large Language Model" OR LLM) AND Efficien* AND Code`

## arXiv
- Use [advanced search](https://arxiv.org/search/advanced).
- Subject: Computer Science (cs).
- Fields: title, abstract.
- Publication date filter: 2022-01-01 to 2026-02-01
- Query example for each field:
  `"Large Language Model" OR LLM` AND `Efficien*` AND `Code`
- Note: arXiv does not support grouping with brackets, so we use "AND" operators provided by the interface to connect three sets of terms.

## dblp
- Use [search interface](https://dblp.org/search).
- Query example:
  `("Large Language Model" | LLM) AND Efficien* AND Code`
- Note:
  - dblp only supports title search, so we only search for the terms in the title.
  - dblp does not support date filtering, and the search results are grouped by year, so we only screen the results from 2022 to date (2026-02-01).
  - dblp use `|` for `OR`.

## Google Scholar
- Use [Google Scholar](https://scholar.google.com/).
- Fields: Google Scholar full-text indexing (not field-restricted).
- Date filter: Since 2022 (up to 2026-02-01).
- Example query:
  `("Large Language Model" OR LLM) AND Efficien* AND Code`
