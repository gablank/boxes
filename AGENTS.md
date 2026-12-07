# Agent Guidelines

This file provides instructions for AI coding agents working on this repository.

## Keeping Agent Documentation Up to Date — BLOCKING

Documentation drift is the #1 maintenance failure in this repo. **Every code change MUST be accompanied by a documentation audit.** A task is not complete until docs are in sync.

The full protocol — what to check before starting, the per-file audit checklist, and the "removing a workaround" greppable-cleanup rule — lives in `.agents/rules/core.mdc`. Read it. The short version:

- **Before** changing code, read the docs that describe the area you're about to change.
- **After** changing code, walk the per-file checklist in `core.mdc` and update every affected doc surface (`README.md`, `AGENTS.md`, the relevant `.agents/skills/*/SKILL.md`).
- When **removing** a workaround/alias/feature, `grep -rn` the repo for stale references and delete them all.

Outdated docs are worse than no docs.

## Proactive Self-Improvement

Beyond keeping docs in sync, agents must **proactively** improve this repository and its agent files:

- If a skill, rule, or section of `AGENTS.md` is missing or stale — fix it, even if it wasn't part of the current task.
- After completing any task, look for automation opportunities: a missing `bin/box` command, a useful CI job, a script that belongs in `local-bin/`. Mention these to the user explicitly.
- If you performed a manual multi-step process, suggest how to automate it.

This is enforced by `.agents/rules/self-improve.mdc`.

## Agent File Layout

`.agents/` is the canonical home for agent files: `.agents/rules/*.mdc` (always-active rules) and `.agents/skills/*/SKILL.md` (topic skills). `CLAUDE.md` imports `AGENTS.md` so that there is one copy of the brief. Because not every harness auto-loads the skills, `AGENTS.md` intentionally duplicates their key points in summary form — when either side changes, sync the other (see the audit table in `.agents/rules/core.mdc`).

## Development Environment

Work on this repo usually happens **inside the dev box**, where `distrobox` and host `podman` are not available. From there you can edit, run `shellcheck`, compile box.tomls, and mirror every CI lint check — but `box assemble`/`pull`/`enter`/`list` and anything else touching containers must be run by the user on the host. If those commands fail inside a box, that is the environment, not a code bug.

## Workarounds & Known Gotchas

There is currently **one** active workaround needing a per-conversation check (below). This section also records resolved ones so a recurrence is recognised fast.

**`TMUX_TMPDIR` bootstrap blocks outside the repo — DELETE once every box runs the new base image (added 2026-08-20):** the canonical mechanism is `scripts/shell-env.sh`, hooked into `/etc/zsh/zshenv` by `Containerfile.base`. That only exists after a base rebuild + `box upgrade`, so until then the setting is carried by hand-written blocks in four files outside this repo — `~/.zshenv` in each of `~/distrobox/{devbox,privbox,workbox}/home`, and `~/.bashrc` on the host. They are marked `# --- boxes: per-box tmux server`. **Trigger to clean up:** after `box upgrade`, run `grep -c TMUX_TMPDIR /etc/zsh/zshenv` inside a box — if that is 1, the image carries it and all four blocks are dead weight; delete them. Leaving them is harmless (same value, set twice) but they will silently drift from `shell-env.sh`, which is the failure this section exists to prevent. Verify with a fresh `zsh -c 'echo $TMUX_TMPDIR'` in each box afterwards.

**distrobox-enter `--pty` patch — REMOVED, do NOT re-apply (resolved 2026-06-04):** From 2026-04-17 the host carried a patched `~/.local/bin/distrobox-enter` that stripped `--pty` from the su block, working around distrobox issue [#2011](https://github.com/89luca89/distrobox/issues/2011) (PR [#2053](https://github.com/89luca89/distrobox/pull/2053)) where `su --pty` killed the shell on Ctrl+C. **That upstream bug is now fixed, and the patch became the cause of a new breakage.** On rootful + init boxes (`priv`, `work`), distrobox switches user via `su` over a `podman exec -t` pty; `--pty` is what gives that shell its *controlling terminal*. With #2011 fixed, stripping `--pty` no longer helped Ctrl+C and instead dropped the controlling terminal — so `Ctrl+C` printed `Session terminated, killing shell...`, `Ctrl+R` failed with `failed to open /dev/tty`, and `sudo` fell back to the host's leaked `ksshaskpass`. Removing the patch (letting stock `distrobox-enter` pass `--pty`) restored all three. Rootless/no-init `dev` never takes the su path, which is why it was unaffected, and entering the same box via `ssh` or `podman exec -it` always worked (both give a real pty). **The patch must stay removed on every host (Bazzite, Aurora, …).** If a rootful box ever again kills the shell on Ctrl+C or breaks Ctrl+R/sudo, first check whether this obsolete `--pty` patch got re-applied — removing it is the fix. Only re-introduce a `--pty` workaround if upstream #2011 actually regresses.

## PUBLIC REPOSITORY -- READ THIS FIRST

This repository is **public on GitHub**. Every file is visible to the entire internet.

- **NEVER** add secrets, tokens, API keys, passwords, or credentials of any kind
- **NEVER** add personal data: email addresses, phone numbers, private IPs, internal hostnames
- **NEVER** add private SSH keys, GPG keys, or certificates
- **NEVER** hardcode authentication tokens for any service

If something needs a secret at runtime, use environment variables. Document the required env var and read it at runtime -- never bake it into images or check it into the repo.

## Repository Structure

This repo defines distrobox container environments built via CI and managed locally with `bin/box`.

```
Containerfile.base          Shared base image (Arch Linux + pacman + vendored AUR builds + VS Code extensions)
aur/                        Vetted AUR PKGBUILDs vendored per pkgbase; images build only from these (see aur/README.md)
  manifest.tsv              pkgbase → upstream git commit + fetch date (provenance)
  <pkgbase>/                PKGBUILD + local source files (*.install, *.sh, *.patch)
priv/
  Containerfile             Thin layer on base for privbox (adds glab, fuse2, firefox, obsidian, codex, ipython, nix, Blender + MCP for Blender)
  box.toml                  Container definition — source of truth (distrobox.ini is generated, gitignored)
  local-bin/                Scripts/binaries installed only into privbox
work/
  Containerfile             Thin layer on base for workbox (adds kubectl, k9s, qemu, glab, rootless podman, firefox, obsidian, codex, ipython, pnpm, nix, Blender + MCP for Blender)
  box.toml                  Container definition — source of truth
  local-bin/                Scripts/binaries installed only into workbox
  systemd-user/             User units installed only into workbox (podman graceful shutdown)
dev/
  Containerfile             Thin layer on base for devbox (no init, no root — for developing box itself)
  box.toml                  Container definition — source of truth
local-bin/                  Scripts/binaries installed into ALL boxes
scripts/
  validate-aur-diff.py      Deterministic review-tier classifier for an AUR bump: A (every changed line
                            a literal version/checksum/manifest update, versions moving forward),
                            B (bounded packager-authored recipe code — model review), C (human only).
                            Never executes the recipe
  test-aur-validator.sh     Adversarial regression tests for the above (runs in CI lint)
  aur-review.py             Publish candidates, isolate Claude review and merge/comment in trusted code
  test-aur-review.py         Offline publication/isolation/merge security regressions
  check-workflow-injection.py  Fails if any workflow puts `${{ }}` inside a `run:` block (runs in CI lint)
  check-workflow-yaml.py   Parses workflow YAML with yq, from the worktree or a Git commit
  test-workflow-yaml.py    Regression tests using local Git pushes (runs in CI lint)
  init-root.sh              First-start root init (chsh, /etc/environment) — no TTY
  init-user.sh              First-start user init (~/.ssh, .zshrc, rustup, ~/.codex/AGENTS.md) — no TTY, no sudo
  shell-init.sh             Sourced from .zshrc on every shell open — interactive runtime env, services
  shell-env.sh              Sourced from /etc/zsh/zshenv + /etc/profile.d — env every shell needs, interactive or not
  box-brief.md              Agent brief — loaded by Claude Code and Codex at the start of every session in every box
  compile-box-toml.py       Compiles box.toml → distrobox.ini (Python 3.11+, stdlib tomllib)
  vendor-aur.sh             Re-vendor AUR PKGBUILDs into aur/ with a diff to vet (box vendor-aur)
bin/
  box                       Host-side CLI for managing boxes
host-systemd/               Host user units (hourly `box pull-all` timer, weekly podman image prune) — run on the HOST, not in a box
.githooks/pre-push           Validates workflow YAML in each pushed commit; enable per clone
setup.sh                    One-shot setup script for new users / forks
.github/workflows/
  build.yml                 Nightly + on-push CI build and image cleanup
  aur-bump.yml              Nightly re-vendor → publish PR/draft → prepare → isolated review → merge/comment.
                            Tier C changes and partial vendors (some AUR clone failed after retries) become needs-review drafts; a partial vendor also fails the run via `vendor-status`. Claude has no GitHub token/tools;
                            finish holds merge permissions and explicitly dispatches image builds.
  CODEOWNERS                Scope guard: everything needs owner review except aur/ (requires live review rules)
  aur-vet-prompt.md         Tier A policy: routine literal version/checksum bumps.
  aur-review-prompt.md      Tier B policy: packager-authored recipe code, read line by line.
                            Both are read directly by isolated Claude Code from the trusted workflow source.
.agents/
  rules/                    Always-active agent rules (core.mdc, self-improve.mdc)
  skills/                   Topic skills, one SKILL.md per topic
```

## Image Build Flow

1. A `changes` job detects which paths changed and computes the `date_tag`; on `schedule`/`workflow_dispatch` all flags are forced true
2. `build-base` runs only if `Containerfile.base`, `scripts/`, `local-bin/`, or `aur/` changed (minus the exclusions in the `base:` filter: `aur/*.md` and the scripts that never reach an image)
3. `build-boxes` builds the affected boxes in parallel via a dynamic matrix (after `build-base`); a box is included only if base changed OR its own directory changed
4. All images are tagged `latest` + `YYYY-MM-DDTHHMM` (e.g. `2026-03-04T2100`, UTC) and pushed to ghcr.io
5. Locally, `box upgrade <name>` pulls the latest image and recreates the container

`<repo-owner>` is derived from `github.repository_owner` in CI — no hardcoding, so forks work out of the box.

**AUR review threat model — read this before changing the tiers.** The upstream
developers whose artifacts these recipes download are trusted; the **AUR
packagers who write the recipes are not**. Everything a hostile packager
controls is text in the diff: PKGBUILD code, `*.install` scriptlets that run as
root during the image build, `*.patch` files applied to upstream source, and
local `*.sh`/completion files installed into the image (`google-cloud-cli.sh`
lands in `/etc/profile.d`, so it is sourced by every login shell in every box).
Reviewing that text is therefore the whole defence, and the tiers decide who
reads it. Do not "simplify" by widening tier A or by routing tier C to the model.

**AUR review handoff contract:** `aur-bump.yml` accepts only schedule/manual
dispatch on main, never PR events. Audit has no write token; publish applies
candidate patches only to an isolated index and commits Git objects without
checking out or executing candidate files. `scripts/validate-aur-diff.py`
classifies every candidate into a tier, and publish recomputes it from the
isolated index rather than trusting the audit job:

- **Tier A** — every changed line is a complete literal version/checksum/manifest
  update in an existing PKGBUILD, and every version moves forward (`vercmp`,
  ported into the script because CI runs on Ubuntu). No `source=` line can
  change without leaving the tier, so download hosts stay pinned to
  human-reviewed values; `pkgver`/`_commit` are interpolated into those URLs, so
  the forward-movement check is what stops a downgrade to a known-vulnerable
  release. Reviewed against `.github/aur-vet-prompt.md`, then merged.
- **Tier B** — bounded, readable packager-authored content: text modifications or
  additions inside a package that is already vendored, within 400 changed lines
  and 20 files. This is where an attack on a vendored recipe actually lives, so
  it is reviewed against `.github/aur-review-prompt.md` with the diff **and the
  complete text of every changed file** (a shell hunk cannot be judged without
  its neighbours), then merged on a PASS.
- **Tier C** — human only, never sent to a model: deletions, renames, mode/type
  changes, binaries, a brand-new vendored package, control characters, anything
  over the caps, a version that does not move forward, a `SKIP` checksum being
  introduced, a non-literal `pkgver`/`pkgrel`/`_commit`/`sha*sums` assignment
  (the 2026-09-08 `pkgver=1.2.3$(...)` finding), and any change to a
  `source=`/`noextract=`/`install=`/`validpgpkeys=` assignment. The last two
  classes stay code-blocked on purpose: there is no legitimate form of the
  first, and the second is the highest-consequence line in the file while
  changing about once a year per package.

Tier A and B candidates become open PRs; tier C ones are needs-review drafts
with a failing eligibility status and never reach the model. Out-of-scope or
unusable artifacts still stop publication. The review request carries its tier
and the digest of that tier's policy, so a verdict can never be replayed from
one tier onto another. Prepare and finish independently verify publisher
metadata, exact SHA, labels and the required GitHub Actions status integration.

The main-only `aur-review` environment stores `CLAUDE_CODE_OAUTH_TOKEN`; only
the review job receives it. Claude runs in an empty directory with a fresh config,
safe mode, all built-in and MCP tools disabled, and an explicit environment
without GitHub credentials. Its only input is the saved policy and the payload
its tier defines — a zero-context diff for tier A, the diff plus whole changed
files for tier B, where every byte of candidate content sits inside a fence
carrying the candidate's own commit hash so nothing it contains can forge a
trusted preamble. Its only output is verdict/reason JSON. Keep
`scripts/aur-review.py`, its tests, the workflow and **both** policy files
(`.github/aur-vet-prompt.md`, `.github/aur-review-prompt.md`) synchronized. The finish job
binds the response to the complete request and policy digest, repeats eligibility,
and uses an atomic SHA-bound merge. FAIL/error posts escaped findings and holds
the PR; model output never supplies shell code, an API endpoint or a target.
Review execution/output errors must exit nonzero while still uploading the
result artifact for finish. Publish only fixed diagnostic categories/messages,
never raw CLI output or session data; finish accepts ERROR explanations only
from the trusted allowlist and only with a matching request digest.
A merge explicitly dispatches `build.yml`, since GITHUB_TOKEN suppresses the
push-triggered build. Do not add PR-triggered jobs, candidate checkouts, redirects,
automatic write retries, tool permissions or agent repository instructions.
Do not use `--bare` for the OAuth reviewer: it cannot use subscription tokens.
CLI upgrades must preserve isolation. See `aur/README.md` for token rotation,
cloud-routine retirement, human merging, deployment and recovery. These scripts
are CI-only and excluded from image path filtering. Live rules and owner review
must protect this policy; CODEOWNERS alone does not enforce review.

## Containerfile Conventions

- **`Containerfile.base` is a three-stage build**: `sysbase` (`FROM archlinux:latest`, every official-repo package), `aur-builder` (`FROM sysbase`; builds the vendored AUR packages as `builduser` and collects the `.pkg.tar.zst` files in `/out`; discarded), and the final stage (`FROM sysbase`; one `pacman -U` with the builder's `/out` bind-mounted via `RUN --mount=type=bind,from=aur-builder` — never `COPY --from`, which is a layer of its own and would ship the archives — then everything else). Image layers are additive — a delete in a later RUN does not shrink an earlier layer — so build garbage must never reach the final stage: makepkg trees, make-dependencies and `builduser` exist only in the builder; every `pacman` RUN cleans its own download cache; a `chmod -R` over a tree belongs in the RUN that created the tree (on its own it copies every file up again); `aur-builder` sets `!debug` in `makepkg.conf` so no `-debug` split packages are built. Before the split, 16.6 GB of base image carried about 8.5 GB of such residue. Only `sysbase` declares the `BUILD_DATE`/`BUILD_SHA` ARGs up front — that is what busts the layer cache nightly so `pacman -Syu` actually updates; the other stages inherit the bust via their parent layer and the final stage re-declares the ARGs only for `/etc/box-build-info`
- `Containerfile.base` installs everything shared: pacman packages, AUR packages built from the vetted PKGBUILDs vendored in `aur/` (including `yay` itself, so it ships for interactive use), VS Code extensions, system fixes, the four `scripts/` init scripts (init-root.sh, init-user.sh, shell-init.sh, shell-env.sh), and `local-bin/`
- `Containerfile.base` also enables `sshd` and redirects its `HostKey` paths to `/var/lib/box-ssh` so host keys survive container recreates — see the "SSH host keys per box" bullet under box.toml Conventions for the mount each init box must pair with it
- **All sshd config lives in `sshd_config.d` drop-ins in the image, never in `/etc/ssh/sshd_config`.** That file is in the container's writable layer, so an edit made inside a box is silently reverted by the next recreate (`replace = true` everywhere) — the box then quietly returns to the packaged defaults, which is how a hardened setting can disappear without anyone noticing. `10-box-auth.conf` sets `PasswordAuthentication no` + `KbdInteractiveAuthentication no`; `10-box-host-keys.conf` sets the `HostKey` paths. Both directives are required for key-only auth: `UsePAM yes` lets keyboard-interactive reach `pam_unix` and accept the same password even when `PasswordAuthentication` is `no`. Password auth is a genuine exposure in `priv`/`work` specifically — their `init_hooks` copy the host's shadow hash into the container, so the box would accept the host login password over a tailnet-reachable sshd. The `10-` prefix is load-bearing: `/etc/ssh/sshd_config` `Include`s the drop-in dir on line 2 and sshd keeps the **first** value obtained for a keyword, so `10-` wins over both the main file and Arch's `99-archlinux.conf`. Do not "fix" a locked-out box by re-enabling passwords — `box enter` uses `podman exec` and bypasses sshd entirely, so lockout is not possible; add a key to `~/distrobox/<box>/home/.ssh/authorized_keys` instead
- **`/.containersetupdone` is created at build time so distrobox skips its first-start setup.** Without the marker, `distrobox-init` runs `setup_pacman` on every recreated container: a full `pacman -Syu` plus its dependency list, and a dropped connection mid-download leaves a stale pacman lock that fails every later start. `Containerfile.base` installs what that list would add, so re-check it against `setup_pacman` when the host's distrobox is upgraded. The marker also skips `setup_pacman`'s other steps: `locale-gen` (`glibc-locales` ships the locales pre-generated) and removing `NoExtract` from `pacman.conf` (the image removes only the man/info filters, so a package installed later still skips its translations and `usr/share/doc`)
- **Per-box tmux server**: `Containerfile.base` hooks `shell-env.sh` into `/etc/zsh/zshenv` and `/etc/profile.d/box-env.sh`, and it exports `TMUX_TMPDIR="$HOME/.local/state/tmux"`. distrobox bind-mounts the host's `/tmp` into every box, and tmux derives its socket from `$TMUX_TMPDIR` (default `/tmp`) as `$TMUX_TMPDIR/tmux-$UID/default` — so with it unset the host and *all* boxes drive one shared tmux server. That matters because tmux forks panes from the **server's** environment, not the client's: a pane opened from workbox while the server was started from privbox gets privbox's `HOME` and `PATH`, so tools silently run against the wrong home. Since each box mounts a different host dir as `$HOME`, keying off `$HOME` gives one server per box. It is **not** keyed off `$XDG_RUNTIME_DIR` (also isolating) because that is a container-private tmpfs — the box's socket would be invisible from the host and `ssh <host>` + `tmux attach` would break, whereas box homes are visible from the host at the same path. Within `$HOME` it uses `.local/state/` and not `~/.tmux`, which is already tmux's own namespace (`~/.tmux.conf`, and `~/.tmux/plugins/` for TPM), and it deliberately ignores `$XDG_STATE_HOME` — that variable is inherited by `distrobox enter`, so honouring it would let one environment aim another's tmux at a shared dir. Deriving strictly from `$HOME` is what makes the scheme hold. For the same reason the assignment is unconditional, not "only if unset". Per-command overrides still work: `TMUX_TMPDIR=/tmp tmux attach`. Coverage is complete for zsh and login-only for bash/sh; `BASH_ENV` is deliberately not used (ssh and sudo strip it) — see the header of `scripts/shell-env.sh`. The host needs its own half of this in `~/.bashrc` — it is outside this repo, so it is not shipped here
- **`EDITOR` is set unconditionally in `shell-env.sh`.** `distrobox enter` inherits the host's environment, and Bazzite's `/etc/profile.d/ms-edit-default-editor.sh` sets `EDITOR=/usr/bin/msedit`, a binary that does not exist in any box, so anything opening `$EDITOR` would fail. Do not relax it to "only if unset", which keeps the host's value. `vim` comes from `Containerfile.base`; a personal override goes in `~/.zshenv` or `~/.zshrc`, both read after `/etc/zsh/zshenv`. The host's own `EDITOR` is outside this repo
- **The agent brief (`scripts/box-brief.md`) reaches Claude Code and Codex by two different routes.** Both tools load a machine-wide instruction file at the start of every session regardless of cwd, but only one of them has an `/etc` slot. Claude Code reads the managed-policy file `/etc/claude-code/CLAUDE.md`, which `Containerfile.base` writes from the brief — that slot loads *before* user (`~/.claude/CLAUDE.md`) and project `CLAUDE.md`, so a repo's own instructions still win on conflict, and it needs no per-home wiring, which means a wiped or brand-new box home still gets it. Codex has no equivalent: it reads `$CODEX_HOME/AGENTS.md` (default `~/.codex/AGENTS.md`), so `init-user.sh` symlinks that at `/usr/local/share/box-init/box-brief.md` — and **only when nothing exists at that path**, because a real file there is the user's own and clobbering it would silently drop their instructions. Keep the brief short and strictly factual about the container: it is prepended to every conversation in every box, and it costs context in all of them. It is *not* the place for personal preferences — those belong in each box's `~/.claude/CLAUDE.md`. Editing it requires a base rebuild + `box upgrade` to take effect
- **The host session bus address must be set in `shell-env.sh`, never `shell-init.sh`** — this is an ordering contract, not a preference. distrobox's own `/etc/profile.d/distrobox_profile.sh` defaults `DBUS_SESSION_BUS_ADDRESS` to `unix:path=/run/user/$UID/bus` and then calls `host-spawn` four times to import `XAUTHORITY`/`XAUTHLOCALHOSTNAME`/`WAYLAND_DISPLAY`/`DISPLAY` from the host; `host-spawn` reaches the host over that bus. In a **no-init** box (`dev`) that default is accidentally right — distrobox bind-mounts the host's `/run/user/$UID`, so the socket is there. In an **init** box (`priv`, `work`) `/run` is a fresh tmpfs and the host's runtime dir exists only under `/run/host`, so every login shell printed `dial unix /run/user/1000/bus: connect: no such file or directory` and silently lost the display variables. `shell-init.sh` set the right value but is sourced from `~/.zshrc`, which runs *after* `/etc/profile.d` — too late. `shell-env.sh` wins in both shells: `/etc/zsh/zshenv` is read before anything else by every zsh, and `box-env.sh` sorts before `distrobox_profile.sh` in `/etc/profile.d`. `PULSE_SERVER` lives beside it for the same host-socket reason (the container's own `/run/user/$UID/pulse` socket is created by distrobox-enter but connected to nothing in an init box). Note that installing `host-spawn` in the image is what turned this from a cosmetic `command not found: host-spawn` into a failing call — do not "fix" a recurrence by removing host-spawn. **Consequence: `distrobox-host-exec` is broken in init boxes, so the agent brief points at `host-spawn` instead.** `distrobox-host-exec` unconditionally prepends `/run/host/` to whatever `DBUS_SESSION_BUS_ADDRESS` holds (it assumes the in-container default), so with the `shell-env.sh` value it dials `/run/host//run/host/run/user/1000/bus` and exits 127. `host-spawn` is what it wraps and works with the value as-is in every box. Overriding the variable to `/run/user/$UID/bus` makes `distrobox-host-exec` work only because it re-adds the prefix — do not make that override permanent, it reinstates the login-shell failure above. If upstream distrobox stops double-prefixing, the brief can go back to `distrobox-host-exec`
- **Smartcards/YubiKeys use the host's `pcscd`, never one in the box.** `Containerfile.base` installs the client side (`yubikey-manager`, `libfido2`, `opensc`, `yubico-piv-tool`, `pcsc-tools`, `age` + `age-plugin-yubikey`; `pcsclite` and `ccid` come in as deps) and then **masks `pcscd.service` and `pcscd.socket`**. Do not "fix" that by enabling them, and do not follow the [Arch wiki YubiKey page](https://wiki.archlinux.org/title/YubiKey) on this point — its `enable pcscd.service` step assumes a normal host. Two reasons: distrobox's entrypoint forwards every host `/run` socket into the box, so `/run/pcscd/pcscd.comm` is already a symlink to the host daemon (the same shadowing mechanism as the tailscale socket); and pcscd needs exclusive USB access to the reader, which no box has — podman gives each container a minimal `/dev` with no `/dev/bus/usb` and no `/dev/hidraw*`, which is also why the tailnet boxes must pass `--device /dev/net/tun` explicitly. An in-box pcscd would find no reader *and* clobber the working socket. **What this buys and costs:** the CCID applets are the ones that can work in a box (`ykman info`, `ykman piv|oath|openpgp`, PIV-backed SSH via PKCS#11, `gpg --card-status`, `age-plugin-yubikey` — it is a PIV consumer, so it inherits both the socket forwarding and the polkit gate below), while the HID transports cannot — `fido2-token`, `ssh-keygen -t ed25519-sk`, `ykman otp|fido`, and WebAuthn in the exported Chrome all open `/dev/hidraw*` directly and must be run on the host. Making those work in a box is a `box.toml` device-passthrough change, not an unmask
- **`WARNING: PC/SC not available` in `priv`/`work` is polkit, not a broken daemon — and the fix is host-side, so it does not belong in this repo.** pcscd grants `org.debian.pcsc-lite.access_pcsc`/`access_card` on `allow_active` only. Rootless boxes (`dev`) are parented under `user@1000.service`, so host logind resolves them to the user's active session and allows them; rootful boxes (`priv`, `work`) are parented under `machine.slice` with no session at all and are denied, which pcscd returns as `SCARD_W_SECURITY_VIOLATION` (0x8010006A) — easy to misdiagnose as a dead daemon. Confirm without changing anything using polkit's own decision procedure on the host: `pkcheck --action-id org.debian.pcsc-lite.access_pcsc --process <host-pid-of-a-uid-1000-process-in-the-box>`. The lift is a `/etc/polkit-1/rules.d/` rule on the host, documented in `README.md` as an opt-in host step and **intentionally not shipped here** — it is host- and user-specific, and it relaxes a security default that forks should opt into consciously. Do not try to "tighten" it with `subject.local`/`subject.active` (both derive from the missing session, so the rule would never match) or with `polkit.Result.AUTH_*` (session-less processes have no authentication agent, so it fails closed). Two traps when investigating: the Bash sandbox blocks AF_UNIX socket creation, so PC/SC probes there report a misleading `SCARD_E_NO_SERVICE` and `host-spawn` silently returns nothing — use `dangerouslyDisableSandbox`; and the boxes have their own PID namespace, so a missing `/proc/<pid>` for the pid in `pcscd.pid` proves nothing about the host daemon
- `Containerfile.base` installs `host-spawn` to `/usr/bin/host-spawn` from a version-pinned, sha256-checked upstream release (it is in neither the official repos nor the AUR). distrobox's `/etc/profile.d/distrobox_profile.sh` (every login shell) and `distrobox-host-exec` both require it, but distrobox bind-mounts only its own shell scripts and no binary — the host has none either. Its fallback is a silent best-effort download during `distrobox-init` (`distrobox-host-exec -Y test ... || :`) into the writable layer that every `replace = true` recreate discards. That download lands in `dev` but not in `priv`/`work`; the untested suspect is egress at init time inside their own netns (`unshare_netns = true`). **Maintenance contract:** keep the pinned version at or above the `host_spawn_version` that the host's `distrobox-host-exec` requires, otherwise `distrobox-host-exec` starts prompting to download a newer one again. The binary dispatches on its own `argv[0]` — never rename it or symlink another command name to it unless you intend that command to run on the host. **cwd wrapper:** `/usr/local/bin/host-spawn` (ahead of `/usr/bin` in `PATH`) strips a leading `/run/host` from `$PWD` and passes it as `-cwd`. `distrobox-enter` starts the shell in `/run/host$PWD` when the host's `$PWD` is outside the box's home (e.g. entering from `~`). host-spawn sends that directory to the host unchanged, where it does not exist, so every login shell printed `Failed to start command: Failed to change to directory “/run/host/home/<user>”` four times and lost the display variables. The wrapper calls `/usr/bin/host-spawn` by that name, so the argv[0] rule holds.
- **AUR recipes are locked to vendored PKGBUILDs** — the build runs `makepkg` against `aur/<pkgbase>/`, never fetching recipes from the AUR. Review the full diff: version and checksum assignments are executable shell, so stripping lines by prefix is unsafe. Recipe provenance does not establish safety. Vendoring also does not pin every artifact: Oh My Zsh follows upstream Git HEAD, the gcloud component installer downloads additional artifacts, and npm/editor extensions have separate upstream trust. See `aur/README.md` for the audit procedure and the limits of the automation.
- Box-specific Containerfiles (`priv/Containerfile`, `work/Containerfile`, `dev/Containerfile`) declare `ARG BASE_IMAGE=ghcr.io/gablank/box-base:latest` followed by `FROM ${BASE_IMAGE}`. CI overrides `BASE_IMAGE` to point to the fork owner's registry.
- Build context is always the repo root
- Both base and box Containerfiles accept `BUILD_DATE` and `BUILD_SHA` build args, written to `/etc/box-build-info`
- Clean pacman's cache in the same RUN as every `pacman -S`/`-Syu`/`-U` (`&& pacman -Scc --noconfirm && rm -rf /var/cache/pacman/pkg/*`). A cleanup in a later RUN removes nothing from the image

### Adding a package

- Official, needed by all boxes: add to `Containerfile.base` `pacman -S --noconfirm --needed <pkg>`
- AUR, needed by all boxes: **never** add a `yay -S` line. Vendor and vet the PKGBUILD first (`box vendor-aur <pkgbase>`, review the diff, commit `aur/`), then add a `makepkg` build step to the `aur-builder` stage of `Containerfile.base` ending in `mv ./*.pkg.tar* /out/` — the final stage's `pacman -U /tmp/pkgs/*` installs whatever lands there. Split pkgbases follow the `google-cloud-cli` pattern (build once, `pacman -U` only the wanted outputs). See `aur/README.md`.
- Needed by one box: add to that box's Containerfile (official deps only; AUR follows the vendored flow above)

### Adding a VS Code extension

Add it to the extension install loop in `Containerfile.base`.

### Nix (priv, work)

`priv/Containerfile` and `work/Containerfile` carry an **identical** Nix block — **sync contract: change one, change the other.** `nix` comes from the official repos in each box's `pacman -Syu` line and runs multi-user (`nix-daemon.socket` enabled at build time; builds run as the `nixbld` users from the package's sysusers.d). `experimental-features = nix-command flakes` is appended to `/etc/nix/nix.conf` at build time — set Nix options there, never by editing `nix.conf` inside a box (the next recreate reverts it). **The store must be persisted:** each box's `box.toml` mounts `${HOME}/distrobox/<box>/nix` at `/nix`, which holds the store, the Nix database and every per-user profile that `~/.nix-profile` points into; without the mount every recreate empties the store and leaves `~/.nix-profile` dangling. The package never creates `/nix/store` (every nix command then fails with `opening file "/nix/store": No such file or directory`), and a build-time `mkdir` is hidden by the mount, so `/etc/tmpfiles.d/box-nix-store.conf` describes it (`1775 root:nixbld`) and an `ExecStartPre` drop-in on `nix-daemon.socket` applies that one file with `systemd-tmpfiles --create` at boot. **distrobox's entrypoint masks every `systemd-tmpfiles*` unit at each container start**, so a `tmpfiles.d` entry on its own never runs in any box. Apply it from a unit, as here. There is no `nix-users` group; the daemon socket is mode 0666. **Agent trap:** nix talks to the daemon over a unix socket, which the Claude Code Bash sandbox blocks — it looks like a hang or a false `No such file`, and the socket appears owned by `nobody:nobody`; run nix with `dangerouslyDisableSandbox`. Never share one `/nix` between boxes (two daemons, one database). `dev` has no Nix: it has no init, so nothing would run the daemon. PATH comes from the package's `/etc/profile.d/nix-daemon.sh`, i.e. login shells only (same coverage as other `profile.d` env). Build sandboxing is left at Nix's default; a rootful box has no `CAP_SYS_ADMIN`, so Nix may fall back to unsandboxed builds (`sandbox-fallback`). Details: `.agents/skills/containerfile-conventions/SKILL.md`.

### Blender + MCP for Blender (priv, work)

`priv/Containerfile` and `work/Containerfile` carry an **identical** block that installs `mcp-for-blender` pinned via `ARG MCP_FOR_BLENDER_VERSION` (`uv tool install` into `/opt/uv-tools`); `blender` itself is in each box's `pacman -Syu` line. **Sync contract: change one, change the other** (version bumps included). The block copies the add-on bundled in that wheel into Blender's system `scripts/addons_core` (on the system scripts path Blender scans only `addons_core`, not `addons`) and writes a `/usr/local/bin/blender-mcp` wrapper that sets `DISABLE_TELEMETRY=true` and `BLENDERMCP_ADDONS_DIR`. `blender` is in both boxes' `exported_apps`. User-side setup (enable the add-on, `claude mcp add` / `codex mcp add`) is documented in `README.md` and lives in `$HOME`. Details: `.agents/skills/containerfile-conventions/SKILL.md`.

## bin/box CLI

- Pure bash, uses `distrobox` and `curl`; no `gh` CLI required
- Box argument is always the directory name (`priv`, `work`), not the container name
- Auto-discovers boxes by scanning for `*/box.toml`
- `OWNER` is auto-detected from the git remote URL (`github.com:<owner>/...`); override with `BOX_OWNER` env var
- `box init [owner]` updates the `image = ` line in all `box.toml` files (then recompiles to `distrobox.ini`) to use the specified (or auto-detected) owner; called automatically by `setup.sh`
- `box set-image <box> [tag]` updates the `image = ` line in `box.toml` and recompiles (default: `latest`); does not rebuild
- `box assemble <box>` recompiles `box.toml` → `distrobox.ini` and runs `distrobox assemble create`; does not touch the image tag
- `box assemble-all` assembles all boxes
- `box pull <box> [tag]` pulls the image via `podman pull` without touching the container or ini; uses the tag currently in the ini if none specified
- `box pull-all [tag]` pulls every discovered box's image. It does **not** abort on the first failure — a transient registry error on one box must not skip the rest — but collects the failures and exits non-zero. `host-systemd/` ships an hourly user timer that runs it on the host so `box upgrade` never waits on a download, plus a weekly `podman-prune.timer` that removes the untagged images those pulls leave behind from both the rootless and the rootful store; see README.md for installation
- `box upgrade <box>` sets the tag to `latest`, pulls, and reassembles — the one-command upgrade path
- `box build [--no-cache] <box>` builds base + box images locally; layer cache is used unless `--no-cache` is given
- `box doctor [box]` checks running boxes for **silent drift** — states where the box keeps working so nothing surfaces until much later, far from the cause. Exits non-zero if any check fails. Five checks today: (1) packaged files edited in the container's writable layer, which the next recreate reverts; (2) for init boxes, that the SSH host keys actually persist and that sshd is key-only; (3) that `$EDITOR`, as a shell in the box would see it with the host's value inherited, is a real command; (4) that wherever `nix` is installed, `/nix` is a mount point (so the store survives a recreate) and `/nix/store` exists; (5) that `/sys/class/net` lists the same interfaces as the box's netns (`/proc/net/dev`), i.e. the box is not seeing the host's sysfs (see Tailscale per-box). Check (3) passes the host's `EDITOR` in explicitly, because `podman exec` does not forward it the way `distrobox enter` does. Check (1) requires *both* a `pacman -Qkk` SHA256 mismatch **and** a `podman diff` `C` entry — testing only the first reports every file `Containerfile.base` modified at build time (the tailscale wrapper, the `.desktop` fixes), which are rebuilt every recreate and are pure noise. `_DOCTOR_EXPECTED_MODIFIED` allowlists the files distrobox/podman legitimately rewrite at every start; keep it tight and give each entry a reason, since every entry is a check being skipped. **When you fix a bug whose symptom showed up somewhere other than its cause, consider adding a check here**
- `box images <box>` lists available tags with a human-readable age column; marks the tag the container is built from with `← current` (green) and the tag the next `assemble` will use with `← next` (yellow)
- `box vendor-aur <pkgbase>... | --all` re-clones AUR PKGBUILDs into `aur/`, prints a diff against the committed copy to vet, and updates `aur/manifest.tsv`; wraps `scripts/vendor-aur.sh`. Use it to bump a stale vendored `-bin`/`-git` package (review the diff, then commit `aur/`). This now also runs nightly in `.github/workflows/aur-bump.yml`, which opens a PR rather than committing — the manual command remains for one-off bumps. **Vetting that diff is the whole point of vendoring** — follow the step-by-step audit procedure in `aur/README.md` ("Auditing a `vendor-aur` bump") rather than eyeballing it: only validated literal version/checksum/manifest changes are routine; inspect every changed line for executable syntax
- Common workflows:
  - Upgrade to latest: `box upgrade priv`
  - Rollback: `box set-image priv <tag> && box pull priv <tag> && box assemble priv`
  - Recreate without re-pulling: `box assemble priv`
- To add a command: add `cmd_<name>()` function (use `_` for hyphens in function name), add the case in the dispatch block, update `usage()`, **and add the command name to `_BOX_COMMANDS`** (see Completions sync contract below)
- `box completions <bash|zsh|install>` — prints or installs shell completions; `install` appends `eval "$(box completions <shell>)"` to the user's rc file so completions always reflect the current `bin/box`

## Completions Sync Contract

**Single source of truth for command names:** `_BOX_COMMANDS` array at the top of `bin/box`.

When adding a new command:
1. Add `cmd_<name>()` and the case entry (as above)
2. **Add the name to `_BOX_COMMANDS`** — the CI `lint` job will fail if a case dispatch command is missing from `_BOX_COMMANDS`
3. If the command takes `<box>` as its first argument, also add it to `_BOX_COMMANDS_WITH_BOX`
4. If the command needs a description in zsh tab-completion, add a line to the `_box_commands()` helper inside `_completions_zsh()`

The completion heredocs **interpolate** the command lists from the arrays at runtime via placeholder substitution (`@@CMDS@@`, `@@BOX_CMDS@@`): the bash top-level list comes from `_BOX_COMMANDS`, and the box-taking subset in both shells comes from `_BOX_COMMANDS_WITH_BOX`. You do **not** hand-edit those lists — keeping the arrays correct (steps 2–3) is enough. The only manually maintained completion text is the descriptive `_box_commands()` list in zsh (step 4).

**Box names** are always discovered dynamically via `box --list-boxes` at completion time — no manual sync needed when adding a new box.

**CI enforcement:** The `lint` job in `.github/workflows/build.yml` runs on every push and verifies:
- Every `*/box.toml` compiles cleanly with `scripts/compile-box-toml.py`
- Workflow YAML parses with Mike Farah's yq v4 (`scripts/check-workflow-yaml.py`), and local push regression tests pass (`scripts/test-workflow-yaml.py`)
- `box completions bash` and `box completions zsh` both exit 0 and contain every entry in `_BOX_COMMANDS`
- Every command extracted from the `case` dispatch block exists in `_BOX_COMMANDS`
- Every `box <cmd>` invocation documented in `README.md`, `AGENTS.md`, the skills, and `setup.sh` exists in `_BOX_COMMANDS` (catches stale command names in docs)
- `shellcheck --severity=error` passes on `bin/box`, `scripts/*.sh`, `setup.sh`, and `.githooks/pre-push`
- **No workflow interpolates `${{ }}` into a `run:` block** (`scripts/check-workflow-injection.py`). Actions splices those into the script *source* before bash parses it, so an expression carrying untrusted text is a shell injection — bind it in `env:` and use `"$VAR"` instead. This is a real bug that shipped here, not a hypothetical
- **The AUR tier classifier puts every change in the right tier** (`scripts/test-aur-validator.sh`) — each case asserts A, B or C, because a case drifting C→B hands a human's decision to a model and B→A removes the review entirely, and neither shows up as a failure anywhere else. Tier A covers makepkg's multi-line checksum arrays. Tier B covers added scriptlets, edited completion scripts and new build functions. Tier C covers command substitution and appended commands on `pkgver=`/checksum lines, indexed checksum assignments (`sha512sums[0]=<hash>`), `SKIP` downgrades, `source=`/`install=` assignments, symlinked/executable/binary PKGBUILDs, hostile filenames, renames, deletions, new packages, control characters, versions that do not move forward, and changes over the review caps
- **The AUR pipeline contains untrusted content and model decisions** (`scripts/test-aur-review.py`): draft publication without checkout/execution, isolated tool-less review, per-tier payloads and policies, cross-tier verdict replay, unreadable candidate bytes, forged/stale/moved targets, invalid verdicts, error comments, SHA-bound merges and explicit image builds.

The `build-base` and `build-boxes` jobs `needs: lint`, so a failed lint cannot coexist with newly published images.

Quote workflow step names containing `: ` — invalid YAML prevents the workflow
from starting, including its own lint job. GitHub reports this as an invalid
workflow with zero jobs, rather than a failed lint step.

## Local checks

The CI `lint` job includes regression scripts; mirror it locally before pushing.
The `dev` image ships `shellcheck` and `go-yq` for these checks.

Enable the tracked hook per clone with `git config --local core.hooksPath .githooks`
(integrate it with an existing hook rather than replacing one). It validates the
actual local commit IDs from Git's pre-push input, not HEAD or worktree files;
deletions are skipped, and missing yq blocks pushes. Python 3 and Mike Farah's
yq v4 are required. `YQ` overrides the executable, then the local Git setting
`box.yq`, then PATH. See README's developer setup for existing boxes. The hook and
CI share `scripts/check-workflow-yaml.py`; this checks YAML syntax only. Keep
`.githooks/pre-push` in the CI shellcheck list and run its regression tests when
changing either the hook or parser wrapper.

```bash
# Parse workflow YAML and test the push hook without network access.
python3 scripts/check-workflow-yaml.py
python3 scripts/test-workflow-yaml.py

# Every box.toml must compile cleanly.
for d in */; do
  if [ -f "$d/box.toml" ]; then python3 scripts/compile-box-toml.py "$d" || exit 1; fi
done

# Every _BOX_COMMANDS entry must appear in both completion outputs.
# Run under bash — `mapfile` is bash-only.
bash -c '
  mapfile -t declared < <(grep -oP "(?<=_BOX_COMMANDS=\()[^)]*" bin/box | tr " " "\n" | tr -d "()" | grep -v "^$")
  for sh in bash zsh; do
    out="$(bin/box completions "$sh")"
    for cmd in "${declared[@]}"; do
      grep -q "$cmd" <<<"$out" || echo "MISSING from $sh: $cmd"
    done
  done
'

# Static analysis (CI runs this at --severity=error)
shellcheck --severity=error --shell=bash bin/box scripts/*.sh setup.sh .githooks/pre-push

# No workflow may interpolate ${{ }} into a run: block.
python3 scripts/check-workflow-injection.py

# The AUR diff validator must still reject every known attack shape.
bash scripts/test-aur-validator.sh

# Draft publication, model isolation and merge authority must remain enforced.
python3 scripts/test-aur-review.py
```

## Shell Script Style

- Shebang: `#!/usr/bin/env bash`
- Always `set -euo pipefail`
- Quote all variable expansions: `"$var"`
- Use `printf` over `echo` for formatted output
- Use `local` for function-scoped variables
- ANSI colors via `$'\033[...'` (dollar-quote syntax)
- No comments explaining obvious code

## box.toml Conventions

`box.toml` is the source of truth; `distrobox.ini` is generated by `scripts/compile-box-toml.py` and gitignored. **Never edit the ini directly.**

- `home` and `[[mount-dir]]` host paths use `${HOME}` / `${XDG_RUNTIME_DIR}` — expanded by distrobox on the host, never hardcode paths
- `init_hooks` use `${container_user_name}` (a distrobox-init shell variable guaranteed in scope at eval time) — **not** `${USER}`, which is unbound when init_hooks run inside the container
- `[[mount-dir]]` entries become `volume=` lines (auto-created on host); `[[mount-file]]` entries become `--volume` flags in `additional_flags` (must already exist)
- All boxes use `--security-opt seccomp=unconfined` (required for bubblewrap/bwrap inside the container)
- **Tailscale per-box**: each box has its own tailscale node (different tailnet per box) via `unshare_netns=true`. The boxes are rootful, so `CAP_NET_ADMIN` inside the container is valid for `TUNSETIFF` in the box's own netns. Setup:
  - `unshare_netns=true`
  - `unshare_devsys=true` **plus** `--volume /dev:/dev:rslave --volume /dev/pts --volume /dev/null:/dev/ptmx` in `additional_flags`. Without `unshare_devsys`, distrobox-create bind-mounts the host's `/sys` (`--volume /sys:/sys:rslave`), so `/sys/class/net` lists the **host's** interfaces while `ip link` shows the box's. Nothing fails until a tool looks up its own device there; tailscale 1.106 does, and `tailscaled` then dies at start with `open /sys/class/net/tailscale0/queues: no such file or directory` (`start-limit-hit`). `unshare_devsys` gates the `/dev` bind and the `/dev/pts`/`/dev/ptmx` volumes in the same branch, and the box needs `/dev` (GPU, `/dev/kvm`, `/dev/fuse`), so those three flags re-add them by hand. They **mirror distrobox-create's own `unshare_devsys=0` branch**, so re-check them when the host's distrobox is upgraded. The fresh sysfs lacks the host's `/sys` submounts (efivars, securityfs, bpf, debugfs, tracefs, configfs, pstore, fuse/connections) unless the box's systemd mounts them. `box doctor` check (5) catches a sysfs/netns mismatch. Do **not** fix a running box with `mount -t sysfs` over `/sys`, which hides `/sys/fs/cgroup` from systemd
  - `[[mount-dir]]` for `${HOME}/distrobox/<box>/tailscale:/var/lib/tailscale` — persists auth state across recreates
  - `--device /dev/net/tun --cap-add NET_ADMIN --cap-add NET_RAW` in `additional_flags`
  - **No init_hooks tweaks needed.** The base image ships a systemd drop-in that runs `tailscaled` with `--socket=/var/run/tailscale/box.sock` and a `/usr/bin/tailscale` wrapper that injects the same flag. This sidesteps the issue where distrobox-init symlinks the host's tailscale socket over the default path inside the container. See `Containerfile.base` for the wrapper definition; `IgnorePkg` keeps in-container `pacman -Syu` from overwriting it.
  - After first `box assemble <box>`, run `tailscale up` inside the box to authenticate
- **SSH host keys per box**: any box with `init = true` runs `sshd`, and stock `sshd` keeps its host keys in `/etc/ssh` — the container's writable layer, wiped by every recreate. Because `replace = true` means `box upgrade`/`assemble`/`rescue` all recreate, and because tailscale state *is* persisted (so the box keeps its name and IP), the box would come back with a new SSH identity at the same address and every client would report `REMOTE HOST IDENTIFICATION HAS CHANGED`. The base image points `HostKey` at `/var/lib/box-ssh` instead, so **every init box needs**:
  ```toml
  [[mount-dir]]
  host = "${HOME}/distrobox/<box>/ssh-hostkeys"
  container = "/var/lib/box-ssh"
  options = "rw,z"
  ```
  Nothing else — `/usr/local/sbin/box-sshd-keygen` runs from an `sshd.service` `ExecStartPre` drop-in and creates only missing keys, so the identity is stable from the first start onward. Keys are never baked into the image (public repo). Delete the host directory to deliberately rotate a box's SSH identity.
- **Docker-compose + work tailnet**: to make compose services reachable from the work box *and* on the work tailnet, add `network_mode: "container:workbox"` to each service in the compose file. Services then share workbox's network namespace; use `localhost:PORT` to reach them from the box.
- See `.agents/skills/box-toml-conventions/SKILL.md` for the full template and field reference

## Adding or Removing a Box

Follow the complete checklist in `.agents/skills/adding-a-box/SKILL.md`. It covers creating the box directory, updating CI, and updating all documentation files.

**CI path filter maintenance:** The `changes` job in `.github/workflows/build.yml` uses `dorny/paths-filter` to detect changes and builds a dynamic `box_matrix` JSON array consumed by `build-boxes` via `fromJson`. It must be kept in sync with the repo layout:
- New box → add a filter entry for `<name>/**` and wire it into the `boxes` array in the `Compute build flags` step
- New shared directory (e.g. a new top-level dir copied into all images) → add it to the `base:` filter
- The `base:` filter ends with `- '!aur/*.md'`, so editing `aur/README.md` alone does not rebuild anything. `Containerfile.base` copies `aur/` only into the throwaway `aur-builder` stage, so those docs never reach the final image. Keep the negation **after** `'aur/**'` — paths-filter applies the patterns in order
- Renamed or moved directory → update the matching filter entry

Whenever you add something to CI that is gated by a path filter, document what must be updated here and in the relevant skill.
