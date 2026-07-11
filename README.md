# ios-swift-rules

**Open constitution for native iOS apps** — shared Cursor agent rules (`.mdc`)
for Swift/SwiftUI apps: project structure, architecture, concurrency,
networking, persistence, platform integration, and spec-driven delivery.

Rules describe **how to code**. They do **not** contain product requirements,
screen catalogs, or environment-specific URLs — those live in each consumer
repo under `docs/specification/`. They also do **not** contain release
engineering (code signing, provisioning profiles, TestFlight, App Store
submission) — that is a build-pipeline concern owned by the consumer's
`fastlane/` lanes and CI config, never by an agent.

| | |
|---|---|
| **License** | [MIT](LICENSE) |
| **Version** | see [`VERSION`](VERSION) (currently **0.1.0**) · [CHANGELOG](CHANGELOG.md) |
| **Mount path** | `.cursor/rules/` (git submodule) |
| **Scaffold** | `ios-swift-foundation` — optional Tuist + cookiecutter chassis |

---

## Sourcing principle

Every module cites **Apple's own official guidance as the primary source**
wherever one exists (Swift API Design Guidelines, WWDC sessions, Swift
Evolution proposals, HIG). Third-party libraries and configs — Alamofire,
`swift-dependencies`, Sentry, PostHog, the Airbnb SwiftLint/SwiftFormat
config — are cited only as the **production-composition or enforcement
layer on top**, never as competing guidance. Where Apple genuinely has no
opinion (e.g. product analytics), the module says so explicitly instead of
inventing an "Apple-first" source that doesn't exist.

## Layout

This repository root **is** the contents of a consumer's `.cursor/rules/`
directory:

```text
ios-swift-rules/
  VERSION
  README.md
  CHANGELOG.md
  code-guidelines-index.mdc     ← module index (start here)
  spec-driven-development.mdc
  testing-verify-flows.mdc
  ios-adr.mdc
  project-structure-spm.mdc
  architecture-swiftui-state.mdc
  dependency-injection.mdc
  concurrency-swift6.mdc
  networking-api-client.mdc
  persistence.mdc
  app-lifecycle-background.mdc
  navigation-deep-linking.mdc
  push-notifications.mdc
  swiftui-composition.mdc
  design-tokens-accessibility.mdc
  swift-api-design.mdc
  logging-observability.mdc
  no-hardcoded-strings.mdc
  security-baseline-mobile.mdc
  privacy-permissions.mdc
  product-analytics.mdc
  …
```

Full module table: [`code-guidelines-index.mdc`](code-guidelines-index.mdc).

---

## Adoption

From the **consumer app repo root**:

```bash
rm -rf .cursor/rules

git submodule add https://github.com/<org>/ios-swift-rules.git .cursor/rules
cd .cursor/rules && git checkout v0.1.0 && cd ../..

git add .gitmodules .cursor/rules
git commit -m "Add iOS Cursor rules at .cursor/rules (v0.1.0)"
```

Cursor loads **`.cursor/rules/*.mdc`** automatically — no copy step.

Greenfield apps may start from `ios-swift-foundation` in your org
(Tuist + cookiecutter chassis), then add the rules submodule as above.

---

## Explicitly out of scope

| Area | Why it stays out |
|---|---|
| Release signing, TestFlight, App Store submission | Build-pipeline concern — lives in the foundation's `fastlane/` + CI config, not an `.mdc` |
| StoreKit / IAP, Widgets & Live Activities, App Clips, Share/Notification extensions | Product-specific, ADR-gated additions — see `ios-adr.mdc`. Adding them by default would force every consumer to carry conventions most apps never use |
| watchOS / visionOS companion apps | Different platform target entirely (WatchKit/watchOS SwiftUI, RealityKit/visionOS) — not an ADR inside this constitution, would need its own rules pairing, same boundary that keeps Android Kotlin separate |

---

## Tooling expected by the rules

`swift-api-design.mdc` and `testing-verify-flows.mdc` define the required
quality gates: **SwiftLint** + **SwiftFormat** (Airbnb config), **Swift
Testing**, **XCUITest**, and a Tuist/`xcodebuild` command contract
(`build`, `test`, `lint`). Exact config files live in the consumer repo or
the `ios-swift-foundation` scaffold — not in this constitution.

---

## Bump rules version

```bash
cd .cursor/rules
git fetch --tags
git checkout v0.1.0    # target version
cd ../..
git add .cursor/rules
git commit -m "Bump iOS rules to v0.1.0"
```

Read [CHANGELOG](CHANGELOG.md) before every bump. **Breaking** releases
require consumer code changes before or alongside the submodule pointer
update.

---

## Governance

| Principle | Detail |
|-----------|--------|
| **Ownership** | Platform / architecture team owns this repo |
| **Consumers** | Pin a release tag — never fork or edit rules in product repos |
| **Changes** | Propose via PR here; consumers update the submodule pointer only |
| **Product truth** | Requirements, ADRs, as-built → `docs/specification/` per app |
| **Do not** | `gitignore` `.cursor/rules` in consumers — breaks the pinned submodule |

---

## What stays in each app repo

| Path | Purpose |
|------|---------|
| `docs/specification/product/` | Requirements, capabilities, features |
| `docs/specification/adr/` | Architecture decision records |
| `docs/specification/as-built/` | What is live today |
| `README.md`, `Tests/README.md` | Setup, environment, verify commands |

---

## Release process (maintainers)

1. Branch `rules/<short-description>` — edit `*.mdc` at repo root; peer review required
2. Bump **`VERSION`** (semver) and **`CHANGELOG.md`**
3. Update version in this README header
4. PR → `develop` → `main`; tag and push:

```bash
git tag v0.1.0
git push origin v0.1.0
```

---

## Related repositories

| Repo | Role |
|------|------|
| `ios-swift-foundation` | Tuist + cookiecutter scaffold for new iOS apps |
| `python-services-rules` | Constitution for backend APIs an iOS app might call |
| `nextjs-bff-rules` | Constitution for BFF portals in the same lab |

---

## License

MIT — see [LICENSE](LICENSE).
