# Efficiency-Aware Code Generation and Refinement with LLMs: A Survey

This package documents the process and results of a systematic survey of research on the use of large language models (LLMs) to study code efficiency/performance, including both code generation and code refinement. The survey aims to identify, categorize, and analyze relevant research contributions in this area, with a focus on explicit performance-related objectives or evaluations.

## Scope and Timeframe
- Topic: Use of large language models (LLMs) to study code efficiency/performance, including but not limited to:
  - **efficiency-aware code generation**: generating code with an explicit performance-related objective or evaluation, and
  - **efficiency-aware code refinement**: improving existing code with an explicit performance-related objective or evaluation.
- Performance dimensions of interest include any explicit performance-related objective or evaluation, such as execution time, resource usage, computational cost, throughput, energy consumption, etc.
- Publication window: from **2022-01-01** to **2026-02-01** (inclusive).

## Sources Queried
We use a combination of bibliographic databases and indexing services:
- ACM Digital Library
- IEEE Xplore
- SpringerLink
- ScienceDirect (Elsevier)
- Wiley Online Library
- arXiv
- dblp
- Google Scholar

## Search Approach
- We use keyword-based searches combining:
  - LLM-related terms (e.g., "large language model", "LLM", "code LLM"),
  - performance/efficiency terms (e.g., "performance optimization", "code optimization", "speedup"), and
  - code-related terms (e.g., "code", "program", "software")
- Queries are adapted to each source's syntax and capabilities (e.g., field restrictions, quoting).
- In addition to database searches, we perform:
  - backward snowballing (reference checking)
  - forward snowballing (citation checking)

Details of the search approach, including specific queries and search dates, are documented in the [`search/`](search/) directory of this package.

## Screening and Labeling
### Inclusion
A paper is included if it explicitly addresses the use of LLMs to conduct efficiency-aware code generation or refinement, either by proposing new methodologies, evaluation frameworks, or application scenarios, or by investigating challenges/opportunities/limitations of such optimization.

### Exclusion
We excluded papers that
1. focus solely on functional correctness or code quality without a performance objective, e.g., readability or maintainability, 
2. optimize the LLM itself (e.g., compression, quantization, inference acceleration) rather than the produced/existing code, or 
3. focus on lexical/style edits without demonstrated or intended performance impact.

### Quality Assessment
We conduct a quality assessment of the included papers, evaluating factors such as methodological rigor, clarity of presentation, and relevance to the research questions. This step helps ensure that our survey is based on high-quality and impactful research. Details of the quality assessment criteria (QAC) are documented in [`qac.md`](qac.md).

## Snowballing

- Backward snowballing: For each included paper, we check its references for additional relevant papers.
- Forward snowballing: For each included paper, we check its citations for additional relevant papers.
- We apply the same quality assessment and labeling to snowballed papers.

## Overall Process
The overall process of the survey is as follows:

0. **Search**: Conduct keyword-based searches in the specified sources, using adapted queries and filters. (~1300 papers)
1. **Initial Screening**: Roughly screen the search results based on titles to exclude clearly irrelevant papers. (160 papers)
2. **Full-Text Screening**: Read the abstract and full text of the remaining papers to determine inclusion/exclusion based on the QAC outlined above. (72 papers)
3. **Snowballing**: Perform backward and forward snowballing on the included papers to identify additional relevant papers. (6 papers added, total 78 papers)

## Paper Lists
The papers included at each step of the process are documented in the [`papers/`](papers/) directory of this package.

## Notes
Some sources (notably Google Scholar) have dynamic ranking and coverage. This package therefore emphasizes (i) transparency of the final included set and (ii) query documentation to support partial or approximate replication.