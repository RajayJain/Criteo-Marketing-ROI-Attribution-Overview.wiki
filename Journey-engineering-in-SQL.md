### Conversion-bounded windows

The journey-stitching query ranks each user’s conversions in timestamp order and uses a `LAG` window function to obtain the previous conversion time. Impressions are joined to the current conversion only when they occurred on or before the conversion and after the user’s previous conversion, if one exists.

Conceptually, the journey window is:

```text
(previous conversion timestamp, current conversion timestamp]
```

This interval is a deliberate design choice. It gives each conversion its own set of touchpoints and prevents the same impression from appearing in more than one converted journey for the same person.

### Ordered path construction

For each conversion, impressions are ordered by `impression_ts` and assigned a touch position. The query then creates:

- a channel path with `STRING_AGG(pseudo_channel, ' > ' ORDER BY touch_position)`;
- a campaign path in the same order;
- total touch count;
- total journey spend;
- first and last touch timestamps; and
- first-touch and last-touch flags for quick diagnostic comparisons.

This structure is more informative than a simple campaign aggregate because it preserves sequence. Sequence is essential for attribution models that assess the role of a channel in the context of what came before and after it.

### Non-converting users

The non-converting-path query identifies users who have recorded impressions but no matching conversion record. It gathers all of their chronological touchpoints and creates one path per user. These paths are required to represent the non-conversion side of the journey population.

For a Markov workflow, converted paths lead to a conversion absorbing state while non-converting paths lead to a `Null` absorbing state. The supplied SQL output provides the channel paths; the downstream modeling step should explicitly append the outcome state when building transition sequences.

### Why this engineering matters

Reliable attribution begins with reliable journeys. Incorrect ordering, duplicated joins, unbounded conversion windows, or omission of non-converting paths can bias model credit. The SQL layer addresses the first three risks directly and supplies the required population for the fourth. It also keeps the logic transparent enough for a reviewer to audit each transformation.