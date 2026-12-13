# journal-fit

A Claude skill that suggests where to submit a manuscript: a tiered shortlist of journals (stretch / realistic / safe) with the evidence behind each placement and the objection a handling editor would most likely raise.

It deliberately does **not** give a percentage chance of acceptance. Published acceptance rates are self-reported, years old, and mix desk rejections with full reviews, so a number would look precise and be invented. Tiers plus reasons are the honest version.

## What it does

1. Pulls the paper's essentials: main finding, novelty, model and scope, what's thin, any constraints (APC budget, open access, prior rejection).
2. Finds where similar work is published — the draft's own reference list first, then PubMed, Consensus or Elicit.
3. Builds or refreshes a profile for each candidate journal from its live author guidelines.
4. Tiers the candidates and names the likely editorial objection for each.
5. Optionally red-teams the top choice with the `council` skill, with the role set to a handling editor at that journal.

## Journal profiles

Profiles are shared with the `manuscript-prep` skill and live outside this repo, at `~/.claude/journal-profiles/`. Each records scope, article types and limits, reference style, required statements, APC and the URL and date the guidelines were read. A profile older than about six months gets re-checked before it's used.

## Requirements

- Literature search: PubMed, Consensus, Elicit or Scite connectors (any one works; more is better)
- A browser tool, for publisher sites that refuse automated fetches — several do, and the skill falls back to the built-in browser
- Companion skills, not bundled: `lgtm` (reporting style) and `beep-boop-not` (prose)

## Install

```bash
git clone <this repo> ~/.claude/skills/journal-fit
```

## Status

Tested once end to end, on a mouse-model manuscript. The browser fallback exists because four of six publisher sites blocked the fetch tool on that run.

## License

Copyright (C) 2026 Stephen Decker

Licensed under the GNU General Public License v3.0. See [LICENSE](LICENSE).

You may use, modify and redistribute this, including commercially. Derivative
works must carry the same license and keep this notice, so the credit and the
freedoms travel together.
