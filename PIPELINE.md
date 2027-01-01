# AI Usagebar fork: pipeline and maintenance runbook

This document records the repository-specific build, test, security, release and deployment contract. It complements [README.md](README.md) and [AGENTS.md](AGENTS.md).

**Configuration reviewed:** January 1, 2027; default branch main; source commit [a3dfbe18a3db](https://github.com/tbols2721/ai-usagebar/tree/a3dfbe18a3dbd87c838492a36a84a748589b79d5). The checked workflow/scripts and effective branch rules are the source of truth. This is configuration evidence, not a claim of successful execution on all platforms or external services by this documentation change.

## Fork-specific maintenance scope

This is the maintainer runbook for the fork of [akitaonrails/ai-usagebar](https://github.com/akitaonrails/ai-usagebar), not a new upstream policy or claim of permission to administer upstream release channels. Preserve upstream source, notices, tags and release history. Read [AGENTS.md](AGENTS.md), CONTRIBUTING.md, DEVELOPMENT.md and CLAUDE.md before changing engineering code. Keep fork-local documentation and XFCE adapter work isolated so upstream synchronization remains reviewable.

The Rust CLI/TUI core in src/ reads supported provider usage data and presents local model/report state. Native tray/UI and desktop integrations include macOS Swift/tray, windows/popover Vite frontend, GNOME/legacy, KDE, Omarchy, Linux Mint and XFCE. The Makefile defines platform build/install and test entry points; Cargo.toml/Cargo.lock specify Rust package, target dependencies and release versions; packaging/ includes AUR, Scoop and Homebrew manifests, and flake.nix provides Nix outputs. Runtime provider/access settings are distinct from CI secrets. Do not use live accounts, already installed tray, desktop panel configuration, credentials or global installation in this documentation pass.

## Workflow inventory

### [CI](.github/workflows/ci.yml)

push to main, pull_request and workflow_dispatch (CI only). Default contents:read, per-ref concurrency cancels previous. All external actions in the reviewed CI are full SHA revisions; Rust toolchain stable and runner images move over time. On GitHub the following native jobs cover different compiled code paths, not just a Linux cross-build.

| Job | Runner(s) | Actual gates |
| --- | --- | --- |
| test (ubuntu-latest) | Linux | Full-history/tag changelog immutability (requires tags), stable Rust fmt, Clippy -D warnings, locked all-targets tests; desktop logic, WSL documented recipe, popover SSR, Omarchy model, Mint model/runtime GTK+IPC, XFCE adapter, KDE translations, opt-in Linux tray WebKit bridge with disposable Xvfb/DBus, unused dependency cargo-machete. |
| test (macos-latest) | macOS | Published changelog BSD-compatible gate, stable Rust Clippy/test all targets, Swift menu-bar compilation/tests and app packaging unittest. |
| test (windows-latest) | Windows | Stable Rust + nasm, Clippy/test all targets, binary must not embed missing-popover stub, KDE and Windows UI model tests. |
| test (rust 1.90, runner) | Ubuntu, macOS and Windows | Declared minimum Rust 1.90.0, locked all-targets check per runner; three contexts. |
| nix (system) | x86_64-linux Ubuntu 24.04; aarch64-linux Ubuntu 24.04 ARM; aarch64-darwin macOS 15 | Nix flake check, Linux development shell mold smoke, app CLI/TUI output smoke for exact system; three contexts. |

No dedicated Gitleaks, cargo-audit, npm audit or CodeQL job was present in these four inherited workflow definitions. Cargo machete checks unused dependencies, not known advisory exposure. Clippy, tests and checksums are important but not complete vulnerability scanning. Checkout persistence is not explicitly disabled in every inherited CI/release job. These are gaps for a separately reviewed fork-local hardening plan, not gates added in this documentation-only PR. Do not claim they've been fixed or use a new scanner bypass.

### [Sync upstream](.github/workflows/sync-upstream.yml)

Mondays 13:17 UTC and manual dispatch; fork-name/ref guard and serialized no-cancel concurrency. The propose job has contents/write and pull-requests/write and uses only built-in github.token. It resolves the exact upstream main SHA, creates or fast-forwards sync/akitaonrails-main (never force), checks comparison with fork main, then opens/reuses one review PR. It never checks out or executes upstream code in the write-permitted job. This is review proposal only, not auto-merge, and must preserve fork-specific commits. Conflict resolution and exact combined CI review remain necessary; do not replace main with upstream or rewrite history.

### [Release](.github/workflows/release.yml) — inherited, do not trigger from the fork docs pass

Runs on tag push v* or manually for an existing release tag. verify-version requires stable vX.Y.Z annotated tag on main history, matches Cargo, plugin manifest, AUR PKGBUILD/SRCINFO versions/checksum counts, Scoop manifest and changelog. Then builds a 5-target matrix (Linux x86_64 native and aarch64 cross, Windows x86_64, macOS aarch64 and x86_64). Locked tests run on native architectures; cross outputs are compiled but not claimed natively executed. Linux release tarballs contain CLI/TUI and notices/config; Windows ZIP and macOS tarball/bundled app plus separate bare update binaries and SHA-256 sidecars. Native tray guards reject missing-popover placeholders. Smoke tests exercise native CLI binaries. Artifacts are uploaded per target; release collects them, creates body/checksums and optionally signs assets with GPG key.

**Important fork risks:** The inherited publisher creates **or updates** a GitHub release, including prior tag upload with --clobber, and edits notes. This does not satisfy an immutable-release requirement. It also contains crates.io publish, AUR source and binary package pushes and a Scoop bucket push to upstream-owned channels. Some paths skip if secrets are absent; missing Scoop token errors. The checks on an annotated tag and native builds do not authorize distributing to those channels, retagging or replacing assets. Do not push a release tag, dispatch release.yml, re-run a publishing job, re-publish an old release, install publisher credentials or perform upstream package changes from this fork without specific authorization and a separate risk-reviewed fork-local publisher design. Documented CI approval is for tests, not publication.

Recommended follow-up (not implemented here): a fork-specific release guard, fork-owned destinations if explicitly approved, fail-closed branch/tag/exact artifact digest binding and immutable compare/no-op or new version only; no --clobber and no writes to upstream distribution. Add source/dependency/advisory gates suited to this stack in a separate PR after review and preserve upstream sync. Maintain this docs distinction until actual code changes/checks are verified.

### [Homebrew cask](.github/workflows/homebrew.yml) — inherited manual publisher, not a fork permission

Manual workflow only with published stable release tag and optional numeric validated_run ID. Preparation validates existing stable release, sign-macos uses macOS 15 for both architectures and release-signing environment; when signed asset absent, verifies published source archive's SHA-256 and update-owner marker, changes bundle ownership marker, signs/notarizes/staples, revalidates and uploads new signed archive without clobber. Existing signed archive is reused. cask job renders the cask from release asset digests, syntax checks, uploads a preparation artifact. Manual install/tray/Open TUI testing on Apple Silicon and Intel must occur independently. A subsequent run supplying validated_run compares freshly rendered cask byte-for-byte against that preparation artifact, then may push to the upstream Homebrew tap with separate credential. This is not automatic proof of manual testing or permission to publish. No Homebrew workflow dispatch in this docs task.

## Local development (read/test only by default)

Match the current Rust toolchain target and minimum commitments; use native Linux provisioned prerequisites for supported adapters. Review Makefile and upstream DEVELOPMENT.md. Tests should run in a disposable checkout/profile/display, no real provider credential access. Core examples:

~~~sh
cargo fmt --all -- --check
cargo clippy --all-targets --locked -- -D warnings
cargo test --all-targets --locked
make desktop-test
make xfce-test
~~~

Other checked targets: make plugin-test, mint-test, wsl-recipe-test, macos-package-test; make popover-ssr-test uses Vite dependencies and npm installation under windows/popover; make test bundles core and adapter tests. Some features need macOS, Windows or Linux GTK/WebKit/X11 packages; use the actual CI native runners rather than infer cross-platform success. Source-level optional status-pages-test is explicitly live/public-network and ignored in normal cargo test; do not run it without separate approval. Never install a package globally or trigger a real desktop panel change during tests.

For a local binary build only, cargo build --release or make build (builds target/release). Makefile has explicit install targets with DESTDIR/PREFIX for CLI/TUI and desktop integrations; macos-app-dist packages under dist without installing to /Applications, whereas macos-app installs there. These are distinct from CI. A staged packaging check does not authorize a system install. Use an isolated destination and verify adapter compatibility before a separately requested real installation. Preserve existing XFCE panel preferences.

## Secrets management and publishing boundaries

The inherited release workflow references these names in public YAML; existence or authorization of any value is unverified, and no values were read. Do not create, inspect, test or log them for this documentation task.

| Secret identifier | Purpose / observed behavior |
| --- | --- |
| GITHUB_TOKEN (github.token / GH_TOKEN) | Short-lived GitHub token for scoped API/publish jobs. Ordinary CI contents:read; sync proposes PR; GitHub release write only where required. |
| GPG_PRIVATE_KEY, GPG_PASSPHRASE | Optional release signing. When key exists, signing runs and publishes public verification key/signature assets. Private material must remain secret; public key is not the private key. |
| CARGO_REGISTRY_TOKEN | Publish upstream crate; missing token skips. Not authorized on this fork. |
| AUR_SSH_KEY | Upstream AUR source/binary package push; missing key skips. Not authorized. |
| SCOOP_BUCKET_TOKEN | Upstream Scoop bucket publisher, missing token errors; not authorized. |
| APPLE_CERTIFICATE, APPLE_CERTIFICATE_PASSWORD, APPLE_SIGNING_IDENTITY, APPLE_ID, APPLE_PASSWORD, APPLE_TEAM_ID | Homebrew preparation's release-signing environment signing/notarization material; no signing authorization inferred. Temporary keychain/cert cleanup is implemented; do not handle real credentials outside approved workflow. |
| HOMEBREW_TAP_TOKEN | Homebrew validated-cask upstream tap publisher; absent value errors; not authorized. |

User provider tokens and local reports are not CI publisher inputs. No secret values, personal paths or provider usage logs in commits or fixtures. Rotate/revoke compromised secrets and review scope/history, use pinned actions and least privilege; do not assume a secret is present from its name. Never add a PAT to make an inherited external publisher work. Current read-only CI/test evidence does not guarantee security scan results or a notarized/installed app.

## Change control and effective protection

On January 1, 2027, the effective main rules required the GitHub Actions checks **test (ubuntu-latest)**, **test (macos-latest)**, **test (windows-latest)**, **test (rust 1.90, ubuntu-latest)**, **test (rust 1.90, macos-latest)**, **test (rust 1.90, windows-latest)**, **nix (x86_64-linux)**, **nix (aarch64-linux)**, **nix (aarch64-darwin)** with strict up-to-date status policy, branch deletion and non-fast-forward protections. Pull requests and resolved review threads are required; the reported required approval count was zero. Maintainer review remains project policy, not a claim that a human approval is technically enforced.

Review the actual changed files, exact head SHA and current base. Require all applicable checks success on that exact candidate; if base/HEAD changes, rerun. Do not use an older passing run as approval. No missing or skipped required checks, no force-push, no administrative overrides, no scanner suppression. A release-only job expected to skip on PR is not itself a missing gate. Check the resulting main run separately. Rules may evolve; inspect current effective rules before publication.
## Failure and rollback guidance

If changelog or tag verification fails, keep published history and do not edit a released section/tag; inspect actual source version and package metadata. On tray stub failure verify expected Vite dashboard output/dependencies rather than bypassing the guard. If a platform test is absent or skipped because a runner is down, report the missing target; don't use non-native cross-build as proof of native operation. On upstream review conflict, keep fork-specific adapter commits and review full merged source; never force sync branch/main. No release/installer credentials or publication actions are needed to validate this runbook. Do not retry an inherited publish job to fix docs checks.
## Evidence and recovery

Record exact base/head/merged SHA, Actions URL and failing step, redacted diagnostic output, tool version, what environment and fixture was used, and whether a release/install was actually performed. A passing source test does not imply live account/platform behavior or a successful deployment. Keep user data and credential values out of issues, logs, committed examples and artifacts. Do not weaken checks, rewrite tags or overwrite previously published assets to make a run pass. Preserve prior installed files until the new artifact is verified. Escalate a material operational or rights change for its own review.
