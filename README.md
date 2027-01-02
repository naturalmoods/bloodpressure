# Blood Pressure

**See which idle AI coding agent is holding your memory, and close it without losing the conversation.**

![bp parks an idle Claude Code, memory pressure falls, then it stops a headless browser an agent left running](demo.gif)

*Made-up projects and figures.*

```sh
curl -fL --create-dirs -o ~/.local/bin/bp https://github.com/naturalmoods/bloodpressure/releases/latest/download/bp && chmod +x ~/.local/bin/bp
```

Then run `bp`. It is one file for Linux on x86-64, with nothing else to install.

## Why

Coding agents stay open after they finish. Each one keeps its memory, and so do the dev servers and headless browsers it started, until the machine swaps and everything slows down. A process monitor shows a list of `node` and `chrome`. `bp` shows which agent is idle, in which project, for how long, and what closing it frees.

## What it shows

![Memory and swap bars, pressure figures, and a list of idle, working and parked agents](preview.png)

- **Bars:** who holds the memory: working agents in white, idle ones in sand, leftovers in red, everything else in grey. The selected agent's part is marked, with what closing it frees.
- **Pressure** is how much of the last 10 seconds programs had to wait: `12.6/3.0` means some of them waited 12.6% of the time, all of them 3.0%. Zero is good. The heart beats faster as it rises. Under the heartbeat at the top, a curve shows up to the last 10 minutes of the longest wait of memory, disk and CPU.
- **Agents:** state, memory and CPU of Claude Code, Codex, OpenCode, Pi, Muse, agy, Grok and Vibe, with everything they started.
- **Leftovers:** what an agent started and never closed, such as dev servers, MCP servers and headless browsers still running without a terminal. They are listed as `leftover`, and `x` stops one after asking.
- **Parking:** `x` closes an idle Claude Code, Grok, Pi, OpenCode, agy, Codex, Muse or Vibe. `Enter` on the parked one copies the command that continues its conversation.
- **Ports and programs:** `Tab` shows the listening TCP ports with who can reach them, then memory and CPU by program.

Press `?` for all keys.

## For scripts and AI agents

Two commands work without a terminal and print JSON:

```sh
bp list        # memory, pressure, and every agent with its PID, state and can_park
bp park 48213  # closes that idle agent, and prints the command that continues it
```

`bp park` refuses an agent that is working or has no conversation to continue. The exit code is 0 when it worked, 1 when it did not, and 2 for a wrong call. An agent should ask you first: an idle one may be a window you still need. Leftovers are in the list, but only `x` on the screen stops them.

## Install

The command at the top downloads the latest release. It needs glibc 2.34 or newer, and `~/.local/bin` in your `PATH`. Optional: `wl-copy` for the clipboard, `sqlite3` for the state of OpenCode and agy.

Or build it with [Blood](https://github.com/anomalyco/blood) 0.0.30:

```sh
blood build --opt z -o bp
ln -s "$PWD/bp" ~/.local/bin/bp
```

## Limits

- Agent state is read from each agent's own undocumented files, so an update can break it. When `bp` cannot be sure, it says `unknown`.
- Only Claude Code tells which of its processes started something. What Codex, OpenCode or Pi left is listed once no older agent of the same kind is running.
- Grok is working while it holds `systemd-inhibit` for the turn. An MCP server Grok started may wipe its environment, so a leftover one can stay unlisted.
- Vibe runs as `vibe-rs`. Its session is the lease its app server holds open.
- A headless browser may still be in use when `bp` offers to stop it: Chrome wipes its environment, so what started it cannot be known.
- An agent waiting for your permission can appear as `working`.
- UDP ports are not listed.

## License

[MIT](LICENSE)
