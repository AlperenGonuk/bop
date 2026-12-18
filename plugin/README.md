# Bop

**A desktop pet for Claude Code.**

Bop is a small pixel pet that lives on your desktop and shows what Claude Code is doing: it
thinks while Claude thinks, types while Claude edits code, waves when Claude needs your
permission, cheers when a task is done and looks sad when something fails. You can make new pets
with Claude, and pets use the same format as Codex pets.

This folder is the Claude Code plugin. The desktop app is built from the same repository and is
installed separately: https://github.com/AlperenGonuk/bop

## What the plugin contains

- `hooks/`: Claude Code hooks that tell the local Bop app what Claude is doing. Each hook runs
  `hooks/bop-hook.sh` or `hooks/bop-hook.ps1`, which starts the app with the event name. If the
  app is not installed, the hook exits without doing anything.
- `skills/bop`: the `/bop` command: open or close the pet, list pets, switch pet, install a pet
  from a folder.
- `skills/hatch`: design a new pet as a JSON spec; the Bop app draws the frames.
- `scripts/`: one readable script per shell that runs the installed app and passes its output
  through.

The plugin does not pre-approve any tool: Claude Code asks you before each command it runs.

## Install

```sh
claude plugin marketplace add AlperenGonuk/bop
claude plugin install bop@bop
```

The plugin does not download anything. Download the Bop app for your platform from the
[latest release](https://github.com/AlperenGonuk/bop/releases/latest) and open it once; it copies
itself to `~/.bop/bin/`.

## Privacy

- The hooks only start the local Bop app, which writes the current state to `~/.bop/state.json`.
  They make no network requests and only write that state file.
- No telemetry, no analytics, no server.
- Full details: https://github.com/AlperenGonuk/bop/blob/main/PRIVACY.md

## License

MIT, see [LICENSE](LICENSE).
