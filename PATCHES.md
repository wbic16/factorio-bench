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
