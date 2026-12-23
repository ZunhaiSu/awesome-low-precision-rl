# What can a mismatch score tell us?

[Survey PDF](../Survey.pdf) · [Figure index](FIGURES.md) · [Evidence from prior work](COMPARISONS.md)

| Question | What varies? | Outcome |
|:--|:--|:--|
| [How far does the gradient turn?](../Survey.pdf#page=7) | Which ratio determines clipping, with responses and advantages fixed | Cosine distance between full parameter gradients |
| [Is a switch useful?](../Survey.pdf#page=38) | One real update from a common optimizer state, with each of ten candidate batches | Signed accuracy gain on new questions per decision |
| [When should we regenerate a batch?](../Survey.pdf#page=40) | Timing of one redraw per ten updates, with each policy generating its own training responses | Mean accuracy per answer after 40 updates |

The full overlap uses the vocabulary distribution. The online gate uses the sampled-token approximation. The online and one-step evaluations use disjoint sets of 512 GSM8K questions.

## Online selection

All six policies start from the same Qwen3-1.7B weights. Each pair shares question order and random streams within a seed. The fixed policies use their original FP8 batches. Every redraw policy uses combined clipping, regenerates all answers for the selected batch from the same frozen weights, and recomputes advantages. The four redraw policies each spent 16 replacements across four seeds.

| Policy | Step 20 (%) | Step 40 (%) | Strict at 40 (%) | Slot 10 | Mean seconds |
|:--|--:|--:|--:|--:|--:|
| Fixed combined | 75.27 | 77.23 | 66.00 | — | 646.7 |
| Fixed separate | 72.01 | 73.67 | 71.69 | — | 599.1 |
| Uniform → BF16 | 74.04 | 77.34 | 67.74 | 3/16 | 692.0 |
| Log gap → BF16 | 73.64 | 75.72 | 68.02 | 11/16 | 690.0 |
| Proxy → BF16 | 74.58 | 76.93 | 67.54 | 9/16 | 691.4 |
| Proxy → FP8 | 75.05 | 77.69 | 59.05 | 8/16 | 704.7 |

Training times include the common diagnostic overhead and discarded responses. Checkpoint evaluation is excluded. A matched number of redraws can take different amounts of time.

[![Redraw positions and accuracy gains across paired seeds](../figures/readme/online-redraws.png)](../Survey.pdf#page=40)

**Trigger calibration.** With *r* positions remaining, the gate compares its score with the 1 − 1/*r* quantile of 40 pilot batches. Every block that reaches slot ten must use its remaining redraw. The FP8 control can change later model states and trigger times, so it cannot isolate the effect of precision at a fixed history.

**Primary contrast.** For BF16 redraws, proxy timing minus uniform timing was −0.415 points at step 40. The four seed differences were −1.07, −0.15, −1.12 and +0.68 points. A crossed bootstrap resampling seeds and questions gave a descriptive 95% interval of [−1.611, +0.818]. The step-20 estimate was +0.55 [−0.66, +1.64]. Four seeds leave substantial uncertainty.

**What counts as correct?** Both scorers require an end token. The strict scorer also requires a canonical integer in the prescribed final-line format. Under that condition the primary contrast was −0.20 [−6.31, +7.37] points. The separate-minus-combined difference in the fixed arms changed from −3.56 to +5.69 points. Of 8,192 answers per arm, 920 under combined clipping and 162 under separate clipping passed only the numeric check. Boxed answers accounted for 546 and five of these cases, respectively. This sensitivity limits conclusions about reasoning quality.

## Comparisons worth running next

| Decision | Evidence motivating the question | A useful control |
|:--|:--|:--|
| Align execution or preserve fidelity? | miniTE and MXFP8 change how each path computes probabilities. | Vary learner and sampler precision independently on fixed prefixes and compare both with the same high-precision reference. |
| Did an update reach the sampler? | Stochastic rounding and Draw Once distinguish export noise from parameter movement. | Replay a weight sequence with shared and fresh rounding draws. Repeat at frozen weights. |
| Which layers merit storage? | TRACE varies how many layers retain rounding information. | At equal bytes, compare fixed layers with layers chosen from earlier batches, including transfer and scoring time. |
| When should the gate adapt? | ACRL uses a first-step reference. TRIAGE considers persistent directional errors. | Compare fixed and moving thresholds with a last-slot rule at matched intervention counts. |
| Can a short stress test predict long-run behavior? | Score Centering uses severe short-run mismatch as a proxy. | Vary severity and duration separately. Record first attainment of a target and later losses of that target. |
| When are fresh histories essential? | GRACE, InterQ-RL and KV4-RL expose different dependencies on prefixes and cache state. | Compare fixed prefixes with fresh multi-turn episodes and vary context length separately from concurrency. |

The [study catalog](CATALOG.md) gives paper links. The online experiment covers one model, a single benchmark and 40 updates. It leaves FP4, other architectures and equal-time training open.
