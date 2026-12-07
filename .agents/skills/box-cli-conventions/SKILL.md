---
name: box-cli-conventions
description: Conventions for the bin/box CLI tool. Use when modifying bin/box, adding commands, or changing how box management works.
---

# bin/box CLI Conventions

## Design principles

- Pure bash, no external dependencies beyond `distrobox`, `curl`, `git` (for `vendor-aur`), Python 3.11+ (for the box.toml compiler), and standard coreutils; no `gh` CLI required
- Resolves repo root from its own location so it works from any working directory
- Auto-discovers boxes by scanning for `*/box.toml` in the repo root
- The box argument is always the directory name (`priv`, `work`), not the container name (`privbox`, `workbox`)
- `box.toml` is the source of truth; commands that mutate config (`init`, `set-image`) edit the toml and recompile to `distrobox.ini` via `scripts/compile-box-toml.py`

## Command responsibilities

Each command has exactly one responsibility:

- `set-image <box> [tag]` — updates `image = ` in `box.toml` and recompiles (default: `latest`); no pull, no assemble
- `assemble <box>` — recompiles `box.toml` → `distrobox.ini` and runs `distrobox assemble create`; no image tag manipulation
- `assemble-all` — calls `assemble` for each discovered box
- `pull <box> [tag]` — `podman pull`; no toml change, no assemble
- `pull-all [tag]` — calls `pull` for each discovered box, and unlike `assemble-all` it keeps going after a failure, reporting the failed boxes and returning non-zero. Takes an optional tag, **not** a box, so it is not in `_BOX_COMMANDS_WITH_BOX`
- `upgrade <box>` — the one composite command: sets the tag to `latest`, then calls `pull` and `assemble`
- `build [--no-cache] <box>` — local image build (base + box); uses the layer cache unless `--no-cache` is given
- `images <box>` — lists registry tags; marks the tag the container is built from with `← current` (green), and the tag the next `assemble` will use with `← next` (yellow); `← current` uses `podman inspect` so it appears on stopped containers too
- `vendor-aur <pkgbase>... | --all` — re-vendors AUR PKGBUILDs into `aur/` and prints a diff to vet (thin wrapper over `scripts/vendor-aur.sh`); takes a pkgbase, **not** a box, so it is not in `_BOX_COMMANDS_WITH_BOX`
- `doctor [box]` — read-only drift checks against *running* containers; no box argument means all boxes. Returns non-zero if any check fails, so it is usable as a gate. The box argument is optional, but it is still in `_BOX_COMMANDS_WITH_BOX` so completion offers box names

## doctor checks

`doctor` exists for failures that are **silent**: the box keeps working, so the problem only shows up later and far from its cause. All current checks came from real incidents — host keys rotating on every recreate, a hand-edited `sshd_config` that a recreate would have quietly reverted, Bazzite's `EDITOR=/usr/bin/msedit` leaking into boxes that have no such binary, a Nix store that a recreate would have silently emptied, and a netns box seeing the host's sysfs, which broke `tailscaled` days after the cause.

- Writable-layer edits to packaged files require **two** signals to be reported: a `pacman -Qkk` SHA256 mismatch *and* a `podman diff` `C` entry. The mismatch alone is not enough — `Containerfile.base` modifies plenty of packaged files at build time (the tailscale wrapper, the `.desktop` fixes), and those are rebuilt on every recreate. Only a change in the writable layer is one you actually lose.
- `_DOCTOR_EXPECTED_MODIFIED` allowlists paths distrobox/podman rewrite at every container start (user/group files, `resolv.conf`, the `systemd-hook` stub in non-init boxes). Every entry is a check being skipped, so each one carries a comment saying why.
- The SSH check tests both halves of the persistent-host-key mechanism separately, because they ship apart — the mount from `box.toml`, the drop-in and `box-sshd-keygen` from the image — and either half alone still rotates keys while looking configured.
- The `EDITOR` check runs as the user through `zsh -c`, so `/etc/zsh/zshenv` and `~/.zshenv` apply, and passes the host's value with `--env`. Without that it would miss the leak it exists to catch: `podman exec` does not forward the host's environment, while `distrobox enter` does. It uses its own `podman exec` because `_box_exec` runs as root and takes no exec flags. An unset `EDITOR` passes, since tools fall back to their own default.
- The Nix check fails when `nix` is present but `/nix` is not a mount point — whether it came from the image or from an ad-hoc `pacman -S nix` in the box — and tells "box.toml lacks the mount" (fix the repo) apart from "the container predates it" (`box assemble`). It also fails when `/nix/store` is missing (image predates the `nix-daemon.socket` drop-in that applies the tmpfiles entry), and when the mount is declared but the image has no nix. Boxes without nix and without the mount (`dev`) produce no output for it.
- The sysfs check compares `/proc/net/dev` (scoped to the netns, so it is the ground truth) with `ls /sys/class/net`. A mismatch means the box sees another netns's sysfs, i.e. distrobox's host `/sys` bind. It tells "box.toml lacks `unshare_devsys`" apart from "the container predates it" (`box assemble`). Boxes sharing the host netns (`dev`) match trivially.
- Helpers are `_doctor_ok` / `_doctor_warn` / `_doctor_fail` / `_doctor_hint`; only `_doctor_fail` sets the exit status. Use `warn` for "can't check this right now" (box not running), not for real problems.

## Image tag management

- The `image = ` line in `box.toml` is managed by `set-image`, `upgrade`, `init`, and `build` (which pins the freshly built `local-` tag); manual edits to `box.toml` are fine (re-run `box assemble` to regenerate the ini), but never hand-edit `distrobox.ini`
- Old `YYYY-MM-DD` tags are still supported by `time_ago()` alongside the current `YYYY-MM-DDTHHMM` format
- `images` uses `_image_markers()` (private helper, prefixed `_`) to annotate tags; it reads the tag from `box.toml`

## Common workflows

| Goal | Commands |
|------|----------|
| Upgrade to latest | `box upgrade priv` |
| Rollback | `box set-image priv <tag> && box pull priv <tag> && box assemble priv` |
| Recreate without re-pulling | `box assemble priv` |

## Shell completions

Completions are embedded in `bin/box` and output by `box completions bash` / `box completions zsh`. `setup.sh` installs them by appending `eval "$(box completions <shell>)"` to `~/.bashrc` / `~/.zshrc`. Because the eval runs at shell startup, completions always reflect the current `bin/box` after a `git pull` — no manual reinstall needed.

**Single source of truth:** `_BOX_COMMANDS` (all commands) and `_BOX_COMMANDS_WITH_BOX` (commands whose first arg is a box) at the top of `bin/box`. The completion heredocs do **not** hardcode command lists — they carry `@@CMDS@@` / `@@BOX_CMDS@@` placeholders that `_completions_bash`/`_completions_zsh` substitute from those arrays via `sed`. Keep the arrays correct and the completions follow automatically. The CI `lint` job verifies the case dispatch matches `_BOX_COMMANDS` and that both completions contain every command.

## Adding a new command

1. Add a `cmd_<name>()` function (use `_` in the function name for hyphens in the command name, e.g. `cmd_set_image` for `set-image`)
2. Add the case to the dispatch block at the bottom
3. Add it to the `usage()` help text
4. Validate arguments (box name, required args) at the top of the function
5. **Add the command name to `_BOX_COMMANDS`** — CI will fail if this is missing
6. If the command takes `<box>` as its first arg, also add it to `_BOX_COMMANDS_WITH_BOX` (both arrays drive the completion heredocs via placeholder substitution — no hand-editing of command lists in the heredocs)
7. Add a description line to the zsh `_box_commands()` helper inside `_completions_zsh()` (the only manually maintained completion text)
