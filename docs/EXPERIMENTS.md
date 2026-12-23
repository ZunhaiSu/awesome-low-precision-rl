# What can a mismatch score tell us?

[Survey PDF](../Survey.pdf) · [Figure index](FIGURES.md) · [Evidence from prior work](COMPARISONS.md)

| Question | What varies? | Outcome |
|:--|:--|:--|
| [How far does the gradient turn?](../Survey.pdf#page=7) | Which ratio determines clipping, with responses and advantages fixed | Cosine distance between full parameter gradients |
| [Is a switch useful?](../Survey.pdf#page=38) | One real update from a common optimizer state, with each of ten candidate batches | Signed accuracy gain on new questions per decision |
| [Can one position drive the difference?](../Survey.pdf#page=40) | Suppress one disputed token by contribution or uniform draw | Gradient distance, visible update and accuracy within each rule |
| [Does precision help on a fresh draw?](../Survey.pdf#page=41) | Keep the original FP8 batch, redraw at FP8 or redraw at BF16 | Accuracy after one combined-clipping update |
| [When should we regenerate a batch?](../Survey.pdf#page=42) | Timing of one redraw per ten updates, with each policy generating its own training responses | Mean accuracy per answer after 40 updates |

The diagnostic 1 − Ω is a cosine distance in stacked logit space. Its first test asks how well it predicts a different distance, measured between full parameter gradients before AdamW. Its second test asks whether using that signal to pick one of ten batches improves accuracy.

The full overlap uses the vocabulary distribution. The online gate uses the sampled-token approximation. The online and one-step evaluations use disjoint sets of 512 GSM8K questions.

## After the optimizer

[Figure 21](../Survey.pdf#page=38) follows the 120 paired fifth updates from the selection test. For each of twelve runs, the FP8 sampler and the BF16 anchor both came from the initial checkpoint. After four learner updates they still supplied the responses and anchor scores for ten alternative fifth steps. The ten candidates share the same starting state within a run. We reuse all 120 candidate batches across stages. The earlier [virtual updates](../Survey.pdf#page=37) use a different replay sample.

| Quantity compared between the two clipping rules | Mean within-state Spearman correlation with 1 − Ω |
|:--|--:|
| Gradient cosine distance | 0.859 |
| FP32 AdamW increment cosine distance | 0.875 |
| BF16 increment cosine distance | 0.876 |
| Fraction of paired generations with different token sequences | 0.057 |
| Fraction with different correctness | 0.002 |
| Signed difference in observed accuracy | −0.023 |

Each distance compares the two branches at one stage. For FP32 and BF16, we subtract the common starting weights in the corresponding precision. Global gradient clipping changed cosine distance by at most 1.3 × 10⁻⁹. AdamW reduced it in 120 of 120 pairs. Its median across pairs fell from 0.356 to 0.118 and rose to 0.141 after BF16 conversion. The mean rank correlation between gradient distance and BF16 increment distance was 0.966. In the separate [virtual updates](../Survey.pdf#page=37) at 1.7B, the correlation of 1 − Ω with BF16 increment distance was 0.375, versus 0.876 here. The virtual comparison ranks eight batches within task and seed. The real updates rank ten candidates within each GSM8K state.

### Scoring the same weights

For each state, we took the first pre-update answer to each question and compared the next-token probabilities after 0, 8, 24 and 48 tokens, wherever available. The first 32 questions gave 1,507 prefixes. We expanded this exploratory measurement to 128 questions and 5,940 prefixes after seeing the initial results. The additional 96 reuse the same endpoints.

| Divergence between rules | Mean, all 128 | Rank correlation, first 32 | Additional 96 | All 128 | Agreement between halves |
|---|---:|---:|---:|---:|---:|
| Total variation, BF16 | 0.01062 | 0.001 | 0.063 | 0.065 | 0.213 |
| Total variation, FP32 | 0.00197 | 0.581 | 0.537 | 0.554 | 0.976 |
| Jensen–Shannon, BF16 | 0.000865 | 0.116 | 0.090 | 0.135 | 0.024 |
| Jensen–Shannon, FP32 | 0.0000376 | 0.546 | 0.545 | 0.552 | 0.977 |

We average each divergence over prefixes per candidate. The next three columns give mean within-state Spearman correlations with 1 − Ω. The last compares the divergence rankings across two sets of 64 questions. In 11 of 12 states, FP32 increased the correlation with total variation. The paired increase averaged **+0.489** [0.270, 0.755] across states. Agreement between halves increased in all twelve. The exploratory 95% interval resamples states 10,000 times with questions fixed.

We promoted the exact stored BF16 values to FP32 for the second pass, disabled TF32 and normalized both sets of logits in FP64. The forward kernels can differ. The comparison measures sensitivity to the execution path. Both the original training and the generation of test answers remained unchanged.

## Why a large change can have a small signed gain

We reused the 120 candidate fifth updates in two exploratory checks. Both concern switching clipping rules. No batch was regenerated in these checks.

| Measure | Largest 1 − Ω in each state | Other candidates |
|:--|--:|--:|
| Batches | 12 | 108 |
| Active tokens with different clipping masks | 3.166% | 3.215% |
| Median largest-token share | 85.36% | 25.21% |
| Mean parameter-gradient cosine distance | 0.824 | 0.348 |
| Paired answers with different correctness | 4.58% | 4.70% |

The largest-token share divides the largest squared logit-gradient contribution by the sum over tokens with different masks. It describes the stacked **logit** gradient difference. Shared model parameters can combine those contributions differently.

Choosing the largest measured parameter-gradient distance instead of estimating it gave a mean within-state rank correlation of +0.013 with signed accuracy gain. The selected updates corrected 291 answers and lost 290 correct answers. Their gain over a uniformly chosen switch was +0.006 percentage points per decision [−0.057, +0.068]. The two draws gave a mean rank correlation of 0.062 for observed gains. Sampling noise may attenuate the relationship with signed gain. This check gives no upper bound on the performance of other selectors. [Tables 27 and 28](../Survey.pdf#page=39) distinguish the primary test from the exploratory comparisons.

## One disputed token

[![Targeted versus uniform suppression at a single position](../figures/readme/token-interventions.png)](../Survey.pdf#page=40)

The two masks disagreed at a median of 309 positions. We kept the response, advantages, masks, length normalization and optimizer state fixed. We set both coefficients to zero at one disputed position chosen either uniformly or by its contribution to the squared difference of the stacked logit gradients (Equation 8). The batch score Ω aggregates tokens. The intervention uses the contribution of one token.

| Targeted minus uniform | Mean difference | Exploratory 95% interval |
|---|---:|---:|
| Gradient cosine distance | −0.0925 | [−0.1137, −0.0717] |
| FP32 increment distance | −0.0249 | [−0.0301, −0.0198] |
| BF16 increment distance | −0.0163 | [−0.0194, −0.0133] |
| Total variation on the first 32 questions in BF16 | +0.00012 | [−0.00038, +0.00057] |
| Combined clipping accuracy (pp) | −0.020 | [−0.251, +0.225] |
| Separate clipping accuracy (pp) | +0.042 | [−0.326, +0.423] |

The first four rows measure differences between rules. Accuracy compares the two selections within a rule, using two answers per question on 128 held-out GSM8K problems. We resampled the twelve states and, for accuracy, crossed them with resampled questions. The intervals condition on one random draw per batch. These exploratory comparisons have no multiplicity correction.

Only the active rule loses a contribution. Targeted suppression affected combined clipping in 33 batches and separate clipping in 87, versus 24 and 96 for uniform suppression. Across the 79 pairs affecting the same rule, targeting reduced the gradient distance in 74 and the BF16 increment distance in 78. This post hoc check matches the branch and count, while the size of the contribution varies. [Table 29](../Survey.pdf#page=40) compares both selections and three coefficient caps with the original update.

## One-step redraws

[![One-step accuracy changes and targeting gains](../figures/readme/redraw-contrasts.png)](../Survey.pdf#page=41)

We evaluated three alternatives at each of the same 120 fifth-step candidates. **A** retained the original FP8 training responses. **B** drew fresh responses at FP8. **F** used BF16 with the same training questions, frozen weights and new Gumbel stream as B. All branches used a BF16 cache. Each used its own tokens, behavior probabilities, learner scores and group advantages to take one combined-clipping update from the same AdamW state.

The learners answered the same 512 held-out GSM8K questions twice at BF16 with paired evaluation randomness. We reused 122,880 A answers and generated 245,760 B and F answers combined. Accuracies were 67.347% (A), 67.450% (B) and 67.382% (F). Averaging the absolute old–sampler log gap first over sampled tokens and then over batches gave 0.0546 for B and 0.0083 for F.

| Action | Mean change over all candidates (pp) | Gain from targeting one in ten (pp per decision) |
|:--|:--|:--|
| F − B · raise precision on a new draw | −0.0684 [−0.2856, +0.1481] | +0.0093 [−0.0527, +0.0729] |
| B − A · draw again at FP8 | +0.1034 [−0.1050, +0.3076] | −0.0128 [−0.0786, +0.0571] |
| F − A · replace an existing FP8 batch | +0.0350 [−0.1961, +0.2596] | −0.0035 [−0.0702, +0.0647] |

Within each state, we subtracted the mean contrast across ten alternatives from the contrast at the largest original 1 − Ω and divided by ten. This gives the expected gain per decision at a 10% allocation rate. We averaged over twelve states. Paired 95% intervals independently resample states and evaluation questions 10,000 times. The point estimates add across contrasts. Their interval endpoints need not.

For F − B, the mean within-state rank correlation of 1 − Ω with accuracy change was −0.041. Strict scoring gave +0.0073 points per decision [−0.0617, +0.0745]. For F − A, **283 wrong answers became correct and 283 correct answers became wrong** among the 12,288 answer pairs on the selected batches. This exploratory follow-up reuses the training states and evaluation questions. It tests selection without an online threshold and leaves the interaction of clipping rule and rollout precision open.

## Matched redraws

[![Matched gradient distances and online accuracy after forty updates](../figures/readme/precision-and-accuracy.png)](../Survey.pdf#page=42)

At each intervention, we held the learner, frozen sampler and questions fixed. Fresh FP8 and BF16 samples shared a new stream of Gumbel draws. Each supplied its own answers, log probabilities and advantages. We computed the cosine distance D between combined and separate clipping gradients within that batch. Only the BF16 redraw advanced these training paths.

| Selection rule | Original FP8 | Fresh FP8 | Fresh BF16 | BF16 minus fresh FP8 | Decreases |
|:--|--:|--:|--:|--:|--:|
| Uniform | 0.3371 | 0.3489 | 0.0921 | −0.2567 | 14/16 |
| Mean absolute log gap | 0.4734 | 0.4131 | 0.1035 | −0.3095 | 16/16 |
| Sampled-token proxy | 0.5329 | 0.4432 | 0.0902 | −0.3530 | 14/16 |

Under proxy selection, another FP8 draw already reduced mean D by 0.0897. Comparing the two fresh draws isolates the local contrast at matched states. The mean absolute log gap fell from 0.04706 to 0.00786 and branch disagreement from 3.44% to 0.69% of active tokens. Each row conditions on the states that policy visited. The rows cannot rank the three timing rules.

## Online selection

All six policies start from the same Qwen3-1.7B weights. The four redraw arms apply combined clipping on both retained and replaced batches. The sampler and proximal anchor refresh before steps 1, 6, 11 and every fifth step thereafter. Each pair shares question order and random streams within a seed. The fixed policies use their original FP8 batches. Every redraw policy uses combined clipping, regenerates all answers for the selected batch from the same frozen weights, and recomputes advantages. The four redraw policies each spent 16 replacements across four seeds.

| Policy | Step 20 (%) | Step 40 (%) | Strict at 40 (%) | Slot 10 | Mean seconds |
|:--|--:|--:|--:|--:|--:|
| Fixed combined | 75.27 | 77.23 | 66.00 | — | 646.7 |
| Fixed separate | 72.01 | 73.67 | 71.69 | — | 599.1 |
| Uniform → BF16 | 74.04 | 77.34 | 67.74 | 3/16 | 692.0 |
| Log gap → BF16 | 73.64 | 75.72 | 68.02 | 11/16 | 690.0 |
| Proxy → BF16 | 74.58 | 76.93 | 67.54 | 9/16 | 691.4 |
| Proxy → FP8 | 75.05 | 77.69 | 59.05 | 8/16 | 704.7 |

Training times include the common diagnostic overhead and discarded responses. Checkpoint evaluation is excluded. A matched number of redraws can take different amounts of time.

[![Redraw positions and accuracy gains across paired seeds](../figures/readme/online-redraws.png)](../Survey.pdf#page=42)

**Trigger calibration.** With *r* positions remaining, the gate compares its score with the 1 − 1/*r* quantile of 40 pilot batches. Every block that reaches slot ten must use its remaining redraw. Replaying the full-vocabulary score with its own thresholds on the observed proxy histories gives the same first trigger in 16 of 16 blocks. Nine reached the mandatory last slot. This offline calculation adds no seventh training arm. The FP8 control can change later model states and trigger times, so it cannot isolate the effect of precision at a fixed history.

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
