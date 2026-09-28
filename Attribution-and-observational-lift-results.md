### Markov removal-effect results

Markov attribution estimates the importance of a channel by measuring how the probability of reaching conversion changes when that channel is removed from the observed transition system. This makes it a useful alternative to rules that award all credit to the first or last touch.

![Markov attribution credit share by channel](https://github.com/RajayJain/Criteo-Marketing-ROI-Attribution-Overview/blob/a97efd32f803553999c673687131b9b93c6919bb/data/markov-credit-share.png)

| Rank | Channel | Removal effect | Credit share | Credited revenue* |
|:---:|---|---:|---:|---:|
| 1 | Channel F | 0.00574 | 19.81% | 85.29 |
| 2 | Channel C | 0.00570 | 19.68% | 84.72 |
| 3 | Channel A | 0.00546 | 18.86% | 81.22 |
| 4 | Channel D | 0.00459 | 15.87% | 68.32 |
| 5 | Channel B | 0.00405 | 13.98% | 60.20 |
| 6 | Channel E | 0.00342 | 11.80% | 50.80 |

\*Values are reported as stored in `markov_results.csv`; their currency and financial definition should be verified before use in external financial reporting.

### Observational lift results

The Python script creates a user-level population by combining converted and non-converted path files. For each channel, it compares conversion rates for users exposed to the channel with users who were exposed to other channels but never the selected one. It calculates a two-proportion z-statistic, a two-sided p-value, and an unpooled 95% confidence interval for the difference in proportions.

| Channel | Relative lift | Difference | 95% CI | p-value | Significant at 5%? |
|---|---:|---:|---:|---:|:---:|
| Channel A | +18.02% | +0.50 pp | +0.27 to +0.72 pp | <0.001 | Yes |
| Channel C | +11.59% | +0.32 pp | +0.11 to +0.53 pp | 0.002 | Yes |
| Channel B | +5.81% | +0.16 pp | −0.07 to +0.40 pp | 0.168 | No |
| Channel F | −1.71% | −0.05 pp | −0.25 to +0.15 pp | 0.630 | No |
| Channel E | −9.49% | −0.27 pp | −0.50 to −0.05 pp | 0.022 | Yes |
| Channel D | −13.06% | −0.38 pp | −0.58 to −0.18 pp | <0.001 | Yes |

### Interpretation guardrail

These lift results are **observational and correlational**. Users who see a channel may differ from users who do not in ways that also influence conversion: intent, eligibility, audience targeting, frequency, time of exposure, or unmeasured campaign factors. Statistical significance indicates that the observed difference is unlikely to be random sampling variation under the test assumptions; it does not establish that channel exposure caused the difference.