# Report guidance

The maintained model and ETL description are in [README](../README.MD); current results are in [Data Analysis](Data_Analysis.md).

Use all three facts: title releases (which also carry series end status and end year), the year-end catalogue snapshot, and current title ratings. There is no separate series fact: interval questions are evaluated from the release fact. Share year, type and audience dimensions. Join each fact to the genre bridge on `genre_group_id` and the bridge to `dim_genre` on `genre_key`. The rating fact has title_id as its sole primary key; the download date and file hash belong to ETL provenance, not an extraction dimension. Use the bridge weight to allocate additive measures equally across a group's genres.

State that all six source datasets were downloaded from IMDb on **30/11/2026**, as supplied by the author. Cite the official download URLs and preserve hashes and sizes. The previous professor-provided data.tsv is a reference, not the active default input.

Keep known intervals and unknown-end counts separate; neither establishes actual airing. Distinguish reconstructed catalogue stocks and intervals from ratings observed in an extract. Catalogue stocks are semi-additive: sum them across categories within one year, never across years. Never sum accumulated votes across extracts, convert missing ratings to zero, or describe release-cohort ratings as historical opinions. Show coverage and sample sizes beside rating means; genre groups overlap. Ranking thresholds are project choices, not official IMDb rankings.

Regenerate analysis_results.json, the nine figures and Data_Analysis.md after a successful warehouse rebuild. Discuss measured results and limitations rather than reusing statistics from the previous extract. Schema version is 7; snapshot semantics version is 3. Tests cover invalid/duplicate ratings, unmatched titles, coverage denominators, bridge multiplicity and publication failure recovery.

For the model diagram, show attributes, PK/FK/UK flags, composite keys and relationship cardinalities, including the direct fact-to-bridge joins on the repeating genre group ID. Regenerate Mermaid and optional Graphviz SVG/PDF exports using `python -m scripts.model_diagram`; do not draw a physical FK between release and rating facts.

Before generating the analysis report, run `python -m scripts.runtime_diagnostics`. Explain the verified 2000s source outlier, report median/P95/P99 and coverage, and label exclusions as sensitivity scenarios rather than corrections. Figure 1 must show the unmodified mean without clipping; Figure 3 uses equal-scale 2D panels and an annual-count denominator. The conclusion should answer the initial release/genre, runtime, series-interval and ratings questions with measured quantities and their limits.
