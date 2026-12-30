# dotagents

Global instructions and skills for coding agents (Claude Code, Codex, Antigravity).

- `AGENTS.md`: instructions loaded in every session
- `skills/aislop`: rewrite AI-sounding phrases in anything people will read
- `skills/uislop`: rules for avoiding generic AI-looking UI
- `skills/roast`: adversarial and simplification reviews of a change, in parallel
- `skills/bugfix`: triage, reproduce and fix a low-risk bug, then open a PR
- `skills/travel-agent`: search and compare flights, stopovers and hotels

## Install a skill

```sh
npx skills add owahltinez/dotagents -s uislop
```

Add `-g` to install it for your user instead of the current project. `uislop` also uses `aislop`,
and `bugfix` uses `roast`, when they are installed.

`travel-agent` reads your budget and preferences from `~/.config/preferences/travel.md`, or asks.

## Development

This repo is public: keep personal preferences in `~/.config/preferences`, never here.

`skills/aislop/SKILL.md` includes [claudisms.md](https://claudisms.ai/claudisms.md), which is free to
copy and adapt. Refresh it, then review the diff before committing:

```sh
f=skills/aislop/SKILL.md
{ sed '/^<!-- Vendored from /q' $f; curl -fsSL https://claudisms.ai/claudisms.md; } > $f.tmp && mv $f.tmp $f
```

`skills/uislop/SKILL.md` condenses the public domain
[LLM UI Smells](https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb).
