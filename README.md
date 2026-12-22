<h1 align="center">🪨 Caveman Ultra for Claude Code</h1>

<p align="center">
  <b>Make <a href="https://claude.com/claude-code">Claude Code</a> talk like a smart caveman: shorter replies, same technical content.</b><br>
  Auto-enabled on every new chat. Ships a slick statusline showing mode, model, and current folder.
</p>

<p align="center">
  <img alt="MIT License" src="https://img.shields.io/badge/license-MIT-green">
  <img alt="Claude Code" src="https://img.shields.io/badge/for-Claude%20Code-8A2BE2">
  <img alt="Shell" src="https://img.shields.io/badge/shell-bash-121011">
  <img alt="PRs welcome" src="https://img.shields.io/badge/PRs-welcome-brightgreen">
</p>

<img src="docs/statusline-v2.png" alt="Caveman Ultra statusline" width="100%">

## Why

Claude's default prose is verbose: articles, hedging, "I'd be happy to help", decorative filler. All of it costs output tokens and slows you down. **Caveman mode strips the fluff and keeps the substance** — file names, commands, code, error strings and paths stay byte-exact. Only the prose gets compressed.

```
Normal:  "Your component re-renders because you create a new object reference
          each render. Wrapping it in useMemo will fix the issue."

Caveman: "Inline object prop, new ref, re-render. `useMemo`."
```

## Measured

Claude Opus 5.6 at high effort, 4 technical write-ups in Portuguese, 3 replies each (12 per row).
A second model then answered 8 questions per reply using only that reply, twice.

| Style | Visible output tokens (mean) | Questions answered correctly |
|-------|------------------------------|------------------------------|
| No style | 827 | 95.3% |
| Previous version of this package | 623 (-25%) | 96.4% |
| **This version (Caveman 5.1 ultracave)** | **589 (-29%)** | **96.4%** |

This is a small test of explanatory replies. The accuracy differences are within noise, and savings
depend on the task. Only the reply text shrinks: thinking, tool calls and input tokens do not.

## Features

- 🧠 **Auto-enabled** — every new Claude Code chat starts in caveman ultra, no command needed.
- 🎚️ **3 levels** — `caveman`, `ultracave` (default here) and classical-Chinese `megacave`.
- 📊 **Statusline** — `🪨 CAVEMAN ULTRA | <model> | <current folder>` under your prompt.
- 🌍 **Language-preserving** — replies stay in whatever language you write; only the style compresses.
- 🤖 **Subagent-aware** — subagents report to the main session in normal prose, so no detail is lost on the way.
- 🔒 **Accuracy-safe** — auto-drops to normal prose for security warnings and destructive-action confirmations.
- 🧩 **Non-destructive install** — merges into your existing config, fully reversible.
- 📦 **Zero dependencies** — pure `bash`, nothing to install first.

## What's inside

| File | Role |
|------|------|
| `skills/` | The `caveman`, `ultracave` and `megacave` skills, from [Caveman](https://github.com/JuliusBrussee/caveman) v5.1.0. |
| `statusline-caveman.sh` | Statusline script (reads model + folder from the session JSON, pure bash). |
| `caveman-ultra.md` | Block injected into your `~/.claude/CLAUDE.md` that forces auto-activation. |
| `install.sh` / `uninstall.sh` | Idempotent, non-destructive install / removal. |

## Requirements

- [Claude Code](https://claude.com/claude-code)
- `bash` 3.2+ — works on macOS, Linux, WSL and Git Bash on Windows

That's it. No `jq`, no runtime, nothing to install first. The statusline parses the
session JSON in pure bash, and the installer edits `settings.json` with whichever of
`node` / `python3` / `jq` your machine already has — if it has none, it tells you the
one line to paste and installs everything else anyway.

## Install

```bash
git clone https://github.com/Gildaciolopes/claude-caveman-ultra.git
cd claude-caveman-ultra
./install.sh
```

Restart Claude Code. Every new chat now opens in caveman ultra and the statusline appears.

The installer is **idempotent** and **non-destructive**:
- copies the three skills to `~/.claude/skills/`
- copies the statusline script and enables `statusLine` in `~/.claude/settings.json` (preserving every other key)
- injects the activation block into `~/.claude/CLAUDE.md` between
  `<!-- BEGIN CAVEMAN ULTRA -->` / `<!-- END CAVEMAN ULTRA -->` markers (re-running only replaces the block, never duplicates)

## Use on another machine

Same `git clone` + `./install.sh` on any machine that has Claude Code.

## Control the level during a session

```
/caveman           # terse, still full sentences where needed
/caveman ultra     # maximum compression (this package's default)
/caveman wenyan    # classical Chinese
stop caveman       # back to normal prose for this session
```

Upgrading from an older version: `lite`, `full` and the three `wenyan-*` levels are gone, because
Caveman 5 replaced them with the three skills above. Run `git pull && ./install.sh`.

## Uninstall

```bash
./uninstall.sh
```

Removes the skills, the script and the `statusLine` line, and deletes only the marked
block from your `CLAUDE.md`. The rest of your config stays intact.

## Contributing

Issues and PRs welcome. If it saves you tokens, a ⭐ helps others find it.

## License

[MIT](LICENSE) for this repository. The files in `skills/` come from
[Caveman](https://github.com/JuliusBrussee/caveman) by Julius Brussee under Apache-2.0: see
[`skills/LICENSE`](skills/LICENSE) and [`skills/NOTICE`](skills/NOTICE). Not affiliated with or endorsed by that project.
