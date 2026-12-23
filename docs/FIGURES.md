# Figures in the survey

[Read the paper](../Survey.pdf) · [Experimental design and controls](EXPERIMENTS.md) · [Institution marks](#timeline-affiliations-and-organization-marks)

Follow a figure title to open the image, or a page number to read its caption and surrounding argument. The numbers below match the current PDF.


## The main argument

| Figure | Page | What to look for |
|:--|:--:|:--|
| [1. One token, two clipping rules](../figures/readme/overview.png) | [1](../Survey.pdf#page=1) | The same token reaches the plateau only under combined clipping. The lower bars span the middle half of 403 groups, with markers at the medians. |
| [2. Four types of intervention](../figures/readme/interventions.png) | [2](../Survey.pdf#page=2) | Read across a row to see which operations a study combines. Diamonds identify studies with matched comparisons in Table 15. |
| [3. When the preferred rule changes](../figures/readme/decision.png) | [4](../Survey.pdf#page=4) | Only QaRL crosses zero after every single-task omission. The protected FourSight margin lies within rounding error. |
| [4. From gradient rotation to accuracy](../figures/readme/omega-results.png) | [7](../Survey.pdf#page=7) | Panel c shows how well the logit score ranks gradient distance, BF16 increments, total variation, correctness flips and accuracy gain. Diamonds mark the means across twelve states. |

## Mechanisms and measurements

| Figure | Page | What to look for |
|:--|:--:|:--|
| [5. Mechanisms across 32 studies](../figures/readme/taxonomy.png) | [12](../Survey.pdf#page=12) | Each branch lists the studies introducing or varying that operation. A study can appear under several branches. |
| [6. Timing the comparison](../figures/readme/measurement.png) | [16](../Survey.pdf#page=16) | At fixed weights we can isolate an execution gap. After an update the measured difference can also reflect policy movement. |
| [7. Two decompositions of a ratio](../figures/readme/ratios.png) | [16](../Survey.pdf#page=16) | The sampling checkpoint identifies the source of the gap. The proximal anchor determines what the loss constrains. |
| [8. Prefix probabilities](../figures/readme/prefixes.png) | [16](../Survey.pdf#page=16) | Equal conditional probabilities at the second step can mask unequal probabilities for complete responses. |

## Worked examples

| Figure | Page | What to look for |
|:--|:--:|:--|
| [9. From rollout to policy update](../figures/readme/learning-loop.png) | [17](../Survey.pdf#page=17) | The worked example follows a token with a combined ratio of 1.30 and a proximal ratio of 1.00. |
| [10. Rounding across a threshold](../figures/readme/rounding.png) | [17](../Survey.pdf#page=17) | Matching the sampler eliminates the path gap while raising the learner’s reconstruction error. |
| [11. Visibility of a weight update](../figures/readme/quantization.png) | [17](../Survey.pdf#page=17) | Only the smaller of two example updates crosses a quantization boundary. |
| [12. Clipping and the advantage sign](../figures/readme/clipping.png) | [18](../Survey.pdf#page=18) | The advantage sign determines which tail has zero slope. |
| [13. Capping and clipping](../figures/readme/operators.png) | [18](../Survey.pdf#page=18) | At the same threshold, capping preserves a nonzero score coefficient while surrogate clipping can remove it. |
| [14. Centering the score](../figures/readme/centering.png) | [18](../Survey.pdf#page=18) | Subtracting the conditional mean shifts both scores, leaving both policies unchanged. |

## Comparing published results

| Figure | Page | What to look for |
|:--|:--:|:--|
| [15. Task omissions across eleven comparisons](../figures/readme/task-omissions.png) | [23](../Survey.pdf#page=23) | The upper panel shows the range after leaving out one task. The lower panel follows individual omissions for three models. |
| [16. Time to a target score](../figures/readme/time-to-target.png) | [23](../Survey.pdf#page=23) | In this example a 20% saving per step disappears if the learner needs 25% more steps. |
| [17. Sensitivity to the task mix](../figures/readme/task-sensitivity.png) | [24](../Survey.pdf#page=24) | A sector represents an omitted task. The curves show the smallest redistribution of task weight needed for a tie. |
| [18. Tasks or individual problems](../figures/readme/task-weights.png) | [30](../Survey.pdf#page=30) | The same three KV4-RL comparisons give opposite signs under two evaluation populations. |
| [19. Timeline of selected studies](../figures/readme/timeline.png) | [32](../Survey.pdf#page=32) | Each entry shows one operation and up to three affiliations. The ordering follows first release. |

## From replay to real updates

| Figure | Page | What to look for |
|:--|:--:|:--|
| [20. Ranking virtual updates](../figures/readme/batch-ranks.png) | [37](../Survey.pdf#page=37) | Each row compares eight batches from one task and seed. The target is disagreement between two hypothetical BF16 weight increments. |
| [21. From gradients to model outputs](../figures/readme/rotation-and-reward.png) | [38](../Survey.pdf#page=38) | The left panel compares rotation at successive stages. The right compares how reproducibly we can rank ten batches per state when scoring the same stored weights in BF16 and FP32. |
| [22. One disputed token](../figures/readme/token-interventions.png) | [40](../Survey.pdf#page=40) | Targeted and uniform selection each suppress the coefficient at one disputed position. The gradients move closer, while accuracy changes remain uncertain. |
| [23. Precision and the value of a redraw](../figures/readme/redraw-contrasts.png) | [41](../Survey.pdf#page=41) | The first row isolates the change in precision on fresh draws. The last measures the effect of replacing an existing FP8 batch. |
| [24. Matched precision and online accuracy](../figures/readme/precision-and-accuracy.png) | [42](../Survey.pdf#page=42) | Compare the two fresh draws in panel a to isolate precision at the same state. Panel b compares four paired seeds per policy after 40 updates. |

### Reading the experimental comparisons

**Figure 4** uses a diagonal for equal distances and a vertical dashed line for a decrease of 0.01 in prediction error. The intervals in panel b condition on the fitted predictors and the observed trajectories. Panel c changes the unit of analysis. Each dot summarizes ten alternative fifth updates at a single state. The two TV rows hold stored weights fixed across scoring paths.

**Figure 21** follows the same 120 pairs of updates. Panel a compares the two clipping rules at each stage. Each thin line connects medians from one state. The diamonds pool the pairs. In panel b, dots represent correlations from individual states and diamonds show their means. [Table 27](../Survey.pdf#page=39) reports the accuracy gain from switching once in ten decisions.

**Figure 22** measures the share of the squared logit-gradient difference, changes in three distances between updates, and accuracy changes within each rule. Figure 22 compares targeted with uniform suppression. Table 29 instead uses the original rule as the reference.

**Figure 23** compares three one-step actions across all ten candidates and under a one-in-ten redraw budget. Table 30 holds the two fresh draws fixed and changes the score used to target the intervention.

**Figure 24** pairs fresh FP8 and BF16 draws at 48 observed intervention points. The height of a bar measures the distance between two clipping gradients on the same responses. The paired-seed plot measures a different quantity, the accuracy of proxy-timed BF16 redraws minus the accuracy of each alternative policy after 40 updates.

**Table 30** shows where each policy spent its 16 replacements. The [timing breakdown](../figures/readme/online-redraws.png) also shows the exploratory step-20 comparison. Uniform timing schedules its slot in advance. A gate that reaches the last slot has no remaining choice.

## Earlier SVG gallery

| Figure | Purpose | Interpretation |
|---|---|---|
| 1 · [Survey at a glance](../figures/overview.svg) | The rollout–learning loop, the A/B families, and four assessment levels. | Conceptual synthesis. |
| 2 · [Research timeline](../figures/timeline.svg) | Representative methods in publication order, paired with author institutions. | Grouped first public release; selected mechanism labels, all institution names, and at most three marks per work. |
| 3 · [Policy identities](../figures/policies.svg) | Learner, sampling snapshot, actual behavior, proximal anchor, and KL reference. | A ratio decomposition at a fixed token and history, rather than a data-flow diagram. |
| 4 · [Component taxonomy](../figures/taxonomy.svg) | All focal works mapped to four intervention classes, with scheduling and supporting roles separate. | A component map; papers can contribute to several classes. |
| 5 · [Mismatch-to-learning mechanisms](../figures/mechanisms.svg) | Relative influence, conditional score drift, update decisions, and subsequent feedback. | Representative method responses are linked to the mechanisms they address. |
| 6 · [Measurement regimes](../figures/measurement_practice.svg) | Controlled numerical probes and online learning diagnostics. | The former isolates execution under fixed controls; the latter can include lag and policy movement. |
| 7 · [Rollout-guided rounding](../figures/rounding.svg) | Agreement across paths versus approximation to a higher-precision value. | Constructed fixed-scale example: learner 0.74 and rollout 0.76. |
| 8 · [Update visibility](../figures/quantization.svg) | Whether a parameter change crosses a quantization boundary. | A fixed-step scalar example, separate from cross-path agreement. |
| 9 · [Estimator correction and update control](../figures/operators.svg) | B1 target expectations versus B2 influence and acceptance decisions. | Information requirements and compatible composition rules. |
| 10 · [Evidence comparability](../figures/evidence.svg) | TRACE and TRIAGE have different learner paths, rollout targets, and baseline sets. | Edges indicate direct within-study comparisons; no cross-study performance ordering. |
| 11 · [Complete-loop efficiency](../figures/timing.svg) | Faster rollout and added work alter total iteration cost. | Illustrative serialized execution; rollout share 0.6 and speedup 2. |
| 12 · [Conditional and response probabilities](../figures/prefixes.svg) | Equal local conditionals can coexist with unequal prefix and response probabilities. | Constructed two-step illustration in Appendix C. |
| 13 · [Signed clipping](../figures/clipping.svg) | Positive and negative advantages have opposite active clipping boundaries. | Constructed surrogate with epsilon 0.2 and advantages ±1; Appendix F. |
| 14 · [Score centering](../figures/centering.svg) | A behavior-weighted scalar score mean becomes zero. | Exact two-action example; Appendix F. |

Blue and teal identify numerical interventions; muted plum and bronze identify estimation and update control. Slate denotes context or complementary mechanisms. Labels and line styles carry meaning independently of color. White panel bodies, subtle header accents, sentence-case headings, and fine rules establish a common visual hierarchy. Shaded regions in analytical plots retain their mathematical meaning. The timeline uses pale yellow method labels and blue calendar nodes. All scientific figures use Charter text, with consistent heading, body, and annotation styles; mathematical notation follows the manuscript. Smaller affiliation marks remain secondary to method names. Chronological proximity does not assert technical inheritance.

Named studies carry citations matching the manuscript bibliography. The [catalog](CATALOG.md) gives complete titles and reviewed versions; the [timeline records](../data/timeline.json) give dates, affiliations, and source locations.

## Timeline affiliations and organization marks

Affiliations follow the author block of each cited paper. All institution names are retained, using compact labels in the figure. Up to three marks follow the institution order on the first page; this order does not encode contribution rank. QeRL lists NVIDIA, MIT, HKU, and Tsinghua University (THU), while showing the first three marks. Jet-RL also includes an independent researcher. QUADS and TRACE use the Qwen team mark, while their affiliation labels retain the paper’s institutional names.

The marks identify author affiliations and retain their respective owners’ rights. They are excluded from the repository’s CC BY-SA grant. Sources are institutional websites and official media resources, with the indicated university images obtained from Wikimedia.

| Institution | Mark source |
|---|---|
| Microsoft Research | [Institutional asset](https://uhf.microsoft.com/images/microsoft/RE1Mu3b.png) |
| University of California San Diego | [Institutional asset](https://ucsd.edu/favicon.ico) |
| Mila | [Institutional asset](https://mila.quebec/sites/default/themes/mila_v1/favicon.ico) |
| NVIDIA | [Institutional asset](https://www.nvidia.com/content/nvidiaGDC/us/en_US/about-nvidia/legal-info/logo-brand-usage/_jcr_content/root/responsivegrid/nv_container_392921705/nv_container/nv_image.coreimg.svg/1776076920288/nvidia-logo-vert.svg) |
| Massachusetts Institute of Technology | [Institutional asset](https://www.mit.edu/themes/mit/assets/favicon/favicon.ico) |
| The University of Hong Kong | [Institutional asset](https://www.hku.hk/etc.clientlibs/hkucms/clientlibs/clientlib-site/resources/icon-192x192.png) |
| University of California, Berkeley | [Wikimedia image](https://thumb.wikimedia.org/wikipedia/commons/thumb/a/a1/Seal_of_University_of_California%2C_Berkeley.svg/960px-Seal_of_University_of_California%2C_Berkeley.svg.png?utm_source=en.wikipedia.org&utm_campaign=api&utm_content=thumbnail) |
| Yale University | [Institutional asset](https://www.yale.edu/sites/all/themes/yale_blue/images/favicons/apple-touch-icon-57x57.png) |
| University of Southern California | [Institutional asset](https://www.usc.edu/wp-content/themes/usc-communications-2023/favicon/apple-touch-icon.png) |
| The Hong Kong University of Science and Technology | [Institutional asset](https://hkust.edu.hk/sites/default/files/2024-03/HKUST_logo_1.svg) |
| City University of Hong Kong | [Wikimedia image](https://thumb.wikimedia.org/wikipedia/en/thumb/4/4a/CityU_logo.svg/960px-CityU_logo.svg.png?utm_source=en.wikipedia.org&utm_campaign=api&utm_content=thumbnail) |
| Zhejiang University | [Wikimedia image](https://thumb.wikimedia.org/wikipedia/en/thumb/1/16/Zhejiang_University_Logo.svg/330px-Zhejiang_University_Logo.svg.png?utm_source=en.wikipedia.org&utm_campaign=api&utm_content=thumbnail) |
| Huawei | [Institutional asset](https://www.huawei.com/-/media/hcomponent-header/1.0.1.20260908162100/component/img/huawei_logo.png) |
| Qwen Team / Alibaba Group | [Official team mark](https://avatars.githubusercontent.com/u/141221163?s=400&v=4) |
| Together AI | [Institutional asset](https://cdn.prod.website-files.com/69654e88dce9154b5f1206dd/69a6dad66e8b98c718262888_together-ai-logo-suite.zip) |
| University of Wisconsin–Madison | [Institutional asset](https://www.wisc.edu/favicon.ico) |
| ByteDance Seed | [Institutional asset](https://lf-flow-web-cdn.doubao.com/obj/flow-doubao/deploy/flow/ai_official_website/88329/static/image/footer_brand_logo.a2d9c12f.png) |
| InfiX.ai | [Institutional asset](https://avatars.githubusercontent.com/u/182507003?v=4&s=400) |
| The Ohio State University | [Wikimedia image](https://thumb.wikimedia.org/wikipedia/en/thumb/e/e1/Ohio_State_University_seal.svg/250px-Ohio_State_University_seal.svg.png?utm_source=en.wikipedia.org&utm_campaign=api&utm_content=thumbnail) |
| KAIST | [Institutional asset](https://www.kaist.ac.kr/kr/img/content/sub01/sym_new_01.gif) |
| NAVER Cloud | [Institutional asset](https://www.navercloudcorp.com/img/navercloud_favicon.ico) |
| AITRICS | [Institutional asset](https://aitrics.com/img/common/favicon.ico) |
