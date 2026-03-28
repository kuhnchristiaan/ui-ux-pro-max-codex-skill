# UI/UX Pro Max Codex Skill

Codex-compatible packaging of `nextlevelbuilder/ui-ux-pro-max-skill` for local Codex environments.

## What This Repo Is

This repository repackages the upstream skill into a self-contained layout that works reliably in Codex, including Windows environments where symlink placeholders may not resolve.

## What's Changed From Upstream

- Repacked as a standalone skill folder with real `data/` and `scripts/` directories.
- Updated command examples in `SKILL.md` to use:
  - `python "$CODEX_HOME/skills/ui-ux-pro-max-codex/scripts/search.py" ...`
- Kept upstream skill logic and datasets intact.

## Install

1. Clone this repository.
2. Copy the repository contents to:
   - Windows: `%USERPROFILE%/.codex/skills/ui-ux-pro-max-codex`
   - macOS/Linux: `~/.codex/skills/ui-ux-pro-max-codex`
3. Restart Codex.

## Quick Test

```powershell
python "$env:USERPROFILE/.codex/skills/ui-ux-pro-max-codex/scripts/search.py" "fintech dashboard" --domain style -n 1
```

## Usage In Codex

Reference the skill as:

```text
$ui-ux-pro-max-codex
```

## Upstream Attribution

Original project:
- https://github.com/nextlevelbuilder/ui-ux-pro-max-skill

This repo is an adaptation/packaging layer for Codex compatibility.

## License

MIT. See [LICENSE](LICENSE).
