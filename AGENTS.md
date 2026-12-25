# AGENTS.md: palmate-plugins

The public marketplace of the Palmate plugins for Claude Code and Codex. The plugins install, log in and update the signed
Palmate CLI and tell a coding agent how to use it. They contain no backend code.

**This repository is public.** Everything in it is readable by anyone: files, commit messages, PR descriptions and comments.
Never write a customer name, an internal address, a server name, a credential or a link to an internal document here.

## Where to start

This file, then `README.md` (what a user sees), then the skill you change.

| Path | What it is |
|---|---|
| `claude-code/`, `codex/` | the two plugin packages: manifest and two skills each |
| `*/skills/palmate-setup/` | install, login, update. `scripts/bootstrap_palmate.py` does the work |
| `*/skills/palmate-workflow/` | how an agent uses the CLI |
| `.claude-plugin/marketplace.json`, `.agents/plugins/marketplace.json` | the marketplace entries for Claude Code and Codex |
| `tests/` | tests of the bootstrap script |
| `dist/` | ZIP files for a manual upload to Claude Chat, Cowork or an organization marketplace; made by hand, not by a script |

The low-code project guide that `palmate checkout` writes into a customer's checkout is **not** here: its source is in the
private backend repository. A text that names `palmate-plugins/shared/` as its source is wrong; that directory does not
exist.

## Rules of this repository

- **Both packages carry the same `palmate-setup`.** `SKILL.md` and `bootstrap_palmate.py` are identical, byte for byte. Change
  both in one commit; check with `diff -r claude-code/skills/palmate-setup codex/skills/palmate-setup`.
- **`palmate-workflow` differs in wording, not in meaning.** A new rule goes into both files.
- **The version stands in four places**, raised together: `BOOTSTRAP_VERSION` in both `bootstrap_palmate.py`,
  `claude-code/.claude-plugin/plugin.json`, `codex/.codex-plugin/plugin.json` (with a `+codex.<timestamp>` suffix) and
  `.claude-plugin/marketplace.json`. A user gets a change only when the version moves.
- **A merge into `master` is a release**: the marketplaces read that branch. Ask first, every time.
- **Never weaken the trust chain.** The CLI is installed only after its size, SHA-256 digest and pinned signature were
  checked, and it is replaced in one step. The scripts and skills never print a token and never ask for a password, a
  one-time code or a cookie.
- The skills describe the CLI that users have now. When a command changes, look at the CLI's own `--help`, not at an older
  text.
- An older plugin version can run on the same machine: keep reading and writing the old keys of the marker file
  (`save_marker`).

## Tests

```bash
python3 -m pytest tests/test_bootstrap_palmate.py
```

Run them on Linux. On Windows two tests about file permission bits fail; that is known and not caused by your change.
Say in the PR which hosts, operating systems and agents you tried for real.

## Pull requests

Base `master`. Palmate developers follow the company rules (approval, no builds on a PC, how a PR is written) from the
private `palmate-handbook`. The rules are not copied here because this repository is public.

One difference from the private repositories: **write no agent line in a commit message and no "Agent session" block in a PR
description here.** Session and model names would be readable by anyone. For the same reason, do not link internal tickets
or private pull requests; link this PR from the ticket instead.
