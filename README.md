# agent-skills

Reusable agent skills for Antigravity (`agy`), Claude Code, Codex, and other `SKILL.md`-compatible agents.

## Skills

| Skill | Path | Description |
| :--- | :--- | :--- |
| `ulw` | [`skills/ulw/SKILL.md`](./skills/ulw/SKILL.md) | Ultrawork multi-agent orchestrator workflow (`/ulw`) coordinating specialist models via `se` orchestration from planning through implementation, verification, adversarial review, and fix-review loops. |

## Usage

### Install globally in Antigravity (`agy`)

Symlink a skill into `~/.gemini/config/skills/` so edits stay in sync:

```bash
mkdir -p ~/.gemini/config/skills
ln -sfn "$(pwd)/skills/ulw" ~/.gemini/config/skills/ulw
```

### Install per project

Copy or symlink into your repository's `.agents/skills/` directory:

```bash
mkdir -p /path/to/repo/.agents/skills
ln -sfn "$(pwd)/skills/ulw" /path/to/repo/.agents/skills/ulw
```
