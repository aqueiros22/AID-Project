# Dimensional Analysis of IMDb Titles and Ratings

This README follows the seven parts of the assignment and serves as the basis for the project report. It describes the implemented model, the ETL process and the measured analytical results. The persistent warehouse is [data/warehouse/warehouse.db](data/warehouse/warehouse.db); its physical schema is defined in [warehouse_schema.sql](sql/warehouse_schema.sql).

> [!NOTE]
> **Team status (updated 28/11/2026).** This note tracks work in progress for the group. Remove it before delivery.
>
> **Professor's suggested improvements and who is doing them**
>
> | # | Suggestion | Owner | Status |
> | --- | --- | --- | --- |
> | 1 | Review the slides on the bridge table | Germán | Assigned |
> | 2 | Add the missing star schema for the required aggregation | Lucas | **Done, on `main`** (`f2051d3`) |
> | 3 | Enrich the dataset (directors, writers, cast, episodes) | Germán | In progress on branch `enriquecer-modelo`, not yet merged |
> | 4 | Remove the redundant TV-series fact table | Lucas | **Done, on `main`** (`f2051d3`) |
>
> **What changed in `f2051d3` (tasks 2 and 4)**
>
> - `fact_series_year_snapshot` is **removed**, together with its triggers. Each series is now stored once, in `fact_title_release`, with two new columns: `series_end_status` (`known` / `unknown` / `invalid`, NULL for non-series) and `end_year`. Queries 2 and 6, figure 2 and `series_counts_by_genres` evaluate intervals from these columns. On the same input files, queries 1–10 give **exactly the same results** as before the change; this was checked by running the old and the new pipeline side by side.
> - **New star `fact_catalog_year_snapshot`**: an aggregate periodic snapshot (year x title type x genre combination x audience, all title types). Its measures are `new_title_count` (additive flow) and `cumulative_title_count` (year-end stock, semi-additive: sum across categories within one year, never across years). It is the model's aggregate fact with a semi-additive measure, as the assignment requires. It has a new **query 16** and a new **figure 9**.
> - Schema `user_version` is now **5**; ETL snapshot semantics version is **3**. A warehouse built with older code is rejected: rebuild it with the commands in section 4.4.
> - Sections 1–4, the Mermaid diagram, `docs/Report_Guidelines.md` and the tests (now 28) are updated.
>
> **Status (29/11)**
>
> - `enriquecer-modelo` has been merged with `main`; the schema `user_version` is now **6** and the full pipeline has been run on the IMDb files downloaded on **27/11/2026** (basics, ratings, crew, names, episode and principals). The current analysis uses the 30/11/2026 download.
> - `docs/Data_Analysis.md`, `data/runtime_diagnostics.json` and the runtime figures of section 5.2 were regenerated with the 27/11 download. `media/dimensional_model.svg/.pdf` still need Graphviz (`python -m scripts.model_diagram`) to include the new tables.
> - Ask the professor whether the catalogue snapshot is the aggregation intended in suggestion 2. A similar year-end catalogue fact existed before `73866ba`.
>
> **Running the pipeline:** the full rebuild (ETL, load and queries) takes about 20 minutes. `scripts/paths.py` expects `data/raw/title.basics.tsv` to be a file. If decompression created a folder with that name, pass `--source data/raw/title.basics.tsv/title.basics.tsv`.

1. [Subject description. Assignment requirements.](#1-subject-description-assignment-requirements)
2. [Planning: dimensional bus matrix, dimensions and facts dictionary.](#2-planning-dimensional-bus-matrix-dimensions-and-facts-dictionary)
3. [Dimensional data model explained.](#3-dimensional-data-model-explained)
4. [Data sources selection. Extraction, transformation and loading.](#4-data-sources-selection-extraction-transformation-and-loading)
5. [Querying and data analysis.](#5-querying-and-data-analysis)
6. [Critical reflection about the advantages and shortcomings with respect to operational databases.](#6-critical-reflection-about-the-advantages-and-shortcomings-with-respect-to-operational-databases)
7. [Conclusion.](#7-conclusion)

## 1. Subject description. Assignment requirements.

### 1.1. Subject and analytical objectives

The subject is the catalogue of audiovisual titles represented in IMDb, including movies, television series, episodes and other title types. The project transforms title metadata and user-rating summaries into a dimensional warehouse for descriptive analysis.

Three analytical processes define the scope: counting titles by release/start year (including the start and end metadata of series), tracking the year-end catalogue stock in an aggregate periodic snapshot, and analysing the ratings available in a dated extract. The main questions are:

- How do release volume, catalogue stock, title types and genre representation vary over time?
- How do known runtimes and metadata completeness differ between categories?
- How many recorded series intervals cover each year, and how many already-started series have an unknown end year?
- What proportion of titles have ratings, and how do current ratings vary by type, release decade and genre?
- How does a minimum vote threshold affect comparisons and movie rankings?

These questions concern the titles present in the datasets, not all worldwide audiovisual production. The sources do not contain revenue, viewing figures, individual votes or dated broadcasting events. A vote count is not a count of viewers, and a missing series end year does not establish that a series is still airing.

All six datasets used in the current warehouse were downloaded from IMDb on **30 November 2026 (30/11/2026)**: `title.basics.tsv`, `title.ratings.tsv`, `title.crew.tsv`, `name.basics.tsv`, `title.episode.tsv` and `title.principals.tsv`. Eligible titles have a numeric start year between 1 and the configured cutoff, currently 2026. Section 4 explains source selection and exclusion rules.

### 1.2. Mapping to assignment requirements

| Requirement | Implementation and evidence |
| --- | --- |
| Subject approval | The professor approved the IMDb dimensional analysis topic. |
| More than 10,000 facts | `fact_title_release` contains **11,518,166** eligible title records. |
| At least one additive measure | Release `title_count`, `runtime_minutes` and `runtime_known_count` can be summed across disjoint title groups. |
| Aggregated facts or snapshots with a semi-additive measure | `fact_catalog_year_snapshot` is an aggregate periodic snapshot with **424,288** rows. Its `cumulative_title_count` (year-end stock) is additive across disjoint categories within a year, but not across years. |
| At least four dimensions, including time | All three facts share year, title type, audience, and individual genre through the bridge. |
| Dimensions shared by the analytical processes | The same conformed dimensions and genre membership bridge are reused across facts. |
| Additional ratings analysis | `fact_title_rating_snapshot` contains **1,737,766** rated-title observations with one row per eligible rated title in the current snapshot. |
| Enrichment with IMDb data (professor feedback) | `dim_person` (**3,747,742** people), `bridge_title_person` (**44,730,443** director, writer and top-five actor credits) and `title_episode` (**8,780,642** episode-to-series links, with season and episode numbers where available). |

The model contains three fact tables. The genre bridge, the title-person bridge, `title_episode` and `warehouse_metadata` support relationships and provenance respectively; neither is an additional fact table.

## 2. Planning: dimensional bus matrix, dimensions and facts dictionary

### 2.1. Dimensional bus matrix

| Process / fact table | Year role | Title type | Adult flag | Genre |
| --- | --- | --- | --- | --- |
| `fact_title_release` | Release/start | X | X | Via bridge |
| `fact_catalog_year_snapshot` | Reference year (year-end) | X | X | Via bridge |
| `fact_title_rating_snapshot` | Release/start | X | X | Via bridge |

All three fact tables use conformed category dimensions. A year key has a different analytical role in the catalogue snapshot (the reference year-end). The same genre bridge supports all three processes. Series interval questions are answered from the release fact, which carries each series' end metadata, so no separate series fact duplicates the title population.

### 2.2. Dimensions dictionary

| Table / grain | Keys and attributes | Interpretation |
| --- | --- | --- |
| `dim_year`: one calendar year | PK `year_key`; `year`, `decade`, `century`, `snapshot_date` | Continuous years from first eligible title through cutoff. `snapshot_date` is a conventional 31 December label, not an observed state on that day. |
| `dim_title_type`: one source type | PK `title_type_key`; `title_type` | Movies, episodes, series and other types are kept distinct. |
| `dim_genre`: one individual genre | PK `genre_key`; `genre` | Supports membership searches including mixed combinations. |
| `bridge_genre`: group x genre | Join key `genre_group_id`, FK `genre_key`, `weight` | The pair (`genre_group_id`, `genre_key`) is unique. Each genre receives an equal share of its group. |
| `dim_person`: one person credited on an eligible title | PK `person_key` (numeric part of the IMDb `nconst`); `nconst`, `person_name`, `birth_year` (NULL when unknown) | Directors, writers and top-five billed actors. Birth year is missing for most people and is never estimated. |
| `bridge_title_person`: title x person x role | Composite PK `title_id`, `person_key`, `role`; FKs to the release fact and `dim_person`; `billing_order` | `role` is `director`, `writer` or `actor`. `billing_order` (1 = first billed) is set only for actors. It is a many-to-many relationship table, not a fact table. |
| `dim_audience`: one adult-flag category | PK `audience_key`; `audience` | `Not adult-flagged`, `Adult-flagged`, `Unknown`; not an age certification. |

`title_episode` (one row per episode) stores the parent series, `season_number` and `episode_number` of episodes that are release facts; both numbers are NULL when IMDb does not provide them. It is a relationship attribute table over `fact_title_release`, not an additional fact.

Category surrogate keys are integers assigned by ETL. Year is a natural integer key. Decade and century are alternative rollups, not a strict hierarchy (the 2000 decade crosses a century boundary). Names and dates use TEXT; counts use INTEGER; ratings use REAL in SQLite STRICT tables.

### 2.3. Facts dictionary

**`fact_title_release`** has one row per eligible title, keyed by `title_id` (IMDb `tconst`, a degenerate identifier). It retains `primary_title`, FKs to year, type and audience, and the genre group ID. Measures:

- `title_count = 1`: additive across disjoint title groups.
- `runtime_minutes`: positive known duration, or zero as an additive placeholder.
- `runtime_known_count`: 1 for positive known duration, otherwise 0.
- Mean known runtime = `SUM(runtime_minutes) / SUM(runtime_known_count)`; missing durations are excluded from the denominator.

Two non-additive attributes describe series ends (`tvSeries` and `tvMiniSeries` only; both NULL for other types):

- `series_end_status`: `known` (valid end year), `unknown` (missing end) or `invalid` (malformed end, or end before start).
- `end_year`: the source end year, set only when the status is `known`. It is a plain attribute rather than a role-playing FK to `dim_year`, because recorded ends may lie after the cutoff year (for example 2028) and therefore outside the year dimension.

Annual series interval measures are evaluated in queries from these attributes. A known interval covers a reference year when `year_key <= year <= end_year`; an unknown end only says the series had started by that year. The two counts are never added into an airing total, and summing them over years counts reporting-year memberships, not distinct series. Missing end year does **not** establish ongoing broadcasting.

**`fact_catalog_year_snapshot`** is an aggregate periodic snapshot with one row per reference year x type x genre combination x audience, with those four keys as its composite PK. Every title type contributes. Once a category has its first title, it has a row in every later year through the cutoff, so the stock is available for any year. Measures:

- `new_title_count`: eligible titles whose start year is the reference year (a flow). **Additive** across categories and across years.
- `cumulative_title_count`: eligible titles with a start year up to the reference year (the year-end stock). **Semi-additive**: additive across disjoint categories within one year, never across years, since a title remains in every later stock.

The stock is reconstructed from current metadata: it describes the titles of this extract by start year, not what IMDb listed at each past year-end.

**`fact_title_rating_snapshot`** has one row per eligible rated title in the current snapshot, with PK `title_id`. It references the release/start year, type and audience dimensions and carries the genre group ID. Each refresh replaces the snapshot rather than appending observations. It carries:

| Measure | Meaning | Aggregation |
| --- | --- | --- |
| `average_rating` | IMDb weighted rating, between 1 and 10 | Non-additive. `AVG` gives an equal-title mean among rated titles, not an average of individual votes. |
| `num_votes` | Accumulated votes for the title in the current extract | Additive across distinct titles in the current snapshot. Counts votes, not unique users. |
| `rated_title_count = 1` | Presence of an eligible rated title | Additive across distinct titles in the current snapshot. |

### 2.4. Keys, physical types and measure classification

The dictionaries describe the implemented [SQL schema](sql/warehouse_schema.sql). All dimension keys and count measures are `INTEGER`, descriptive attributes and ISO dates are `TEXT`, and `average_rating` is `REAL`. PK means primary key; FK means foreign key.

| Fact | Primary key | Direct foreign keys | Additional attributes |
| --- | --- | --- | --- |
| `fact_title_release` | `title_id` (TEXT) | `year_key`, `title_type_key`, `genre_group_id`, `audience_key` | `primary_title`, `series_end_status` (TEXT); `end_year` (INTEGER) |
| `fact_catalog_year_snapshot` | All four category keys together | `year_key`, `title_type_key`, `genre_group_id`, `audience_key` | None |
| `fact_title_rating_snapshot` | `title_id` (TEXT) | `year_key`, `title_type_key`, `genre_group_id`, `audience_key` | None |

All three facts join directly to `bridge_genre` on `genre_group_id`. The bridge references `dim_genre` on `genre_key`. SQLite validates the group links during warehouse loading because the bridge can contain multiple rows per group ID. The ratings file SHA-256 and download date are stored in `ratings_provenance` in the ETL validation report, also embedded in `warehouse_metadata.source_report_json`. This load-level provenance is separate from the release/start year and is not a dimension.

| Measure | Physical type | Classification | Correct use |
| --- | --- | --- | --- |
| `title_count` | INTEGER | Additive | Count titles in disjoint release groups. |
| `runtime_minutes` | INTEGER | Additive | Sum known durations. |
| `runtime_known_count` | INTEGER | Additive | Denominator for the mean known runtime. |
| `new_title_count` | INTEGER | Additive | Sum new titles across categories and years. |
| `cumulative_title_count` | INTEGER | Semi-additive | Sum disjoint categories within one reference year; never sum over years. |
| `average_rating` | REAL | Non-additive | Calculate an explicitly labelled equal-title mean within one extract. |
| `num_votes` | INTEGER | Additive within the current snapshot | Sum votes across distinct titles and disjoint category groups. |
| `rated_title_count` | INTEGER | Additive within the current snapshot | Count rated titles in disjoint groups. |

## 3. Dimensional data model (explained)

### 3.1. Structure and relationships

The model is a fact constellation: three fact tables share conformed dimensions. One release is a title-level record, one catalogue snapshot row aggregates a year-end and category combination, and one current rating record describes an eligible rated title. Releases and current ratings both have title-level grain, but represent different processes and populations: unrated titles still belong to releases. Keeping ratings separate makes that optional coverage explicit. Joining the aggregate catalogue rows directly to title-level facts would multiply measures unless they are first aggregated to compatible grains.

Missing ratings produce no rating fact and never become zero. Release facts remain available for coverage denominators. The rating PK guarantees at most one current rating per title, so rating queries join directly to releases by `title_id`. The ETL reconciles the shared identifier and all category keys; fact-to-fact SQL joins are restricted to this controlled grain. Catalogue/release comparisons aggregate each table to the same grain before drill-across.

The rating fact does not have an FK to another fact table: shared dimensions describe the process, while the title identifier supports cross-process reconciliation. Load validation rejects orphan rating titles and inconsistent dimension keys.

```mermaid
erDiagram
    direction LR
    dim_year {
        INTEGER year_key PK
        INTEGER year UK
        INTEGER decade
        INTEGER century
        TEXT snapshot_date
    }
    dim_title_type {
        INTEGER title_type_key PK
        TEXT title_type UK
    }
    dim_audience {
        INTEGER audience_key PK
        TEXT audience UK
    }
    dim_genre {
        INTEGER genre_key PK
        TEXT genre UK
    }
    bridge_genre {
        INTEGER genre_group_id "Join key"
        INTEGER genre_key FK
        REAL weight
    }
    fact_title_release {
        TEXT title_id PK
        TEXT primary_title
        INTEGER year_key FK
        INTEGER title_type_key FK
        INTEGER genre_group_id
        INTEGER audience_key FK
        INTEGER title_count
        INTEGER runtime_minutes
        INTEGER runtime_known_count
        TEXT series_end_status
        INTEGER end_year
    }
    fact_catalog_year_snapshot {
        INTEGER year_key PK, FK
        INTEGER title_type_key PK, FK
        INTEGER genre_group_id PK
        INTEGER audience_key PK, FK
        INTEGER new_title_count
        INTEGER cumulative_title_count
    }
    fact_title_rating_snapshot {
        TEXT title_id PK
        INTEGER year_key FK
        INTEGER title_type_key FK
        INTEGER genre_group_id
        INTEGER audience_key FK
        REAL average_rating
        INTEGER num_votes
        INTEGER rated_title_count
    }
    dim_person {
        INTEGER person_key PK
        TEXT nconst UK
        TEXT person_name
        INTEGER birth_year
    }
    bridge_title_person {
        TEXT title_id PK, FK
        INTEGER person_key PK, FK
        TEXT role PK
        INTEGER billing_order
    }
    title_episode {
        TEXT title_id PK, FK
        TEXT parent_series_id FK
        INTEGER season_number
        INTEGER episode_number
    }
    bridge_genre }o..|| dim_genre : "genre_key"
    fact_title_release }o..|| dim_year : "year_key"
    fact_title_release }o..|| dim_title_type : "title_type_key"
    fact_title_release }o..|{ bridge_genre : "genre_group_id"
    fact_title_release }o..|| dim_audience : "audience_key"
    fact_catalog_year_snapshot }o--|| dim_year : "year_key"
    fact_catalog_year_snapshot }o--|| dim_title_type : "title_type_key"
    fact_catalog_year_snapshot }o..|{ bridge_genre : "genre_group_id"
    fact_catalog_year_snapshot }o--|| dim_audience : "audience_key"
    fact_title_rating_snapshot }o..|| dim_year : "year_key"
    fact_title_rating_snapshot }o..|| dim_title_type : "title_type_key"
    fact_title_rating_snapshot }o..|{ bridge_genre : "genre_group_id"
    fact_title_rating_snapshot }o..|| dim_audience : "audience_key"
    bridge_title_person }o--|| fact_title_release : "title_id"
    bridge_title_person }o--|| dim_person : "person_key"
    title_episode }o--|| fact_title_release : "title_id"
    title_episode }o..|| fact_title_release : "parent_series_id"
```

**Diagram notation.** `PK` marks a primary-key column, `FK` a foreign key and `UK` a unique attribute. All four `PK, FK` columns of `fact_catalog_year_snapshot` together form its composite PK; the two bridge columns likewise form one composite PK. Each fact or bridge row references **exactly one** parent dimension member; a dimension member may be referenced by **zero or many** rows (`1 : 0..N`). Solid relationships identify children through a parent key; dashed relationships use FKs outside the child's PK. These cardinalities describe the physical schema.

There is no physical FK between the release and rating facts. Their optional one-rating-per-title correspondence is checked during loading, as explained above. `warehouse_metadata` is omitted because it is provenance, not a dimensional entity.

For the report, download the [vector diagram (SVG)](media/dimensional_model.svg) or [printable diagram (PDF)](media/dimensional_model.pdf). The [Mermaid source](docs/dimensional_model.mmd) and embedded diagram are generated from the actual SQL schema with `python -m scripts.model_diagram`; Graphviz is optional for SVG/PDF export.


### 3.2. Design decisions

**Conformed dimensions.** Using the same category keys and labels allows comparisons between processes without redefining title types, genres or adult flags. The year dimension is shared, but its role must be stated: a release/start year in releases and ratings, and a reference year-end in the catalogue snapshot.

**Title identity.** `title_id` retains IMDb's `tconst` as a degenerate identifier. There is no separate `dim_title` in this implementation. `primary_title` is retained in the release fact for readable search and ranking results. Ratings use the shared identifier to retrieve the title name with at most one current rating per title.

**Multiple genres.** Each title references one normalized genre combination. A bridge connects that combination to individual genres, so a Comedy search includes Comedy,Romance. The bridge stores one row per distinct genre in each combination. Its weight is 1 divided by the number of genres in the group. A group with three genres stores 1/3 per genre, which displays as 0.33 at two decimal places. For allocated counts, use `SUM(f.title_count * b.weight)` after joining the release fact to the bridge. Membership counts still count a title once in each matching genre.

**Missing information.** Unknown genre combinations and adult flags have explicit labels when encountered. Missing ratings create no rating fact and are not replaced with zero. For runtime, the zero placeholder is paired with a known-value indicator, so it does not enter the mean as a real zero-minute duration.

**Temporal scope.** A year dimension matches the granularity of the title source; month and day of release are not invented. The ratings download date and source hash are load-level metadata. Because the warehouse stores only the current ratings snapshot, an extraction dimension and a per-row extraction key are unnecessary. The `snapshot` name describes the current state; it does not imply retained periodic history. A future historical model would need a dated observation key and a different primary key before appending ratings for the same title.

**People and roles (many-to-many).** A title has several directors, writers and actors, and a person works on many titles, so the relationship is held in `bridge_title_person` with the role in its key. A person who directs and writes the same title has two rows. Counts through this bridge overlap (a title with two directors counts once for each), so they are never added into a distinct-title total. The person key is the numeric part of IMDb's `nconst`, so it does not depend on file reading order. Only the first five billed actors are loaded (`cast_billing_limit = 5`) to bound the size of the bridge.

**Seasons and episodes.** `title_episode` keeps the series, season and episode number of episodes without changing the grain of the release fact. Episodes whose series is not an eligible release fact are excluded and counted in the ETL report.

### 3.3. Series end metadata and the catalogue snapshot

**Why there is no separate series fact.** An earlier version stored a `fact_series_year_snapshot` with annual counts of series intervals. Its rows were derived only from series that are already release facts, so the same titles were represented twice and had to be reconciled. The model now keeps each series once, in `fact_title_release`, with its `series_end_status` and `end_year`. The interval questions are answered by evaluating those attributes for a reference year.

For a valid known interval, a series contributes from its start year through its end year, inclusive. For an unknown end, it contributes to the separate already-started/unknown-end count from its start year onwards. For example, a series starting in 2018 and ending in 2020 is a known interval in 2018, 2019 and 2020. A series starting in 2019 with no end year counts as started with unknown end from 2019 through 2026. This expresses missing metadata, not evidence of continued broadcasting. Invalid ends remain releases but enter neither interval count.

**Catalogue snapshot.** The ETL counts new titles per start year and category, then takes a running sum from the first year through the cutoff to obtain each year-end stock. Every category that has started keeps a row in later years even without new titles, so a stock never has to be inferred from a missing row. The ETL and the loader both check that flows sum to the release population, that stocks at the cutoff equal it, and that each stock equals the previous year's stock plus that year's flow.

These annual rows reconstruct the catalogue from the current extract. They are not observations of what IMDb knew at each historical year-end, and summing stocks over years would count the same titles repeatedly.

### 3.4. Physical implementation and validation

The persistent SQLite schema uses `STRICT` tables, PKs, FKs and CHECK constraints. CHECK constraints tie `end_year` to a `known` status, and triggers allow series end metadata only on `tvSeries` and `tvMiniSeries` releases. Indexes support filtering releases by type/year, genre combination and series end status, the catalogue snapshot by genre combination, and reverse genre membership lookups. Constraints and load-time reconciliation establish structural consistency; they do not prove the factual accuracy of source metadata.

`warehouse_metadata` stores the ETL provenance and validation results. Schema version 7 introduces the direct fact-to-bridge genre relationships and the genre allocation weights. These physical choices support the implementation but do not change the grain or meaning of the facts.

## 4. Data sources selection. Extraction, transformation and loading.

### 4.1. Sources and selection rationale

| Source | Relevant fields | Analytical role |
| --- | --- | --- |
| `title.basics.tsv` | `tconst`, `titleType`, `primaryTitle`, `originalTitle`, `isAdult`, `startYear`, `endYear`, `runtimeMinutes`, `genres` | Title population, release facts, categories and series intervals. |
| `title.ratings.tsv` | `tconst`, `averageRating`, `numVotes` | Ratings and accumulated vote counts for a subset of titles. |
| `title.crew.tsv` | `tconst`, `directors`, `writers` | Director and writer credits. |
| `name.basics.tsv` | `nconst`, `primaryName`, `birthYear` (others unused) | Person name and birth year. |
| `title.principals.tsv` | `tconst`, `ordering`, `nconst`, `category` | Billing order of actors and actresses (first five kept). |
| `title.episode.tsv` | `tconst`, `parentTconst`, `seasonNumber`, `episodeNumber` | Series, season and episode of each episode. |

The datasets were downloaded manually from **IMDb on 30/11/2026** and decompressed into `data/raw/` (IMDb only serves its current version, so an earlier 12/11 download of basics and ratings was replaced by the final one):

- [IMDb dataset documentation](https://data.imdb.com/non-commercial-datasets/).
- [title.basics.tsv.gz](https://datasets.imdbws.com/title.basics.tsv.gz).
- [title.ratings.tsv.gz](https://datasets.imdbws.com/title.ratings.tsv.gz).
- [title.crew.tsv.gz](https://datasets.imdbws.com/title.crew.tsv.gz), [name.basics.tsv.gz](https://datasets.imdbws.com/name.basics.tsv.gz), [title.principals.tsv.gz](https://datasets.imdbws.com/title.principals.tsv.gz) and [title.episode.tsv.gz](https://datasets.imdbws.com/title.episode.tsv.gz).
- [IMDb usage conditions](https://help.imdb.com/article/imdb/general-information/can-i-use-imdb-data-in-my-software/G5JTRESSHJBBHTGX): personal/non-commercial use subject to the stated restrictions, not unrestricted redistribution rights.

Information courtesy of IMDb (https://www.imdb.com). Used with permission.

These sources provide a common title identifier, temporal attributes, descriptive categories and sufficient volume for dimensional analysis. Country of origin is not part of IMDb's public datasets (`title.akas` only has a weak region proxy), so the enrichment uses directors, writers, birth year, cast, seasons and episodes instead. Ratings extend the analytical questions without excluding unrated titles from the release population. The download date records acquisition, not the timestamp of the last vote or a guarantee that the files were published simultaneously. SHA-256 hashes and byte sizes identify the exact inputs in [validation_report.json](data/refined/validation_report.json).

The previous professor-provided `data/raw/data.tsv` is retained as a reference. The 12/11 basics file contained 12,953,566 titles versus 7,697,093 in the previous source. A full identifier comparison found 7,514,596 common titles, 5,438,970 only in the new extract and 182,497 only in the previous one. Among common titles, 2,064,624 changed, and missing runtimes were filled for 1,118,073 titles. (These comparison counts were computed on the 12/11 download.) The newer source therefore expands coverage and updates metadata, but is not simply the old file with additional rows and does not improve every record.

### 4.2. Extraction, transformation and loading workflow

The implementation is in [refine_dataset.py](scripts/refine_dataset.py), [ratings_etl.py](scripts/ratings_etl.py) and [build_warehouse.py](scripts/build_warehouse.py).

1. **Acquisition:** datasets downloaded from IMDb on **30/11/2026** and decompressed into `data/raw/` (`title.basics`, `title.ratings`, `title.crew`, `name.basics`, `title.episode`, `title.principals`). No scraping is used.
2. **Extraction:** read UTF-8 TSV with literal tabs and no CSV quote interpretation. Check mandatory columns and malformed records. Preserve source hashes, sizes, URLs and download date.
3. **Title transformation:** retain numeric start years from 1 through cutoff (default 2026). Count missing, malformed and out-of-range years separately. Preserve all eligible types. Normalize genre combinations and adult flags; distinguish missing and invalid/nonpositive runtimes.
4. **Series and catalogue transformation:** classify each series end as known, unknown or invalid and store it on the release; ends after the cutoff are kept. Count new titles per start year and category and accumulate them into the year-end catalogue stock through the cutoff.
5. **Rating transformation:** validate unique `tconst`, finite ratings between 1 and 10 and positive integer votes; reject invalid input. Join to eligible releases and copy conformed keys. Report unmatched ratings (absent or excluded titles) separately. Emit the rating fact CSV with one row per title and keep download date, URL, hash and byte size in the validation report. No rating is imputed.
6. **Credits and episodes:** `crew_etl.py` keeps credits of eligible titles from `title.crew` (directors, writers) and `title.principals` (actors and actresses with billing order 1 to 5), drops duplicate credits, and writes `dim_person` for the people who are needed, taking name and birth year from `name.basics`. People without a name record are dropped and their credits counted. `episode_etl.py` keeps episodes whose series is also an eligible release. Large files are read in streaming passes with bitmap identifier sets, so memory stays low.
7. **Publication:** write to a staging directory and roll back ordinary publication failures. Failed rating validation also leaves previously published outputs intact.
8. **Loading:** create a temporary SQLite database with PKs, FKs, STRICT types and CHECK constraints; load dimensions, all three facts, `dim_person`, `bridge_title_person` and `title_episode` (the last three only when their sources were used); create indexes; validate integrity, row counts, measures, genre memberships, series end metadata, catalogue flows and stocks, rating/release alignment and credit role counts. Publish by atomic replacement only after successful validation.

`warehouse_metadata` stores build time, ETL report and validation results. It is operational metadata, not a dimensional fact table. Schema version **7** requires the weighted genre bridge. Snapshot semantics are version 3 (catalogue snapshot; series end metadata on the release fact).

Refreshes rebuild the complete warehouse. The rating PK enforces one row per title; the current snapshot is replaced on refresh and historical ratings are not retained. Changes to category metadata are not tracked as slowly changing dimensions. Missing dates and future years are reported rather than invented. 2026 is incomplete at acquisition, and records in that year need not have been released by 30 November.

### 4.3. Data-quality controls and current load results

| Control / result | Records |
| --- | ---: |
| Source title records | 13,014,930 |
| Eligible release facts | 11,518,166 |
| Excluded titles with missing start year | 1,489,264 |
| Excluded titles with malformed start year | 0 |
| Excluded titles with numeric year outside cutoff | 7,500 |
| Eligible titles with positive known runtime | 4,662,462 |
| Eligible titles with missing runtime | 6,855,700 |
| Eligible titles with invalid/nonpositive runtime | 4 |
| Eligible titles with unknown genres | 464,308 |
| Eligible titles with unknown adult flag | 0 |
| Eligible series | 353,155 |
| Series with a known end year | 165,285 |
| Series with an unknown end year | 187,870 |
| Series with an invalid end year | 0 |
| Catalogue snapshot rows | 424,288 |
| Source ratings | 1,738,037 |
| Eligible rating facts | 1,737,766 |
| Ratings without an eligible title match | 271 |
| People in `dim_person` | 3,747,742 |
| People without a name record (dropped) | 70 |
| People without known birth year | 3,341,490 |
| Credits without a person record (dropped) | 2,626 |
| Total title-person credits | 44,730,443 |
| Bridge rows: directors / writers / actors | 8,470,077 / 13,223,189 / 23,037,177 |
| Source `title.principals` rows | 103,079,573 |
| Principals rows of other categories / beyond billing limit 5 | 60,287,092 / 16,049,677 |
| Duplicate cast credits ignored | 666,614 |
| Episode rows loaded (series with episodes) | 8,780,642 (236,705) |
| Episodes without eligible title / parent | 1,296,749 / 876 |
| Episodes with unknown season and number | 2,121,470 |

The counts reconcile: source titles equal eligible titles plus exclusions, and source ratings equal integrated ratings plus unmatched ratings. The latter include absent titles or titles excluded by year rules; the current aggregate does not distinguish the two causes. Missing runtime is recorded separately from invalid or nonpositive runtime, even though both are omitted from runtime means.

The loaded year dimension spans 1874 to 2026. There are 11 title types, 2,363 genre combinations, 29 individual genre members, 2 audience members observed in eligible titles, 6,686 genre memberships. The current ratings source is identified in load metadata rather than in an extra dimension. `Unknown` audience is supported by the model but was not needed in this load.

The implementation was validated with 49 tests covering transformation rules, series end metadata, catalogue stocks, credits, episodes, storage constraints, duplicate/invalid ratings, matching and coverage denominators, overlapping genres and failure recovery. The full warehouse load also passed integrity, foreign-key and control-total checks. These checks validate implementation consistency rather than certify the external source as complete.

### 4.4. Reproduction commands and project organisation

Python 3.11+ and SQLite 3.37+ are required. Matplotlib is needed for figures (`python -m pip install matplotlib`); the remaining pipeline uses the standard library.

```powershell
python -m scripts.refine_dataset --cutoff-year 2026 --download-date 2026-11-30
python -m scripts.build_warehouse
python -m scripts.run_queries
python -m scripts.runtime_diagnostics
python -m scripts.analysis_report
python -m scripts.model_diagram
python -m unittest discover -s tests
```

Alternative paths: ETL accepts `--source`, `--ratings-source`, and `--output`; loading accepts `--source` and `--database`; queries accept `--database`. Set `--download-date` accurately when loading a later download. Use `--no-plots` to export query results without Matplotlib. `python -m scripts.build_warehouse --verify` checks the existing database without rebuilding.

```powershell
python -m scripts.run_queries --genre Comedy --genre Romance --snapshot-year 2025
```

The genre-search command uses OR membership with `EXISTS`, so a title matching both genres is counted once. Querying the warehouse does not rerun ETL or recreate the database.

| Location | Purpose |
| --- | --- |
| `data/raw/` | Original and updated sources |
| `data/refined/` | Intermediate dimension/fact CSVs and validation report |
| `data/warehouse/warehouse.db` | Persistent queryable database |
| `sql/warehouse_schema.sql` | Enforced physical model |
| `scripts/` | ETL, loading, queries and report generation |
| `data/analysis_results.json` | Full results of all ten analytical queries |
| `data/runtime_diagnostics.json` | Runtime distributions, sensitivity results and source tracing |
| `docs/dimensional_model.mmd` | ER diagram source generated from the physical schema |
| `docs/Data_Analysis.md` | Reproducible results and interpretation |
| `media/` | Nine analytical figures and SVG/PDF model diagrams |
| `tests/` | Transformation, storage, queries and failure recovery tests |

## 5. Querying and data analysis

### 5.1. Querying approach

The queries run against the existing persistent warehouse. The SQL is maintained in [run_queries.py](scripts/run_queries.py) and [rating_queries.py](scripts/rating_queries.py). All result sets are available in [analysis_results.json](data/analysis_results.json); complete tables and additional interpretation are in [Data_Analysis.md](docs/Data_Analysis.md). The following subsections include the main measured findings directly in this report base.

Additive measures use sums over disjoint groups. Runtime means divide total known duration by the number of known durations. Series interval measures are evaluated per reference year from the release fact's end metadata. Catalogue stocks are summed across categories within one year only. Rating queries use the current snapshot, with one row per rated title, and preserve unrated releases when calculating coverage. Individual-genre analyses use the bridge and explicitly treat genre groups as overlapping.

### 5.2. Query 1: release volume and average known runtime

| Release decade | Movies | Movies with known runtime | Runtime coverage | Mean known runtime (minutes) |
| --- | ---: | ---: | ---: | ---: |
| 1980s | 44,572 | 33,346 | 74.8% | 92.0 |
| 1990s | 46,376 | 34,040 | 73.4% | 92.4 |
| 2000s | 79,347 | 64,615 | 81.4% | 89.5 |
| 2010s | 170,113 | 138,013 | 81.1% | 89.5 |
| 2020s, incomplete | 139,793 | 105,806 | 75.7% | 91.8 |

Recorded movie volume rises substantially between the 1980s and 2010s, while the mean known duration stays near 90 minutes. This describes the extract and does not by itself establish worldwide production growth. Runtime coverage varies, and the 2020s cannot be treated as a completed decade.

#### Investigation of the series-runtime anomaly

Supplement to Query 1, restricted to `tvSeries`. Missing/invalid runtimes are excluded from all duration statistics and reported through coverage. Percentiles use linear interpolation at `(n - 1) * p`. No source values or warehouse facts are changed.

| Start decade | Eligible series | Known runtimes | Coverage | Mean (min) | Median (min) | P95 | P99 | Maximum |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1980s | 12,511 | 6,753 | 53.98% | 50.07 | 30.00 | 120.00 | 332.88 | 4,800 |
| 1990s | 22,304 | 11,096 | 49.75% | 50.17 | 30.00 | 120.00 | 252.15 | 8,400 |
| 2000s | 47,227 | 22,752 | 48.18% | 213.10 | 30.00 | 120.00 | 308.94 | 3,692,080 |
| 2010s | 105,331 | 36,478 | 34.63% | 41.73 | 30.00 | 100.00 | 210.00 | 6,834 |
| 2020s | 74,471 | 21,780 | 29.25% | 93.13 | 35.00 | 120.00 | 269.21 | 1,000,000 |

The largest recorded value is **The Angry Grandpa Show** (`tt7493646`, start year 2007): **3,692,080 minutes**. This one record accounts for **76.15%** of the 2000s known-runtime sum. Removing only this largest observation for comparison reduces the mean from **213.10 to 50.82 minutes**. The median is **30 minutes**.

The top ten values were checked against `title.basics.tsv`; their type, start year and runtime match the warehouse. The extreme value therefore originates in the source, rather than the ETL conversion. This check does not establish whether the source value is erroneous, cumulative, or uses another interpretation of series duration. It is not justified to label it a normal episode length or silently replace it.

| 2000s sensitivity scenario | Observations removed | Share removed | Mean remaining (min) |
| --- | ---: | ---: | ---: |
| Keep runtimes <= 120 min | 877 | 3.85% | 40.35 |
| Keep runtimes <= 240 min | 292 | 1.28% | 43.98 |
| Keep runtimes <= 1,440 min | 15 | 0.07% | 49.41 |

The 120, 240 and 1,440 minute limits are illustrative sensitivity thresholds (two hours, four hours and one day), not validated definitions of a correct series runtime. Their differing results show why an arbitrary cutoff cannot be presented as a correction. For comparisons, report median, upper percentiles, coverage and the unmodified mean together.

| Title ID | Series | Start year | Source and warehouse runtime (min) |
| --- | --- | ---: | ---: |
| tt7493646 | The Angry Grandpa Show | 2007 | 3,692,080 |
| tt13281484 | P3aksjonen | 2009 | 6,000 |
| tt0804414 | Desire | 2006 | 3,900 |
| tt37300532 | Historias de fuego | 2007 | 2,610 |
| tt3675380 | Ariel Mothers aka Ariel Maa | 2000 | 2,288 |

Reproduce with `python -m scripts.runtime_diagnostics`. The complete statistics and original source records for the ten largest values are stored in `data/runtime_diagnostics.json`.


The revised figure displays the full, unmodified mean without clipping the 2000s peak. A second panel compares the median with the mean after excluding only the largest value in each decade. The panels show different summaries of the same known-runtime population.

![Mean, median and runtime sensitivity by decade](media/1_runtime_evolution.png)

### 5.3. Query 2: new series, known intervals and unknown ends

| Reference year | New series | Known intervals covering year | Started series with unknown end |
| --- | ---: | ---: | ---: |
| 2000 | 3,640 | 6,420 | 25,876 |
| 2010 | 8,144 | 9,512 | 56,716 |
| 2020 | 17,495 | 14,035 | 137,088 |
| 2026, incomplete | 11,851 | 5,419 | 187,870 |

The three columns answer different questions: a release flow, coverage by recorded intervals and a cumulative count of missing end metadata. The large unknown-end count makes an inferred airing total unjustified. The lower known-interval count for 2026 cannot establish a decline in broadcasting: unknown ends and the incomplete reference year constrain interpretation.

All three columns now come from the release fact: new series by start year, and the two interval measures from `series_end_status` and `end_year`. For the same input files, the results are identical to those of the former series snapshot.

![New series and interval metadata](media/2_series_releases_vs_intervals.png)

### 5.4. Query 3: adult-flagged titles by decade and format

In the 1990s, 18,676 of 20,442 adult-flagged titles have source type `video`. In the 2010s, `tvEpisode` accounts for 156,781 of 197,137 titles. In the incomplete 2020s, episodes account for 90,975 of 105,637 titles, or 86.1%.

These results show a change in the composition of recorded title types. They do not measure audience demand, revenue or distribution-channel migration. Query aliases such as `theatrical_movie` and `home_video` refer to the source categories `movie` and `video`; they are not independently verified release channels. The annual chart stops at 2025 to exclude incomplete 2026. Five 2D panels use the same 0-100% scale, so each source type can be compared without perspective or occlusion. A sixth panel shows the annual denominator. Each percentage uses all adult-flagged titles in that year; years with fewer than 25 titles are omitted and any gaps are retained.

![Adult-flagged release mix](media/3_adult_evolution_by_decade.png)

### 5.5. Query 4: runtime completeness

Among categories with more than 10,000 eligible titles, the proportion without a positive known runtime is 99.01% for video games, 66.70% for television episodes, 60.37% for television series and 25.38% for movies. The query's missing-runtime count includes invalid/nonpositive values; ETL reports those separately.

The same measure is not equally documented or equally meaningful across formats. Runtime-based conclusions must therefore report the known-value denominator. Replacing missing durations with zero in the mean would systematically understate duration.

![Runtime missingness by type](media/4_missing_runtime_pct.png)

### 5.6. Query 5: individual genres versus exact combinations

Drama appears in 242,502 movies, but only 117,628 of them have Drama as their sole genre (48.5%). Comedy appears in 110,423 movies, of which 42,630 have Comedy alone (38.6%). For Romance, the standalone share is only 14.6%.

This demonstrates why an exact-combination filter is insufficient for an individual-genre question. The bridge recovers mixed-genre titles. The resulting genre groups overlap and cannot be summed into a distinct movie total.

![Genre membership versus exact combination](media/5_genre_membership_vs_exact.png)

### 5.7. Query 6: series intervals by individual genre

Comedy has 2,442 known series intervals covering 2010 and 3,331 covering 2020. Drama rises from 1,721 to 3,229 over those reference years. However, the separate 2020 unknown-end counts are 29,877 for Comedy and 16,639 for Drama.

The query demonstrates reuse of the same genre bridge on the series end metadata of the release fact. The differences describe interval metadata; they do not prove changes in annual broadcasting activity. Each series may also contribute to several genre groups.

![Known series intervals by genre](media/6_series_by_genre.png)

### 5.8. Query 7: rating coverage and mean by title type

Overall, **1,737,766 of 11,518,166 eligible titles have a rating (15.09%)**. The remaining 9,780,400 titles remain in release analyses. Coverage differs substantially by type:

| Type | Eligible titles | Rated titles | Coverage | Mean title rating |
| --- | ---: | ---: | ---: | ---: |
| Movie | 647,266 | 352,381 | 54.44% | 6.14 |
| TV series | 283,291 | 115,874 | 40.90% | 6.77 |
| TV miniseries | 69,683 | 26,744 | 38.38% | 7.09 |
| Short | 1,126,397 | 186,316 | 16.54% | 6.78 |
| TV episode | 8,775,619 | 899,399 | 10.25% | 7.42 |

Episodes dominate the title population but have relatively low rating coverage, helping explain the low overall percentage. Their higher mean rating describes only the rated subset; it does not demonstrate that episodes are intrinsically better than movies. The query also reports accumulated votes, which count votes rather than unique users or viewers.

![Rating coverage by type](media/7_rating_coverage.png)

### 5.9. Query 8: ratings by release decade and vote threshold

| Movie release decade | Rated movies | Mean of all rated movies | Movies with at least 1,000 votes | Mean with threshold |
| --- | ---: | ---: | ---: | ---: |
| 1960s | 18,000 | 6.02 | 2,048 | 6.60 |
| 2000s | 48,564 | 6.20 | 8,495 | 6.20 |
| 2010s | 95,823 | 6.22 | 14,568 | 6.07 |
| 2020s, incomplete | 72,780 | 6.27 | 10,218 | 6.10 |

The vote threshold raises the mean for the 1960s but lowers it for the 2010s and 2020s. Its effect is therefore not uniform: it changes the population selected for analysis. These are ratings in the 2026 extract grouped by release decade, not ratings observed in each historical decade. Older titles have had more time to accumulate votes.

![Current movie ratings by release decade](media/8_movie_ratings_by_decade.png)

### 5.10. Query 9: ratings by individual genre

| Genre | Rated movies | Rating coverage | Mean title rating | Mean with at least 1,000 votes |
| --- | ---: | ---: | ---: | ---: |
| Drama | 159,341 | 65.71% | 6.19 | 6.49 |
| Documentary | 58,201 | 40.94% | 7.17 | 7.19 |
| Comedy | 84,224 | 76.27% | 5.88 | 6.15 |
| Horror | 27,496 | 79.40% | 4.96 | 5.25 |

Documentary has a higher mean than these other selected genres but lower rating coverage. The comparison is descriptive and does not establish an objective genre-quality hierarchy. Genre groups overlap, and coverage and vote support differ. The complete results include sample sizes for the thresholded populations and smaller genre groups, which need particular care.

### 5.11. Query 10: movie ranking with a minimum vote count

The query selects movies with at least 10,000 votes and orders them by rating descending, vote count descending, then identifier. The first three results are:

| Movie | Release year | Rating | Votes |
| --- | ---: | ---: | ---: |
| The Shawshank Redemption | 1994 | 9.3 | 3,268,579 |
| The Godfather | 1972 | 9.2 | 2,274,695 |
| The Dark Knight | 2008 | 9.1 | 3,254,311 |

The complete top 20 is in [Data_Analysis.md](docs/Data_Analysis.md). This is a project-defined ranking, not IMDb's official Top 250. The 10,000-vote threshold makes the support criterion explicit but does not remove selection bias or establish objective quality. Likewise, the 1,000-vote threshold in Queries 8 and 9 is a sensitivity-analysis choice.

IMDb's published rating is already weighted. An equal-title mean answers a question about title ratings; weighting those values again by vote count would not reconstruct the raw mean of individual votes.

### 5.12. Query 16: year-end catalogue stock by title type

Query 16 uses the aggregate `fact_catalog_year_snapshot`. For 1990, 2010 and 2025 it reports, per title type, the titles that started in that year (flow), the year-end stock and each type's share of that year's stock. Shares are computed within a year; the stocks of different years are not added. In 2025, tvEpisode accounts for 8,539,205 titles (76.23%) of the year-end stock, short for 1,092,482 (9.75%) and movie for 629,386 (5.62%); in 1990 episodes were 70.20% and movies 12.01% of that year's stock. New titles in the flow rise from 206,864 episodes in 2010 to 328,594 in 2025.

The stock shows how the composition of the recorded catalogue changes, for example the growing weight of episodes. It describes the current extract, not the historical size of IMDb, and a growing stock is consistent with retrospective cataloguing as well as new production.

![Catalogue stock and flow by type](media/9_catalog_stock_by_type.png)

### 5.13. Queries 11 to 15: credits, directors and series structure

These queries use the person dimension, the role bridge and the episode table added in schema version 6. The bridge holds 44,730,443 credits (8,470,077 director, 13,223,189 writer and 23,037,177 actor rows) for 3,747,742 people. A title with several directors counts once for each of them, so the groups overlap and their totals must not be added together. Only the first five billed actors of each title are loaded, and 3,341,490 people have no known birth year.

| Query | Question | Notes |
| --- | --- | --- |
| 11 | Which directors have the most movies, and how are those movies rated? | Rating means use only rated movies. |
| 12 | Which directors have the best mean rating with at least 5 movies of 1,000 votes? | The thresholds limit the effect of small samples; they are project choices. |
| 13 | How many directors and movie credits are there per birth decade? | Only people with a known birth year; the rest are excluded, not estimated. |
| 14 | How many episodes and seasons does each series have? | Episodes with unknown season or number are counted as episodes but not as seasons. |
| 15 | Which actors are most often billed first in movies? | Restricted to movies, so long-running television series do not dominate. |

**Query 11.** The directors with the most movies are very prolific and mostly poorly covered by ratings: Kinya Ogawa has 438 movies but only 6 with a rating, and Gérard Courant 402 movies with 11 ratings. A volume ranking and a quality ranking therefore identify different people, and the mean rating of a director with 1 or 2 rated movies says little.

**Query 12.** Requiring at least five movies with 1,000 votes selects directors with a stable audience. Park Jun-soo (8 movies, mean 8.36), Humayun Ahmed (5, 8.28) and Christopher Nolan (13, 8.18) lead the list. Both thresholds are project choices, and the result describes current ratings of the people credited as directors, not a judgement of their work.

**Query 13.** The directors with a known birth year are concentrated in the 1960s to 1980s (7,865 born in the 1960s, 9,873 in the 1970s and 7,591 in the 1980s). The drop for later decades reflects that younger people have had less time to direct, and the decade counts exclude every director without a known birth year.

**Query 14.** The season columns must be read with care. Long-running programmes such as news bulletins or daily soap operas often have no season number in the source (for example WCSH 6 News has 26,605 episodes and no known season) or a single season for thousands of episodes. The episode count is reliable; the season count only describes the numbers present in IMDb.

**Query 15.** The most frequent leading actors in movies are Matsunosuke Onoe (524 first-billed movies), Mohanlal (295), Brahmanandam (281) and Shin Seong-il (278). The list is dominated by actors with very long careers in prolific national film industries, and it counts movies where the actor is billed first within the loaded top five of each title where the actor is billed first within the loaded top five of each title. It depends on IMDb's billing order, which is not an objective measure of importance.

Results are reproduced by `python -m scripts.run_queries` once the warehouse has been built with the crew, names, episode and principals files. The person identifiers come directly from IMDb, so no person matching is needed.

## 6. Critical reflection about the advantages and shortcomings with respect to operational databases

### 6.1. Operational and analytical purposes

An operational database typically supports frequent, detailed business operations, such as creating a title record, correcting metadata or recording a vote. A dimensional warehouse supports comparisons and aggregation across many records. Both can be implemented in a relational database: using SQLite does not make this project operational, and using dimensional tables does not remove the need for integrity constraints.

The source here is a pair of published TSV extracts. IMDb's internal operational database design is not available to this project. The following comparison therefore concerns typical operational and analytical requirements, not a claim about IMDb's actual internal architecture.

| Aspect | Typical operational database | This dimensional warehouse |
| --- | --- | --- |
| Main workload | Frequent inserts, updates and detailed record lookups | Aggregations by release/reference year, type, genre and audience, including current ratings |
| Organisation | Often normalized around entities and business transactions | Facts with declared grains and shared descriptive dimensions |
| Freshness | Reflects committed operational changes | Reflects the downloaded files until the next full refresh |
| Detail | Can retain individual events required by the application | Retains title-level facts and an aggregate year-end catalogue snapshot; no individual votes |
| Consistency | Constraints support valid operational changes | Constraints plus ETL reconciliation support consistent analytical measures |
| Historical information | Depends on operational audit/history design | Current title metadata and one rating extract; annual stocks and intervals are reconstructed |
| Performance objective | Efficient short transactions and concurrent changes | Efficient scanning and grouping for the defined questions; no comparative benchmark was performed |

### 6.2. Advantages of the dimensional approach

The declared grains and reusable measures make analytical questions easier to express consistently. For example, runtime comparisons use the same known-duration denominator, and ratings coverage always uses the eligible release population. Conformed dimensions support comparisons between processes without translating categories for every query.

The precomputed catalogue snapshot answers stock questions without re-scanning every release for each reference year. The genre bridge provides a reusable solution for mixed-genre membership. Shared dimensions and indexes can reduce repeated transformation work and simplify query paths, although no measured speedup over an operational alternative is claimed.

The warehouse also separates analytical processing from a hypothetical live transactional workload. In this implementation, all analysis occurs on local copies and does not query IMDb's operational systems. Provenance, constraints and repeatable ETL make the input version and transformation rules auditable.

### 6.3. Shortcomings and trade-offs

The warehouse requires additional storage for source files, intermediate CSVs, dimensions, facts and indexes. Full refreshes consume processing time and disk space; the staged and temporary outputs needed for safe publication add further overhead. Compared with a live operational system, the information becomes stale between downloads.

The analytical model also selects and summarizes information. `originalTitle` is not carried into the warehouse, the catalogue snapshot loses individual title identity, and the ratings source has no individual votes. New questions may therefore require revisiting the raw data or acquiring a different source. Title metadata is not versioned as slowly changing dimensions, and previous rating extracts are not retained by the current refresh process.

The credits enrichment shows the cost side of a bridge: the person bridge alone holds 44,730,443 rows and, with the other tables, takes several gigabytes and a long load. Counts through it overlap and need care, and sparse source attributes (birth year unknown for 3,341,490 of 3,747,742 people, unknown season for 2,121,470 episodes) limit what can be analysed.

Denormalized analytical structures need coordinated loading: title classifications are copied into the rating fact, so ETL and validation must keep them aligned with releases. Direct edits outside the pipeline can violate that alignment even when individual FKs remain valid. The precomputed catalogue snapshot must be regenerated whenever releases change.

Dimensional modelling does not eliminate analytical mistakes. Joining facts at incompatible grains can multiply rows; overlapping genre groups can double-count titles; accumulated votes cannot be added across extracts; and means need clear denominators. These constraints require documentation and disciplined query design as well as database checks.

### 6.4. Source limitations and analytical validity

Only 15.11% of eligible titles have ratings, and the large differences in coverage show that the rated subset is not interchangeable with the full catalogue. Minimum vote thresholds change the analysed population rather than curing that selection problem. Rating and genre comparisons remain descriptive.

Missing end years leave series status indeterminate, while even known intervals cannot reveal hiatuses or prove annual activity. Runtime completeness differs by title type, and a positive duration is not sufficient to guarantee a comparable meaning across formats. The current year and decade are incomplete, and title counts reflect IMDb coverage as well as the phenomena being studied.

These are limits on the conclusions that can be drawn from the sources. A well-formed dimensional schema improves consistency and accessibility but cannot supply observations that the datasets do not contain.

## 7. Conclusion

The warehouse integrates the IMDb datasets downloaded on 30/11/2026 into three fact tables that share year, title type, audience and genre. Each fact joins directly to year, title type and audience, and reaches `dim_genre` through `bridge_genre` on `genre_group_id`. The person dimension, credits bridge and episode table support analyses of credits and series structure. The resulting 11,518,166 release facts, 424,288 catalogue snapshot rows, 1,737,766 rating observations and 44,730,443 credits support the original questions. Sixteen analytical queries, a reproducible runtime investigation and nine figures provide four main conclusions:

1. **How have recorded releases and genres evolved?** The catalogue contains 44,575 movies released in the 1980s and 170,119 in the 2010s, about **3.82 times as many**. This is growth in recorded catalogue coverage, not a measured worldwide production rate. Genre membership must include mixed combinations: Drama appears in 242,540 movies, but only **48.5%** have Drama alone.
2. **Are duration differences representative of typical titles?** The apparent **213.09-minute** mean for series starting in the 2000s is dominated by one source record accounting for **76.15%** of the runtime sum. Without that single observation the mean is **50.82 minutes**, while the median is **30 minutes**. The evidence supports reporting distribution and sensitivity measures, rather than concluding that a typical 2000s series is unusually long. The raw-source check establishes where the value came from, not whether its meaning is correct.
3. **What can be established about series over time?** For 2026, **5,463** recorded known intervals cover the reference year and **187,870** already-started series have unknown end dates. These measures describe different metadata states and cannot be added into an airing total. The model answers interval and missingness questions, but the available source cannot establish actual annual broadcasting activity.
4. **How representative are the ratings and comparisons?** Ratings cover **15.09%** of eligible titles, with **54.45%** coverage for movies and **10.25%** for episodes. Coverage therefore needs to accompany any mean. A minimum of 1,000 votes changes the 1960s movie mean from **6.03 to 6.60**, but changes the 2010s mean from **6.22 to 6.07**: the selection rule affects cohorts differently and does not remove selection bias.

The assignment requirements are supported by declared grains, additive release measures, a semi-additive catalogue stock and conformed dimensions. ETL reconciliation and 49 tests check implementation consistency. The model improves analytical consistency and traceability, while requiring storage, refresh and maintenance effort. It cannot repair missing observations or ambiguous source semantics by itself.

The next useful steps are to investigate the meaning of extreme source durations, retain dated rating observations when historical analysis is required, and acquire dated episode-level evidence for broadcasting questions. Ratings grouped by release year remain a description of the current extract, not a historical measure of opinion.
