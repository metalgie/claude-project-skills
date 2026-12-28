# Foundations by stack

The order is the same for every stack (SKILL.md, Phase 3). This file gives the standard tool for
each step per stack, and the commands. Prefer the first-listed tool; the alternative is there for
when the user already knows it. Pin versions. Commit after each step.

## Common to every stack

| Step | Tool | Command or file |
|---|---|---|
| Repo | git, GitHub | `git init -b main`, `gh repo create <name> --private --source . --push` |
| Branch protection | GitHub | `gh api -X PUT repos/{owner}/{repo}/branches/main/protection -f required_status_checks...` or the web UI; PRs only, CI required, no force push |
| Ignore file | gitignore.io / GitHub templates | `curl -sL https://www.toptal.com/developers/gitignore/api/<stacks>` or `gh api /gitignore/templates/<Name> -q .source` |
| Editor config | `.editorconfig` | UTF-8, LF, final newline, 2 or 4 spaces per stack |
| Line endings | `.gitattributes` | `* text=auto eol=lf` (scripts and shell files must stay LF) |
| Dependency updates | Dependabot | `.github/dependabot.yml`, weekly, grouped |
| Secrets | `.env.example` + ignored `.env`; never a key in git | README line on where keys come from |
| CI | GitHub Actions | `.github/workflows/ci.yml`: checkout, toolchain, cache, format, lint, test; on `pull_request` and `push` to `main` |
| Self-hosted CI | Actions runner on the user's own machine when minutes matter | `gh api repos/{owner}/{repo}/actions/runners/registration-token`, then the runner's `config` script; label the job `runs-on: [self-hosted, <os>]` |
| Release | per stack below; tags `vX.Y.Z`; a CHANGELOG generated from commits | Conventional Commits (`feat:`, `fix:`, `docs:` ...) so the tool can read them |
| Commit sign-off | DCO | `git commit -s`; a `dco` check in CI if contributors are expected |

## Rust (service, CLI, library)

| Step | Tool | Notes |
|---|---|---|
| Toolchain | `rust-toolchain.toml` | `channel = "stable"` pinned to a version; `components = ["rustfmt", "clippy"]` |
| Workspace | Cargo workspace from day one | `[workspace] members = ["crates/*"]`; `resolver = "2"`; shared `[workspace.dependencies]` and `[workspace.lints]` |
| Crates | start with few: `core` (types, no IO), `app` (the binary); split only when a boundary hurts | one crate per deployable binary at most |
| Format | rustfmt | `cargo fmt --check` in CI |
| Lint | clippy | `cargo clippy --workspace --all-targets -- -D warnings`; add `[workspace.lints.clippy]` for `unwrap_used`, `expect_used` in library code |
| Tests | cargo-nextest | `cargo nextest run --workspace`; `cargo test --doc` beside it (nextest skips doc-tests) |
| Dependencies | cargo-deny | `deny.toml`: advisories, licences, bans, sources; `cargo deny check` in CI |
| Unsafe | `#![forbid(unsafe_code)]` in library crates | lift per crate only with an ADR |
| Database | sqlx with compile-time checked queries, `.sqlx` cache committed | never string-built SQL |
| Processes | `tokio::process::Command` with `args([...])` | never a shell string |
| Paths from users | a wrapper that canonicalises and checks the root | never a raw user path |
| Release | release-plz or cargo-dist | tags, CHANGELOG, binaries per OS; code-sign where the OS wants it |
| Web frontend beside it | see Website; embed with `rust-embed` in release builds, proxy in dev |

## iPhone, iPad, Mac (Swift)

| Step | Tool | Notes |
|---|---|---|
| Project | Xcode project generated from a file: XcodeGen (`project.yml`) or Tuist | the `.xcodeproj` is generated and ignored, so merges never fight over it |
| Toolchain | `.xcode-version` (xcodes) | pin the Xcode version the CI uses |
| Language | Swift 6, SwiftUI; strict concurrency on | `SWIFT_STRICT_CONCURRENCY = complete` |
| Packages | Swift Package Manager; `Package.resolved` committed | no CocoaPods for a new project |
| Format | swift-format or SwiftFormat | one `.swiftformat` or `.swift-format` file; run in CI |
| Lint | SwiftLint | `.swiftlint.yml`; CI fails on warnings |
| Tests | XCTest / Swift Testing; UI tests for the one main flow | `xcodebuild test -scheme <App> -destination 'platform=iOS Simulator,name=iPhone 16'` |
| CI | GitHub Actions `macos-latest`, or a self-hosted Mac | cache SPM; build + test on PR |
| Signing | Fastlane match, or Xcode cloud signing; secrets in GitHub Actions secrets | never a certificate in git |
| Release | Fastlane (`beta` lane to TestFlight, `release` lane to App Store) | version in one place (`MARKETING_VERSION`), bumped by the lane |
| Privacy | `PrivacyInfo.xcprivacy` from day one | app review asks for it |

## Android (Kotlin)

| Step | Tool | Notes |
|---|---|---|
| Project | Gradle with Kotlin DSL, version catalog (`gradle/libs.versions.toml`) | Android Studio's "Empty Activity (Compose)" template is a fine start |
| Toolchain | `.java-version` (or `.sdkmanrc`), Gradle wrapper committed | `./gradlew` always, never a local gradle |
| Language | Kotlin, Jetpack Compose, Material 3 | one `app` module; add `core` and `feature:*` modules when the app grows |
| Format | ktlint (or ktfmt) | Gradle plugin; `./gradlew ktlintCheck` in CI |
| Lint | detekt + Android Lint | `detekt.yml`; `./gradlew detekt lint`; CI fails on warnings |
| Tests | JUnit 5 + Turbine for flows; Compose UI tests; one instrumented test on an emulator for the main flow | `./gradlew test`; `connectedCheck` nightly or on a self-hosted box |
| CI | GitHub Actions `ubuntu-latest` with the Android SDK action; cache Gradle | build + unit tests on PR |
| Signing | upload key in GitHub secrets, decoded in the release job | never a keystore in git |
| Release | Fastlane supply or Gradle Play Publisher; internal testing track first | `versionCode` bumped by the release job |
| Baseline | `baseline-prof.txt` later; R8 on for release from day one so shrinking problems surface early | |

## Website or web app (TypeScript)

| Step | Tool | Notes |
|---|---|---|
| Runtime | Node LTS pinned in `.nvmrc`; pnpm (`packageManager` field) | `corepack enable` |
| Framework | static site: Astro; app with a backend: Next.js or SvelteKit; a UI for an existing API: Vite + React | pick by the spec's "where it runs" |
| Language | TypeScript `strict: true`, `noUncheckedIndexedAccess: true` | no `any` without a comment |
| Format | Prettier | `.prettierrc`; `prettier --check .` in CI; never `--write` on files you did not touch |
| Lint | ESLint flat config with `typescript-eslint`, `eslint-plugin-react-hooks` where React; `no-restricted-syntax` to ban `dangerouslySetInnerHTML` | `eslint .` with 0 warnings in CI |
| Styling | Tailwind v4 with design tokens in CSS variables, or CSS Modules | no hard-coded colours outside the token file; a lint for it if the team grows |
| Tests | Vitest (unit, components with Testing Library); Playwright (one end-to-end test of the main flow) | `vitest run` (never watch mode in CI); `playwright test` |
| Types check | `tsc --noEmit` as its own CI step | |
| Dependencies | `pnpm audit --audit-level high` in CI; Dependabot weekly | lockfile committed, `--frozen-lockfile` in CI |
| Deploy | Vercel or Cloudflare Pages for static/serverless; a container for a server; preview deploy per PR | environment variables in the host, `.env.example` in git |
| Accessibility | eslint-plugin-jsx-a11y; axe in the Playwright test | |

## Python (if asked)

uv for environments and locking; `ruff` for format and lint; `pytest`; `mypy --strict` or
pyright; `pyproject.toml` only; `pip-audit`.

## What "proven" means for each step

- Format: run it, see "0 files changed".
- Lint: introduce one deliberate error, see it fail, remove it, see it pass.
- Tests: one passing test and one deliberately failing test; see the failure; delete it.
- CI: one red run on purpose, then green. Screenshot or `gh run view` output kept in the PR.
- Branch protection: try `git push origin main` directly; see it refused.
- Dependabot: `gh api repos/{owner}/{repo}/dependabot/...` or the Insights page shows it enabled.
