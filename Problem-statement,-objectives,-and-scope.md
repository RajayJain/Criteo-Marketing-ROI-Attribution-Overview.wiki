### Problem statement

Marketing teams need to decide where advertising investment is most effective. A last-touch approach awards all conversion credit to the final interaction, even when an earlier channel created awareness or moved a user toward conversion. This can lead to overinvestment in closing channels and underinvestment in channels that support or initiate the journey.

The central question for this project is:

> How can campaign-impression and conversion data be transformed into reliable customer journeys, channel-attribution insights, and dashboard-ready recommendations?

### Objectives

The project has six practical objectives:

- Build a clean one-to-one campaign-to-pseudo-channel mapping.
- Reconstruct chronological user journeys without reusing touches across repeat conversions.
- Include non-converting users so attribution analysis does not focus only on successful paths.
- Compare channel contribution using a Markov removal-effect approach.
- Quantify channel-level exposed-versus-unexposed conversion-rate differences.
- Present the analysis in a clear and reusable Power BI dashboard.

### In scope

| Area | Included work |
|---|---|
| Data preparation | Campaign mapping validation and defensive deduplication |
| Journey construction | Ordered conversion and non-conversion path tables |
| Attribution | Markov removal-effect result review and comparison-ready output |
| Statistical analysis | Two-proportion z-test, confidence interval, p-value, and significance flag |
| Reporting | Power BI dashboard and CSV result exports |

### Out of scope

The supplied materials do not establish a randomized treatment design, a geo field, or a ghost-ad/PSA control group. Therefore, the project does **not** make a causal claim about incrementality. It also does not provide the source implementation that generated `markov_results.csv`; the report documents and interprets the supplied result file without presenting that implementation as reproducible code.

### Deliverables

The project consists of a Power BI dashboard (`Criteo_Dash.pbix`), SQL transformation scripts, a Python observational-lift script, and CSV outputs for journey paths, Markov attribution, and lift testing. Together, these assets form an end-to-end analytical workflow from raw event data to decision support.