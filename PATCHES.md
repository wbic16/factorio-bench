# PATCHES.md — divergence of this fork from upstream

Upstream: `olamlabs/factorio-bench`. This fork: `wbic16/factorio-bench`.
Base of record for the changes below: `main` @ `e7df96a`.

Per the fork rule, this file is the complete record of what changed since
the fork. Upstream files not listed here are byte-identical to upstream.

## 1. Factorio 2.0.77 → 2.1.25 (branch `upgrade-factorio-2.1.25`)

Will's direction: "just upgrade the bench to 2.1.25". Classes of change:

1. **Version re-pin.** Every literal `2.0.77` in text files became `2.1.25`
   (194 occurrences across 160 files): `FACTORIO_VERSION` in
   `scripts/build-base-image.py`, `EXPECTED_FACTORIO_VERSION` in
   `scripts/validate.py`, `factorio_version` in `manifest.json`, the
   `factorio-world:2.0.77` image tag in `base/Dockerfile` labels and every
   task's `environment/Dockerfile`, the game-version probe in every task's
   `environment/display.py`, `script.active_mods.base` asserts in
   `world/setup.lua` files, `ENGINE` in DST `tests/grade.py` files,
   `environment/world/overlay.json` + `stage-scenario.py`, test fixtures,
   mod dependencies of the form `base = 2.0.77`, and the README /
   multi-agent README (including the setup-heading anchor fragments,
   `factorio-2077-…` → `factorio-2125-…`).
2. **Archive names and checksums** in `scripts/build-base-image.py`
   (`ENGINE`). Factorio 2.1 changed the archive naming scheme:
   - headless: `factorio-headless_linux_2.1.25.tar.xz`,
     SHA-256 `78da2f5aa99e9e0af7586d6bf82c04aae91165d53036720dabb26e855688f3ae`
   - alpha (desktop client): `factorio_linux_2.1.25.tar.xz`,
     SHA-256 `09d57c7b59c4d02b537e5ab5d50e68baa6c7bfb74f31bde99179da7b40b1ba27`

   Both checksums are Wube's published values from
   https://factorio.com/download/sha256sums — not computed guesses. The
   headless checksum was additionally verified against the actual
   `factorio-headless_linux_2.1.25.tar.xz` supplied by Will (61,484,908
   bytes, hash matches). The `get-download/<version>/<flavor>/linux64`
   URL pattern is unchanged in 2.1.
3. **Mod compatibility.** Factorio 2.1 will not load mods whose
   `info.json` declares `factorio_version: "2.0"`, so all 46 task and
   verifier mod `info.json` files were bumped to `"2.1"`, and the
   expectation in `scripts/validate.py` was updated `"2.0"` → `"2.1"` to
   match.

Intentionally **not** changed:

- Binary save data (`level.dat*`, `level-init.dat`) — the authored
  2.0.77 worlds. Whether they load under 2.1.25 is a runtime question,
  answered by starting the environment, not by editing bytes.
- `dataset.toml` task digests — they identify the published upstream
  Harbor dataset artifacts, not this fork's files.
- Mod dependency `base >= 2.0.0` — already satisfied by base 2.1.25.
- Prose references to "Factorio 2.0" meaning the 2.x generation.

Known gate: the 2.1.25 desktop client tarball is license-gated at
factorio.com. Its pin above is Wube's published checksum, but the tarball
itself must be supplied by a licensed account — place it at
`~/.cache/factorio-bench/factorio_linux_2.1.25.tar.xz`, or pass
`--client-tarball` / `--auth-file` — before
`scripts/build-base-image.py` can build `factorio-world:2.1.25`.

Validation: `scripts/validate.py` passes every version check on this
branch; its only remaining complaints (no Lua syntax checker installed on
the staging node) are identical on unmodified `main`.

## 2. Wave-defense scenario pins moved to the 2.1.25 files

`tasks/wave-defense/environment/stage-scenario.py` verifies every file it
copies from the engine's data directory against SHA-256 pins in
`tasks/wave-defense/environment/world/overlay.json`. Wube changed two of
the six pinned files in 2.1.25, so the environment build failed at the
first mismatch. The pin mechanism is unchanged; two pin values moved,
computed from the actual files in the 2.1.25 client tarball
(`factorio_linux_2.1.25.tar.xz`, Wube checksum
`09d57c7b59c4d02b537e5ab5d50e68baa6c7bfb74f31bde99179da7b40b1ba27`):

- `base/scenarios/wave-defense/locale/en/wave-defense.cfg`:
  `3d3b9fd114a1fa6df7459e8f50e1075ed1ae6a9344b9c3d68c4b8cb6abf61bc5` →
  `899a830fdd165a941c8d64519133aa82e62cf1912a8610bcbe82313db8949041`
  (whitespace only: a stray leading space removed, trailing newline added)
- `base/script/wave-defense/wave_defense.lua`:
  `5bf5cda33333da9971f86f0f1d7998c0b2357546b27fdd8fcd745bc187748215` →
  `63f97e3334d06fe685bc8465be6ddd2f966b3d7bfb1756aec117520c2e6694eb`
  (three small hunks: `player.spectator = true` removed before the god
  controller switch, `silo.minable` → `silo.minable_flag`, and a block of
  commented-out steering settings deleted. All seven overlay edit anchors
  in `overlay.json` still occur exactly once in the 2.1.25 file, verified
  before re-pinning.)

The other four pins (blueprint.zip, description.json,
wave_defense_config.lua, wave_defense_upgrades.lua) still match 2.1.25
byte-for-byte and did not move. No scenario logic was altered: the fork
ships Wube's 2.1.25 scenario files exactly as pinned. Also new in the
2.1.25 scenario directory, neither pinned nor copied by the overlay:
`base/scenarios/wave-defense/image.png` (scenario preview image). No
scenario files were removed in 2.1.25.

## 3. Wave-defense mod-lists: pin `recycler` disabled

Factorio 2.1.25's headless (server) install ships a bundled `recycler`
mod in its data directory (`/opt/factorio/server/data/recycler`). The
2.0.77 server install did not, and the 2.1.25 desktop client install
does not ship the expansion mod folders at all (its data directory
holds `base` and `core` only). Neither shipped wave-defense mod-list
mentioned `recycler`.

Factorio's mod manager auto-discovers bundled mods that are missing
from `mod-list.json` and enables them by default. So when
`make-world.sh` ran the 2.1.25 server with `--scenario2map` during the
environment image build, the generation server activated `recycler`,
rewrote `/var/game/server/mods/mod-list.json` inside the image with
`recycler` enabled (the file in the built image is Factorio's own
pretty-printed rewrite of the shipped one-line JSON — the rewrite is
the evidence), and recorded `recycler` in the generated `task.zip`
(`recycler` strings throughout `level-init.dat`). At runtime the
server loaded `recycler` to match the save, and the base-only client
could not follow: its log stops at "Mod recycler requires Space Age
expansion" and it never joins, so `/var/game/ready` is never set.

Fix: both shipped wave-defense mod-lists —
`tasks/wave-defense/environment/game/server/mods/mod-list.json` and
`tasks/wave-defense/environment/game/mods/mod-list.json` — now list
`{"name":"recycler","enabled":false}` explicitly, between `quality`
and `space-age`. The generation server therefore keeps `recycler`
off, and the generated save's active mod set is exactly the shipped
set: `base` only. The same latent issue applies to any other task
whose world generation runs on the 2.1.25 server; each will need the
same one-line pin when it is brought up. No other task is touched
here.

## 4. Wave-defense display pins: window class and version string

Two more 2.0.77-era pins in
`tasks/wave-defense/environment/display.py` broke the environment's
startup under 2.1.25 — after the client had already joined (the mod
fix in section 3 works: the server log shows `[JOIN] engineer joined
the game`):

1. **Window search.** `display.py` searched for the game window with
   `xdotool search --onlyvisible --class "^factorio$"`. Factorio 2.1
   moved to SDL3, which sets the window's WM_CLASS to
   `("factorio", "com.factorio.Factorio")` — the *class* string is now
   the reverse-DNS app id, so the anchored `^factorio$` class match
   finds nothing and `start.sh` aborts before `/var/game/ready`. The
   *instance* string is still `factorio` (verified live against the
   2.1.25 client: `xwininfo` shows `("factorio"
   "com.factorio.Factorio")`, and `--classname "^factorio$"` matches
   exactly that one visible window). The search now uses
   `--classname` with the same `^factorio$` pattern.
2. **Version pin.** The client-log check still read
   `Factorio 2\.0\.77 \(` — the section-1 sweep missed it because the
   pattern is backslash-escaped in the source, so the literal `2.0.77`
   replacement never matched it. It now pins `Factorio 2\.1\.25 \(`,
   matching the real client log line (`Factorio 2.1.25 (build 88022,
   linux64, full)`). The failure message already said 2.1.25; only the
   regex was stale.

All other display pins (geometry, DPI, UI scale, fullscreen/vsync,
`Video driver: x11`) were re-verified against a real 2.1.25 client
log and hold unchanged. Same latent-issue note as section 3: every
task ships its own `display.py`, and each will need the same two-line
treatment when it is brought up on 2.1.25.
