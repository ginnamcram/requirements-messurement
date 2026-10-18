# Requirements Messurement

Agent plugin that measures how well a **branch implementation** matches a **specification document**. The agent reports three KPIs as percentages:

| KPI | Meaning |
|-----|---------|
| **SCS** (Specification Compliance Score) | Weighted share of requirements fully or partially met |
| **Deviation Rate** | Weighted gaps vs the spec (missing, wrong, extra, interpretation) |
| **MIR** (Manual Intervention Rate) | Functional change after the first commit on the branch (AI baseline heuristic) |

The workflow, formulas, and report template are defined in [`skills/requirements-messurement/SKILL.md`](skills/requirements-messurement/SKILL.md).

## Quick invoke

In any harness that loads this plugin’s skills:

```text
Run requirements-messurement on docs/specs/my-feature.md against main
```

Optional: `target_branch=develop`, or an explicit AI baseline commit if MIR should not use the first-commit heuristic.

## Installation

Install separately in each harness you use. This repo is a **skills-only** plugin (no runtime dependencies, no session hooks).

### Cursor

- Agent chat: `/add-plugin` and install from a Git URL, or search the marketplace when published.
- From this repository:

  ```text
  /add-plugin https://github.com/ginnamcram/requirements-messurement
  ```

Skills are loaded from `./skills/` via [`.cursor-plugin/plugin.json`](.cursor-plugin/plugin.json).

### Claude Code

**Marketplace (local or fork):**

```bash
/plugin marketplace add ginnamcram/requirements-messurement
/plugin install requirements-messurement@requirements-messurement
```

Or add the repo as a marketplace root and install from [`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json).

**Direct:**

```bash
/plugin install https://github.com/ginnamcram/requirements-messurement
```

Claude Code discovers skills under `skills/` per [`.claude-plugin/plugin.json`](.claude-plugin/plugin.json).

### Codex App / Codex CLI

Install from the Codex plugin marketplace when listed, or point the app at this repo. Manifest: [`.codex-plugin/plugin.json`](.codex-plugin/plugin.json) (`skills: ./skills/`).

### Gemini (extension)

Use [`gemini-extension.json`](gemini-extension.json) and [`GEMINI.md`](GEMINI.md) so the harness loads the skill at session start.

### Pi

```bash
pi install git:github.com/ginnamcram/requirements-messurement
```

Declared in [`package.json`](package.json) (`pi.skills`).

### OpenAI Codex / Copilot / generic agents

Copy or symlink the skill into the harness skills directory, or rely on [`AGENTS.md`](AGENTS.md) in the project and point the agent at `skills/requirements-messurement/SKILL.md`.

### Project-only (no plugin)

Copy into a single repo:

```bash
mkdir -p .cursor/skills
cp -R skills/requirements-messurement .cursor/skills/
```

## Repository layout

```text
.cursor-plugin/plugin.json   # Cursor manifest
.codex-plugin/plugin.json    # Codex manifest
.claude-plugin/              # Claude Code manifest + optional marketplace
gemini-extension.json        # Gemini extension
skills/requirements-messurement/
  SKILL.md                   # Agent instructions (source of truth)
  examples.md                # Numeric examples for KPIs
AGENTS.md                    # Generic agent pointer
GEMINI.md                    # Gemini context entry
package.json                 # Pi package metadata
assets/icon.svg              # Plugin icon
```

## Development

1. Edit `skills/requirements-messurement/SKILL.md` for behavior changes.
2. Bump `version` in all `plugin.json` files and `package.json` together.
3. Reinstall or reload the plugin in your harness to pick up changes.

## License

MIT — see [LICENSE](LICENSE).
