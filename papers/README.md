# Paper Lists

Since the initial search results are numerous (~1300 papers). For some sources (Google Scholar, dblp and arXiv), the search results are dynamic or the search interfaces do not support exporting the full list of results, we only record the number of results and conduct a rough title-based screening directly on the result page to exclude clearly irrelevant papers. Therefore, it is not feasible to share the full list of search results. Instead, we share the list of papers that passed the initial screening (step 1), which contains 160 papers.

## Specific Lists
- [search_list.csv](`search_list.csv`): the list of papers that passed the initial screening (step 1). (160 items)
- [included_list.csv](`included_list.csv`): the list of papers that were included after full-text screening and snowballing (step 2 and 3). The snowballing process added 6 papers, which are in the last 6 rows of the list. (72 + 6 = 78 items)
- [all_list.csv](`all_list.csv`): the combined list of all papers from the above two lists. (160 + 6 = 166 items)
- [all.bib](`all.bib`): the BibTeX entries for all papers in `all_list.csv`.

## Entry Fields
The paper lists are provided in CSV format, with the following fields:
- `index`: a unique identifier for each paper (integer).
- `title`: the title of the paper (string).
- `venue`: the publication venue (string).
- `year`: the publication year (integer).
- `bibtex_key`: the BibTeX entry for the paper (string) in [all.bib](all.bib).
- `source`: the source/database from which the paper was retrieved (string). Note that some papers may be retrieved from multiple sources, in which case we record the source from which the paper was first retrieved.
- `included`: a binary label indicating whether the paper was included in the final set (1) or excluded (0) based on the QAC. Available in [all_list.csv](all_list.csv) and [search_list.csv](search_list.csv).
- `is_generation`: a binary label indicating whether the paper addresses efficiency-aware code generation (1) or not (0). Available in [included_list.csv](included_list.csv) and [all_list.csv](all_list.csv).
- `is_refinement`: a binary label indicating whether the paper addresses efficiency-aware code refinement (1) or not (0). Available in [included_list.csv](included_list.csv) and [all_list.csv](all_list.csv).
