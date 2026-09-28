### Limitations

- **No randomized experiment:** The supplied data does not contain randomized treatment assignment, geography, PSA, or ghost-ad controls. Causal incrementality cannot be inferred from the observed comparisons.
- **Observational selection bias:** Exposed and unexposed users may differ in important, unmeasured ways.
- **Model dependency:** Markov credit depends on observed journeys, the treatment of repeated paths, transition construction, and other modeling choices.
- **Incomplete reproducibility:** The source code used to produce `markov_results.csv` was not supplied, so the exact result-generation process cannot be fully audited or rerun from the available files.
- **Outcome definition:** The units and financial definition of `credited_revenue` require verification before financial reporting.
- **Short recorded journeys:** A median of one touch may reflect the measurement window, identity resolution, or channel coverage as well as actual customer behavior.

### Future scope

| Priority | Next step | Expected value |
|---|---|---|
| Causal measurement | Run a randomized geo-holdout, PSA, or ghost-ad experiment | Estimate true incremental conversions or revenue |
| Observational robustness | Add propensity weighting, matching, doubly robust models, and sensitivity analysis | Reduce and quantify selection-bias risk |
| Financial depth | Add revenue, margin, lifetime value, returns, and retention | Optimize toward business value, not only conversions |
| Media efficiency | Join spend, reach, frequency, and saturation data | Estimate marginal ROAS and budget response |
| Reproducibility | Version the Markov implementation and model parameters | Enable auditability and repeatable refreshes |
| Data operations | Add schema checks, freshness alerts, lineage, and scheduled refreshes | Improve trust and reliability at scale |

### Conclusion

This project demonstrates a well-structured approach to marketing attribution. It starts with data-quality controls, constructs conversion-bounded and chronological customer journeys, includes non-conversion paths, and combines model credit with statistical evidence in a usable Power BI dashboard.

The central conclusion is intentionally disciplined: attribution models describe contribution within observed data, while controlled experiments estimate causal incrementality. The most responsible path forward is to use the current results to focus investigation and experiment design—especially for Channel A and the F/C pair—then use randomized evidence before changing budgets at scale.

---

## Appendix — Files referenced

```text
Criteo_Dash.pbix
data_export.csv
incrementality_results.csv
incrementality_test.py
markov_results.csv
SQL_Queries/Cleaning dim_campiagn.sql
SQL_Queries/Initial_query.sql
SQL_Queries/journey_paths.sql
SQL_Queries/non_converting_paths.sql
```

> The report is written from the supplied project materials. Any deployment, publication, or financial use should include a final data-owner review and validation of source definitions.
