# Agent instructions: AI Usagebar

## Scope
- This repository is a fork of [akitaonrails/ai-usagebar](https://github.com/akitaonrails/ai-usagebar); the fork default branch is main.
- Keep upstream code and fork-specific commits intact. Compare upstream before changes; do not force-push, rewrite history, change release tags, or open upstream PRs without approval.
- Work in a separate branch or checkout. Keep changes narrowly scoped, review the diff, and record exact checks and limitations before merging.

## Development and validation
- Read CONTRIBUTING.md, DEVELOPMENT.md and CLAUDE.md for the upstream engineering conventions.
- Preserve the fork's platform adapters, especially XFCE integration. Keep credential and usage-provider access mocked.
- Rust: cargo fmt --all -- --check; cargo clippy --all-targets --locked -- -D warnings; cargo test --all-targets --locked.
- Frontends: make desktop-test, make xfce-test and the other adapter checks from the CI workflow. Use make test for the full local suite.
- Do not change live desktop panels, provider credentials, installed binaries or configuration during tests. Use disposable displays for GUI testing.

## Security
- Keep secrets, local settings, logs and personal data out of Git. Do not expose credentials in logs or fixtures.
- Do not run live provider calls, install globally, or change system or account settings as part of automated tests.
