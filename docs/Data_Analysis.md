# Data analysis — IMDb download 30 November 2026

Generated from the current ETL controls and executed warehouse queries. All ratings refer to the current snapshot, with one row per rated title; 2026 and the 2020s are incomplete. Download date and source hash are ETL provenance, not a dimensional axis; the warehouse does not retain rating history.

## Population and data quality

| Indicator | Value |
| --- | ---: |
| Source title records | 13,014,930 |
| Eligible release facts | 11,518,166 |
| Excluded missing start years | 1,489,264 |
| Excluded malformed start years | 0 |
| Excluded numeric years outside cutoff | 7,500 |
| Known positive runtimes | 4,662,462 |
| Missing runtimes | 6,855,700 |
| Invalid or nonpositive runtimes | 4 |
| Unknown genre combinations | 464,308 |
| Unknown adult flags | 0 |
| Catalogue snapshot rows | 424,288 |
| Eligible series | 353,155 |
| Series with known end | 165,285 |
| Series with unknown end | 187,870 |
| Series excluded due to invalid end | 0 |
| Source ratings | 1,738,037 |
| Eligible rating facts | 1,737,766 |
| Ratings without eligible title | 271 |
| Eligible titles without rating | 9,780,400 |
| Votes on eligible titles | 1,805,250,121 |

**Rating coverage is 15.09%** of eligible titles. The remaining 84.91% have no rating in this extract. A larger catalogue can lower this percentage even while matching more rating records. Unmatched ratings include titles absent from basics or excluded by the year rules; this aggregate does not distinguish those causes.

The year dimension spans 1874–2026. The warehouse has 11 title types, 2 audience members and 29 genres. The bridge has 6,686 memberships across 2,363 genre groups.

## 1. [Additive] Release Volume and Average Known Runtime (Movies vs TV Series by Decade)

Counts are additive; mean duration uses only titles with a positive known runtime. Changes in runtime may reflect changing metadata coverage as well as title composition. The 2020s are a partial decade and must not be compared as a completed decade.

| decade | title_type | total_releases | titles_with_runtime | pct_with_runtime | avg_runtime_mins |
| --- | --- | --- | --- | --- | --- |
| 2020 | movie | 139938 | 105951 | 75.7 | 91.8 |
| 2020 | tvSeries | 74569 | 21802 | 29.2 | 93.1 |
| 2010 | movie | 170119 | 138019 | 81.1 | 89.5 |
| 2010 | tvSeries | 105338 | 36480 | 34.6 | 41.7 |
| 2000 | movie | 79352 | 64623 | 81.4 | 89.5 |
| 2000 | tvSeries | 47232 | 22752 | 48.2 | 213.1 |
| 1990 | movie | 46378 | 34062 | 73.4 | 92.4 |
| 1990 | tvSeries | 22313 | 11102 | 49.8 | 50.2 |
| 1980 | movie | 44575 | 33355 | 74.8 | 92.0 |
| 1980 | tvSeries | 12513 | 6753 | 54.0 | 50.1 |

The 2020s contain 139,938 eligible movies, with 75.7% runtime coverage and a mean known duration of 91.8 minutes. These three quantities describe volume, completeness and duration separately.

### Runtime anomaly investigation

Supplement to Query 1, restricted to `tvSeries`. Missing/invalid runtimes are excluded from all duration statistics and reported through coverage. Percentiles use linear interpolation at `(n - 1) * p`. No source values or warehouse facts are changed.

| Start decade | Eligible series | Known runtimes | Coverage | Mean (min) | Median (min) | P95 | P99 | Maximum |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1980s | 12,513 | 6,753 | 53.97% | 50.07 | 30.00 | 120.00 | 332.88 | 4,800 |
| 1990s | 22,313 | 11,102 | 49.76% | 50.18 | 30.00 | 120.00 | 251.98 | 8,400 |
| 2000s | 47,232 | 22,752 | 48.17% | 213.09 | 30.00 | 120.00 | 308.94 | 3,692,080 |
| 2010s | 105,338 | 36,480 | 34.63% | 41.73 | 30.00 | 100.00 | 210.00 | 6,834 |
| 2020s | 74,569 | 21,802 | 29.24% | 93.07 | 35.00 | 120.00 | 268.99 | 1,000,000 |

The largest recorded value is **The Angry Grandpa Show** (`tt7493646`, start year 2007): **3,692,080 minutes**. This one record accounts for **76.15%** of the 2000s known-runtime sum. Removing only this largest observation for comparison reduces the mean from **213.09 to 50.82 minutes**. The median is **30 minutes**.

The top ten values were checked against `title.basics.tsv`; their type, start year and runtime match the warehouse. The extreme value therefore originates in the source, rather than the ETL conversion. This check does not establish whether the source value is erroneous, cumulative, or uses another interpretation of series duration. It is not justified to label it a normal episode length or silently replace it.

| 2000s sensitivity scenario | Observations removed | Share removed | Mean remaining (min) |
| --- | ---: | ---: | ---: |
| Keep runtimes <= 120 min | 876 | 3.85% | 40.35 |
| Keep runtimes <= 240 min | 292 | 1.28% | 43.97 |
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
| 1960 | 651 | 1456 | 2247 |
| 1970 | 975 | 2261 | 5618 |
| 1980 | 1250 | 3019 | 9427 |
| 1990 | 2059 | 4283 | 14995 |
| 2000 | 3640 | 6420 | 25879 |
| 2010 | 8146 | 9514 | 56716 |
| 2015 | 14166 | 12731 | 93949 |
| 2018 | 15823 | 14926 | 118811 |
| 2020 | 17501 | 14040 | 137088 |
| 2021 | 17055 | 13525 | 146767 |
| 2022 | 15368 | 12345 | 155379 |
| 2026 | 11949 | 5463 | 187870 |

For 2026, there are 11,949 new series, 5,463 known intervals covering the year, and 187,870 already-started series with an unknown end. The much larger unknown-end group makes an inferred airing total unjustified.

## 3. [Audience x Time x Title Type] Adult-Flagged Releases Across Decades by Format

The format breakdown describes adult-flagged titles, not age certifications or audience behaviour. Changes in format mix cannot establish a causal change in distribution channels.

| decade | total_adult | theatrical_movie | home_video | tv_episodes | shorts | other_formats |
| --- | --- | --- | --- | --- | --- | --- |
| 2020 | 105758 | 467 | 12343 | 91062 | 281 | 1605 |
| 2010 | 197158 | 785 | 36631 | 156799 | 532 | 2411 |
| 2000 | 83453 | 433 | 44885 | 36232 | 77 | 1826 |
| 1990 | 20445 | 1174 | 18679 | 245 | 61 | 286 |
| 1980 | 7291 | 3414 | 3384 | 53 | 395 | 45 |
| 1970 | 3910 | 2718 | 31 | 3 | 1157 | 1 |

In the 2020s, tv_episodes contributes 91,062 of 105,758 adult-flagged titles (86.1%). This is a share of recorded titles, not viewers or revenue.

## 4. [Data Quality] Percentage of Titles Missing Runtime Information by Category

Missingness varies by type. Runtime comparisons need the known-runtime denominator; substituting zero would artificially depress averages.

| title_type | total_titles | missing_runtime | missing_percentage |
| --- | --- | --- | --- |
| videoGame | 50244 | 49751 | 99.02 |
| tvEpisode | 8781518 | 5857487 | 66.7 |
| tvMiniSeries | 69739 | 44249 | 63.45 |
| tvSeries | 283416 | 171121 | 60.38 |
| tvSpecial | 62681 | 33087 | 52.79 |
| short | 1126859 | 383748 | 34.05 |
| video | 332275 | 105875 | 31.86 |
| tvMovie | 152955 | 44838 | 29.31 |
| movie | 647425 | 164226 | 25.37 |
| tvShort | 11053 | 1321 | 11.95 |

The highest missing-runtime percentage among the reported categories is videoGame: 99.02%, or 49,751 of 50,244 titles. Duration is not equally meaningful or equally documented for all formats.

## 5. [Genre bridge] Movies: Individual-Genre Membership vs Exact Standalone Combination

Genre membership includes mixed combinations, while standalone counts include exactly one genre. The groups overlap, so their counts cannot be added to obtain a distinct movie total.

| genre | movies_with_genre | standalone_only | pct_standalone |
| --- | --- | --- | --- |
| Drama | 242540 | 117649 | 48.5 |
| Documentary | 142237 | 109006 | 76.6 |
| Comedy | 110448 | 42642 | 38.6 |
| Action | 50103 | 12021 | 24.0 |
| Romance | 49854 | 7269 | 14.6 |
| Thriller | 38602 | 9912 | 25.7 |
| Crime | 38586 | 4151 | 10.8 |
| Horror | 34638 | 13220 | 38.2 |
| Adventure | 26987 | 3421 | 12.7 |
| Family | 18141 | 3412 | 18.8 |

Drama leads the reported movie memberships with 242,540 titles, but only 117,649 (48.5%) have that genre alone. Filtering exact combinations would omit the remaining mixed-genre titles.

## 6. [Series end metadata x Genre bridge] Known Series Intervals by Individual Genre (2010 vs 2020)

This comparison applies the same genre bridge to the series end metadata of the release fact. Known intervals do not establish actual annual activity; the separate unknown-end counts show why known intervals alone are incomplete as an activity proxy.

| genre | known_2010 | known_2020 | unknown_end_2020 |
| --- | --- | --- | --- |
| Comedy | 2442 | 3332 | 29878 |
| Drama | 1721 | 3230 | 16636 |
| Documentary | 1150 | 2316 | 20791 |
| Animation | 880 | 1246 | 5715 |
| Reality-TV | 922 | 1121 | 14340 |
| Talk-Show | 1108 | 1105 | 13302 |
| Crime | 411 | 885 | 3381 |
| Romance | 426 | 830 | 3722 |

Comedy has 2,442 known intervals in 2010 and 3,332 in 2020; its separate unknown-end count in 2020 is 29,878. This difference describes recorded interval metadata, not proven growth in broadcasting.

## 7. Ratings coverage and mean by title type

Coverage differences demonstrate that availability of ratings is uneven. Mean title rating describes only rated titles; total votes count votes, not unique viewers.

| title_type | total_titles | rated_titles | coverage_pct | mean_title_rating | total_votes |
| --- | --- | --- | --- | --- | --- |
| tvEpisode | 8781518 | 899994 | 10.25 | 7.42 | 221874868 |
| short | 1126859 | 186387 | 16.54 | 6.78 | 14335834 |
| movie | 647425 | 352528 | 54.45 | 6.14 | 1311736807 |
| video | 332275 | 60679 | 18.26 | 6.63 | 12616862 |
| tvSeries | 283416 | 115933 | 40.91 | 6.77 | 185730442 |
| tvMovie | 152955 | 57601 | 37.66 | 6.55 | 16070674 |
| tvMiniSeries | 69739 | 26769 | 38.38 | 7.09 | 31198812 |
| tvSpecial | 62681 | 14615 | 23.32 | 6.74 | 3553336 |
| videoGame | 50244 | 20577 | 40.95 | 6.61 | 7525510 |
| tvShort | 11053 | 2683 | 24.27 | 6.74 | 606976 |
| tvPilot | 1 | 0 | 0.0 | — | 0 |

Among types with at least 10,000 titles, **movie** has the highest coverage (54.45%), and **tvEpisode** the lowest (10.25%). This is direct evidence against treating the overall rating mean as representative of all types.

## 8. Current movie ratings by release decade

These are current ratings grouped by release decade, not ratings recorded in each decade. Comparing all rated movies with the 1,000-vote subset tests sensitivity to low-vote titles; the threshold also changes the population and does not remove selection bias.

| decade | total_movies | rated_movies | coverage_pct | mean_title_rating | movies_1000_votes | mean_1000_votes |
| --- | --- | --- | --- | --- | --- | --- |
| 1950 | 23849 | 13377 | 56.09 | 6.15 | 1632 | 6.65 |
| 1960 | 31904 | 18003 | 56.43 | 6.03 | 2050 | 6.6 |
| 1970 | 40742 | 23967 | 58.83 | 5.88 | 2641 | 6.46 |
| 1980 | 44575 | 26692 | 59.88 | 5.98 | 3390 | 6.27 |
| 1990 | 46378 | 27780 | 59.9 | 6.03 | 4353 | 6.33 |
| 2000 | 79352 | 48567 | 61.2 | 6.2 | 8497 | 6.2 |
| 2010 | 170119 | 95840 | 56.34 | 6.22 | 14569 | 6.07 |
| 2020 | 139938 | 72884 | 52.08 | 6.27 | 10230 | 6.1 |

The largest absolute change under the vote threshold occurs in the 1970s: 5.88 for all rated movies versus 6.46 for movies with at least 1,000 votes (2,641 movies). This is a composition effect, not a before/after change in ratings.

## 9. Movie ratings and coverage by individual genre

Means give each rated movie equal weight within each genre. Coverage and the 1,000-vote subset should accompany any genre comparison. Mixed-genre movies appear in several groups; these groups are not independent or additive.

| genre | total_movies | rated_movies | coverage_pct | mean_title_rating | movies_1000_votes | mean_1000_votes |
| --- | --- | --- | --- | --- | --- | --- |
| Drama | 242540 | 159391 | 65.72 | 6.19 | 27657 | 6.49 |
| Documentary | 142237 | 58227 | 40.94 | 7.17 | 2607 | 7.19 |
| Comedy | 110448 | 84249 | 76.28 | 5.88 | 16543 | 6.15 |
| Action | 50103 | 35972 | 71.8 | 5.74 | 9014 | 5.93 |
| Romance | 49854 | 37954 | 76.13 | 6.08 | 8263 | 6.39 |
| Thriller | 38602 | 30261 | 78.39 | 5.58 | 7610 | 5.82 |
| Crime | 38586 | 30645 | 79.42 | 5.96 | 8300 | 6.3 |
| Horror | 34638 | 27515 | 79.44 | 4.96 | 6718 | 5.25 |
| Adventure | 26987 | 21232 | 78.67 | 5.85 | 5373 | 6.11 |
| Family | 18141 | 13456 | 74.17 | 6.18 | 2088 | 6.24 |
| Mystery | 17922 | 13997 | 78.1 | 5.8 | 4226 | 5.98 |
| Biography | 17226 | 11304 | 65.62 | 6.92 | 2638 | 6.9 |
| Music | 15952 | 9684 | 60.71 | 6.8 | 1507 | 6.71 |
| History | 15060 | 9984 | 66.29 | 6.76 | 1950 | 6.82 |
| Fantasy | 14753 | 10815 | 73.31 | 5.82 | 2684 | 5.94 |
| Sci-Fi | 10854 | 8320 | 76.65 | 5.32 | 2404 | 5.43 |
| Musical | 10516 | 7186 | 68.33 | 6.17 | 862 | 6.58 |
| Animation | 9349 | 6543 | 69.99 | 6.31 | 1652 | 6.63 |
| War | 9204 | 6867 | 74.61 | 6.36 | 1236 | 6.77 |
| Adult | 9030 | 4735 | 52.44 | 5.63 | 18 | 5.69 |
| Sport | 8336 | 4581 | 54.95 | 6.64 | 927 | 6.53 |
| Western | 7221 | 5151 | 71.33 | 5.82 | 669 | 6.38 |
| News | 1507 | 695 | 46.12 | 7.18 | 29 | 7.57 |
| Film-Noir | 881 | 881 | 100.0 | 6.46 | 468 | 6.84 |
| Reality-TV | 533 | 101 | 18.95 | 6.42 | 0 | — |
| Talk-Show | 216 | 31 | 14.35 | 6.76 | 1 | 6.8 |
| Game-Show | 7 | 3 | 42.86 | 7.43 | 0 | — |
| Short | 2 | 0 | 0.0 | — | 0 | — |

## 10. Top 20 movies with at least 10000 votes

This is a project ranking of movies with at least 10,000 votes, ordered by rating, votes and identifier. It is not IMDb Top 250. The threshold improves vote support but is an analytical choice, and does not establish objective quality.

| title_id | primary_title | release_year | average_rating | num_votes |
| --- | --- | --- | --- | --- |
| tt0111161 | The Shawshank Redemption | 1994 | 9.3 | 3269565 |
| tt0068646 | The Godfather | 1972 | 9.2 | 2275280 |
| tt0468569 | The Dark Knight | 2008 | 9.1 | 3255141 |
| tt0252487 | The Chaos Class | 1975 | 9.1 | 47058 |
| tt0259534 | Ramayana: The Legend of Prince Rama | 1993 | 9.1 | 18781 |
| tt0167260 | The Lord of the Rings: The Return of the King | 2003 | 9.0 | 2210867 |
| tt0108052 | Schindler's List | 1993 | 9.0 | 1615404 |
| tt0071562 | The Godfather Part II | 1974 | 9.0 | 1525869 |
| tt0050083 | 12 Angry Men | 1957 | 9.0 | 1013859 |
| tt15176374 | Unpaarvayil | 2025 | 9.0 | 10064 |
| tt0120737 | The Lord of the Rings: The Fellowship of the Ring | 2001 | 8.9 | 2255853 |
| tt33175825 | Attack on Titan: The Last Attack | 2024 | 8.9 | 41458 |
| tt11989890 | David Attenborough: A Life on Our Planet | 2020 | 8.9 | 36579 |
| tt5275892 | O.J.: Made in America | 2016 | 8.9 | 24325 |
| tt43383343 | BLEACH: Thousand-Year Blood War - The Calamity | 2026 | 8.9 | 18405 |
| tt0075143 | The Message | 1976 | 8.9 | 12266 |
| tt1375666 | Inception | 2010 | 8.8 | 2894107 |
| tt0137523 | Fight Club | 1999 | 8.8 | 2688142 |
| tt0109830 | Forrest Gump | 1994 | 8.8 | 2556540 |
| tt0110912 | Pulp Fiction | 1994 | 8.8 | 2486410 |

The first movie under these rules is **The Shawshank Redemption** (1994), rated 9.3 with 3,269,565 votes.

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
| Nick Randall | 210 | 48 | 5.47 |
| Masahiro Makino | 207 | 81 | 6.51 |
| Shinya Yamamoto | 200 | 7 | 5.14 |
| Jason Young | 192 | 2 | 7.85 |
| Kunio Watanabe | 189 | 15 | 6.13 |
| William Beaudine | 189 | 147 | 5.87 |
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
