# Search Approaches

This file records the search approaches.

## Boolean Template and Term Lists
(LLM_TERMS) AND (EFFICIENCY_TERMS) AND (CODE_TERMS)

LLM_TERMS, EFFICIENCY_TERMS, and CODE_TERMS are presented in [`llm_terms.txt`](llm_terms.txt), [`efficiency_terms.txt`](efficiency_terms.txt), and [`code_terms.txt`](code_terms.txt) respectively. Each line in those files is a separate term, if multi-word it is quoted, and we used OR to combine them within each category.

Followings are specific examples of how we applied the Boolean template to different sources, adapted to their syntax and capabilities. For simplicity, we only show a few terms from each category in the examples below, but in practice we used the full lists from the respective files.

## ACM Digital Library
- Use [advance search](https://dl.acm.org/search/advanced).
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
- Publication date filter: 2022 to date (2026-02-01). SpringerLink only suppport year-based filtering.
- Query example for each field:
  `("Large Language Model" OR LLM) AND Efficien* AND Code`

## ScienceDirect (Elsevier)
- Use [advanced search](https://www.sciencedirect.com/search/entry).
- Fields: "Title, abstract or author-specified keywords" (this is one field).
- Publication date filter: 2022 to 2026
- Subject: Computer Science
- Query example:
  `("Large Language Model" OR LLM) AND Efficiency AND Code`
- Note that ScienceDirect does not support wildcards (\*), so we delete the all wildcards and enumerate the possible variations, e.g., Efficien\* becomes Efficiency OR Efficient OR Efficiencies, \*GPT\* becomes "GPT-3" OR "GPT-4" OR "CodeGPT", etc.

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
  - dblp does not support date filtering, furtunately the search results are grouped by year, so we only screen the results from 2022 to date (2026-02-01).
  - dblp use `|` for `OR`.

## Google Scholar
- Use [Google Scholar](https://scholar.google.com/).
- Fields: Google Scholar full-text indexing (not field-restricted).
- Date filter: Since 2022 (up to 2026-02-01).
- Example query:
  `("Large Language Model" OR LLM) AND Efficien* AND Code`
