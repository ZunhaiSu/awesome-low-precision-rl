# Classification and evidence roles

A change in precision can alter token probabilities at a shared checkpoint. **Numerical design (A)** changes how the learner or sampler computes and represents values. **Learning rules (B)** change how those values shape a policy update. A single paper can introduce several operations, each with its own control.

| Class | Direct target | Assignment rule |
|---|---|---|
| A1 | Shared computation | Match learner and rollout operators, representations, or realized execution choices. |
| A2 | Numerical fidelity | Preserve update resolution or sensitive information through scaling, compensation, calibration, or selective precision. |
| B1 | Estimation | Change action weights or score expectations to address a distributional estimation problem. |
| B2 | Update influence | Change the constraints, magnitude, or direction of sampled contributions, or accept/reject a whole candidate update. |

[Figure 2](../Survey.pdf#page=2) shows eight studies that vary both numerical and learning components. Five contribute a matched comparison. A study qualifies for that comparison when the same two rules have reported scores in two numerical settings at a common model, task suite, metric and horizon. The [full study map](../Survey.pdf#page=12) links each classification to its source.

A2 contains two preservation mechanisms: retaining activation/state fidelity through compensation, calibration, or selective precision, and retaining the expression of parameter updates after quantization. These mechanisms share an information-preservation goal but address different failures. They remain within A2 without additional primary labels.

Control granularity is independent of the rule used to enforce a decision. P3O uses batch statistics to change contributions through the objective; ACRL uses response statistics to guide token weights; MIPU assesses a whole synchronized candidate. Objective design and token, segment, batch, or policy units therefore describe complementary dimensions. The [mechanism and information map](SYNTHESIS.md#mechanism-granularity-and-required-information) illustrates these distinctions.

A loss can contain an importance ratio while contributing a new update constraint. DPPO and DRPO are classified by trust-region geometry (B2), whereas Score Centering changes a conditional gradient expectation (B1). The presence of a ratio or mask alone does not fix the assignment.

These purposes can overlap. QaRL varies A1, B1 and B2 components, QuRL introduces A2 and B2 components, and QUADS combines A1 with A2. Rollout-ResQ is A2 activation compensation. P3O, DRPO, and MIPU are B2 controls over batch reliability, divergence geometry, and whole-update acceptance. Miles contributes A1 contracts and A2 precision choices; QATFactory's QARL component aligns quantized representations while retaining BF16 training matmuls. A system's adoption of TIS is distinguished from its numerical or integration contribution.

`primary_section` and `secondary_sections` refer to the earlier catalog outline. They do not rank a paper's components, novelty, or evidence strength. Ordering in `categories` does not make other components less important.

Three other fields answer different questions:

- `role`: core method/system study, supporting formulation/theory/general mismatch study, or exploration boundary case.
- `evidence_domain`: direct low-precision RL, general TIM, higher-precision comparison, diagnostic reference, or exploration boundary. MiniRL has a supporting role and direct FP8 experiments; QeRL contributes low-precision exploration evidence at a different research boundary.
- `replication_status`: whether this survey independently reproduced the source. The current records state that it did not; they do not characterize replication elsewhere.

Contribution roles describe relevance independently of experimental strength. Assessing evidence quality requires experiment-level controls, training seeds, uncertainty, baselines, and reproduction records.

Reviewed arXiv versions are pinned where the source record identifies one. Formal publication records remain distinct from arXiv versions; version-unspecified records are left explicit. The [catalog](CATALOG.md) and [source observations](EVIDENCE.md) are generated from the JSON records with `python3 scripts/build_tables.py`.

The [configuration and comparison records](COMPARISONS.md) additionally distinguish learner arithmetic, rollout W/A/KV scope, direct baselines, checkpoint selection and evaluation randomness. Method classes do not imply experimental validation in every precision regime.

The [survey](../Survey.pdf) develops the four classes in §3 and tests what diagnostics can predict in §4. [Table 15](../Survey.pdf#page=29) documents the twelve selected comparisons. [Table 18](../Survey.pdf#page=32) explains why the other 23 studies supply no row.

## Control decisions inside B2

| Decision | Representative components | Unit or signal level |
|---|---|---|
| Place update boundaries | QuRL ACR, QaRL TBPO, Calibrated Clipping | Token or response |
| Adapt to batch reliability | P3O | Batch ESS and objective weights |
| Choose constraint geometry | DPPO, DRPO | Token-level probability shifts |
| Select directional influence | ACRL, TRIAGE | Tokens/segments within responses |
| Accept a synchronized candidate | MIPU | Whole inference-policy candidate |

These are descriptions within B2, not five additional primary classes. QAT and PTQ describe adaptation procedures; low-rank/full-parameter updates and native/simulated arithmetic remain separate axes. QuRL also illustrates repeated quantization during RL without an explicit learner-side QAT path.

[Perspectives from the primary papers' related work](RELATED_WORK.md) explains the source distinctions used to refine this framework.

## Measurement is a separate view

A study can report a smaller probability gap without measuring the direction of the resulting gradient. [Table 11](../Survey.pdf#page=25) indexes the measures reported in the 32 studies. [Appendix H](../Survey.pdf#page=33) tests whether weighted overlap helps predict gradient rotation. [Appendix I](../Survey.pdf#page=38) asks whether those predictions help choose between clipping rules. The [earlier measurement catalog](MEASUREMENTS.md) gives additional examples.
