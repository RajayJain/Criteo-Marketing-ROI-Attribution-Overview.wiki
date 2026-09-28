### Business context

Digital advertising journeys are rarely linear. A customer can be exposed to several campaign channels before purchasing, which means a simple last-click or last-touch model can understate the contribution of earlier or assisting touchpoints. This project develops a structured marketing-attribution workflow for analysing customer journeys, comparing channel contributions, and presenting results in a Power BI dashboard.

The workflow combines three complementary perspectives:

1. **Journey stitching in SQL** reconstructs the ordered channel sequence leading to each conversion.
2. **Markov removal-effect attribution** estimates the relative contribution of each channel within observed conversion and non-conversion paths.
3. **Exposed-versus-unexposed conversion-rate testing** identifies observational lift signals that can be used to prioritize future experiments.

The supplied conversion-journey export contains **8,571 unique conversion records** from **8,373 unique users**, spanning **1–31 January 2024**. The analysis covers six pseudo-channels: Channels A, B, C, D, E, and F. The Power BI dashboard makes the results accessible through KPI cards, filtering, a model-comparison chart, a touch-count chart, and a results table.

### Headline findings

- **Channels F and C** receive the greatest Markov credit share, at **19.81%** and **19.68%**, respectively. Together, they account for **39.5%** of model credit.
- **Channel A** is the strongest candidate for validation: it receives **18.86%** Markov credit and has the largest positive observed lift, **+18.02%** relative lift or **+0.50 percentage points**.
- **Channel C** also has a statistically significant positive observed association: **+11.59%** relative lift or **+0.32 percentage points**.
- **Channels D and E** have statistically significant negative associations in the observational test. This is a diagnostic result, not evidence that these channels cause harm.
- Journeys are short: the median conversion journey has **one touch**, and the mean is **1.40 touches**. Multi-touch insights should therefore be segmented by journey depth rather than generalized to every conversion.

### Decision statement

The project provides a strong descriptive and diagnostic foundation for channel planning. Markov attribution should be used to understand relative journey contribution; observational lift should be used to develop hypotheses; and controlled experimentation should be used to establish true incrementality before making material budget changes.