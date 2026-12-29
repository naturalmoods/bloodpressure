# Blood Pressure

**Is this machine short of memory, and which idle AI agent can I close to fix it?** `bp` answers that in a Linux terminal, and brings a closed Claude Code conversation back later.

![Memory and swap bars, pressure figures, and a list of idle, working and parked agents](preview.png)

*Made-up projects and figures.*

- **Pressure** is how much of the last 10 seconds programs had to wait: `12.6/3.0` means some of them waited 12.6% of the time, all of them 3.0%. Zero is good. The heart beats faster as it rises.
- **Agents:** state, memory and CPU of Claude Code, Codex, OpenCode, Pi, Muse and agy, with everything they started.
- **Parking:** `x` closes an idle Claude Code. `Enter` on the parked one copies the command that continues its conversation.
- **Ports and programs:** `Tab` shows the listening TCP ports with who can reach them, then memory and CPU by program.

Press `?` for all keys.

## Install

Needs Linux on x86-64 and [Blood](https://github.com/anomalyco/blood) 0.0.26. Optional: `wl-copy` for the clipboard, `sqlite3` for the state of OpenCode and agy.

```sh
blood build --opt z -o bp
ln -s "$PWD/bp" ~/.local/bin/bp
```

## Limits

- Agent state is read from each agent's own undocumented files, so an update can break it. When `bp` cannot be sure, it says `unknown`.
- An agent waiting for your permission can appear as `working`.
- UDP ports are not listed.

## License

[MIT](LICENSE)
