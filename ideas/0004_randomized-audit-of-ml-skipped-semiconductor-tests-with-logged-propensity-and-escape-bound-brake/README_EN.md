# 0004: Randomized audit of semiconductor tests skipped by AI, with unbiased escape-rate estimation from logged audit probabilities and an automatic brake on the upper bound

- **ID**: 0004
- **Published**: 2026-12-23
- **Conceived**: 2026-12-22
- **Field**: Testing of integrated circuits (G01R 31/28) / quality control in semiconductor manufacturing / machine learning (G06N 20) / sampling inspection
- **License**: [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/) (public domain)
- **日本語**: [README.md](./README.md) / **简体中文**: [README_CN.md](./README_CN.md)

> This document is a defensive publication. Its purpose is to make the technical ideas below public knowledge. Anyone may make, sell, modify or use them freely without permission or attribution. Examiners and applicants may cite every configuration, method and variant in this document as prior art.

## Representative drawing

![Representative drawing](./figure.svg)

FIG. 1: A risk model 20 gives each die 10 a risk score 21, and a test policy unit 30 decides whether the die gets a reduced test 41. A die assigned to the reduced test still gets the full test 42 (an audit) if a random number source 31 selects it with the logged audit probability 32. The log 50 keeps, per die, the score, audit probability, random seed, model version and result. An escape estimator 60 weights audit results by the inverse of the audit probability to estimate the escape rate. When the upper confidence bound 61 exceeds the quality target 71, a brake unit 70 raises the audit probability or stops reducing.

## Summary

When AI skips tests die by die (adaptive test), **the answer to a skipped test never comes back**. If a die the AI judged "safe" is actually defective, nobody ran that test, so neither the AI nor the line notices. Escapes can rise while the logs show nothing happening.

The method here **deliberately sends a random fraction of the reduced dies to the full test**. The probability of selection (audit probability) may differ per die, but it is **always greater than zero and logged per die**. Weighting audit results by the inverse of the audit probability gives an unbiased estimate of the escape rate over all reduced dies (Horvitz–Thompson estimation). When the **upper confidence bound** of the estimate exceeds the quality target, the system automatically audits more or stops reducing.

## Background

- Changing per-die test content according to inline defect inspection scores is known. KLA's US11798827B2 (priority 2021-05-06) chooses, per die, a nominal test, added tests, a skip, or a deep test according to an inline defect score (I-PAT). KLA's US11624775B2 (priority 2021-06-07) skips burn-in or system-level test for low-risk dies. In the parts read, neither has a random audit of skipped dies, logged audit probabilities, or control by a confidence bound on the escape rate.
- Keeping skipped tests running on some dies is also known. Xilinx's US6367041B1 (priority 1998-03-19) runs the full test on a set number of sample devices, such as the start of a lot, skips the tests that all passed for the rest, and sets the sample size and skip size statistically from the guaranteed AQL. National Semiconductor's US7626412B2 (priority 2007-09-05) alternates full tests and skip tests by fixed counts, and returns to the full test after a failure until enough consecutive passes. Qualcomm's US20170010325A1 (priority 2015-07-08, abandoned) runs non-failing tests periodically and quantifies the escape rate with a statistical model. In all of them the audit is chosen by **period, position or fixed count**. In the parts read, none varies the probability with per-die risk and weights by that probability.
- IBM's US11199505B2 (priority 2018-08-23) predicts per-die pass/fail with a confidence level from optical metrology spectra and decides whether to run the full inline test. It says dynamic die selection reduces the bias of fixed die maps, but that bias is about placement, not estimator weighting.
- Statistics and other fields have the same mechanism under other names (convergence).
  - **Horvitz–Thompson estimation** (1952): weights a sample with known selection probabilities by their inverses to estimate a population total without bias.
  - **Switching rules in sampling inspection** (ISO 2859-1 and others): switch between normal, reduced and tightened inspection according to results. Skip-lot sampling (Dodge) is of the same family.
  - **Reject inference in credit scoring**: applicants rejected at screening never get repayment records (labels). One method approves a random fraction to get them.
  - **Off-policy evaluation in contextual bandits**: logs the probability with which each action was chosen and estimates another policy's performance by inverse-probability weighting.

  This document is the combination of these applied to adaptive test in semiconductors. That the searches above found nothing with all three elements is only a report on the terms, databases (Google Patents, general web search) and language (English) searched. J-PlatPat and non-patent literature (conference papers such as ITC and VTS) were not searched.

## Problems to be solved

1. Estimate the escape rate, for the skipped tests, of the dies the AI judged reducible, while those dies get no labels.
2. Keep the estimate unbiased even when the audit share differs per die (for example, auditing likely-risky dies more).
3. Decide when the escape rate exceeds the quality target in a way that does not raise false alarms each time the data is looked at, and stop automatically.
4. Reduce the skew of the AI's retraining labels toward "dies the AI sent to the full test".

## Corrections to the original idea

The original discussion (between the proposer and generative AIs) raised the following.

| Original idea | Problem | Treatment here |
| :--- | :--- | :--- |
| (1) Dynamically skip or focus ATE test items per die | US11798827B2 is nearly this | Treated as known background, not claimed |
| (2) Score latent defects before burn-in | US11624775B2 is nearly this | Same. Listed as one application in variant V6 |
| (3) Automatically back-propagate physical causes to PDK differences when porting across foundries | Prior art not searched. The data flow was not made concrete | Not included |
| "Make semiconductor QA efficient with AI" | Too abstract to be a strong citation | Narrowed to one point: the answer to a skipped test never comes back |

## Configuration

| Ref. | Element | Role |
| :--- | :--- | :--- |
| 10 | Die | Device under test, on the wafer or after packaging |
| 11 | Input data | Inline defect inspection and metrology, parametric values from wafer test, results of neighboring dies on the same wafer, etc. |
| 20 | Risk model | Produces the risk score 21 from input data 11. Machine learning or rules |
| 21 | Risk score | Defect likelihood r_i of die i |
| 30 | Test policy unit | Decides per die whether to use the reduced test 41 and the audit probability 32 |
| 31 | Random number source | Random numbers that decide audits. The seed is logged so the choice can be reproduced |
| 32 | Audit probability | Probability p_i that a die assigned to the reduced test is sent to the full test |
| 40 | Tester | ATE, prober, handler |
| 41 | Reduced test | Test with some test items T skipped |
| 42 | Full test (audit) | Test including T |
| 50 | Log | Per die: identifier, r_i, reduce decision, p_i, random seed, audited or not, result of T, model version |
| 60 | Escape estimator | Estimates the escape rate from audit results |
| 61 | Upper confidence bound | Upper bound of the estimate |
| 70 | Brake unit | Compares the upper bound with the quality target 71 and changes the policy |
| 71 | Quality target | Escape budget (DPPM, etc.) allotted to the skipped tests T |
| 80 | Retraining unit | Uses audit results, weighted, to train the risk model 20 |

### Test policy unit 30

1. If the risk score r_i is below a threshold θ, the die is a reduce candidate. At or above the threshold, it gets the full test 42 (this is not an audit).
2. Each reduce candidate gets an audit probability p_i. p_i is at least a floor p_min (e.g., 0.5–5 %, example values) and may grow as r_i nears the threshold (e.g., p_i = p_min + (1 − p_min)·(r_i / θ)^k, k an example shape factor).
3. With a uniform random number u_i in 0–1, the die gets the full test 42 if u_i < p_i, otherwise the reduced test 41.
4. p_i and the seed of u_i are written to the log 50 before testing. **Whether to audit is decided before the test and is not changed by results during the test.** Deciding afterward breaks the meaning of p_i.

Keeping p_i above zero is the key. In any stratum where p_i = 0, no weighting can estimate that stratum's escapes (no return is not the same as nothing there).

### Escape estimator 60

Let S be the set of reduce candidates and A the set of audited dies among them. y_i = 1 if any of T fails on die i, 0 if all pass.

- **Estimated escape count (Horvitz–Thompson)**: Ŷ = Σ_{i∈A} y_i / p_i
- **Estimated escape rate**: ê = Ŷ / |S| (per reduce candidate). Multiply by the share of reduce candidates to express it per shipped unit.
- **Ratio estimate (Hájek)**: ê_H = (Σ_{i∈A} y_i / p_i) / (Σ_{i∈A} 1 / p_i). Often has smaller variance, at the cost of a slight bias.

If p_i is known and greater than zero, ê is unbiased (derived: E[1{i∈A}] = p_i, so each term has expectation y_i). This holds even if the risk model is wrong, as long as p_i is read from the log. It breaks when the logged p_i disagrees with how dies were actually chosen.

### Upper confidence bound 61 and brake unit 70

Escapes are rare, so normal-approximation intervals do not work (only zero to a few cases have y_i = 1).

- If all p_i are equal, use the exact binomial upper bound from audit count and failure count (Clopper–Pearson). With zero failures the upper 95 % bound is about 3 / audit count (derived: the "rule of three").
- If p_i differ, get the upper bound from a concentration inequality on the weighted sum (empirical Bernstein, etc.) or by bootstrap.
- The log grows every day and the bound is looked at each time, so using a fixed-sample interval each time accumulates the chance of catching an accidental exceedance with every look. Use **a confidence sequence that is valid whenever it is looked at (e.g., betting-based constructions)**, or fix the number of looks and split the significance level.

The brake unit 70 compares the upper bound U with the quality target 71, E*.

| State | Condition | Action |
| :--- | :--- | :--- |
| Normal | U ≤ E* | Use the current θ and p_i |
| Tightened | U > E* | Raise p_min, lower θ (reduce fewer dies), or stop reducing for that product or stratum |
| Relaxing | After tightening, U ≤ E*·h (h < 1, e.g., 0.5, example value) holds for a set period | Return to normal one step at a time |

Relaxing on a condition stricter than E* prevents flapping at the boundary (hysteresis). This has the same shape as the switching rules of ISO 2859-1.

### Retraining unit 80

Audited dies are the few correct labels from dies the risk model 20 judged "safe" yet ran T on. In retraining, the loss of each audited die is weighted by 1 / p_i. Without this, training data skews toward "dies the model sent to the full test", and the next model keeps learning that its own judgment is right.

When the model version changes, restart the escape estimate per model version. Do not mix audit results of dies under the old version into the new version's estimate.

## Variants

All of the following are within the scope of this publication and may be combined freely.

**V1. Unit of audit**
(a) Per die (default), (b) a separate p_i per test item, (c) per wafer or lot (when there is correlation within a lot, treat the estimate and confidence bound as clustered by lot).

**V2. How to set the audit probability**
(a) Constant, (b) varied with the risk score (default), (c) fixed per risk stratum and stratum estimates combined, (d) optimized to minimize the estimate's variance (allotting more to strata where escapes are likely), (e) raised or lowered with tester idle time (still decided and logged before testing).

**V3. Source of randomness**
(a) Pseudo-random numbers with logged seed, (b) a hash of the die identifier and a secret key (reproducible, and unpredictable to operators and the line), (c) physical random numbers. In all cases, periodically check from the tally of audit shares that selection matches the logged p_i.

**V4. Using answers that come back late**
Also log defects found in later steps (final test, system-level test, burn-in, field failures) on reduced dies. These are only a lower bound of what was found, so the escape estimate uses audit results. The difference between the two is used to estimate the detection power of later steps.

**V5. Improving the estimate**
(a) Doubly robust estimation (fill in y with the risk model's prediction and weight only the residual by inverse probability), (b) truncating weights at a floor of p_i (trading bias for variance), (c) Bayesian estimation with the escape rate of past products as a prior.

**V6. Steps it applies to**
Item skipping in wafer test, item skipping in final test, burn-in exemption, system-level test exemption, sampling in inline inspection and metrology (which wafers and points to measure), re-inspection of items a visual inspection AI judged good.

**V7. Beyond semiconductors**
When AI omits inspections in board assembly, or for automotive parts, pharmaceuticals or food. In continuous integration of software, when a predictive model judges "this change will not fail" and skips tests, run them randomly with logged probabilities.

**V8. Allotting the quality target**
Split the product-wide DPPM target into escape budgets per group of skipped tests. Stop reducing first for the test groups about to use up their budget.

**V9. Publishing audit results**
Include the reduce share, audit count, escape estimate and upper bound in quality reports to customers.

## Method

1. The risk model 20 produces the risk score r_i of die i from input data 11.
2. The test policy unit 30 decides whether the die is a reduce candidate and its audit probability p_i (> 0), decides the audit by random number, and writes p_i and the seed to the log 50.
3. The tester 40 applies the full test 42 including T if audited, otherwise the reduced test 41.
4. The result of T on audited dies is written to the log 50.
5. The escape estimator 60 weights audit results by 1 / p_i to produce the escape rate and the upper confidence bound 61.
6. The brake unit 70 compares the upper bound with the quality target 71, raises audit probability or reduces less if exceeded, and relaxes once the bound stays well below.
7. The retraining unit 80 retrains the risk model 20 with audit results weighted by 1 / p_i. When the model version changes, the estimates are separated.

## Effects

- **Escapes of skipped tests become visible**: the escape rate of a set with no labels becomes a number, without bias.
- **Audits can be focused where needed without bias**: auditing likely-risky dies more is corrected by the logged probabilities.
- **A stopping point is defined**: tightening happens automatically when the upper bound exceeds the target, and false alarms do not grow with the number of looks.
- **The AI does not keep learning that it is right**: weighting corrects the skew of retraining labels.

Remaining error: the escape estimate is bound by the audit count. For products whose escape rate is near the target, the upper bound may not fall below the target unless audits are increased, so reduction may never start (derived: with zero failures the upper bound is about 3 / audit count, so showing 10 DPPM needs about 300,000 audited units). The balance between test time added by audits and test time saved by reduction has not been measured in this document.

## Technical features disclosed (scope of this defensive publication)

Each of the following is intended to be public knowledge alone and in any combination.

**System**

1. A semiconductor test system that selects a reduced test skipping some test items based on a per-die risk score, wherein some of the dies judged for the reduced test are selected by random number with an audit probability greater than zero and sent to a full test including the test items that would be skipped, and the audit probability of each die is logged.
2. The system of 1, wherein the audit probability varies with each die's risk score.
3. The system of 1, wherein results of audited dies are weighted by the inverse of the audit probability to estimate the escape rate over all dies judged for the reduced test.
4. The system of 3, wherein an upper confidence bound of the escape rate is obtained and, when it exceeds a quality target, the audit probability is raised, the reduction threshold is lowered, or reduction is stopped.
5. The system of 4, which returns to normal only when a condition stricter than the quality target holds for a set period.
6. The system of 4, wherein the upper confidence bound is obtained as a confidence sequence that keeps the false-alarm probability under repeated looks.
7. The system of 1, wherein whether to audit is decided before the test, and the audit probability and random seed are logged before the test.
8. The system of 1, wherein the random number is determined by a hash of the die identifier and a secret key.
9. The system of 1, wherein the risk model is retrained with results of audited dies weighted by the inverse of the audit probability.
10. The system of 3, wherein the escape rate estimate is separated per version of the risk model.
11. The system of 3, wherein defects of reduced dies found in later steps or in the field are also logged, and the detection power of the later steps is estimated from the difference from the audit-based estimate.
12. The system of 1, wherein the unit of audit is a test item, a wafer or a lot.
13. The system of 1, wherein the reduced test is item skipping in wafer test or final test, burn-in exemption, system-level test exemption, or sampling in inline inspection or metrology.

**Method**

14. A method of monitoring omission of inspections, wherein inspections that AI or rules judge omittable are performed at random with a logged probability greater than zero, results are weighted by the inverse of that probability to estimate the escape rate of the omitted inspections, and the omission share is reduced when its upper confidence bound exceeds a target.
15. The method of 14, wherein the inspection is a manufacturing inspection of board assembly, automotive parts, pharmaceuticals or food, or a test in software continuous integration.
16. The method of 14, wherein a product-wide defect-rate target is split into budgets per group of omitted inspections, and omission is stopped first for the inspection groups about to use up their budget.

## Open items

- [ ] The claims and the latter part of the description of US11798827B2 and US20170010325A1 have not been read in full in the original (checked via summaries)
- [ ] J-PlatPat and conference literature on adaptive test (ITC, VTS, ETS, etc.) have not been searched
- [ ] The balance between test time added by audits and saved by reduction has not been measured on real data
- [ ] The width of the confidence bound under strong within-lot correlation has not been calculated

## Reference signs

| Ref. | Name |
| :--- | :--- |
| 10 | Die |
| 11 | Input data |
| 20 | Risk model |
| 21 | Risk score |
| 30 | Test policy unit |
| 31 | Random number source |
| 32 | Audit probability |
| 40 | Tester |
| 41 | Reduced test |
| 42 | Full test (audit) |
| 50 | Log |
| 60 | Escape estimator |
| 61 | Upper confidence bound |
| 70 | Brake unit |
| 71 | Quality target |
| 80 | Retraining unit |

## Sources

- [US11798827B2: Systems and methods for semiconductor adaptive testing using inline defect part average testing (KLA)](https://patents.google.com/patent/US11798827B2/en)
- [US11624775B2: Systems and methods for semiconductor defect-guided burn-in and system level tests (KLA)](https://patents.google.com/patent/US11624775B2/en)
- [US11199505B2: Machine learning enhanced optical-based screening for in-line wafer testing (IBM)](https://patents.google.com/patent/US11199505B2/en)
- [US6367041B1: Self-adaptive test program (Xilinx)](https://patents.google.com/patent/US6367041B1/en)
- [US7626412B2: Adaptive test time reduction for wafer-level testing (National Semiconductor)](https://patents.google.com/patent/US7626412B2/en)
- [US20170010325A1: Adaptive test time reduction (Qualcomm)](https://patents.google.com/patent/US20170010325A1/en)
- Horvitz, D. G.; Thompson, D. J. "A Generalization of Sampling Without Replacement From a Finite Universe." *Journal of the American Statistical Association* 47 (1952): 663–685.
- ISO 2859-1: Sampling procedures for inspection by attributes (switching rules)

(All accessed 2026-12-23. Patents were checked in the Google Patents text, partly via summaries.)

## License

This document is dedicated to the public domain under [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/).
