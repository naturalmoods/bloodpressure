# Blood Pressure

**Is this machine short of memory, and which idle AI agent can I close to fix it?** `bp` answers that in a Linux terminal, and brings a closed Claude Code conversation back later.

![Memory and swap bars, pressure figures, and a list of idle, working and parked agents](preview.png)

*Made-up projects and figures.*

- **Bars:** who holds the memory: working agents in white, idle ones in sand, leftovers in red, everything else in grey. The selected agent's part is marked, with what closing it frees.
- **Pressure** is how much of the last 10 seconds programs had to wait: `12.6/3.0` means some of them waited 12.6% of the time, all of them 3.0%. Zero is good. The heart beats faster as it rises. Under the heartbeat at the top, a curve shows up to the last 10 minutes of the longest wait of memory, disk and CPU.
- **Agents:** state, memory and CPU of Claude Code, Codex, OpenCode, Pi, Muse, agy, Grok and Vibe, with everything they started.
- **Leftovers:** what an agent started and never closed, such as dev servers, MCP servers and headless browsers still running without a terminal. They are listed as `leftover`, and `x` stops one after asking.
- **Parking:** `x` closes an idle Claude Code, Grok, Pi, OpenCode, agy, Codex, Muse or Vibe. `Enter` on the parked one copies the command that continues its conversation.
- **Ports and programs:** `Tab` shows the listening TCP ports with who can reach them, then memory and CPU by program.

Press `?` for all keys.

## Install

Needs Linux on x86-64 with glibc 2.34 or newer. Optional: `wl-copy` for the clipboard, `sqlite3` for the state of OpenCode and agy.

```sh
curl -fLo ~/.local/bin/bp https://github.com/naturalmoods/bloodpressure/releases/latest/download/bp
chmod +x ~/.local/bin/bp
```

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
