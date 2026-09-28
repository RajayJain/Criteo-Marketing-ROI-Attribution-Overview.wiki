### Source tables and files

The SQL scripts indicate a source model built around three core tables:

| Source | Primary purpose | Relevant fields |
|---|---|---|
| `fact_impressions` | Captures ad exposure events | `impression_id`, `uid`, `campaign_id`, `impression_ts`, `click`, `spend` |
| `fact_conversions` | Captures conversion events | `conversion_id`, `uid`, `campaign_id`, `conversion_ts`, `attributed_conversion`, `cpo` |
| `dim_campaign` | Maps campaigns to pseudo-channels | `campaign_id`, `pseudo_channel` |

The supplied `data_export.csv` is a stitched conversion-journey export. Each row represents one conversion record and includes the user identifier, timestamps, channel and campaign paths, touch count, cost-per-order field, and total journey spend. Results are stored separately in `incrementality_results.csv` and `markov_results.csv`.

### Journey structure

A journey is represented as an ordered path, for example:

```text
Channel A > Channel C > Channel B
```

The path order reflects the chronological sequence of impressions. Alongside the sequence, the project records `total_touches`, `total_journey_spend`, `first_touch_ts`, and `last_touch_ts`. This produces an analysis-ready table that supports both simple attribution comparisons and sequence-based modeling.

### Population profile

| Metric | Value |
|---|---:|
| Conversion-journey records | 8,571 |
| Distinct users | 8,373 |
| Distinct conversion IDs | 8,571 |
| Pseudo-channels | 6 |
| Start timestamp | 1 January 2024, 00:00:41 |
| End timestamp | 31 January 2024, 11:09:29 |
| Minimum touches | 1 |
| Median touches | 1 |
| Mean touches | 1.40 |
| Maximum touches | 13 |

The difference between conversion records and unique users shows that a small number of users converted more than once. It is therefore important to define the boundary of each journey carefully; otherwise, an impression could be attributed to more than one purchase.

### Analytical logic

The design moves from data integrity to path construction, then from paths to two different forms of evidence. Markov attribution quantifies contribution within observed journeys. The exposed/unexposed comparison measures differences in conversion rates between users who saw a particular channel and users who saw other channels but not that one. These are useful together, but they answer different questions and must not be conflated.