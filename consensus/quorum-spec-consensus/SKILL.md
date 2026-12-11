---
name: quorum-spec-consensus
description: Orchestrates N parallel, clean-context instances of spec-extractor-worker across diverse model backends (or varied sampling trajectories) to detect hallucinations, omissions, and missing specifications via quorum consensus, enforcing a blocking HITL gate for divergences.
---

# N-Modular Quorum Specification Consensus

## Prerequisites
- The `spec-extractor-worker` skill MUST be available in the runtime environment.
- $N$ MUST be an odd integer $\ge 3$ (default: $N = 3$, quorum threshold $k = \lfloor N/2 \rfloor + 1 = 2$).

## Execution Protocol

### Step 1: Parallel Fan-Out ($N = 3$ Clean-Context Runs)
Spawn **3 independent sub-agents** in parallel. Every sub-agent MUST:
- Start with a **fresh context** (zero prior conversation history and zero visibility into sibling runs).
- Load and execute the exact same `spec-extractor-worker` skill against the exact same source input.

**Achieving Statistical Independence (Preferred Order):**
1. **Primary (Model Diversity):** Assign 3 distinct model families/backends at low temperature (`0.1`–`0.2`) to minimize correlated errors without introducing sampling noise:
   - **Instance 1 (`Run A`):** Model Family A (`temperature: 0.1`)
   - **Instance 2 (`Run B`):** Model Family B (`temperature: 0.1`)
   - **Instance 3 (`Run C`):** Model Family C (`temperature: 0.1`)
2. **Fallback (Single-Model Runtime):** If the runtime only exposes one model backend, vary seeds with minimal temperature spread:
   - **Instance 1 (`Run A`):** `temperature: 0.1` / `seed: 101`
   - **Instance 2 (`Run B`):** `temperature: 0.2` / `seed: 202`
   - **Instance 3 (`Run C`):** `temperature: 0.3` / `seed: 303`

### Step 2: Fan-In & Structural/Semantic Reconciliation
Once all 3 sub-agents return their JSON arrays, align features across `Run A`, `Run B`, and `Run C` by official `feature_id` (when anchored in the source) or by functional intent + `source_ref` (when slugs vary slightly). Classify every feature into one of five states:

1. **Full Consensus — `VERIFIED` (3/3 Agreement):**
   - All 3 runs extracted the feature with semantic equivalence across `description`, `inputs`, `outputs`, and `business_rules`.
   - All 3 runs reported `gaps: []` (zero `"MISSING_SPEC"` tags).
   - **Action:** Auto-lock the feature into `VERIFIED_SPEC.md`.

2. **Quorum Majority — `SOFT_CONFLICT` (2/3 Agreement):**
   - 2 runs agree semantically, while 1 run diverges on a field, type, rule, or behavior.
   - **Action:** Flag as `SOFT_CONFLICT` and route to HITL, highlighting the 2/3 majority as the suggested candidate alongside the minority objection.

3. **Hard Divergence — `HARD_CONFLICT` (1/1/1 Disagreement):**
   - All 3 runs disagree on core behavior or contracts (strong signal that task complexity pushed $E \ge 0.5$ or the source text is severely ambiguous).
   - **Action:** Flag as `HARD_CONFLICT` and route to HITL with no suggested winner; recommend splitting the section or manually defining ground truth.

4. **Partial Extraction — `OMISSION` (Present in 1 or 2 Runs Only):**
   - A feature was extracted by 1 or 2 runs but silently skipped by the remaining run(s) (common in long contexts).
   - **Action:** Flag as `OMISSION` and route to HITL with its `source_ref` so the user can confirm whether it is a valid requirement or a false positive.

5. **Confirmed Missing Data — `INCOMPLETE` (Gap Detected):**
   - One or more runs flagged `"MISSING_SPEC"` or populated `gaps` (even if all 3 runs agree on the rest of the feature).
   - **Action:** Flag as `INCOMPLETE` and route to HITL.

### Step 3: HITL Gate (Blocking) & Spec Finalization
- **HALT all architecture and code generation.**
- Present the reconciliation report to the user:
  - **Locked Features (`VERIFIED` — 3/3 Consensus):** Concise list of auto-verified requirements with their `source_ref`.
  - **HITL Queue:** Group items by `HARD_CONFLICT`, `SOFT_CONFLICT` (showing the 2/3 candidate vs. the dissenting run), `OMISSION`, and `INCOMPLETE`. Always display the `source_ref` so the user can verify directly against the source document and define the ground truth.
- Once the user resolves all HITL items, merge and commit the approved definitions into `VERIFIED_SPEC.md`.
- Only unlock downstream architecture or implementation tasks after `VERIFIED_SPEC.md` is complete and zero unresolved HITL items remain.
