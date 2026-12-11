# Consensus Skills

N-modular quorum consensus workflow for exhaustively extracting, cross-checking, and verifying software specifications from source documents while detecting hallucinations, omissions, and missing requirements before any architecture or code generation begins.

---

## Skills Included

| Skill | Role | Description |
| :--- | :--- | :--- |
| [`quorum-spec-consensus`](./quorum-spec-consensus/SKILL.md) | Orchestrator | Runs $N$ parallel, clean-context instances of `spec-extractor-worker` across diverse model backends (or varied sampling trajectories) to reconcile outputs via quorum consensus, enforcing a blocking HITL gate for divergences. |
| [`spec-extractor-worker`](./spec-extractor-worker/SKILL.md) | Worker | Atomic specification extractor that exhaustively extracts features, contracts, source anchors (`source_ref`), and explicit `MISSING_SPEC` gaps in strict JSON with zero extrapolation. |

---

## Workflow Overview

```text
Source Document
       │
       ▼
1. quorum-spec-consensus (Orchestrator)
       ├──► 2. spec-extractor-worker (Run A) ──┐
       ├──► 2. spec-extractor-worker (Run B) ──┼──► Fan-In Diff + HITL Gate ──► VERIFIED_SPEC.md
       └──► 2. spec-extractor-worker (Run C) ──┘
```

### Execution Order
1. **Invoke `quorum-spec-consensus`** against your source document (PRD, RFC, RFP, technical spec, etc.).
2. **Parallel Fan-Out:** The orchestrator automatically spawns $N = 3$ independent, clean-context sub-agents running `spec-extractor-worker` (preferring 3 distinct model families at low temperature `0.1–0.2`, or varied seeds as fallback).
3. **Fan-In & Classification:** Outputs are aligned by `feature_id` / `source_ref` and classified into:
   * **`VERIFIED` (3/3 consensus, zero gaps):** Auto-locked into `VERIFIED_SPEC.md`.
   * **`SOFT_CONFLICT` (2/3 majority):** Routed to HITL with the 2/3 majority candidate vs. minority objection.
   * **`HARD_CONFLICT` (1/1/1 disagreement):** Routed to HITL with no suggested winner.
   * **`OMISSION` (present in 1–2 runs only):** Routed to HITL with `source_ref` for confirmation.
   * **`INCOMPLETE` (`MISSING_SPEC` / `gaps` detected):** Routed to HITL to define missing details.
4. **Blocking HITL Gate:** Architecture and code generation remain halted until all HITL items are resolved and merged into `VERIFIED_SPEC.md`.

---

## Installation

Install **both** skill folders together in your agent's skills directory (the orchestrator requires `spec-extractor-worker` to be available in the runtime):

* **Antigravity / Gemini CLI:** `~/.gemini/config/skills/`
* **Claude Code:** `~/.claude/skills/`
* **Project-Local:** `.agents/skills/`

---

## Author & Links

Created and maintained by **Marcos Barrera (`@Markz7e`)** — [mmbe.dev](https://mmbe.dev/)

---

## License & Attribution

Licensed under the **Apache License 2.0** — see [LICENSE](../LICENSE) and [NOTICE](../NOTICE) for details.

You are free to use, modify, and distribute these skills (including commercially), provided you retain the copyright notice and [NOTICE](../NOTICE) attribution.
