# Changelog

All notable changes to `ios-swift-rules` are documented here.

Format: **Breaking** changes require code changes in consumer repos before
or alongside the version bump. **Additive** changes are safe to adopt
incrementally.

---

## v0.1.0

### Summary

Initial release. 21 `.mdc` modules covering process, structure, data &
platform integration, UI, and cross-cutting concerns for native iOS/SwiftUI
apps, benchmarked against `python-services-rules`, `nextjs-bff-rules`, and
`terraform-infra-rules` for shape, and against current (2026) Apple/Swift
ecosystem guidance for content.

### Design decisions

- **Apple-first sourcing.** Every module names Apple's own official guidance
  as the primary source where one exists; third-party libraries/configs are
  the enforcement or production-composition layer on top, not competing
  guidance.
- **Third-party SDKs over hand-rolled wrappers** where the ecosystem has a
  proven, actively maintained answer: Alamofire for the API client's
  auth/retry/logging composition, Sentry for crash reporting, PostHog for
  product analytics + feature flags — mirroring how `python-fastapi-foundation`
  leans on SQLAlchemy/`injector`/OpenTelemetry instead of hand-rolled
  equivalents.
- **Release engineering excluded on purpose.** Code signing, provisioning
  profiles, TestFlight, App Store submission are build-pipeline concerns,
  not coding rules — enforced by `scripts/check_mdc_boundary.sh`.
- **watchOS/visionOS excluded as a platform-scope boundary**, not an ADR-gated
  deferral — a different platform target needs its own rules pairing, same
  as Android Kotlin.
- **StoreKit/IAP, Widgets/Live Activities/App Clips, and Share/Notification
  extensions are ADR-gated**, not day-0 defaults — each is a genuine
  product-specific decision with real trade-offs, mirroring how
  `terraform-infra-rules` gates flavor/topology changes through
  `infra-adr.mdc` rather than hard-coding one answer for every consumer.
- **Product analytics is a day-0 module, not an ADR-gated afterthought** —
  it fails the "is this near-universal" test the same way logging and crash
  reporting do; the only genuinely open question is vendor, not whether.

### Modules

Process: `code-guidelines-index`, `spec-driven-development`,
`testing-verify-flows`, `ios-adr`.

Structure: `project-structure-spm`, `architecture-swiftui-state`,
`dependency-injection`.

Data & platform integration: `concurrency-swift6`, `networking-api-client`,
`persistence`, `app-lifecycle-background`, `navigation-deep-linking`,
`push-notifications`.

UI: `swiftui-composition`, `design-tokens-accessibility`.

Cross-cutting: `swift-api-design`, `logging-observability`,
`no-hardcoded-strings`, `security-baseline-mobile`, `privacy-permissions`,
`product-analytics`.

### Migration guide

- N/A — initial release.
