# agent-skills

Model- and platform-agnostic Agent Skills in standardized `SKILL.md` format for any LLM.

---

## Skills Catalog

### Consensus (`consensus/`)

| Skill | Role | Description |
| :--- | :--- | :--- |
| [`quorum-spec-consensus`](./consensus/quorum-spec-consensus/SKILL.md) | Orchestrator | Runs $N$ parallel, clean-context instances of `spec-extractor-worker` across diverse models or sampling trajectories to detect hallucinations, omissions, and missing specifications via quorum consensus, enforcing a blocking HITL gate. |
| [`spec-extractor-worker`](./consensus/spec-extractor-worker/SKILL.md) | Worker | Atomic specification extractor that exhaustively extracts features, contracts, source anchors, and explicit `MISSING_SPEC` gaps in strict JSON with zero extrapolation. |

#### Consensus Workflow

```text
Source Document
       │
       ▼
quorum-spec-consensus (Orchestrator)
       ├──► spec-extractor-worker (Run A) ──┐
       ├──► spec-extractor-worker (Run B) ──┼──► Fan-In Diff + HITL Gate ──► VERIFIED_SPEC.md
       └──► spec-extractor-worker (Run C) ──┘
```

---

## How to Use

Each skill is self-contained inside its own directory (`<skill-name>/SKILL.md`) using standard YAML frontmatter (`name`, `description`) and structured Markdown instructions.

### 1. Antigravity / Gemini CLI
Copy or symlink the desired skill folders into your global skills directory:
```bash
# Global (all workspaces)
~/.gemini/config/skills/<skill-name>/SKILL.md
```

### 2. Claude Code
Copy or symlink the desired skill folders into:
```bash
~/.claude/skills/<skill-name>/SKILL.md
```

### 3. Project-Local (Cross-Platform Convention)
Place the skill folders in your repository's `.agents/skills/` directory so multiple agent harnesses can discover them automatically:
```bash
.agents/skills/<skill-name>/SKILL.md
```

### 4. Any LLM / Custom Script / OSS Models
Because skills are plain structured Markdown, you can inject any `SKILL.md` directly into a system prompt or agent framework (LangGraph, CrewAI, AutoGen, custom API calls, etc.).

---

## License & Attribution

Licensed under the **Apache License 2.0** — see [LICENSE](./LICENSE) and [NOTICE](./NOTICE) for details.

You are free to use, modify, and distribute these skills (including commercially), provided you retain the copyright notice and [NOTICE](./NOTICE) attribution.
