<h1 align="center">Awesome Low-Precision RL</h1>

<p align="center">
  <strong>How Low Precision Shapes Policy Updates: A Survey of Training–Rollout Mismatch in LLM Reinforcement Learning</strong><br>
</p>

<p align="center">
  Zunhai Su<sup>1,†,*</sup> · Wei Wu<sup>2,†</sup> · Yifan Zhang<sup>2,†</sup> · Chao Zhang<sup>2</sup> · Yuxuan Sun<sup>2</sup><br>
  He Xiao<sup>1</sup> · Junlin Li<sup>1</sup> · Jing Xiong<sup>1</sup> · Hengyuan Zhang<sup>1</sup> · Chaofan Tao<sup>1</sup> · Jiajun Zhou<sup>1</sup><br>
  Xin Wang<sup>3</sup> · Zhongwei Wan<sup>3</sup> · Zhen Li<sup>4</sup> · Yiming Zhang<sup>4</sup> · Jianchao Tan<sup>2</sup><br>
  Kefeng Zhang<sup>2</sup> · Yuchen Xie<sup>2</sup> · Yik-Chung Wu<sup>1</sup> · Hongxia Yang<sup>4</sup> · Ngai Wong<sup>1,*</sup><br>
  <sup>1</sup>The University of Hong Kong &nbsp;·&nbsp; <sup>2</sup>Meituan Longcat Team<br>
  <sup>3</sup>The Ohio State University &nbsp;·&nbsp; <sup>4</sup>The Hong Kong Polytechnic University<br>
  <sup>†</sup>Equal contribution &nbsp;·&nbsp; <sup>*</sup>Corresponding authors &nbsp; <a href="mailto:zunhai.su@connect.hku.hk">Zunhai Su</a> · <a href="mailto:nwong@eee.hku.hk">Ngai Wong</a>
</p>

<p align="center">
  <a href="Survey.pdf"><strong>Read the survey</strong></a> &nbsp;·&nbsp;
  <a href="https://raw.githubusercontent.com/ZunhaiSu/awesome-low-precision-rl/main/Survey.pdf">Download PDF</a> &nbsp;·&nbsp;
  <a href="https://www.preprints.org/manuscript/202610.2922">Earlier preprint</a> &nbsp;·&nbsp;
  <a href="docs/FIGURES.md">Figures</a> &nbsp;·&nbsp;
  <a href="#paired-fp8-replay">FP8 replay</a> &nbsp;·&nbsp;
  <a href="#paired-policy-updates">One-step test</a> &nbsp;·&nbsp;
  <a href="#online-redraws">Online test</a> &nbsp;·&nbsp;
  <a href="#paper-catalog">Paper catalog</a> &nbsp;·&nbsp;
  <a href="papers/README.md">Reading library</a> &nbsp;·&nbsp;
  <a href="#citation">Cite</a>
</p>

**Can a token lose its gradient before the first update?** A sampler generates a successful response. The learner scores the same tokens in parallel. Even when the two share weights, a numerical difference can put a token on the flat part of the clipping curve. In our [FP8 replay](#paired-fp8-replay), combined clipping suppressed a median **2.8% of tokens** and **29.9% of the squared logit-gradient norm** across 403 eligible groups.

<p align="center">
  <a href="figures/readme/overview.png"><img src="figures/readme/overview.png" width="480" alt="The sampler and learner score the same token at a shared checkpoint. The combined ratio reaches the clipping plateau while the policy ratio remains active. At collection, median shares suppressed by combined clipping were 2.8% of tokens and 29.9% of the squared logit-gradient norm."></a>
</p>

**One token, two ways to intervene.** Suppose a token with positive advantage has sampling probability 0.50 and learner probability 0.65. The combined ratio is **1.30**. Clipping it at **1.20** gives this token zero slope in the policy objective. [Figure 9](Survey.pdf#page=17) works through the example.

- **A · Numerical design** changes how values are represented or computed. Aligning execution (A1) could bring the learner probability to 0.55 and the ratio to **1.10**. Preserving the effect of a weight update during export (A2) serves a different purpose and need not close the gap.
- **B · Learning rules** change how the scores shape an update. The learner can keep **1.30** as a sampling weight (B1) and clip only the ratio to the frozen learner (B2). That second ratio starts at **1.00**, so the term remains active.

## Contents

[Start here](#start-here) · [Taxonomy](#taxonomy) · [Timeline](#development-timeline) · [Measurements](#measuring-mismatch) · [Findings](#research-findings) · [Methods](#comparing-methods) · [Reading routes](#reading-routes) · [Papers](#paper-catalog) · [Contribute](#contribute)

## Start here

The [survey](Survey.pdf) asks when lower precision calls for a different learning rule. Each question below calls for a different comparison.

- **When does the preferred rule change?** Two of nine studies with [matched comparisons](Survey.pdf#page=29) show a reversal that survives rounding. Only one reversal spans bit widths, and that study also changes weighting, masking and clipping.
- **Which batches are sensitive to clipping?** Across twelve Qwen3-1.7B states, the [gradient overlap diagnostic](Survey.pdf#page=7) ranks gradient rotation at **0.86**, versus **0.12** for switch rate. Its rank correlation with observed accuracy gain is **−0.02**. Those gain rankings also vary considerably [across answer draws](Survey.pdf#page=39).
- **Which batches warrant a higher-precision redraw?** With the same random draws, switching from FP8 to BF16 [reduced the log-probability gap by 85%](Survey.pdf#page=41). Targeting batches by gradient sensitivity showed no clear accuracy advantage over random selection, either after one update or in a [40-step test with a proxy](Survey.pdf#page=42).

| Question | Main text | Supporting material |
|---|---|---|
| Which interventions have been tested? | [Intervention map, p. 2](Survey.pdf#page=2) · §3, Tables 1–2 | [Appendix A, pp. 11–13](Survey.pdf#page=11) · Taxonomy, study selection and source tables |
| Why can a token lose its gradient? | §§1–2, Figure 1 | Appendix B, pp. 13–19 · Worked examples of rounding, clipping and reweighting |
| Does the choice of learning rule depend on precision? | §3.3, Figure 3 and Table 3 | [Appendix C, p. 19](Survey.pdf#page=19) · Joint interventions and controls |
| Can equal clipping rates conceal different updates? | §4, Table 4 | Appendix D, pp. 20–22 · Bounds, counterexamples and shared parameters |
| Does a reported gain survive a different task mix? | §5, Table 5 | [Appendix E, pp. 22–24](Survey.pdf#page=22) · Task scores, weighting and time to target |
| Which quantities do different studies actually measure? | §4 and [Table 6](Survey.pdf#page=12) | [Appendix F, pp. 25–28](Survey.pdf#page=25) · Evidence across 32 studies, precision settings and diagnostics |
| Which comparisons are missing? | §§3.3 and 5 | [Appendix G, pp. 29–32](Survey.pdf#page=29) · Matched comparisons across nine studies, task weights and system costs |
| Can we predict how far gradients turn? | [§4.4, Figure 4](Survey.pdf#page=7) | [Appendix H, pp. 33–37](Survey.pdf#page=33) · FP8 replay, held-out errors, virtual updates and batch rankings |
| Does switching help on new problems? | [§5.1, p. 7](Survey.pdf#page=7) | [Appendix I, pp. 38–39](Survey.pdf#page=38) · Paired fifth updates and accuracy on new GSM8K questions |
| Can one token change the update? | [§5.1](Survey.pdf#page=7) | [Appendix I.2, p. 40](Survey.pdf#page=40) · One disputed position versus a random one |
| What does higher precision add to a fresh draw? | [§5.1](Survey.pdf#page=7) | [Appendix I.3, p. 41](Survey.pdf#page=41) · Three alternatives at the same training state |
| When should a batch be redrawn? | [§5.1 and §6](Survey.pdf#page=7) | [Appendix J, p. 42](Survey.pdf#page=42) · Six policies, paired seeds and the timing of BF16 redraws |

## Taxonomy

We classify **individual operations**. An intervention can target the numerical computation, the learning rule, or both. A fixed component receives no separate label. [TRIAGE](https://arxiv.org/abs/2610.07043v2) varies truncated importance sampling (B1) separately from its gate and repair rule (B2). [TRACE](https://arxiv.org/abs/2610.07767v2) compares rounding alignment (A1) against a baseline that bundles two corrections, which leaves their individual effects unresolved.

**Which studies test the combination?** Five of the eight studies spanning both families compare two learning rules in two numerical settings. Four more make that comparison while proposing only learning rules. Diamonds mark the five studies in the middle column that supply matched scores. Each dot marks an operation that the authors propose or vary.

<p align="center">
  <a href="figures/readme/interventions.png"><img src="figures/readme/interventions.png" width="920" alt="The two numerical and two learning interventions flank a matrix of eight studies spanning both families. Five supply a matched comparison."></a>
</p>

| Intervention | What to compare | Examples |
|---|---|---|
| **A1 · Alignment** | Compare the two engines on the same token, prefix and checkpoint. | [Jet-RL](https://arxiv.org/abs/2601.14243v2), [TRACE](https://arxiv.org/abs/2610.07767v2), [IsoExec](https://arxiv.org/abs/2612.27534v1) |
| **A2 · Fidelity** | Compare weights, activations, gradients or exported updates with a higher-precision reference. | [QuRL](https://proceedings.iclr.cc/paper_files/paper/2026/hash/6b4880ced785077159b340710ceb7681-Abstract-Conference.html), [KV4-RL](https://arxiv.org/abs/2610.14448v1), [Draw Once](https://arxiv.org/abs/2611.39082v1) |
| **B1 · Estimation** | Check how weighting or centering changes the gradient estimate at a fixed prefix. | [AIS](https://arxiv.org/abs/2605.13907v1), [Score Centering](https://arxiv.org/abs/2609.20807v1), [Sampler Replay](https://arxiv.org/abs/2611.41862v1) |
| **B2 · Update control** | Identify which constraints, gates or acceptance tests limit a step. | [TRIAGE](https://arxiv.org/abs/2610.07043v2), [QaRL](https://aclanthology.org/2026.findings-acl.841/), [MIPU](https://arxiv.org/abs/2606.29526v1) |

[All 32 studies by operation](figures/readme/taxonomy.png) · [Search coverage](docs/SEARCH.md) · [Why 23 studies contribute no matched comparison](Survey.pdf#page=32)

## Development timeline

<p align="center">
  <a href="figures/readme/timeline.png"><img src="figures/readme/timeline.png" width="900" alt="Selected methods by first public release, with representative interventions and up to three institutional marks per study."></a>
</p>

Dates follow first public release. In [Figure 19](Survey.pdf#page=32), each method links to its reference. Each label from A1 to B2 identifies one intervention, with up to three affiliations per study. The [full map](Survey.pdf#page=12) includes all classified interventions. See the [sources for the institution marks](docs/FIGURES.md#timeline-affiliations-and-organization-marks).

## Measuring mismatch

| Observation | What to check next | Survey |
|---|---|---|
| A log-probability gap grows during asynchronous training. | Rescore the recorded token at the collection checkpoint and at the current checkpoint. Match decoding rules and cache state. | §2.1, Eq. 1 |
| More ratios leave the clipping interval. | Identify the denominator, hold advantages fixed and compare the tokens whose surrogate slope actually changes. | §§2.2 and 4.1, Eq. 3 |
| Training remains stable through the last checkpoint. | Report the training horizon and time above a quality target. A longer run may reveal delayed failure. | §§5.3 and 6.3 |
| Generation speeds up. | Measure held-out quality at equal budget and the time to reach and sustain a target score. | Eq. 10 and Fig. 16 |

## Research findings

**How much does a token count miss?** In [Behavioral Consistency in Machine Learning, Table 3](https://arxiv.org/pdf/2606.07581v2#page=16), 10.65% of FP8 sampling mass falls outside a ratio band of 1 ± 0.2 under FP32 scoring. Whether a token loses its gradient also depends on the sign of its advantage. How much that loss matters depends on the gradient it would have contributed.

**When does a small KL divergence help?** At the first step the learner still matches its frozen copy. Consider draws at a fixed prefix with common support, a clipping width of 0.20 and a sampler-to-learner KL divergence of 0.0001 nats. Excluding ties, at most **0.57%** of draws switch between an active and a flat term when we move the sampling correction outside the clip (Eq. 6). Together, those draws carry at most **0.68%** of the expected importance weight before conditioning on the advantage sign (Appendix D). Neither bound determines the direction of a shared parameter update.

**Later steps depend on distance to the threshold.** As the learner changes, its ratio to the frozen copy can approach a clipping threshold. In the example below, switching the denominator moves each of four tokens across its threshold. Both rules clip one positive and one negative term, yet they retain different tokens. The gradients with respect to the shared logits are 90° apart even as the KL divergence between the sampler and frozen learner tends to zero. The [FP8 replay](#paired-fp8-replay) measures how often the two rules disagree on sampled responses.

<p align="center">
  <a href="figures/readme/thresholds.png"><img src="figures/readme/thresholds.png" width="840" alt="Paired ratios for four tokens straddle 1.20 for positive advantages and 0.80 for negative advantages. Each token switches between active and clipped."></a>
</p>

**What does a 50% clipping rate tell us?** In the [four-action example](Survey.pdf#page=20), two rules each clip half the draws within each advantage sign. One retains actions 2 and 3. The other retains 1 and 4. Across all 256 ordered groups, their expected gradients with respect to shared logits are orthogonal.

### Paired FP8 replay

Of 32 studies, nine contribute comparisons of two rules in two numerical settings and three report gradient or residual angles at the [indexed locations](Survey.pdf#page=12). DLC appears in both sets. Its angle compares predicted and measured gradient residuals in a separate experiment. None of the twelve selected comparisons isolates the ratio inside the clip.

We replayed **the same FP8 responses** with fixed advantages and uncapped correction weights. Only the ratio tested for clipping changed. In Qwen3-1.7B the two rules disagreed on 2.81% of tokens with nonzero advantage at collection and 2.82% after four updates. Over the same period, median cosine distance between full parameter gradients rose from **0.237 to 0.294**.

At collection, combined clipping suppressed a median **2.8% of tokens** but removed a median **29.9% of the squared logit-gradient norm**. The norm share exceeded the token share in 393 of 403 groups. These [post hoc summaries](Survey.pdf#page=33) give each eligible group one vote across all folds. The pooled rates above give each token one vote. The prediction errors below use held-out questions.

<p align="center">
  <a href="figures/readme/omega-results.png"><img src="figures/readme/omega-results.png" width="920" alt="Prediction error falls when the overlap weights reflect token contributions. Under two forward passes, the correlation with next-token distribution differences changes from 0.065 to 0.554."></a>
</p>

**Which tokens matter?** Weighting active tokens by their squared logit-gradient norms gives an overlap Ω equal to the cosine between stacked logit gradients. Shared parameters can rotate these vectors during backpropagation, so we tested whether Ω helps predict the resulting distance. Each row reports held-out mean absolute error after four updates. Lower is better.

| Model | Eligible questions | Baseline | + Ω | + sampled-token proxy | + shuffled weights |
|---|---:|---:|---:|---:|---:|
| Qwen3-1.7B | 48/104 | 0.2241 | 0.1696 | 0.1679 | 0.2243 |
| Qwen3-0.6B | 70/104 | 0.1159 | 0.0793 | 0.0784 | 0.1172 |

The baseline includes probability gaps, KL, ESS, sign-specific clipping and switch rates, and unweighted overlap. At 1.7B, Ω reduced error by **0.0545** (paired 95% interval 0.0237 to 0.0850). Once the baseline included coefficient and sampled-token weights, the gain was **−0.0004** (−0.0021 to 0.0013). The proxy avoids an extra vocabulary sum for the overlap itself. Both baselines still use full KL. Directly using 1 − Ω or the analogous proxy gave even lower error at 1.7B, about 0.1433 each.

We used 256 integer-answer questions each from GSM8K and MATH-500 at both model sizes. For both seeds we froze the FP8 sampler and the anchor, then took four BF16 learner steps with separate clipping on disjoint training questions. Only questions with a pair of nonzero gradients contribute to the error. Intervals condition on the two observed trajectories and fitted predictors. These errors measure prediction of gradient rotation. The [paired policy updates](#paired-policy-updates) test accuracy on fresh answers.

[Figure 4](Survey.pdf#page=7) · [Sampling and eligibility](Survey.pdf#page=33) · [Prediction errors and intervals](Survey.pdf#page=34) · [Mask and optimizer controls](Survey.pdf#page=35) · [Sensitivity checks](Survey.pdf#page=36)

**Which batches produce the largest disagreement between updates?** We simulated a fifth AdamW step under each clipping rule from the same optimizer state. For each task and seed, we ranked eight batches of 32 questions by the cosine distance between the two BF16 weight increments. We then compared that order with the rankings from three diagnostics.

<p align="center">
  <a href="figures/readme/batch-ranks.png"><img src="figures/readme/batch-ranks.png" width="900" alt="At 1.7B the switch rate has a higher correlation than either weighted distance on MATH-500 for seed 7301. The order reverses in the other three strata."></a>
</p>

At 1.7B the mean within-stratum Spearman correlation was **0.375** for 1 − Ω, **0.381** for its sampled-token proxy and **0.161** for the switch rate. On MATH-500 with seed 7301 the switch rate led, **0.643** versus **0.024** for 1 − Ω. This [exploratory analysis](Survey.pdf#page=37) reuses development and test questions. Neither virtual step was applied. The next test applies the updates on a disjoint set of training questions.

### Paired policy updates

**Would switching rules on the largest predicted rotations improve accuracy?** In twelve Qwen3-1.7B streams, the learner took four updates while the FP8 sampler and BF16 anchor stayed at the initial checkpoint. At each state we held both fixed for ten alternative fifth steps. On every batch we applied both clipping rules from the same AdamW state, then drew two BF16 answers per policy on each of 512 new GSM8K questions.

<p align="center">
  <a href="figures/readme/rotation-and-reward.png"><img src="figures/readme/rotation-and-reward.png" width="930" alt="AdamW reduces the distance in 120 paired updates. For the same stored endpoints, batch rankings agree more closely across question halves under FP32 scoring than under BF16."></a>
</p>

**Does AdamW erase the ranking?** We followed the same 120 pairs of fifth updates from gradients to answers. AdamW reduced the cosine distance between the two rules in every pair. The median fell from **0.356** for gradients to **0.118** for FP32 increments and rose to **0.141** for BF16 increments. The diagnostic still ranked the batches well at all three stages, with mean within-state Spearman correlations of **0.859**, **0.875** and **0.876**.

**Can the forward pass change what we detect?** We scored the same two sets of stored weights on 5,940 prefixes from 128 questions. In FP32, the mean total variation between the two policies was smaller, yet 1 − Ω ranked these differences more accurately. The mean rank correlation rose from **0.065** in BF16 to **0.554** in FP32. Agreement between rankings on two halves of the questions rose from **0.213** to **0.976**. Only this [exploratory probability measurement](docs/EXPERIMENTS.md#scoring-the-same-weights) used FP32. We kept the original training runs and BF16 answers.

**Which scores locate large gradient rotations?** We ranked the ten alternatives within each state by each diagnostic and compared those ranks with the cosine distance between the two full parameter gradients before AdamW. The following correlations average across the twelve states.

| Batch diagnostic | Mean Spearman correlation with gradient distance |
|---|---:|
| Mean absolute log gap | 0.166 |
| Fraction of tokens switching clipping branch | 0.122 |
| Unweighted overlap distance | 0.121 |
| Squared coefficient weights | 0.549 |
| Sampled-token proxy distance | 0.844 |
| Full distance (1 − Ω) | 0.859 |

In this [post hoc comparison of eleven diagnostics](Survey.pdf#page=38), the full and sampled-token distances selected the same batch at 11 of 12 states. Their mean correlation difference was **+0.014** before rounding, with a paired 95% interval of **[−0.006, +0.031]** from resampling states. The extra value of the full vocabulary is uncertain.

**Does a large rotation favor separate clipping?** For the observed accuracy gain from switching, the mean rank correlation with 1 − Ω was **−0.023**. The sign of that gain reverses when we exchange the rules. The gradient distance stays the same.

In the offline decision test we assigned separate clipping to one of ten alternative fifth steps and combined clipping to the other nine. Selecting the largest 1 − Ω changed accuracy by **−0.036 percentage points per decision** relative to choosing uniformly. The approximate 95% interval **[−0.097, +0.026]** includes zero and excludes the prespecified gain of 0.10 points. The interval accounts for shared evaluation questions and the twelve starting states. This comparison covers alternative single updates. It leaves sustained training gains open.

**Could a better estimate of rotation solve the problem?** In a post hoc check, we picked the largest *measured* gradient distance at each state. Among 12,288 paired answers, 291 went from wrong to right and 290 went from right to wrong. Relative to a uniform switch, the gain was +0.006 percentage points per decision [−0.057, +0.068]. This check reuses the original batches.

[Figure 21 and Table 26 · From gradient rotation to model outputs](Survey.pdf#page=38) · [Tables 27–28 · Switching and token concentration](Survey.pdf#page=39)

### One disputed token

How much can one position change the update? In each batch we found positions where only one clipping rule retained the token gradient. We set the coefficient to zero at one such position, keeping the response and its advantage fixed.

<p align="center">
  <a href="figures/readme/token-interventions.png"><img src="figures/readme/token-interventions.png" width="930" alt="Relative to a random disputed position, suppressing the largest logit-gradient contribution reduces mean gradient and BF16 increment distance. Both accuracy intervals include zero."></a>
</p>

The largest contributor accounted for a median **27.3%** of the squared difference between stacked logit gradients. A uniform draw accounted for **0.019%**. Targeting the largest contribution brought the two rules closer in **111/120** gradient pairs and **119/120** BF16 updates. The resulting accuracy changes were small and uncertain under both rules.

[Figure 22 and Table 29 · Single-token interventions](Survey.pdf#page=40) · [Controls and intervals](docs/EXPERIMENTS.md#one-disputed-token)

### Precision and resampling

**What does higher precision add to a fresh draw?** For each of the 120 candidate updates, we held combined clipping fixed and compared keeping the original FP8 batch with drawing again at FP8 or BF16. The two new draws used the same training questions, frozen model and Gumbel noise. Raising precision reduced the mean absolute log-probability gap from **0.0546 to 0.0083**. On fresh evaluation questions the mean accuracy difference was **−0.0684 percentage points** (95% interval −0.2856 to +0.1481).

<p align="center">
  <a href="figures/readme/redraw-contrasts.png"><img src="figures/readme/redraw-contrasts.png" width="930" alt="Three one-step contrasts compare higher precision, new sampling and total replacement. The intervals for average and targeted accuracy gains all cross zero."></a>
</p>

**What if we already have a batch?** Replacing one FP8 batch in ten changes both the sample and its precision. Compared with uniform choice, picking the highest original 1 − Ω gave **−0.0035 points per decision** (−0.0702 to +0.0647). The precision component was +0.0093 and the contribution of drawing again at FP8 was −0.0128. This exploratory test ranks all ten candidates at once. It needs no online threshold.

[Figure 23 and Table 30 · One-step redraws](Survey.pdf#page=41) · [Paired estimates and controls](docs/EXPERIMENTS.md#one-step-redraws)

### Online redraws

**Can the same idea guide a decision during training?** The online test keeps combined clipping fixed and chooses when to generate fresh answers as training proceeds. Each policy that redraws has one replacement in every ten updates.

**What did higher precision change?** At 16 proxy-selected slots, the mean distance between the two clipping gradients was 0.533 on the original FP8 responses. With fresh draws at the same state, it was **0.443 for FP8 and 0.090 for BF16**. It fell in 14 of 16 pairs. Each distance compares clipping rules on the same batch of answers.

<p align="center">
  <a href="figures/readme/precision-and-accuracy.png"><img src="figures/readme/precision-and-accuracy.png" width="940" alt="Matched redraws reduce gradient distance under all three timing rules. In the online test, just one of four seeds favors proxy timing over uniform timing of BF16 redraws."></a>
</p>

**Did targeting help?** We trained Qwen3-1.7B for 40 updates with four paired seeds per policy. On 512 new GSM8K questions, timing BF16 redraws by a sampled-token proxy gave **76.93%** single-answer accuracy, compared with **77.34%** for uniform timing. The paired difference was **−0.42 percentage points** with a descriptive 95% interval of **[−1.61, +0.82]**. Only one seed favored proxy timing.

The proxy gate reached the mandatory final slot in **9 of 16 blocks**. Its threshold left little room for choice in those blocks. The comparison provides no clear evidence of an advantage at this budget. Whether a better calibrated gate would help remains open.

[Figure 24 and Table 31 · Online results](Survey.pdf#page=42) · [Six policies, scorer sensitivity and follow-up tests](docs/EXPERIMENTS.md)

### Choosing a learning rule

**When should the learning rule change?** A large change in the margin can leave the same rule ahead. With quantization-aware training, the lead of AIS over TIS on ALFWorld falls from 28.20 to 2.11 points in the final six evaluations of [InterQ-RL](https://arxiv.org/abs/2610.35303v2). A smaller change reverses the ranking in [QaRL, Table 3](https://aclanthology.org/2026.findings-acl.841.pdf#page=12). Both rules lose accuracy after quantization, but TBPO loses less.

| QaRL evaluation tasks | TBPO minus GRPO in BF16 | TBPO minus GRPO in W4A16 |
|---|---:|---:|
| All three, reported mean | −1.00 | +2.90 |
| Omit MATH-500 | −0.60 | +3.05 |
| Omit AIME25 | −1.85 | +4.00 |
| Omit AMC | −0.55 | +1.75 |

<p align="center">
  <a href="figures/readme/decision.png"><img src="figures/readme/decision.png" width="600" alt="In QaRL the advantage of TBPO changes sign in every leave-one-task-out comparison. In FourSight under FSDP the sign depends on the tasks."></a><br>
  <sub>Solid lines use all tasks. Each dashed line omits one task from both rules and both numerical settings. A crossing of zero indicates a reversal in rank.</sub>
</p>

**How much accuracy does switching recover?** In [QaRL, Table 3](https://aclanthology.org/2026.findings-acl.841.pdf#page=12), GRPO falls from 57.2 to 49.2 at four bits. TBPO reaches 52.1, recovering **2.9 of 8.0 points**. The best four-bit result still trails the best BF16 score by 5.1 points. [Table 3 of the survey](Survey.pdf#page=5) separates the change in rank from the change in the best score.

**How robust is the reversal?** In QaRL, TBPO trails GRPO in BF16 and leads in W4A16 under every omission. The two objectives differ in weighting, masking and clipping. In FourSight on FSDP, the **+0.04** point lead with protected channels lies inside the **±0.10** point rounding interval. Excluding OCW puts filtering behind in both settings.

[Table 15](Survey.pdf#page=29) documents the intervention, controls and scope of twelve selected comparisons from nine studies. Three show reversals in the printed scores. Two exceed the uncertainty from rounding the reported scores. QaRL changes weight precision. Draw Once changes whether exports reuse the same rounding draws. The examples share some training runs, so these counts cannot estimate how often a change in precision favors a different rule.

**How much does compensation change the gain from filtering?** In [FourSight, Tables 1 and 3](https://arxiv.org/abs/2611.04887v1), subtract the gain from filtering alone from the gain with precision compensation, keeping FP4 inference fixed.

<p align="center">
  <a href="figures/readme/cross.png"><img src="figures/readme/cross.png" width="540" alt="On MATH-500, protecting channels changes the gain from filtering from +3.0 to +16.8 points on Megatron and from +2.2 to −2.2 on FSDP."></a>
</p>

| Training engine | MATH-500 | Five-task mean | Mean without AMC23 |
|---|---:|---:|---:|
| Megatron | +13.8 | +9.72 | +10.28 |
| FSDP | −4.4 | +1.42 | −0.48 |

All entries are percentage points calculated from published scores. For FSDP, removing AMC23 reverses the sign of the interaction. This measures how much protection changes the benefit of filtering. The plot above it asks which rule leads within each setting. The reported scores do not provide uncertainty estimates for these differences.

**The objective changes the payoff from rounding.** [Draw Once, Table 11](https://arxiv.org/html/2611.39082v1#A7.SS2) compares coupled rounding with fresh draws on Qwen3-0.6B at a lag of one export. In a single-seed comparison, the gain in held-out accuracy averaged over training was **27.3 percentage points** with a clipped surrogate and **3.5 points** with importance weights capped at two. Under coupled rounding, clipping leads capped weighting by 0.4 points on average over training and 0.7 points at the final checkpoint.

**What would a learner need to decide online?** Exchanging the two rules preserves the gradient angle but reverses the sign of the gain. A learner would need to predict that sign before seeing later batches. [Section 6](Survey.pdf#page=8) outlines a test against fixed rules and random switching at matched cost.

**Closer scores can cost more.** In [EpiLoRA, Tables 34–35](https://arxiv.org/abs/2611.03899v1), the mean absolute log-probability gap over steps 181–200 fell from 0.0220 to 0.0075, while the cost of 200 steps rose from 3.10 to 4.20 H100 GPU-hours. The two systems differed in activation precision and sampling correction, so this comparison cannot isolate either effect.

**A reported gain can depend on a single task.** In **six of eleven** comparisons with BF16 from four studies, omitting one task reverses the sign of the mean difference. [TRACE](https://arxiv.org/abs/2610.07767v2) at 35B and [KV4-RL](https://arxiv.org/abs/2610.14448v1) at 8B each gain about 0.4 percentage points. With one task omitted, the TRACE difference ranges from −0.33 to +1.43 points and the KV4-RL difference from +0.22 to +0.60. [Figure 15](Survey.pdf#page=23) shows all eleven comparisons and a task breakdown for the first three.

<p align="center">
  <a href="figures/readme/task-sensitivity.png"><img src="figures/readme/task-sensitivity.png" width="900" alt="Dropping AIME24 or HMMT25 reverses the TRACE mean gain over BF16. The KV4-RL mean stays positive after any single omission."></a><br>
  <sub>Centers show the mean gain over each study’s own BF16 baseline. Each outer value omits the named task. Diamonds mark sign reversals. The lower panel shows the smallest shift in task weights that erases each lead, 7.1% for TRACE and 23.3% for KV4-RL.</sub>
</p>

**The baseline and scoring rule matter.** In [KV4-RL, Tables 1 and A5](https://arxiv.org/html/2610.14448v1), selective protection at 8B improves on uniform four-bit caching across all six tasks. Against BF16, omitting AIME25 leaves a **+0.22** point mean difference for avg@k (fraction of correct answers) and **−0.48** for pass@k (at least one correct answer). These comparisons measure sensitivity to the evaluation choices at fixed checkpoints. They cannot establish training variance or rank methods across studies.

**The same scores can favor different policies.** At the same 8B checkpoint, KV4-RL gains **0.37 percentage points** over BF16 when the three monitored tasks receive equal weight. Giving every problem equal weight puts KV4-RL **0.36 points behind** because MATH-500 accounts for 500 of 560 problems. This reversal applies to the three monitored tasks. Both averages are positive on the full six-task suite at the reported precision. [Figure 18 and Table 16](Survey.pdf#page=30) give the two comparisons.

<p align="center">
  <a href="figures/readme/task-weights.png"><img src="figures/readme/task-weights.png" width="850" alt="Equal task weights give a gain of 0.37 points. Equal problem weights emphasize MATH-500 and give a loss of 0.36 points."></a>
</p>

## Comparing methods

| Work | Mechanism | Reviewed execution setting |
|---|---|---|
| **TRACE**<br>[TRACE: Rollout-Guided Quantization-Aware Training for FP4 Reinforcement Learning of MoE Language Models](https://arxiv.org/abs/2610.07767v2) | Guide learner rounding using rollout quantization information. | Joint NVFP4 expert W4A4 and softmax KV4 rollout, guided fake-quantized learner forward, BF16 backward. |
| **TRIAGE**<br>[TRIAGE: Direction-Aware Mismatch Stabilization of Native NVFP4 Reinforcement Learning](https://arxiv.org/abs/2610.07043v2) | Gate selected contributions, normalize their weights and add a bounded repair term. | Native NVFP4 W4A4 forward on both endpoints with BF16 KV in the characterization runs. KV4 was not evaluated. |
| **Score Centering**<br>[Score Centering Stabilizes Off-policy Reinforcement Learning](https://arxiv.org/abs/2609.20807v1) | Center the behavior-weighted score to remove conditional drift. | BF16 learner with FP4 or INT4 KV in quantization stress tests. Lag was studied separately. |
| **KV4-RL**<br>[KV4-RL: Unlocking Faster Asynchronous Rollouts for RLVR with INT4 KV Cache Quantization](https://arxiv.org/abs/2610.14448v1) | Protect sensitive cache positions at higher precision. | INT4 KV with bounded INT8 protection, BF16 learner, quota-based partial collection. |

TRACE changes the loss and weight cap relative to its TIS + Score Centering baseline. TRIAGE compares against TIS in a different precision regime. The two papers do not establish a head-to-head ranking. See [Tables 7 and 8](Survey.pdf#page=13) for the settings and source comparisons.

## Reading routes

| Question | Suggested reading | Survey |
|---|---|---|
| Which policy produced the sample? | [FlashRL / TIS](https://www.opt-ml.org/papers/2025/paper116.pdf) → [MiniRL](https://arxiv.org/abs/2512.01374v3) → [DLC](https://arxiv.org/abs/2610.40945v1) | §§2, 4 |
| Where does low precision matter most? | [Jet-RL](https://arxiv.org/abs/2601.14243v2) → [QUADS](https://arxiv.org/abs/2607.15810v1) → [TRACE](https://arxiv.org/abs/2610.07767v2) → [KV4-RL](https://arxiv.org/abs/2610.14448v1) | §3.1 |
| How can we learn with residual mismatch? | [AIS](https://arxiv.org/abs/2605.13907v1) → [Score Centering](https://arxiv.org/abs/2609.20807v1) → [TRIAGE](https://arxiv.org/abs/2610.07043v2) → [GRACE](https://arxiv.org/abs/2612.02058v2) | §§3.2–3.3 |
| What changes in an asynchronous system? | [InterQ-RL](https://arxiv.org/abs/2610.35303v2) → [s³](https://arxiv.org/abs/2611.08615v2) → [SN-Bridge](https://arxiv.org/abs/2612.08480v1) | §§2.1 and 3.2 |

## Paper catalog

The first two groups correspond to **Tables 7 and 8 in Appendix A**. Each title links to the edition used in the survey. The first group covers 19 studies of low-precision RL. The second covers 13 broader remedies tested under quantization. The other two identify specific comparisons and system evidence. The [numbered reading library](papers/README.md) is a separate collection organized for sequential reading.

[Low-precision studies](#low-precision-studies) · [General remedies](#general-remedies) · [Controlled comparisons](#controlled-comparisons) · [System evidence](#system-evidence)

The [six supplementary searches](Survey.pdf#page=19) recovered 29 of the 32 studies. An abstract search for mismatch phrases missed both reversals that survive rounding. A title search combining low precision and RL found both. The search field and vocabulary changed together, and incomplete screening records prevent a recall estimate. The [retrospective vocabulary check](docs/SEARCH.md) covers all [557 distinct records](data/search-coverage.csv).

### Low-precision studies

| Work | Paper | Setting | Components |
|---|---|---|---|
| **Jet-RL** | [Jet-RL: Enabling On-Policy FP8 Reinforcement Learning with Unified Training and Rollout Precision Flow](https://arxiv.org/abs/2601.14243v2) | FP8 on both paths | A1, A2 |
| **FP8-RL** | [FP8-RL: A Practical and Stable Low-Precision Stack for LLM Reinforcement Learning](https://arxiv.org/abs/2601.18150v2) | FP8 W/A and KV | A1, A2 |
| **QuRL** | [QuRL: Low-Precision Reinforcement Learning for Efficient Reasoning](https://proceedings.iclr.cc/paper_files/paper/2026/hash/6b4880ced785077159b340710ceb7681-Abstract-Conference.html) | INT8 or FP8 rollout | A2, B2 |
| **QaRL** | [QaRL: Rollout-Aligned Quantization-Aware RL for Fast and Stable Training under Training–Inference Mismatch](https://aclanthology.org/2026.findings-acl.841/) | MoE, aligned QAT | A1, B1, B2 |
| **AIS** | [AIS: Adaptive Importance Sampling for Quantized RL](https://arxiv.org/abs/2605.13907v1) | BF16 / FP8 | B1 |
| **QUADS** | [QUADS: Stabilizing NVFP4 Reinforcement Learning for MoE via QUantization-error Alignment across Dual Sides](https://arxiv.org/abs/2607.15810v1) | Native NVFP4 MoE | A1, A2 |
| **Rollout-ResQ** | [HiFloat4 Format for End-To-End Reinforcement Learning Post-Training of Large Language Models](https://arxiv.org/abs/2607.26515v2) | Simulated HiFloat4 | A2 |
| **TRIAGE** | [TRIAGE: Direction-Aware Mismatch Stabilization of Native NVFP4 Reinforcement Learning](https://arxiv.org/abs/2610.07043v2) | NVFP4 W4A4, BF16 KV | B1, B2 |
| **TRACE** | [TRACE: Rollout-Guided Quantization-Aware Training for FP4 Reinforcement Learning of MoE Language Models](https://arxiv.org/abs/2610.07767v2) | NVFP4 expert W/A and softmax KV | A1 |
| **miniTE** | [miniTE: Diagnosing and Bridging the Execution Gap in Native NVFP4 Reinforcement Learning](https://arxiv.org/abs/2610.23928v1) | Native NVFP4 | A1 |
| **KV4-RL** | [KV4-RL: Unlocking Faster Asynchronous Rollouts for RLVR with INT4 KV Cache Quantization](https://arxiv.org/abs/2610.14448v1) | INT4 KV, INT8 protection | A2 |
| **End-to-End MXFP8** | [End-to-End MXFP8 Reinforcement Learning on Blackwell: What Matching Buys, When It Pays Off, and How It Fails](https://arxiv.org/abs/2610.34915v1) | Blackwell, dense and MoE | A1, A2 |
| **InterQ-RL** | [InterQ-RL: Interaction-Aware Correction of Execution Mismatch in Quantized Agentic RL](https://arxiv.org/abs/2610.35303v2) | W8A8-KV8 agents | A1, B1, B2 |
| **MoEResQ** | [Aligning Training and Rollout Policies for End-to-End FP4 RL on Mixture-of-Experts LLMs](https://arxiv.org/abs/2611.04376v2) | Simulated HiFloat4 MoE | A1, A2 |
| **FourSight** | [FourSight: Stable FP4 RL Post-Training via Sequence Filtering and Sparse Channel Compensation](https://arxiv.org/abs/2611.04887v1) | NVFP4, sparse BF16 | A2, B2 |
| **Draw Once** | [Draw Once: Coupled Stochastic Rounding for RL Post-Training](https://arxiv.org/abs/2611.39082v1) | FP8 exports | A1, A2, B1, B2 |
| **Stochastic rounding** | [Stochastic Rounding Enables End-to-End Low-Precision Asynchronous RL](https://arxiv.org/abs/2612.18291v1) | NVFP4, MXFP8 | A2 |
| **MXFP4 drift** | [Decomposing MXFP4 quantization error for LLM reinforcement learning: reducible bias, recoverable deadzone, and an irreducible floor](https://arxiv.org/abs/2605.20402v3) | MXFP4 W4A4 | A2, B1 |
| **EpiLoRA** | [EpiLoRA: Fusing Many LoRA Adapters into Low-Precision GEMMs for Serving and RL](https://arxiv.org/abs/2611.03899v1) | FP8 LoRA | A1, A2, B1 |

### General remedies

| Work | Paper | Setting | Components |
|---|---|---|---|
| **FlashRL / TIS** | [On the Rollout-Training Mismatch in Modern RL Systems](https://www.opt-ml.org/papers/2025/paper116.pdf) | Quantized rollout | B1 |
| **DC-GRPO** | [Reformulate LLM Reinforcement Learning for Efficient Training under Black-box Discrepancy](https://arxiv.org/abs/2606.08779v2) | BF16 / FP8 vLLM | B2 |
| **MIPU** | [The Mirage of Optimizing Training Policies: Monotonic Inference Policies as the Real Objective for LLM Reinforcement Learning](https://arxiv.org/abs/2606.29526v1) | BF16 / FP8 | B2 |
| **ACRL** | [ACRL: Adaptive Control of Training-Inference Discrepancy for Stable Reinforcement Learning](https://arxiv.org/abs/2607.24062v1) | FP8 or MXFP8 | B2 |
| **Score Centering** | [Score Centering Stabilizes Off-policy Reinforcement Learning](https://arxiv.org/abs/2609.20807v1) | Low-bit W/A or KV | B1 |
| **DLC** | [On the Origin and Evolution of Training-Inference Mismatch in LLM Reinforcement Learning](https://arxiv.org/abs/2610.40945v1) | FP8 and lag crossed | B1, B2 |
| **RSC** | [Regularized Score Centering](https://arxiv.org/abs/2611.21791v1) | FP8 W/A, BF16 KV | B1, B2 |
| **Gumbel Substitution** | [Gumbel Substitution: Removing Sampler Drift from RL Without Trusting the Sampler](https://arxiv.org/abs/2611.27375v1) | FP8 and lag | B1 |
| **EPRO** | [EPRO: Robust Policy Optimization Through an Imperfect Execution-Policy Predictor](https://arxiv.org/abs/2611.32810v1) | FP8 or NVFP4, including KV4 | B1, B2 |
| **Sampler Replay** | [Sampler Replay: Train The Sampler Not The Trainer in Reinforcement Learning with Verifiable Rewards](https://arxiv.org/abs/2611.41862v1) | INT8, INT4 KV | A1, B1 |
| **GRACE** | [Refresh or Reweight? Two Kinds of Training-Inference Mismatch in LLM Reinforcement Learning](https://arxiv.org/abs/2612.02058v2) | Low-bit probes and asynchronous FP8/FP4 | B1, B2 |
| **SeqSC** | [Sequence-Level Score Centering Stabilizes Off-Policy LLM Reinforcement Learning](https://arxiv.org/abs/2612.02448v1) | 8-bit W/A, 4- or 8-bit KV | B1, B2 |
| **IsoExec** | [IsoExec: Eliminating Training-Inference Mismatch in LLM Reinforcement Learning Systems](https://arxiv.org/abs/2612.27534v1) | Mixed FP8/FP4 MoE | A1 |

### Controlled comparisons

| Work | Paper | Setting | Source location |
|---|---|---|---|
| **Jackpot** | [Jackpot: Optimal Budgeted Rejection Sampling for Extreme Actor-Policy Mismatch Reinforcement Learning](https://arxiv.org/abs/2602.06107v1) | FP8 KV | Tables 2, 6 |
| **Laguna** | [Laguna M.1/XS.2 Technical Report](https://arxiv.org/abs/2605.27605v1) | FP8 KV and optional FP8 weights | Sec. 4.4.5 |
| **A.X K2** | [A.X K2 Technical Report](https://arxiv.org/abs/2608.30181v1) | Fixed FP8 rollout | Fig. 6 |
| **OPD tolerance** | [How Much Training-Inference Mismatch Can On-Policy Distillation Tolerate?](https://arxiv.org/abs/2611.11450v1) | FP8 and simulated NVFP4 | Fig. 8 |
| **Drift and Distance** | [Drift and Distance: When Is Score Centering Enough in Asynchronous RL?](https://arxiv.org/abs/2612.21267v1) | FP8, lag up to 15 steps | Figs. 1c, 10 |
| **SAKI-RL** | [SAKI-RL: Kernel-Independent Sampling-Time Alignment for Aggressive Reinforcement Learning Rollouts](https://arxiv.org/abs/2612.28051v1) | INT4 proposals | Tables 4, 6 |

### System evidence

[BitDecoding-FP4: Native FP4 KV Cache Decoding via Algorithm-System Co-Design](https://arxiv.org/abs/2611.09825v1) compares RL validation curves under different KV cache designs in [Figure 8](https://arxiv.org/pdf/2611.09825v1#page=8). We include it here as context. The curves do not isolate the learner–sampler gap or cross the same two learning rules with both cache settings.

| Work | Paper | Setting | Source location |
|---|---|---|---|
| **Intern-S1** | [Intern-S1: A Scientific Multimodal Foundation Model](https://arxiv.org/abs/2508.15763v2) | FP8 MoE | Sec. 5.2.3 |
| **MiniRL** | [Stabilizing Reinforcement Learning with LLMs: Formulation and Practices](https://arxiv.org/abs/2512.01374v3) | BF16 / FP8 | Sec. 4.2 |
| **Intern-S1-Pro** | [Intern-S1-Pro: Scientific Multimodal Foundation Model at Trillion Scale](https://arxiv.org/abs/2603.25040v2) | FP8 experts | Sec. 4.1 |
| **P3O** | [Let the Batch Decide, On- or Off-Policy: Effective Sample Size for RL Post-Training](https://arxiv.org/abs/2605.12380v2) | BF16 / FP8 | Fig. 3 |
| **DRPO** | [Rethinking the Divergence Regularization in LLM RL](https://arxiv.org/abs/2606.09821v1) | FP8 on one or both paths | App. D.4 |
| **Predictive masks** | [Predictive Divergence Masks for LLM RL](https://arxiv.org/abs/2607.10848v1) | FP8 on one or both paths | Figs. 7–8 |
| **Miles** | [Miles v0.1: Production-Level Post-Training](https://arxiv.org/abs/2609.08368v1) | FP8, MXFP8, NVFP4 | Sec. 3.1 |
| **QATFactory** | [QATFactory: A Versatile, Deployment-Aligned Framework for Quantization-aware Training and Distillation of LLMs](https://arxiv.org/abs/2609.39223v2) | NVFP4 rollout | Sec. 4.6 |
| **s³** | [s³: Simple Scaling of Swarms via Cooperative Multi-agent RL](https://arxiv.org/abs/2611.08615v2) | FP8 weights and KV | App. A |
| **SN-Bridge** | [SN-Bridge: Stabilizing Off-Policy LLM Reinforcement Learning via Joint Self-Normalization](https://arxiv.org/abs/2612.08480v1) | FP8 W/A and NVFP4 KV | Sec. 4.1 |

### Diagnostic comparisons

Table 6 examines what each comparison can tell us about the link between clipping decisions and gradient direction. Three additional studies isolate parts of that question.

- [Towards Full Pipeline FP8 Reinforcement Learning for LLMs](https://arxiv.org/abs/2609.22870v1) measures lost slopes against a BF16 shadow on the same batch.
- [Two Clocks: Why Larger Rollout Batches Learn Slower but Fail on Schedule in Reinforcement Learning with Verifiable Rewards](https://arxiv.org/abs/2610.18853v1) measures the angle between gradients with and without clipping as batches are reused.
- [Diagnosing Training Inference Mismatch in LLM Reinforcement Learning via a Zero-Mismatch Reference](https://arxiv.org/abs/2605.14220v2) compares learning curves with different ratio denominators.

## Reading library

The [reading library](papers/README.md) groups 13 quantization papers and 16 related studies into two numbered routes. The [source notes](docs/SOURCES.md), [measurement guide](docs/MEASUREMENTS.md), [evidence records](docs/EVIDENCE.md) and [method comparisons](docs/COMPARISONS.md) accompany that library.

<details>
<summary>Original reading library with its earlier section numbering</summary>

The following tables use the classification and section numbers of the earlier [preprint](https://www.preprints.org/manuscript/202610.2922). For the current paper, use the [catalog above](#paper-catalog).

<!-- BEGIN GENERATED CATALOG -->

### Core methods and systems

| First public | Paper | Focus | Class / discussion |
|---|---|---|---|
| 2025 | **FlashRL / TIS**<br>[On the Rollout-Training Mismatch in Modern RL Systems](https://www.opt-ml.org/papers/2025/paper116.pdf) | Recorded behavior probabilities and truncated correction | B1 · 5.1 |
| 2026-01-20 | **Jet-RL**<br>[Jet-RL: Enabling On-Policy FP8 Reinforcement Learning with Unified Training and Rollout Precision Flow](https://arxiv.org/abs/2601.14243v2) | Unified FP8 precision flow | A1; A2 · 4.1 |
| 2026-01-26 | **FP8-RL**<br>[FP8-RL: A Practical and Stable Low-Precision Stack for LLM Reinforcement Learning](https://arxiv.org/abs/2601.18150v2) | W8A8 rollout, FP8 attention/KV, and stack integration | A2; system · 4.2 |
| 2026-02-15 | **QuRL**<br>[QuRL: Low-Precision Reinforcement Learning for Efficient Reasoning](https://proceedings.iclr.cc/paper_files/paper/2026/hash/6b4880ced785077159b340710ceb7681-Abstract-Conference.html) | Adaptive clipping and update-aware quantization | B2; A2 · 5.2 |
| 2026-04-09 | **QaRL**<br>[QaRL: Rollout-Aligned Quantization-Aware RL for Fast and Stable Training under Training–Inference Mismatch](https://aclanthology.org/2026.findings-acl.841/) | Rollout-aligned QAT and trust-band updates | A1; B2 · 4.1 |
| 2026-05-12 | **P3O / ESS**<br>[Let the Batch Decide, On- or Off-Policy: Effective Sample Size for RL Post-Training](https://arxiv.org/abs/2605.12380v2) | Batch-adaptive ESS cap and regularization | B2 · 5.2 |
| 2026-05-13 | **AIS**<br>[AIS: Adaptive Importance Sampling for Quantized RL](https://arxiv.org/abs/2605.13907v1) | Adaptive importance-weighted estimator mixture | B1 · 5.1 |
| 2026-06-08 | **DRPO**<br>[Rethinking the Divergence Regularization in LLM RL](https://arxiv.org/abs/2606.09821v1) | Smooth corrective divergence regularization | B2 · 5.2 |
| 2026-06-28 | **MIPU**<br>[The Mirage of Optimizing Training Policies: Monotonic Inference Policies as the Real Objective for LLM Reinforcement Learning](https://arxiv.org/abs/2606.29526v1) | Inference-policy candidate construction and acceptance | B2; formulation · 5.2 |
| 2026-07-17 | **QUADS**<br>[QUADS: Stabilizing NVFP4 Reinforcement Learning for MoE via QUantization-error Alignment across Dual Sides](https://arxiv.org/abs/2607.15810v1) | NVFP4 MoE weight alignment and activation compensation | A1; A2 · 4.1 |
| 2026-07-27 | **ACRL**<br>[ACRL: Adaptive Control of Training-Inference Discrepancy for Stable Reinforcement Learning](https://arxiv.org/abs/2607.24062v1) | Discrepancy-dependent update control | B2 · 5.2 |
| 2026-07-29 | **HiFloat4 / Rollout-ResQ**<br>[HiFloat4 Format for End-To-End Reinforcement Learning Post-Training of Large Language Models](https://arxiv.org/abs/2607.26515v1) | Sparse residual correction for FP4 rollout activations | A2 · 4.2 |
| 2026-09-08 | **Miles v0.1**<br>[Miles v0.1: Production-Level Post-Training](https://arxiv.org/abs/2609.08368v1) | Shared quantization, synchronization, and precision contracts | A1; A2; system · 4.1 |
| 2026-09-17 | **Score Centering**<br>[Score Centering Stabilizes Off-policy Reinforcement Learning](https://arxiv.org/abs/2609.20807v1) | Additive behavior-weighted score correction | B1 · 5.1 |
| 2026-09-19 | **Full Pipeline FP8 RL**<br>[Towards Full Pipeline FP8 Reinforcement Learning for LLMs](https://arxiv.org/abs/2609.22870v1) | FP8 learner/rollout and calibrated clipping | B2; system · 5.2 |
| 2026-09-30 | **QATFactory / QARL**<br>[QATFactory: A Versatile, Deployment-Aligned Framework for Quantization-aware Training and Distillation of LLMs](https://arxiv.org/abs/2609.39223v2) | Deployment-aligned QARL and inference-ready weight synchronization | A1; system · 4.1 |
| 2026-10-05 | **TRIAGE**<br>[TRIAGE: Direction-Aware Mismatch Stabilization of Native NVFP4 Reinforcement Learning](https://arxiv.org/abs/2610.07043v2) | Direction-aware control for native NVFP4 | B2 · 5.2 |
| 2026-10-06 | **TRACE**<br>[TRACE: Rollout-Guided Quantization-Aware Training for FP4 Reinforcement Learning of MoE Language Models](https://arxiv.org/abs/2610.07767v2) | Rollout-guided FP4 rounding for MoE | A1 · 4.1 |
| 2026-10-10 | **KV4-RL**<br>[KV4-RL: Unlocking Faster Asynchronous Rollouts for RLVR with INT4 KV Cache Quantization](https://arxiv.org/abs/2610.14448v1) | INT4 KV with selective INT8 protection | A2; system · 4.2 |

### Supporting formulation, theory, and general TIM studies

| First public | Paper | Focus | Class / discussion |
|---|---|---|---|
| 2025-10-13 | **R3**<br>[Stabilizing MoE Reinforcement Learning by Aligning Training and Inference Routers](https://arxiv.org/abs/2510.11370v2) | MoE routing alignment | Support; A1 · 3.1 |
| 2025-10-30 | **FP16-Mismatch**<br>[Defeating the Training-Inference Mismatch via FP16](https://arxiv.org/abs/2510.26788v1) | BF16/FP16 precision-selection evidence | Support; A2 · 3.1 |
| 2025-11-21 | **TBIK / Deterministic Inference**<br>[Deterministic Inference across Tensor Parallel Sizes That Eliminates Training-Inference Mismatch](https://arxiv.org/abs/2511.17826v2) | Cross-TP deterministic kernels as an alignment reference | Support; A1 · 3.1 |
| 2025-12-01 | **MiniRL**<br>[Stabilizing Reinforcement Learning with LLMs: Formulation and Practices](https://arxiv.org/abs/2512.01374v3) | Policy roles and mismatch-aware formulation; FP8 experiments | Support; B1/B2 · 2.1 |
| 2026-02-02 | **Beyond Precision**<br>[Beyond Precision: Training-Inference Mismatch is an Optimization Problem and Simple LR Scheduling Fixes It](https://arxiv.org/abs/2602.01826v1) | Optimization schedule under general TIM | Support; S · 5.3 |
| 2026-02-04 | **DPPO**<br>[Rethinking the Trust Region in LLM Reinforcement Learning](https://arxiv.org/abs/2602.04879v3) | Divergence-based trust regions under general TIM | Support; B2 · 5.2 |
| 2026-05-14 | **VeXact / Diagnosing TIM**<br>[Diagnosing Training Inference Mismatch in LLM Reinforcement Learning via a Zero-Mismatch Reference](https://arxiv.org/abs/2605.14220v2) | Zero-mismatch diagnostic reference | Diagnostic · 3.4 |
| 2026-09-26 | **CIS**<br>[Rethinking Training-Inference Mismatch in LLM Reinforcement Learning: Where It Arises and How to Correct It](https://arxiv.org/abs/2609.32444v1) | Confidence-dependent correction under BF16 cross-engine mismatch | Support; B1 · 5.1 |
| 2026-10-15 | **Baselines and Score Centering**<br>[Baselines and Score Centering in Policy Gradient Estimation](https://arxiv.org/abs/2610.22263v1) | Granularity-dependent roles of baselines and score centering | Support; B1 · 5.1 |

### Exploration boundary

| First public | Paper | Focus | Class / discussion |
|---|---|---|---|
| 2025-10-13 | **QeRL**<br>[QeRL: Beyond Efficiency - Quantization-enhanced Reinforcement Learning for LLMs](https://proceedings.iclr.cc/paper_files/paper/2026/hash/a15a2ece7f0663d1ba7db91103ac61c9-Abstract-Conference.html) | NVFP4 with LoRA and adaptive noise; exploration setting. | Boundary · Box 1 |

Roles describe relevance to the survey, rather than evidence quality. Primary and secondary discussion locations are navigation fields; a work can introduce several coequal components.

<!-- END GENERATED CATALOG -->

</details>

## Contribute

The collection welcomes new work, technical corrections, and research collaborations through [GitHub Issues](https://github.com/ZunhaiSu/awesome-low-precision-rl/issues). Primary sources and precise section/equation references make corrections especially useful. See [contribution guidance](CONTRIBUTING.md) for catalog fields, evidence records, and version handling.

## Citation

Use the citation below or GitHub's **Cite this repository** control, which uses [CITATION.cff](CITATION.cff). Please cite the original papers for their individual results.

```bibtex
@misc{su2026trainingrollout,
  title  = {How Low Precision Shapes Policy Updates: A Survey of Training--Rollout Mismatch in LLM Reinforcement Learning},
  author = {Su, Zunhai and Wu, Wei and Zhang, Yifan and Zhang, Chao and Sun, Yuxuan and Xiao, He and Li, Junlin and Xiong, Jing and Zhang, Hengyuan and Tao, Chaofan and Zhou, Jiajun and Wang, Xin and Wan, Zhongwei and Li, Zhen and Zhang, Yiming and Tan, Jianchao and Zhang, Kefeng and Xie, Yuchen and Wu, Yik-Chung and Yang, Hongxia and Wong, Ngai},
  year   = {2026},
  url    = {https://github.com/ZunhaiSu/awesome-low-precision-rl}
}
```

## Attribution and license

The survey uses the [ACL style files](https://github.com/acl-org/acl-style-files). [Typesetting credits](docs/TEMPLATE.md) include the template for the earlier technical report.

The survey PDF, repository content, and template adaptations use [CC BY-SA 4.0](LICENSE). Third-party papers and institution marks retain their respective rights. Mark sources are documented in the [figure notes](docs/FIGURES.md#timeline-affiliations-and-organization-marks). The [reading library](papers/README.md) provides 11 explicitly licensed PDF mirrors and 18 official-source links, with attribution and version records in [NOTICES](papers/NOTICES.md) and the [manifest](papers/manifest.json).
