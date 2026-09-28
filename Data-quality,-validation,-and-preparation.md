### Campaign-dimension cleanup

The campaign mapping is a high-risk part of the data model because duplicate `campaign_id` values could multiply impressions during a join. The cleanup script first checks for duplicate campaign IDs and then materializes a deduplicated table using one row per `campaign_id`. The journey queries also repeat this deduplication defensively before joining to the campaign dimension.

This safeguard is important: a duplicated campaign mapping would overstate touch counts and total spend, alter channel paths, and distort attribution results. The repeatable SQL pattern creates a clear data-quality control at the point where campaign codes become analytical channels.

### Export validation results

The supplied journey export was profiled across its core analytical fields.

| Validation check | Result | Interpretation |
|---|---:|---|
| Missing `conversion_id` values | 0 | Every row can be tied to a conversion record |
| Missing `uid` values | 0 | User-level journey grouping is possible |
| Missing conversion timestamps | 0 | Chronological ordering is available |
| Missing channel paths | 0 | Every exported conversion has a route through the channel taxonomy |
| Duplicate conversion IDs | 0 | No duplicated conversion rows were found |
| Path/touch reconciliation | 8,571 of 8,571 | Every path’s channel count matches `total_touches` |

The observed path-length distribution is concentrated at one touch: 6,316 of 8,571 conversion paths have a single recorded touch. There are 1,546 two-touch paths, 448 three-touch paths, and progressively fewer longer paths. The data is therefore suitable for path analysis, but the interpretation should recognize that a large share of conversions are not multi-touch in the recorded window.

### Additional controls for production

Before a scheduled production refresh, the project should add automated tests for duplicate impression IDs, invalid or future timestamps, negative spend, unmatched campaign IDs, unexpected pseudo-channel labels, duplicate joins, and daily/weekly volume anomalies. It should also maintain data lineage documenting source systems, transformation owners, refresh cadence, retention requirements, and access controls for pseudonymous user identifiers.

### Privacy note

The user field is pseudonymous in the supplied files. Even so, it should be treated as user-level data and governed under the organisation’s privacy, consent, retention, and access-control policies. Raw user-level exports should not be published to a public repository without a documented authorization and data-sharing review.
