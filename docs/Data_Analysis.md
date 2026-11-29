# Data analysis — IMDb download 12 November 2026

Generated from the current ETL controls and executed warehouse queries. All ratings refer to the current snapshot, with one row per rated title; 2026 and the 2020s are incomplete. Download date and source hash are ETL provenance, not a dimensional axis; the warehouse does not retain rating history.

## Population and data quality

| Indicator | Value |
| --- | ---: |
| Source title records | 13,007,323 |
| Eligible release facts | 11,510,950 |
| Excluded missing start years | 1,489,105 |
| Excluded malformed start years | 0 |
| Excluded numeric years outside cutoff | 7,268 |
| Known positive runtimes | 4,660,282 |
| Missing runtimes | 6,850,664 |
| Invalid or nonpositive runtimes | 4 |
| Unknown genre combinations | 464,120 |
| Unknown adult flags | 0 |
| Catalogue snapshot rows | 424,249 |
| Eligible series | 352,974 |
| Series with known end | 165,183 |
| Series with unknown end | 187,791 |
| Series excluded due to invalid end | 0 |
| Source ratings | 1,737,066 |
| Eligible rating facts | 1,736,796 |
| Ratings without eligible title | 270 |
| Eligible titles without rating | 9,774,154 |
| Votes on eligible titles | 1,804,193,394 |

**Rating coverage is 15.09%** of eligible titles. The remaining 84.91% have no rating in this extract. A larger catalogue can lower this percentage even while matching more rating records. Unmatched ratings include titles absent from basics or excluded by the year rules; this aggregate does not distinguish those causes.

The year dimension spans 1874–2026. Dimension member counts: {'title_type': 11, 'genre_set': 2363, 'audience': 2, 'genre': 29}. The genre bridge has 6,686 memberships.

## 1. [Additive] Release Volume and Average Known Runtime (Movies vs TV Series by Decade)

Counts are additive; mean duration uses only titles with a positive known runtime. Changes in runtime may reflect changing metadata coverage as well as title composition. The 2020s are a partial decade and must not be compared as a completed decade.

| decade | title_type | total_releases | titles_with_runtime | pct_with_runtime | avg_runtime_mins |
| --- | --- | --- | --- | --- | --- |
| 2020 | movie | 139793 | 105806 | 75.7 | 91.8 |
| 2020 | tvSeries | 74471 | 21780 | 29.2 | 93.1 |
| 2010 | movie | 170113 | 138013 | 81.1 | 89.5 |
| 2010 | tvSeries | 105331 | 36478 | 34.6 | 41.7 |
| 2000 | movie | 79347 | 64615 | 81.4 | 89.5 |
| 2000 | tvSeries | 47227 | 22752 | 48.2 | 213.1 |
| 1990 | movie | 46376 | 34040 | 73.4 | 92.4 |
| 1990 | tvSeries | 22304 | 11096 | 49.7 | 50.2 |
| 1980 | movie | 44572 | 33346 | 74.8 | 92.0 |
| 1980 | tvSeries | 12511 | 6753 | 54.0 | 50.1 |

The 2020s contain 139,793 eligible movies, with 75.7% runtime coverage and a mean known duration of 91.8 minutes. These three quantities describe volume, completeness and duration separately.

### Runtime anomaly investigation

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


## 2. [Series end metadata] New Series vs Known Intervals vs Started with Unknown End, by Year

All three measures come from the series end metadata on the release fact, evaluated per reference year. New releases are a flow; interval and unknown-end measures describe different populations. An unknown end cannot establish ongoing broadcasting. Historical rows use current metadata.

| year | new_series | known_intervals | started_unknown_end |
| --- | --- | --- | --- |
| 1960 | 651 | 1455 | 2246 |
| 1970 | 974 | 2259 | 5618 |
| 1980 | 1250 | 3018 | 9427 |
| 1990 | 2058 | 4281 | 14995 |
| 2000 | 3640 | 6420 | 25876 |
| 2010 | 8144 | 9512 | 56716 |
| 2015 | 14164 | 12726 | 93952 |
| 2018 | 15823 | 14921 | 118815 |
| 2020 | 17495 | 14035 | 137088 |
| 2021 | 17051 | 13519 | 146764 |
| 2022 | 15365 | 12339 | 155376 |
| 2026 | 11851 | 5419 | 187791 |

For 2026, there are 11,851 new series, 5,419 known intervals covering the year, and 187,791 already-started series with an unknown end. The much larger unknown-end group makes an inferred airing total unjustified.

## 3. [Audience x Time x Title Type] Adult-Flagged Releases Across Decades by Format

The format breakdown describes adult-flagged titles, not age certifications or audience behaviour. Changes in format mix cannot establish a causal change in distribution channels.

| decade | total_adult | theatrical_movie | home_video | tv_episodes | shorts | other_formats |
| --- | --- | --- | --- | --- | --- | --- |
| 2020 | 105637 | 460 | 12319 | 90975 | 280 | 1603 |
| 2010 | 197137 | 784 | 36629 | 156781 | 532 | 2411 |
| 2000 | 83448 | 432 | 44883 | 36230 | 77 | 1826 |
| 1990 | 20442 | 1174 | 18676 | 245 | 61 | 286 |
| 1980 | 7291 | 3414 | 3384 | 53 | 395 | 45 |
| 1970 | 3907 | 2718 | 31 | 3 | 1154 | 1 |

In the 2020s, tv_episodes contributes 90,975 of 105,637 adult-flagged titles (86.1%). This is a share of recorded titles, not viewers or revenue.

## 4. [Data Quality] Percentage of Titles Missing Runtime Information by Category

Missingness varies by type. Runtime comparisons need the known-runtime denominator; substituting zero would artificially depress averages.

| title_type | total_titles | missing_runtime | missing_percentage |
| --- | --- | --- | --- |
| videoGame | 49984 | 49491 | 99.01 |
| tvEpisode | 8775619 | 5853014 | 66.7 |
| tvMiniSeries | 69683 | 44211 | 63.45 |
| tvSeries | 283291 | 171028 | 60.37 |
| tvSpecial | 62623 | 33075 | 52.82 |
| short | 1126397 | 383570 | 34.05 |
| video | 332129 | 105859 | 31.87 |
| tvMovie | 152907 | 44835 | 29.32 |
| movie | 647266 | 164263 | 25.38 |
| tvShort | 11050 | 1321 | 11.95 |

The highest missing-runtime percentage among the reported categories is videoGame: 99.01%, or 49,491 of 49,984 titles. Duration is not equally meaningful or equally documented for all formats.

## 5. [Genre bridge] Movies: Individual-Genre Membership vs Exact Standalone Combination

Genre membership includes mixed combinations, while standalone counts include exactly one genre. The groups overlap, so their counts cannot be added to obtain a distinct movie total.

| genre | movies_with_genre | standalone_only | pct_standalone |
| --- | --- | --- | --- |
| Drama | 242502 | 117628 | 48.5 |
| Documentary | 142171 | 108957 | 76.6 |
| Comedy | 110423 | 42630 | 38.6 |
| Action | 50106 | 12024 | 24.0 |
| Romance | 49841 | 7261 | 14.6 |
| Thriller | 38589 | 9907 | 25.7 |
| Crime | 38587 | 4150 | 10.8 |
| Horror | 34631 | 13218 | 38.2 |
| Adventure | 26982 | 3421 | 12.7 |
| Family | 18138 | 3414 | 18.8 |

Drama leads the reported movie memberships with 242,502 titles, but only 117,628 (48.5%) have that genre alone. Filtering exact combinations would omit the remaining mixed-genre titles.

## 6. [Series end metadata x Genre bridge] Known Series Intervals by Individual Genre (2010 vs 2020)

This comparison applies the same genre bridge to the series end metadata of the release fact. Known intervals do not establish actual annual activity; the separate unknown-end counts show why known intervals alone are incomplete as an activity proxy.

| genre | known_2010 | known_2020 | unknown_end_2020 |
| --- | --- | --- | --- |
| Comedy | 2442 | 3331 | 29877 |
| Drama | 1721 | 3229 | 16639 |
| Documentary | 1150 | 2316 | 20786 |
| Animation | 879 | 1245 | 5715 |
| Reality-TV | 921 | 1120 | 14339 |
| Talk-Show | 1107 | 1105 | 13303 |
| Crime | 410 | 885 | 3380 |
| Romance | 427 | 830 | 3725 |

Comedy has 2,442 known intervals in 2010 and 3,331 in 2020; its separate unknown-end count in 2020 is 29,877. This difference describes recorded interval metadata, not proven growth in broadcasting.

## 7. Ratings coverage and mean by title type

Coverage differences demonstrate that availability of ratings is uneven. Mean title rating describes only rated titles; total votes count votes, not unique viewers.

| title_type | total_titles | rated_titles | coverage_pct | mean_title_rating | total_votes |
| --- | --- | --- | --- | --- | --- |
| tvEpisode | 8775619 | 899399 | 10.25 | 7.42 | 221581009 |
| short | 1126397 | 186316 | 16.54 | 6.78 | 14333350 |
| movie | 647266 | 352381 | 54.44 | 6.14 | 1311135079 |
| video | 332129 | 60653 | 18.26 | 6.63 | 12612511 |
| tvSeries | 283291 | 115874 | 40.9 | 6.77 | 185627387 |
| tvMovie | 152907 | 57573 | 37.65 | 6.55 | 16059206 |
| tvMiniSeries | 69683 | 26744 | 38.38 | 7.09 | 31171701 |
| tvSpecial | 62623 | 14604 | 23.32 | 6.74 | 3550737 |
| videoGame | 49984 | 20569 | 41.15 | 6.61 | 7515949 |
| tvShort | 11050 | 2683 | 24.28 | 6.74 | 606465 |
| tvPilot | 1 | 0 | 0.0 | — | 0 |

Among types with at least 10,000 titles, **movie** has the highest coverage (54.44%), and **tvEpisode** the lowest (10.25%). This is direct evidence against treating the overall rating mean as representative of all types.

## 8. Current movie ratings by release decade

These are current ratings grouped by release decade, not ratings recorded in each decade. Comparing all rated movies with the 1,000-vote subset tests sensitivity to low-vote titles; the threshold also changes the population and does not remove selection bias.

| decade | total_movies | rated_movies | coverage_pct | mean_title_rating | movies_1000_votes | mean_1000_votes |
| --- | --- | --- | --- | --- | --- | --- |
| 1950 | 23850 | 13373 | 56.07 | 6.15 | 1631 | 6.65 |
| 1960 | 31904 | 18000 | 56.42 | 6.02 | 2048 | 6.6 |
| 1970 | 40742 | 23963 | 58.82 | 5.88 | 2640 | 6.46 |
| 1980 | 44572 | 26689 | 59.88 | 5.98 | 3390 | 6.27 |
| 1990 | 46376 | 27772 | 59.88 | 6.03 | 4353 | 6.33 |
| 2000 | 79347 | 48564 | 61.2 | 6.2 | 8495 | 6.2 |
| 2010 | 170113 | 95823 | 56.33 | 6.22 | 14568 | 6.07 |
| 2020 | 139793 | 72780 | 52.06 | 6.27 | 10218 | 6.1 |

The largest absolute change under the vote threshold occurs in the 1960s: 6.02 for all rated movies versus 6.60 for movies with at least 1,000 votes (2,048 movies). This is a composition effect, not a before/after change in ratings.

## 9. Movie ratings and coverage by individual genre

Means give each rated movie equal weight within each genre. Coverage and the 1,000-vote subset should accompany any genre comparison. Mixed-genre movies appear in several groups; these groups are not independent or additive.

| genre | total_movies | rated_movies | coverage_pct | mean_title_rating | movies_1000_votes | mean_1000_votes |
| --- | --- | --- | --- | --- | --- | --- |
| Drama | 242502 | 159341 | 65.71 | 6.19 | 27641 | 6.49 |
| Documentary | 142171 | 58201 | 40.94 | 7.17 | 2606 | 7.19 |
| Comedy | 110423 | 84224 | 76.27 | 5.88 | 16534 | 6.15 |
| Action | 50106 | 35957 | 71.76 | 5.74 | 9012 | 5.93 |
| Romance | 49841 | 37941 | 76.12 | 6.08 | 8257 | 6.39 |
| Thriller | 38589 | 30251 | 78.39 | 5.58 | 7609 | 5.82 |
| Crime | 38587 | 30635 | 79.39 | 5.96 | 8299 | 6.3 |
| Horror | 34631 | 27496 | 79.4 | 4.96 | 6719 | 5.25 |
| Adventure | 26982 | 21221 | 78.65 | 5.85 | 5370 | 6.11 |
| Family | 18138 | 13446 | 74.13 | 6.18 | 2086 | 6.24 |
| Mystery | 17916 | 13995 | 78.11 | 5.8 | 4227 | 5.98 |
| Biography | 17224 | 11300 | 65.61 | 6.92 | 2637 | 6.9 |
| Music | 15941 | 9672 | 60.67 | 6.8 | 1507 | 6.71 |
| History | 15060 | 9982 | 66.28 | 6.76 | 1949 | 6.82 |
| Fantasy | 14752 | 10814 | 73.31 | 5.82 | 2682 | 5.94 |
| Sci-Fi | 10850 | 8321 | 76.69 | 5.32 | 2404 | 5.43 |
| Musical | 10515 | 7182 | 68.3 | 6.17 | 862 | 6.58 |
| Animation | 9349 | 6541 | 69.96 | 6.31 | 1651 | 6.63 |
| War | 9204 | 6865 | 74.59 | 6.36 | 1235 | 6.77 |
| Adult | 9021 | 4735 | 52.49 | 5.63 | 18 | 5.69 |
| Sport | 8331 | 4578 | 54.95 | 6.64 | 927 | 6.53 |
| Western | 7221 | 5151 | 71.33 | 5.82 | 668 | 6.39 |
| News | 1506 | 695 | 46.15 | 7.18 | 29 | 7.57 |
| Film-Noir | 879 | 879 | 100.0 | 6.46 | 466 | 6.84 |
| Reality-TV | 533 | 101 | 18.95 | 6.43 | 0 | — |
| Talk-Show | 215 | 31 | 14.42 | 6.76 | 1 | 6.8 |
| Game-Show | 7 | 3 | 42.86 | 7.43 | 0 | — |
| Short | 2 | 0 | 0.0 | — | 0 | — |

## 10. Top 20 movies with at least 10000 votes

This is a project ranking of movies with at least 10,000 votes, ordered by rating, votes and identifier. It is not IMDb Top 250. The threshold improves vote support but is an analytical choice, and does not establish objective quality.

| title_id | primary_title | release_year | average_rating | num_votes |
| --- | --- | --- | --- | --- |
| tt0111161 | The Shawshank Redemption | 1994 | 9.3 | 3268579 |
| tt0068646 | The Godfather | 1972 | 9.2 | 2274695 |
| tt0468569 | The Dark Knight | 2008 | 9.1 | 3254311 |
| tt0252487 | The Chaos Class | 1975 | 9.1 | 47046 |
| tt0259534 | Ramayana: The Legend of Prince Rama | 1993 | 9.1 | 18753 |
| tt0167260 | The Lord of the Rings: The Return of the King | 2003 | 9.0 | 2210280 |
| tt0108052 | Schindler's List | 1993 | 9.0 | 1615060 |
| tt0071562 | The Godfather Part II | 1974 | 9.0 | 1525502 |
| tt0050083 | 12 Angry Men | 1957 | 9.0 | 1013507 |
| tt15176374 | Unpaarvayil | 2025 | 9.0 | 10064 |
| tt0120737 | The Lord of the Rings: The Fellowship of the Ring | 2001 | 8.9 | 2255142 |
| tt45368240 | You Can See Everything | 2026 | 8.9 | 50224 |
| tt33175825 | Attack on Titan: The Last Attack | 2024 | 8.9 | 41288 |
| tt11989890 | David Attenborough: A Life on Our Planet | 2020 | 8.9 | 36577 |
| tt5275892 | O.J.: Made in America | 2016 | 8.9 | 24320 |
| tt43383343 | BLEACH: Thousand-Year Blood War - The Calamity | 2026 | 8.9 | 18391 |
| tt0075143 | The Message | 1976 | 8.9 | 12266 |
| tt1375666 | Inception | 2010 | 8.8 | 2893276 |
| tt0137523 | Fight Club | 1999 | 8.8 | 2687295 |
| tt0109830 | Forrest Gump | 1994 | 8.8 | 2555955 |

The first movie under these rules is **The Shawshank Redemption** (1994), rated 9.3 with 3,268,579 votes.

## 11. Directors with the most movies and their current ratings

The catalogue snapshot is a periodic snapshot: new titles are a flow and can be summed over years, while the year-end stock is semi-additive and may only be summed across types within one year. The stock describes titles recorded in the current extract, not what IMDb listed at each past year-end.

| person_name | movies | rated_movies | mean_title_rating |
| --- | --- | --- | --- |
| Kinya Ogawa | 438 | 6 | 4.95 |
| Gérard Courant | 402 | 11 | 6.31 |
| Satoru Kobayashi | 385 | 7 | 5.64 |
| Minoru Inao | 345 | 10 | 5.08 |
| Jirō Yoshino | 260 | 2 | 5.45 |
| Sakae Nitta | 246 | 2 | 7.9 |
| Kaoru Umezawa | 213 | 1 | 6.4 |
| Wui Ng | 213 | 10 | 6.49 |
| Sam Newfield | 212 | 204 | 5.64 |
| Mamoru Watanabe | 210 | 17 | 5.36 |
| Nick Randall | 210 | 48 | 5.45 |
| Masahiro Makino | 207 | 81 | 6.51 |
| Shinya Yamamoto | 200 | 7 | 5.14 |
| Jason Young | 192 | 2 | 7.85 |
| Kunio Watanabe | 189 | 15 | 6.13 |
| William Beaudine | 189 | 147 | 5.86 |
| Richard Thorpe | 185 | 132 | 5.73 |
| Jesús Franco | 184 | 184 | 4.87 |
| Shirō Nakagawa | 181 | 0 | — |
| Michael Curtiz | 172 | 171 | 5.69 |

## Figures

![1_runtime_evolution](../media/1_runtime_evolution.png)

![2_series_releases_vs_intervals](../media/2_series_releases_vs_intervals.png)

![3_adult_evolution_by_decade](../media/3_adult_evolution_by_decade.png)

![4_missing_runtime_pct](../media/4_missing_runtime_pct.png)

![5_genre_membership_vs_exact](../media/5_genre_membership_vs_exact.png)

![6_series_by_genre](../media/6_series_by_genre.png)

![7_rating_coverage](../media/7_rating_coverage.png)

![8_movie_ratings_by_decade](../media/8_movie_ratings_by_decade.png)

![9_catalog_stock_by_type](../media/9_catalog_stock_by_type.png)

## Interpretation limits

The updated catalogue extends recent-year coverage, but is not a production census. Ratings are available for a selected minority of titles. Release cohorts differ in exposure time and vote accumulation. No causal claims about genre, quality or popularity follow from these descriptive comparisons. A future history of separately dated extracts would be required to measure rating changes over time.
