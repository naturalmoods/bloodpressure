# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@AGENTS.md

## Commands

- One test: `blood test -k "parked agent"` (matches part of the test's name).
- Lint: `blood lint`. One advice is known and accepted: `silent_try_discard` in `record`.
- `./bp list` shows what the program sees without a terminal. The screen itself needs one, for example `tmux`.
- `~/.local/bin/bp` may be a link to `./bp`, so a build there replaces the `bp` in daily use. To try something, build with `-o` to another path.

The Blood version is pinned in `package.blood` (`toolchain:`). When it changes, run `blood pkg update` for `package.lock` and update the version named in the README.

## Architecture

`bp` is a Linux terminal monitor of memory pressure and AI coding agents. All code is in `main.blood`, in sections marked `// ---`:

1. **Parsing:** pure functions from text (`/proc`, agent logs, session files) to values. Most tests call these directly.
2. **Collecting:** `collect` reads everything into `State`, every 2 seconds from the screen or once for `bp list`.
3. **Screen:** `draw` renders `State`, `on_key` changes it. `on_key` has no access to the system: it only sets `State.request`, and `perform` carries that out. This keeps key handling testable with `tui.TestApp`.
4. **Commands for scripts and agents:** `bp list` and `bp park PID`, on the same `collect` and `park`.

What is easy to break:

- **Support for an agent is spread out.** A new one needs `is_agent`, its state (`other_activity`, or a reader like `read_grok`), its conversation ID (`other_id` or `open_log_id`), `parkable`, `resume_command`, and a branch in `park` that checks again that it is idle.
- **`refusal` decides what can be parked**, for both `x` and `bp park`. `park` and `stop` look again just before they signal, because the agent may have changed or its PID may be reused. Keep both checks.
- **The parked list** is `~/.local/state/bloodpressure-parked.json`. Several `bp` instances share it, so change it only under `lock_parked`, and save before closing the agent.
- **Agents' files are undocumented.** When something is missing or unclear, the state stays empty, shown as `unknown`. Never guess `idle`, since that allows closing it.
- **Units:** percentages are in tenths (`126` is 12.6%), memory is in kB. Agent memory is private memory plus swap, not RSS, so that the bars add up.
- `HELP` has to fit in 78 columns and 15 rows. Text for the command line only goes in `COMMANDS`.

## Testing by hand

`x` and `bp park` close real agents. To test parking, run a copy of `sleep` named `claude`, with a separate `HOME` holding its session file and transcript. Start it detached with `setsid`: an agent below another agent is counted as part of that one.

## Release

Raise `version` in `package.blood` in a commit named `Version X.Y.Z`, build with `--opt z`, push, then create the GitHub release `vX.Y.Z` with two files: `bp` and `bp.sha256` (output of `sha256sum bp`). The README's install command downloads the latest release, so the README on `main` should not promise what is not released yet.

`demo.gif` and `preview.png` show made-up projects. Never record real ones.
