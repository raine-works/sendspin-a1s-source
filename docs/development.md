# Development

## Layout

| Path | What it is |
| :--- | :--- |
| `a1s-sendspin-source.yaml` | The ESPHome configuration: the product of this repository |
| `docs/` | These guides |
| `.github/workflows/ci.yml`, `.github/ci/` | Validates and compiles the configuration with a locked ESPHome |
| `.github/workflows/release.yml` | Tags and releases `master` |
| `AGENTS.md` | Rules for anyone changing the repository, people and AI agents alike |

## Checking a change

There are no tests. The CI workflow (`.github/workflows/ci.yml`) validates and compiles the configuration on every pull request and push to `master`, with the ESPHome version locked in `.github/ci/requirements.txt` and placeholder Wi-Fi credentials. To run the same checks locally, use a `secrets.yaml` with placeholder credentials:

```bash
esphome config a1s-sendspin-source.yaml
esphome compile a1s-sendspin-source.yaml
```

Move CI to a newer ESPHome in a change of its own: edit `.github/ci/requirements.in` and regenerate the lock with the `uv pip compile` command in the workflow's header.

Anything that changes audio, line sensing or pairing also needs checking on a board: flash it, pair it with Music Assistant, play a stream and watch the log. Say in the pull request what you checked on hardware and what you didn't.

## Rules to keep

The repository's `AGENTS.md` sets these, and they apply to anyone changing the configuration:

- Don't change the ES8388 register overrides unless you're diagnosing the codec. See [ES8388 registers](reference/registers.md).
- Keep the firmware capture-only. Don't add a speaker or media player on the I²S bus.
- Build on ESPHome's own components. Lambdas stay on the main loop (sensor lambdas, `on_boot`, actions) and never hook the microphone's data callback.
- Keep the task stacks in PSRAM (`task_stack_in_psram`).
- Keep entities and logs quiet: `Audio Peak Level` publishes once a second, and the `Pairing Token` sensor returns nothing while the token hasn't changed.
- Keep the README and these docs in step with the configuration.

## Releases

Every push to `master` runs the Release workflow. It reads the Conventional Commits since the last `vX.Y.Z` tag and publishes a tagged GitHub release when one of them calls for it.

| Commits since the last tag | Bump |
| :--- | :--- |
| any type with `!` (`feat!:`, `fix(config)!:`), or a line starting `BREAKING CHANGE:` or `BREAKING-CHANGE:` in the body | major |
| `feat:` | minor |
| `fix:` or `perf:` | patch |
| only `docs:`, `chore:`, `refactor:`, `ci:`, `test:`, `style:` | no release |

The format is `<type>(<optional scope>): <imperative summary>`. Scopes in use are `config`, `audio`, `line-sense`, `pairing` and `deps`. Pick the type by its effect on someone flashing the firmware, make one logical change per commit, and don't create tags by hand.

You can force a bump from **Actions → Release → Run workflow** (`auto`, `patch`, `minor` or `major`).
