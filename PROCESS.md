# Research process and selected results

[Overview](README.md) · [Solution](SOLUTION.md) · [Full historical log](docs/RESEARCH_LOG.md)

## Start with the data

I investigated input distributions, numerical ordering, changes over time and relationships between the two targets before expanding the model. Some interpretations of the anonymised inputs proved too strong: price-like values were not necessarily comparable raw prices, and useful correlations did not reveal the undisclosed target formula.

## Establish a reference

The recurrent baseline provided a practical way to learn temporal structure. Later comparisons tested additional event/flow features, head fine-tuning and state-dependent context. A useful comparison required the same sequences, scoring mask and prediction aggregation.

## Keep the comparisons matched

The following entries are recorded in the historical log on the common screen of **300 sequences and 580,714 scored rows**. WP denotes the reported weighted-correlation score.

| Recipe | Masked WP |
| --- | ---: |
| Original uploaded reference | 0.645729 |
| Base ensemble plus scored-row head fine-tuning | 0.646531 |
| Heads/flow parents | 0.625001 |
| Heads/flow plus scored-row fine-tuning | 0.625703 |
| Larger heads/flow plus scored-row fine-tuning | 0.627891 |
| Ordinary regime control | 0.624933 |
| Constant FiLM context | 0.627127 |
| Changing FiLM context | 0.623985 |

The base fine-tuning contrast was +0.000802, with a reported 95% sequence interval [+0.000455, +0.001130]. Changing versus constant FiLM context was -0.003143, interval [-0.004986, -0.001297]. These intervals condition on the fitted models and validation history; they do not account for all model-selection attempts or future distribution shift.

The weaker heads/flow recipes changed more than one component, so their difference from the base cannot be attributed solely to architecture. Feature gains in a Ridge model also mostly failed to yield a clear additional gain when stacked on the frozen GRU.

## What I would carry forward

- Preserve input identities and neutral feature names when semantics are uncertain.
- Treat a useful association, incremental model improvement and leaderboard outcome as separate claims.
- Prefer controlled comparisons over accumulating untested components.
- Track sample coverage and previous validation exposure before calling a dataset untouched.
- Benchmark the entire streaming callback, including state updates and warm-up handling.

The final placement was 830. The experiments are retained because they explain the modelling decisions and limits, rather than implying that every attempted idea improved the submission.
