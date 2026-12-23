# Instructions for AI Coding Agents (`AGENTS.md`)

This file contains critical guidelines and operating rules for AI coding assistants working in the `sendspin-a1s-source` repository.

## Raineworks base rules

This repository follows Raineworks' base rules, in [`.raineworks/base.md`](.raineworks/base.md): read them before
changing anything. They're a copy of `base.md` in `raine-works/agents`, kept current by its sync: change them there,
not here. Where this file is more specific, it wins.

@.raineworks/base.md

---

## ⚠️ Core Operating Rules

1. **NO COMMITS OR PUSHES WITHOUT EXPLICIT APPROVAL**
   - **Never** execute `git commit`, `git push`, `git rebase`, `git reset`, or switch branches without direct, unambiguous instruction from the user.
   - Always present code changes, test results, and `git diff` output to the user for review first.

2. **HARDWARE INTEGRITY & REGISTER PRESERVATION**
   - **Do not modify ES8388 codec register overrides** in `a1s-sendspin-source.yaml` (`esphome.on_boot`) unless specifically diagnosing codec register issues.
   - Register `0x0C = 0x0C` fixes ESPHome's 1-bit I²S offset / Left-Justified mismatch (prevents inverted sign bits and channel swap).
   - Register `0x09 = 0x00` sets 0 dB ADC PGA gain. (+12 dB / `0x44` clipped line-level turntable output at 0 dBFS.)
   - Register `0x12 = 0x22` and `0x16 = 0x00` disable voice ALC volume pumping and noise gating.

3. **STRICT HALF-DUPLEX INVARIANT (SOURCE ONLY)**
   - The Ai-Thinker ESP32-A1S Audio Kit shares its I²S bus pins (`GPIO0`, `GPIO27`, `GPIO25`). ESPHome's `i2s_audio` component **does not support full duplex**.
   - **Never configure speaker/DAC media player entities on this bus.** Any concurrent output will hold the I²S DMA lock, starve the microphone input, and cause immediate buffer overruns. This firmware is strictly an audio capture source.

4. **BUILD ON ESPHOME'S OWN COMPONENTS (NO CUSTOM C++)**
   - The configuration uses ESPHome's built-in `sendspin` source role. Don't bring back an external component, or a lambda that hooks the microphone's data callback: that callback runs in the real-time microphone task, where blocking I/O, allocation and logging cause drops.
   - Lambdas belong on the main loop only (sensor lambdas, `on_boot`, actions). Line sensing stays built from `sound_level`, a template binary sensor and `sendspin.source.set_signal`. See [How it works](docs/how-it-works.md).

5. **MEMORY DISCIPLINE (PSRAM PREFERRED)**
   - ESP32 internal SRAM is severely constrained (~100–150 KB free heap). Keep `task_stack_in_psram: true` on both the hub and the source.

6. **LOG HYGIENE & ANTI-SPAM**
   - Do not emit high-frequency or unthrottled logs during active audio capture.
   - Entities fed by the 100 ms level measurement must be throttled before they reach Home Assistant (`Audio Peak Level` publishes once a second).
   - State sensors (such as `Pairing Token`) must deduplicate their outputs (returning `{}` when unchanged) to avoid flooding the log with recurring poll updates.

7. **ESPHOME VERSION: A MINIMUM, NOT AN EXACT PIN**
   - This repository is a configuration that users compile with their own ESPHome, so it can't fix the exact version they build with. The ESPHome floor is this repository's form of the base rules' ESPHome pin: `min_version: 2026.11.0` in `a1s-sendspin-source.yaml`, stated the same in [Installation](docs/installation.md), [Configuration](docs/configuration.md), [Troubleshooting](docs/troubleshooting.md) and the README (its badge and Getting started).
   - Raise the floor on purpose, in a change of its own, and update all of those places together. This exception covers ESPHome only: every other dependency stays pinned exactly, as the base rules require.

---

## 📐 Architecture & Local Iteration

Which ESPHome component does what is in [How it works](docs/how-it-works.md). The repository layout, and how to validate and build a change, are in [Development](docs/development.md): run `esphome config` and `esphome compile` before opening a pull request, and say what was checked on hardware.

## 🏷️ Versioning

Commit messages **must** follow [Conventional Commits](https://www.conventionalcommits.org/). They are not just style: `.github/workflows/release.yml` reads them on every push to `master` to decide the next `vX.Y.Z` tag and GitHub release. A wrong type ships a wrong version.

**Format:** `<type>(<optional scope>): <imperative summary>`, e.g. `fix(line-sense): debounce the signal for 200 ms`. Scopes in use: `config`, `audio`, `line-sense`, `pairing`, `deps`.

| Type | Use for | Release |
|---|---|---|
| `feat` | New user-visible capability or config option | minor |
| `fix` | Bug fix (wrong audio, crash, bad codegen, broken config) | patch |
| `perf` | Faster / less memory / fewer drops, same behavior | patch |
| `refactor`, `docs`, `chore`, `ci`, `test`, `style` | No change to firmware behavior | none |

**Breaking changes → major:** add `!` before the colon (`feat(config)!: rename capture_buffer to ring_buffer`) **and** a `BREAKING CHANGE: <what users must do>` footer in the body. A change is breaking when existing users must edit their YAML, re-pair with the server, or lose a previously supported setup after updating. The workflow matches only a body line that *starts* with `BREAKING CHANGE:` (or `BREAKING-CHANGE:`), so mentioning the phrase mid-sentence is safe, but never start a line with it in a non-breaking commit.

- Pick the type by effect on someone flashing the firmware, not by the size of the diff. A one-line register change that fixes audio is `fix`; a large internal restructure with identical behavior is `refactor`.
- One logical change per commit, so each type stays accurate. Don't bundle a `feat` into a `fix` commit.
