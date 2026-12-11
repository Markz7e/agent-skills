# Agent Skills

Model- and platform-agnostic Agent Skills in standardized `SKILL.md` format for any LLM.

This repository is a growing collection of reusable, structured workflows and agent protocols built around the open **Agent Skills** standard (`<skill-name>/SKILL.md`). Each skill is self-contained, dependency-free at the prompt level, and designed to work across Gemini/Antigravity, Claude, GPT, and open-source LLMs with minimal adaptation.

---

## Skills Index

| Category | Skills Included | Overview |
| :--- | :--- | :--- |
| [**`consensus/`**](./consensus/README.md) | [`quorum-spec-consensus`](./consensus/quorum-spec-consensus/SKILL.md), [`spec-extractor-worker`](./consensus/spec-extractor-worker/SKILL.md) | N-modular quorum consensus workflow for extracting and verifying software specifications with a blocking HITL gate. |

---

## How to Use

Each skill lives in its own directory (`<skill-name>/SKILL.md`) with standard YAML frontmatter (`name`, `description`) and structured Markdown instructions.

* **Antigravity / Gemini CLI:** Copy or symlink the skill folder(s) into `~/.gemini/config/skills/`
* **Claude Code:** Copy or symlink the skill folder(s) into `~/.claude/skills/`
* **Project-Local (Cross-Platform):** Place the skill folder(s) inside `.agents/skills/` at the root of your repository
* **Any LLM / Custom Script / OSS Models:** Inject the contents of `SKILL.md` directly into your system prompt or agent orchestration framework

---

## Author & Links

Created and maintained by **Marcos Barrera (`@Markz7e`)**.

* Website & Blog: [mmbe.dev](https://mmbe.dev/)
* GitHub: [@Markz7e](https://github.com/Markz7e)

---

## License & Attribution

Licensed under the **Apache License 2.0** — see [LICENSE](./LICENSE) and [NOTICE](./NOTICE) for details.

You are free to use, modify, and distribute these skills (including commercially), provided you retain the copyright notice and [NOTICE](./NOTICE) attribution.
