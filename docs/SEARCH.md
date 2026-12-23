# Search coverage

[Search strings](../Survey.pdf#page=19) · [Study coverage](../Survey.pdf#page=25) · [Vocabulary check](../Survey.pdf#page=26) · [Record-level CSV](../data/search-coverage.csv)

Six supplementary searches returned 748 hits and 557 distinct arXiv records. They located 29 of the 32 primary studies. We subsequently checked how much a filter requiring three concepts in the title or abstract would have missed. The filter identified 53 records and missed seven of the 29 primary studies in the search results. It would have missed QuRL despite its direct comparison of clipping rules.

| Terms present | Primary studies | Diagnostics | Related comparisons | Outside the selected index | Total |
|---|---:|---:|---:|---:|---:|
| Precision, RL and disagreement | 22 | 1 | 5 | 25 | 53 |
| Precision and RL only | 2 | 0 | 2 | 132 | 136 |
| RL and disagreement only | 5 | 1 | 11 | 110 | 127 |
| Other combinations | 0 | 0 | 0 | 241 | 241 |
| **Distinct records** | **29** | **2** | **18** | **508** | **557** |

The CSV lists the version, query IDs, three binary flags and relationship to the study index. The last column groups the 25 additional three-concept hits by scope. The filter was applied after study selection. Its results depend on the vocabulary and the six searches. We cannot reconstruct every original screening decision or estimate recall across the literature.

## Matching the three concepts

Concatenate the archived title and abstract with a space. Apply Unicode NFKC normalization, lowercase the result and replace en dashes and nonbreaking hyphens with ASCII hyphens. Test each pattern independently with Python regular expressions. A match anywhere in either field gives a value of one.

### Precision

```text
quantiz|quantis|low[- ]?(?:bit|precision)|mixed[- ]?precision|(?:nv|mx)?(?:int|fp)[48]|\b[1248][ -]?bit|w[48]a[48]|\brounding\b
```

### RL

```text
reinforcement|\brl\b|\b(?:rlhf|rlvr|grpo|ppo|gspo|dapo)\b|roll[- ]?out|policy optimi
```

### Disagreement

```text
mismatch|discrepan|divergen|off[- ]?policy|align(?:ment|ed)? (?:the )?(?:train|rollout|infer)|importance (?:weight|sampl)|inconsisten|staleness|log[- ]?prob|\brounding\b|bit[- ]?exact|bitwise|training[- ]inference|train[- ]inference|training[- ]rollout|train[- ]rollout
```
