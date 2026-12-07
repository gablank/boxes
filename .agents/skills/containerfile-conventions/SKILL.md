---
name: containerfile-conventions
description: Conventions for editing Containerfiles in this repo. Use when modifying Containerfile.base, priv/Containerfile, work/Containerfile, adding packages, adding VS Code extensions, or touching the Blender / MCP for Blender or Nix setup.
---

# Containerfile Conventions

## Base image (`Containerfile.base`)

- Three stages: `sysbase` (`FROM archlinux:latest`, all official-repo packages), `aur-builder` (`FROM sysbase`, discarded after the build) and the final image (`FROM sysbase`). Layers are additive — deleting in a later RUN frees nothing — so build garbage is confined to the builder or cleaned in the RUN that made it
- The bootstrap-package reinstall (`pacman -Qqn | pacman -S --overwrite '*' -`, which restores man pages stripped by the bootstrap image) runs immediately after the first layer, **before any customization**. Never add a blanket package reinstall later in the file — it re-extracts package files over earlier layer modifications (this once silently overwrote the tailscale wrapper).
- Installs shared packages used by ALL boxes: pacman packages, plus AUR packages built with `makepkg` from the vetted PKGBUILDs vendored in `aur/` (never `yay -S`/`git clone` from the AUR — supply-chain control; see `aur/README.md`). `yay` itself is vendored and built here so it still ships for interactive use.
- Vendoring pins recipes, not all downloaded code: Oh My Zsh follows floating Git HEAD, the gcloud component installer fetches extra artifacts, and npm/editor extensions are unpinned. Review complete PKGBUILD assignments; never strip version/checksum lines as inherently safe. See `aur/README.md`.
- Builds the AUR packages in `aur-builder` as `builduser`, collecting each pkgbase's `.pkg.tar.zst` files in `/out` (`mv ./*.pkg.tar* /out/` at the end of its RUN; google-cloud-cli moves only gcloud core + the GKE auth plugin). The final stage bind-mounts the builder's `/out` for a single `RUN --mount=type=bind,from=aur-builder,source=/out,target=/tmp/pkgs pacman -U ...`, which also pulls the runtime dependencies. Not `COPY --from`: that is a layer of its own, so the archives would ship and a later `rm` would only hide them. Sources, make-dependencies (e.g. the Go toolchain for yay) and `builduser` never reach the image
- `aur-builder` flips `debug` to `!debug` in `/etc/makepkg.conf` so no `-debug` split packages are built or installed
- Enables `sshd` and redirects its `HostKey` paths to `/var/lib/box-ssh` (drop-in + `box-sshd-keygen` `ExecStartPre`) so host keys outlive container recreates. Host keys are generated at runtime, never baked into the image — the repo is public. Init boxes must pair this with the `ssh-hostkeys` `[[mount-dir]]`; see `.agents/skills/box-toml-conventions/SKILL.md`.
- **sshd settings go in `/etc/ssh/sshd_config.d/*.conf` from this file, never as an edit to `/etc/ssh/sshd_config`** — that path is in the writable layer and every recreate reverts it to the packaged default, so a hardened setting silently un-hardens. `10-box-auth.conf` enforces key-only auth (`PasswordAuthentication no` **and** `KbdInteractiveAuthentication no` — with `UsePAM yes`, keyboard-interactive would otherwise still accept the password, and `priv`/`work` import the host's shadow hash). Keep the `10-` prefix: sshd takes the first value obtained for a keyword and the main config `Include`s the dir on line 2, so `10-` beats Arch's `99-archlinux.conf`. See the matching bullet in `AGENTS.md`.
- Installs the smartcard/YubiKey client stack (`yubikey-manager`, `libfido2`, `opensc`, `yubico-piv-tool`, `pcsc-tools`, plus `age` + `age-plugin-yubikey`, whose identities live on the PIV applet; `pcsclite` + `ccid` arrive as deps) and **masks `pcscd.service` and `pcscd.socket`**. The daemon runs on the host: distrobox forwards `/run/pcscd/pcscd.comm` in as a symlink to it (same mechanism as the tailscale socket shadowing), and an in-box pcscd could not work anyway because podman gives each container a minimal `/dev` with no `/dev/bus/usb`. **Never enable those units** — the Arch wiki's `enable pcscd.service` step does not apply here. CCID paths (`ykman info|piv|oath|openpgp`, PKCS#11 SSH, `gpg --card-status`, `age-plugin-yubikey`) can work in a box; HID paths (`fido2-token`, `ssh-keygen -t ed25519-sk`, `ykman otp|fido`, Chrome WebAuthn) need `/dev/hidraw*` and must run on the host until a box passes USB devices through.
- The CCID path is additionally polkit-gated on the host, and that gate is **not** configured from this repo. pcscd allows `access_pcsc`/`access_card` on `allow_active` only: rootless `dev` sits under `user@1000.service` and resolves to the user's session (allowed), rootful `priv`/`work` sit under `machine.slice` with no session (denied, reported as `SCARD_W_SECURITY_VIOLATION` / `WARNING: PC/SC not available`). `README.md` documents the opt-in host polkit rule; keep it host-side. See the matching bullet in `AGENTS.md` for the `pkcheck` proof command and the two diagnosis traps (sandboxed AF_UNIX, container PID namespace).
- Installs `host-spawn` to `/usr/bin/host-spawn` from a version-pinned, sha256-checked upstream GitHub release — it is in neither the official repos nor the AUR, keep the checksum pin. The npm and editor-extension installs have separate upstream trust and are not locked by this pin. distrobox requires it (`/etc/profile.d/distrobox_profile.sh` on every login shell, and `distrobox-host-exec`) but bind-mounts only its own shell scripts and no binary. Its fallback is a silent best-effort download during `distrobox-init`, into the writable layer that every `replace=true` recreate discards; it lands in `dev` but not in `priv`/`work` (suspected: no egress at init time inside their own netns, `unshare_netns = true`). **Contract:** the pinned version must be >= the `host_spawn_version` that the host's `distrobox-host-exec` requires, or that prompt returns. The binary dispatches on its own `argv[0]`, so it must keep the name `host-spawn` — a differently named symlink to it runs *that* command on the host. Use `host-spawn` directly rather than `distrobox-host-exec` in init boxes: the latter double-prefixes the `/run/host` bus address `shell-env.sh` sets (see AGENTS.md, host session bus bullet). **cwd wrapper:** `/usr/local/bin/host-spawn` (ahead of `/usr/bin` in `PATH`) strips a leading `/run/host` from `$PWD` and passes it as `-cwd`. `distrobox-enter` starts the shell in `/run/host$PWD` when the host's `$PWD` is outside the box's home (e.g. entering from `~`). host-spawn sends that directory to the host unchanged, where it does not exist, so every login shell printed `Failed to start command: Failed to change to directory “/run/host/home/<user>”` four times and lost the display variables. The wrapper calls `/usr/bin/host-spawn` by that name, so the argv[0] rule holds.
- Pre-installs VS Code extensions to `/opt/vscode-extensions/`; a failed install fails the build, and the `chmod -R a+w` that follows lives in the same RUN — as its own RUN it copied the whole ~600 MB tree into a second layer. As root, `code` needs `--user-data-dir`, so the RUN passes a throwaway one
- Creates `/.containersetupdone` so `distrobox-init` skips `setup_pacman` on every recreate, after installing what that function would add; re-check the list when the host's distrobox is upgraded
- COPYs the four `scripts/*.sh` init scripts to `/usr/local/share/box-init/` and `local-bin/` into the image, and hooks `shell-env.sh` into `/etc/zsh/zshenv` + `/etc/profile.d/box-env.sh`
- COPYs `scripts/box-brief.md` to `/usr/local/share/box-init/box-brief.md` and installs it as `/etc/claude-code/CLAUDE.md`, Claude Code's managed-policy file — loaded at the start of every session in the box whatever the cwd, ahead of user and project `CLAUDE.md`. Codex has no `/etc` slot, so `init-user.sh` symlinks `~/.codex/AGENTS.md` at the same copy (only when nothing is already there). Keep the brief short and strictly factual about the container: it costs context in every conversation in every box, and personal preferences belong in each box's `~/.claude/CLAUDE.md` instead. See the matching bullet in `AGENTS.md`.
- Writes `/etc/box-build-info` using `BUILD_DATE` and `BUILD_SHA` build args
- Clean pacman's cache in the same RUN as each `pacman -S`/`-Syu`/`-U` (`&& pacman -Scc --noconfirm && rm -rf /var/cache/pacman/pkg/*`); the final RUN repeats it as a backstop

## Box-specific Containerfiles

- Declare `ARG BASE_IMAGE=ghcr.io/gablank/box-base:latest` followed by `FROM ${BASE_IMAGE}`. CI passes the correct fork owner's registry via this build arg.
- Add only packages unique to that box
- COPY `{box}/local-bin/` for box-specific scripts
- Overwrite `/etc/box-build-info` with the box-specific image name
- Build context is the repo root (not the box subdirectory)
- `dev/Containerfile` installs `shellcheck` and `go-yq` for local CI checks and the
  workflow YAML pre-push hook. Use Mike Farah's `go-yq`, not the different Python
  package named `yq`; keep the developer-check prerequisites in README and
  AGENTS.md in sync when changing these packages.

## Workbox rootless podman (podman-in-podman)

`work/Containerfile` carries two pieces of glue for the box-local rootless podman; keep both when touching it:

- `containers.conf.d/10-box-rootless.conf` — `cgroup_manager = "cgroupfs"` and `events_logger = "file"`, because the user systemd manager inside distrobox has no cgroup delegation and no user journal.
- `work/systemd-user/podman-graceful-shutdown.service` (COPY'd to `/etc/systemd/user/` and enabled via a `default.target.wants` symlink, since `systemctl --global enable` needs a running systemd) — runs `podman stop --all` from `ExecStop` so inner containers exit cleanly when the box stops. Without it, box shutdown SIGKILLs conmon before exits are recorded and containers reappear Dead/stuck after restart. Inner podman's RunRoot (`/run/user/UID/containers`) is on the box's own `/run` tmpfs (init boxes get a fresh `/run`; distrobox only binds the host's `/run/user/UID` into init=0 boxes), so reboot detection itself works — unclean shutdown was the problem.

## Nix (priv and work)

`priv/Containerfile` and `work/Containerfile` carry an **identical** Nix block — keep them in sync:

- `nix` is in each box's `pacman -Syu` line (official `extra/nix`, so no vendoring). It is multi-user: `nix-daemon.socket` is enabled with `systemctl enable` at build time and starts the daemon on first use; builds run as the `nixbld` users created by the package's `sysusers.d`.
- `experimental-features = nix-command flakes` is appended to `/etc/nix/nix.conf` in the image. Further Nix options go in that same `RUN`, never in a box's writable layer.
- `/nix` is a `[[mount-dir]]` in each box's `box.toml` (`${HOME}/distrobox/<box>/nix`) — the store, database and per-user profiles live there and must survive recreates. One store per box. See `.agents/skills/box-toml-conventions/SKILL.md` § "Nix store per box".
- `/nix/store` is described by `/etc/tmpfiles.d/box-nix-store.conf` (`d /nix/store 1775 root nixbld -`), and an `ExecStartPre` drop-in on `nix-daemon.socket` (`nix-daemon.socket.d/box-nix-store.conf`) applies it with `systemd-tmpfiles --create` at boot. The package does not create the directory, nix fails immediately without it, and a build-time `mkdir` would be hidden by the `/nix` mount. **Never rely on `tmpfiles.d` alone in a box:** distrobox's entrypoint masks every `systemd-tmpfiles*` unit (`systemd-tmpfiles-setup` included) at each container start, so an entry is silently never applied. Run `systemd-tmpfiles --create <file>` from a unit instead. `box doctor` catches the Nix case. There is no `nix-users` group to join — the daemon socket is already mode 0666.
- Agents: the Claude Code Bash sandbox blocks the daemon's unix socket (looks like a hang or a false `No such file`; the socket shows as `nobody:nobody`). Run nix with `dangerouslyDisableSandbox`.
- PATH setup comes from the package's `/etc/profile.d/nix-daemon.sh`, so login shells get `~/.nix-profile/bin`. If non-login shells ever need it, add it to `scripts/shell-env.sh`.
- Not in `dev`: it has no init, so nothing would run `nix-daemon`.
- The build sandbox is left at Nix's default. A rootful box lacks `CAP_SYS_ADMIN`, so Nix may fall back to unsandboxed builds (`sandbox-fallback = true` is the default); set `sandbox = false` explicitly only if builds fail with a sandbox error.

## Blender + MCP for Blender (priv and work)

`priv/Containerfile` and `work/Containerfile` carry an **identical** Blender block — keep them in sync, including `ARG MCP_FOR_BLENDER_VERSION`:

- `blender` comes from the official repos in each box's `pacman -Syu` line (`openai-codex` is already there).
- `mcp-for-blender==${MCP_FOR_BLENDER_VERSION}` is installed with `uv tool install --python /usr/bin/python3` into `UV_TOOL_DIR=/opt/uv-tools` (`UV_PYTHON_DOWNLOADS=never`; the uv cache is removed in the same RUN). The PyPI wheel bundles both the MCP server and the Blender add-on, so one pin covers both. The old PyPI name `blender-mcp` is only a redirect package — always use `mcp-for-blender`.
- The bundled `addon.py` is copied to `/usr/share/blender/<ver>/scripts/addons_core/blender_mcp.py`. On the system scripts path, Blender's `addon_utils.paths()` scans only `addons_core`, never `addons`. The step asserts exactly one version dir and that `addons_core` exists, so a layout change fails the build instead of shipping an add-on Blender never loads.
- `/usr/local/bin/blender-mcp` is a wrapper (same pattern as the tailscale wrapper) that exports `DISABLE_TELEMETRY=true` (the server uploads usage data, and consented trajectories, by default) and `BLENDERMCP_ADDONS_DIR` (so the server's startup add-on check sees the system copy), then execs `/opt/uv-tools/bin/mcp-for-blender`.
- To bump: change `MCP_FOR_BLENDER_VERSION` in both files, and check that `blender_mcp/telemetry.py` still honours `DISABLE_TELEMETRY` and that the wheel still ships `blender_mcp/bundled/addon.py`.

## Adding a new package

- All boxes, official: add to `Containerfile.base` `pacman -S --noconfirm --needed <pkg>`
- All boxes, AUR: **never** add a `yay -S` line. Vendor + vet the PKGBUILD first (`box vendor-aur <pkgbase>`, review the diff, commit `aur/`), then add a `makepkg` build step to the `aur-builder` stage of `Containerfile.base` ending in `mv ./*.pkg.tar* /out/` (the final stage installs everything in `/out`). Split pkgbases follow the `google-cloud-cli` pattern (build once, `pacman -U` only the wanted outputs). See `aur/README.md`.
- One box: add to that box's Containerfile (official deps only; AUR uses the vendored flow above)

## Adding a new VS Code extension

Add it to the extension install loop in `Containerfile.base`.
