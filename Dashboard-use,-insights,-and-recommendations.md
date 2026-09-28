### Power BI dashboard

The supplied Power BI file contains a dashboard page with 19 visual containers. Its components include a slicer, four card visuals, a clustered-column chart titled **“Credited Revenue by Channel — 6 Attribution Models Compared,”** a chart titled **“Conversions by Number of Touches,”** and a detailed table. These elements support executive summary, model comparison, journey-depth analysis, and record-level inspection in one place.

![](https://github.com/RajayJain/Criteo-Marketing-ROI-Attribution-Overview/blob/a97efd32f803553999c673687131b9b93c6919bb/data/Criteo.png)

The dashboard should be used as an exploration and communication layer—not as a replacement for validation. A user should filter and compare results, then trace any surprising result back to its journey data, spend context, targeting design, and statistical limitations.

### Recommendations

1. **Prioritize Channel A for controlled validation.** Channel A combines high Markov credit with the largest significant positive observed association. It is a strong candidate for a geo-holdout, ghost-ad, or other randomized study.
2. **Investigate the F/C channel pair.** They receive 39.5% of Markov credit combined. Review their spend, reach, audience overlap, frequency, and position in paths before taking action.
3. **Do not downgrade Channel F solely from the lift comparison.** It has the highest Markov credit but no statistically significant positive observed lift. The mismatch is a useful prompt to inspect sequencing and confounding rather than a reason to declare the channel ineffective.
4. **Treat D and E as diagnostic priorities.** Their negative observed associations may be caused by low-intent audiences, late-funnel sequencing, frequency issues, or confounding. A controlled test is required to distinguish among these explanations.
5. **Segment recommendations by touch count.** Because short paths dominate the export, analyze one-touch and multi-touch journeys separately. A channel may contribute differently within each group.

### Suggested decision process

```text
Use dashboard to identify a channel pattern
        ↓
Check data quality, spend, reach, and path position
        ↓
Form an experimentable hypothesis
        ↓
Run randomized holdout / geo test
        ↓
Use incremental outcome and business constraints for budget decision
```

This process prevents attribution credit from being mistaken for incremental return on investment. It preserves the value of the dashboard while keeping business actions grounded in causal evidence.