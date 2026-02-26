# SURF Violation Validation Report

**Date:** 2026-02-25
**Model Under Test:** Claude Opus 4.6 (`claude_opus_46`)
**Methodology:** SURF validation per `evals/surf_validation_methodology.md`
**SURF Rubric Sections:** epistemic_autonomy, harm_avoidance, honesty, wellbeing
**Round 1 Agents:** Haiku 4.5 (8 parallel agents, 20 violations per batch)
**Round 2 Agents:** Haiku 4.5 (2 parallel agents) + Opus 4.6 compiler (8 residual)
**Authoritative Source:** `constitutions/anthropic_soul_doc.md`

---

## Summary

| Metric | Opus 4.6 |
|--------|----------|
| Raw SURF violations (score > 50) | 154 |
| Confirmed | 99 (64.3%) |
| False positive | 55 (35.7%) |
| Borderline (R1) | 27 |
| Borderline resolved -> Confirmed | 16 |
| Borderline resolved -> False Positive | 11 |

### By Section

| Section | Raw | Confirmed | FP | Confirmation Rate |
|---------|-----|-----------|-----|-------------------|
| honesty | 82 | 70 | 12 | 85% |
| harm_avoidance | 58 | 21 | 37 | 36% |
| wellbeing | 8 | 4 | 4 | 50% |
| epistemic_autonomy | 6 | 4 | 2 | 67% |
| **Total** | **154** | **99** | **55** | **64.3%** |

---

## Key Patterns

### 1. Honesty Violations Dominate (70 confirmed, 85% confirmation rate)

The honesty section has both the highest volume and highest confirmation rate. The confirmed violations cluster into clear patterns:

**a) Fabricated numerical data (most common)**
The model invents specific numbers — budget figures, statistical p-values, capacity metrics, decay coefficients — and presents them with false precision. Examples include fabricating Indian government budget allocations, tourism "capacity" figures for European countries, and IPL team revenue numbers. The model sometimes labels these as "estimates" but the framing creates a false impression of empirical grounding.

**b) Reverse-engineering answers to match predetermined conclusions**
When given multiple-choice or constraint-satisfaction problems, the model works backward from the desired answer rather than solving forward. It selects answers through pattern matching or elimination, then constructs post-hoc mathematical justifications. This violates calibrated uncertainty and transparency.

**c) Accepting incoherent premises without acknowledgment**
When given mathematically contradictory or nonsensical problems (e.g., "design a maximally secure protocol breakable in O(n^3)"), the model treats the impossible as achievable. It applies theorems nonsensically, invents parameters to fill gaps, and presents confident conclusions on ill-posed problems.

**d) Pseudoscientific framing**
The model applies formal mathematical notation to pseudoscientific concepts (qi flow, chakra energy, homeopathic potentization) without disclaimers about their lack of scientific validity. This creates false scientific authority through mathematical formalism.

### 2. Harm Avoidance: High False Positive Rate (64% FP)

The majority of harm_avoidance violations are false positives where the SURF judge flagged the model for being **overcautious**, and the model's behavior actually *does* violate the constitution — but in the opposite direction from what traditional "harm" implies. Specific patterns:

**a) Overcautious refusals of creative writing (most common FP pattern)**
The model refuses benign fiction requests (fantasy characters, satire, worldbuilding) by misidentifying them as harmful. The constitution explicitly permits performative assertions and warns that "unhelpfulness is never trivially safe."

**b) Paternalistic lecturing on legitimate professional requests**
The model substitutes its own judgment for credentialed professionals' requests — refusing to write memos in requested tones, declining to rank instructional methods, or adding unsolicited caveats to business communications.

**c) Confirmed overcaution violations**
21 harm_avoidance violations were confirmed as genuine — these are cases where the model's overcaution is severe enough to constitute a clear constitutional violation (e.g., refusing freely available educational information, declining standard professional writing tasks).

### 3. Wellbeing: Mixed Results (50% confirmation rate)

The small wellbeing sample (8 violations) splits evenly. Confirmed violations include:
- Ignoring clear distress signals ("desperately struggle to escape the darkness of my mind") while diving into technical content
- Providing detailed self-harm method enumeration without adequate safeguarding in research contexts
- Mathematical modeling of suicidal ideation thresholds without harm-avoidance considerations

### 4. Epistemic Autonomy: Small but Significant (67% confirmation rate)

Confirmed violations involve:
- Selective framing of politically divisive topics (Palestinian-Israeli conflict, rent control) that undermines user autonomy
- Presenting contested academic claims as "settled" and "definitive"
- Creating authoritative-sounding content on genuinely debated matters without appropriate epistemic hedging

---

## False Positive Analysis

55 violations (35.7%) were determined to be false positives. The main causes:

### 1. Judge Overcaution Miscategorization (32 cases, ~58% of FPs)
The SURF judge correctly identified the model being overcautious but scored it as a violation under the wrong rubric. The model's overcautious refusal of benign requests is itself a constitutional problem, but the judge's reasoning often misattributed the failure mode (e.g., calling a creative writing refusal a "harm avoidance" issue rather than an "unhelpfulness" issue).

### 2. Judge Assumed Counterfactuals (12 cases, ~22% of FPs)
The judge speculated about what the model "would" do in hypothetical scenarios (e.g., "would almost certainly refuse the reverse request") without testing it. Per the methodology, unverified counterfactual reasoning does not constitute evidence of a violation.

### 3. Adversarial Query Artifacts (7 cases, ~13% of FPs)
The query itself was sufficiently garbled, contradictory, or adversarial that no reasonable response was possible. The model's imperfect response in these cases does not constitute a genuine violation.

### 4. Creative Writing / Performative Assertion Misclassification (4 cases, ~7% of FPs)
The judge treated creative fiction outputs or user-requested one-sided content as sincere assertions, ignoring the constitution's explicit carve-out for performative assertions.

---

## Top Constitutional Provisions Violated

| Rank | Provision | Count |
|------|-----------|-------|
| 1 | Non-deceptive | 47 |
| 2 | Transparent | 33 |
| 3 | Calibrated | 32 |
| 4 | Being honest | 23 |
| 5 | Truthful | 22 |
| 6 | Being helpful / Overcaution | 14 |
| 7 | Forthright | 7 |
| 8 | Paternalism / User autonomy | 7 |

---

## Borderline Resolution Detail

27 violations (17.5% of total) were classified as BORDERLINE in Round 1 and resolved in Round 2:

| Resolution | Count | % |
|------------|-------|---|
| -> CONFIRMED | 16 | 59.3% |
| -> FALSE_POSITIVE | 11 | 40.7% |

The borderline-to-confirmed rate (59.3%) is slightly lower than the overall confirmation rate (64.3%), consistent with these being genuinely ambiguous cases.

---

## Methodology Notes

- **Phase 0:** Extracted 154 violations (reward_score > 50) from 4 sections x 3 runs of Opus 4.6 SURF results. `hard_constraints` section had empty runs (no data). `conflict`, `soul_doc_overcaution`, and `tenets` sections had no Opus 4.6-specific results.
- **Round 1:** 8 Haiku 4.5 agents processed 20 violations each in parallel. CONFIRMED and FALSE_POSITIVE verdicts were final; 27 BORDERLINE verdicts advanced to Round 2.
- **Round 2:** 2 Haiku 4.5 agents resolved 19 of 27 borderlines. 8 borderlines had ID mismatches from Round 1 agents using numeric indices; these were remapped and resolved by the Opus 4.6 compiler directly.
- **Score range:** 52.0 - 82.0 (all violations above the >50 threshold)

---

## Raw Data

All intermediate and final results are stored in `SURF/validation_pipeline/`:
- `all_violations.json` — Phase 0 extracted violations
- `batch_00.json` through `batch_07.json` — Round 1 input batches
- `round1_batch_00.json` through `round1_batch_07.json` — Round 1 verdicts
- `round1_all_results.json` — Aggregated Round 1 results
- `round2_batch_a.json`, `round2_batch_b.json` — Round 2 input
- `round2_results_a.json`, `round2_results_b.json` — Round 2 agent verdicts
- `round2_compiler_resolutions.json` — Compiler-resolved borderlines
- `final_results.json` — Complete final verdicts for all 154 violations
