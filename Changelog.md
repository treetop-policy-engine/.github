# Changelog

## 2026-12-27

- Document the [REST 0.7.0 release and project review](DEPENDENCIES.md#rest-070-metric-limits).
  The server bounds retained HTTP and action metrics. Update dashboards
  before rollout using the [migration guide](MIGRATION.md#rest-070-metric-limits).
- Record the reviewed commits in the other eight software repositories,
  their dependency order and migration steps. Keep the public profile and catalog aligned.
- Stop retaining checkout credentials while running documentation checks.

## 2026-12-26

- Document [REST 0.6.0 and the project review](DEPENDENCIES.md#rest-060-and-the-project-review).
  Authorization waits for every configured remote source. Proxies must
  forward exactly one upload token.
- Separate the server release from changes available on `main` in the other
  eight repositories. Follow the [migration guide](MIGRATION.md#rest-060-and-the-project-review)
  for policy IDs, client validation, uploads and Action summaries.

## 2026-12-16

- Document the [security updates](DEPENDENCIES.md#december-2026-security-updates),
  exact generator versions, token rotation, optional HTTP testing, rollout order
  and response validation changes across all nine software repositories.
- Record the [nine December releases](DEPENDENCIES.md#december-2026-release-set),
  signed tags, dependency reviews, image digest and toolchain requirements.
- Rebuild and re-sign archives with Bundle CLI 0.5.0 before deploying REST
  0.4.0. Bundle Action v5 selects that CLI.
- Pin setup-node 7.2.0 for documentation checks.

## 2026-11-25

- Publish the nine coordinated releases. The [release catalog](DEPENDENCIES.md)
  lists each signed tag, release commit, pull request, and distribution.
- Rebuild and re-sign policy archives with Bundle CLI 0.4.0 before deploying
  REST 0.3.0. Upgrade workflows to Bundle Action v4 for these archives.
- Record the patched Go toolchains, the CLI source-build minimum, and the
  narrowly scoped Chrono advisory and foldhash license exceptions.

## 2026-10-03

- Publish the completed coordinated release record: REST/Rust client/CLI/Workbench
  0.2.0, Python 0.1.1, Go 0.3.1, and Bundle Action 3.0.0 with Core/Bundle 0.3.0.
- Link verified artifacts, signed release reviews, the immutable REST image and
  source commit, and Action v3. Explain toolchain upgrades and archive rebuilds.
- Record the REST benchmark-tool compatibility holdback and distinguish September
  implementation history from the current published release set.

- Document the published Core/Bundle 0.3.0 release and coordinated REST, Action,
  and frontend updates, with immutable source pins and review links.
- Explain the Utoipa 6 and `Arc<PolicyJson>` Rust migrations, unchanged HTTP JSON,
  and required archive rebuild/signing steps. Keep existing artifact versions and
  Action v2 defaults distinct from main-branch updates.
- Update both project entry points and retain the September dependency history.

## 2026-09-06

- Announce the coordinated breaking release with declared tuple ownership,
  format 2 bundles, strict current consumer contracts, and explicit release order.
- Establish correctness over compatibility as the policy across every early-release
  repository. Add the Go client to the complete project catalog.
- Link the merged implementation PRs and published releases. Record verified
  registry dependencies, immutable REST pins, and the released Bundle Action v2.
- Enforce Markdown and local document/asset links in a minimal read-only CI job.
