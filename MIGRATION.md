# Treetop migration guide

## REST 0.7.0 metric limits

### Roll out the server

1. Remove `client_ip` filters and groupings on `http_requests_total`.
   For a rolling upgrade, combine the old and new rates with
   `sum without (client_ip) (rate(http_requests_total[5m]))`.
   For per-client investigations, use protected logs. Join events by
   request ID. The request start event omits the path, and completion
   records the route template or `unmatched`.
2. Include `method="OTHER"` and `action="__other__"` in totals and alerts.
   Each process retains the first 256 distinct Cedar action UIDs that
   fit within 256 UTF-8 bytes each, including representation quotes.
   Oversized and additional UIDs share the overflow series until restart.
   Individual names cannot be recovered from that aggregate. Keep a small,
   stable action vocabulary and restrict requests at the ingress.
3. For Rust integrations, remove the IP argument from `HttpMetrics::observe`
   and supply a registered route template or `unmatched`. The REST decision
   format and client-IP admission controls are unchanged.
4. Deploy [REST 0.7.0](DEPENDENCIES.md#rest-070-metric-limits).
   Keep compatible archives. If upgrading from before 0.6.0, also follow
   the [readiness and upload changes](#rest-060-and-the-project-review).
   Check readiness, expected Allow and Deny responses, and aggregate
   request rates as each instance joins the fleet.

### Adopt the reviewed source changes

These changes are available at the [pinned commits](DEPENDENCIES.md#rest-070-metric-limits).
They have separate release schedules.

- **Core and Bundle**. Check the receiver and every argument of multi-range
  `isInRange` conditions. Split local cross-store rules. Use global placement
  only for rules intended to run in every store. Keep module roots disjoint,
  declare applicable imports and remove store annotations that conflict
  with the manifest. Rebuild affected bundles and re-sign them.
- **Bundle Action**. Custom wrappers must finish stdout with a complete JSON
  result on its own line. Send subsequent progress to stderr. Fix errors and
  denied warnings before using build outputs. Read `diagnostics-json` for
  failure details.
- **Rust, Go and Python SDKs**. Send only `result` on success or only a string
  `error` on failure. Omit the opposite key, even when null. Correct mocks,
  proxies and fixtures. Handle Python `ValueError` on invalid direct model
  construction. Refuse access on any failed or malformed result.
- **CLI**. Split matrices into at most 1,024 checks or the server limit,
  whichever is lower. Use one group list per principal, one argument per
  resource key and nonempty alternatives. Use the returned IDs verbatim.
  Parse JSON stdout without a preview and collect timing on stderr. Rust
  callers of `expand_matrix` must now handle a `Result`.
- **Workbench**. Recreate invalid profiles with root-relative paths or
  HTTP(S) URLs without credentials, query or fragment. Supply only `name`,
  `url` and optional `id` per profile. Keep tokens separate and on one
  line. Rotate previously embedded credentials, then rebuild or restart.

## REST 0.6.0 and the project review

### Deploy the server fix

1. Configure clients and gateways to refuse access on HTTP 503. Wait for
   `/readyz` to return 200 before sending authorization traffic. A live
   process can still be waiting for policy, label, schema or bundle data.
   Handle `ServiceError::SourcesNotReady` in exhaustive Rust matches.
2. Send exactly one `X-Upload-Token` on each upload. If a proxy sets it,
   replace any incoming copies. Duplicate values return HTTP 403. Serve a
   complete HTTP 200 archive to unconditional bundle requests.
3. Deploy [REST 0.6.0](DEPENDENCIES.md#rest-060-and-the-project-review).
   Keep existing REST 0.5.0 archives built with Bundle CLI 0.6.0, Core 0.5.0
   and Cedar 4.15.0. For earlier generator versions, rebuild from source and
   re-sign. No format or decision JSON changes are required.
4. Confirm `/readyz` and test both an expected Allow and an expected Deny.
   Before all configured sources load, both detail levels return 503 with
   `sources_not_ready` and no decisions. Later refresh failures preserve
   the last valid state. Monitor refresh errors separately from readiness.

### Prepare for the changes on main

These changes are available from the [reviewed commits](DEPENDENCIES.md#rest-060-and-the-project-review)
in the other eight projects. The server release retains its published dependencies.

- Give each policy a unique, nonblank `@id`. Core falls back to a Cedar ID
  for blank annotations. Generated IDs can change when policies move.
  Bundle now rejects such IDs in sources and archives. Rebuild and re-sign
  any changed archive. Correct blank IDs before adopting stricter clients.
- For the Rust and Go SDKs and CLI, use printable ASCII upload tokens
  without surrounding whitespace. Remove file terminators. In Python, omit
  the token or pass `None` to send no upload credential.
- Supply nonblank policy and schema hashes, brief Allow IDs and detailed
  permit Cedar IDs in servers and fixtures for Go and Python. Brief Deny
  IDs must be empty. Treat failed response validation as a refusal.
- Use a nonempty user ID other than `.` and `..` for Python and Workbench
  policy lookups. Use the dedicated full download operation for all policies.
- Bundle Action escapes markup in summaries and bounds each output stream
  at 16 MiB. Read `diagnostics-json` for the original structured text.

## December 2026 security updates

1. Upgrade the CLI to 0.3.2. Treat correlation IDs as opaque UUIDs. Check log access
   and remove sensitive entries from the saved history file shown by `show` with the REPL closed.
   Rotate exposed upload tokens. For REST-generated upload tokens, restart each affected
   instance and protect the startup logs that deliver the replacement token.
2. Use Python SDK 0.2.0 with an absolute HTTP(S) URL without credentials, query or fragment.
   Use a printable ASCII token without leading or trailing whitespace.
   Use HTTPS outside localhost and loopback. For isolated plaintext tests only, explicitly
   set `danger_allow_insecure_uploads=True`. Rotate tokens sent over untrusted HTTP.
3. Pin Core 0.5.0 for embedded evaluation. Review optional data in Cedar conditions.
   Supply required attributes and handle missing values explicitly with `has`.
   A policy error now prevents an allow. Never authorize a failed evaluation.
4. Rebuild format 2 sources with Bundle CLI 0.6.0 or Bundle Action v6 and re-sign the new archives.
   Do not edit signed metadata. Use single-line binary directories. The Action omits
   its download token, `GH_TOKEN` and `GITHUB_TOKEN` when starting the CLI or archive
   extractor. Run authenticated setup outside custom executables.
5. Deploy REST 0.5.0 with the new archives. Retain old archives for rollback.
   Return HTTP 200 with complete content within 60 seconds or HTTP 304 for unchanged
   conditional requests. Serve independent policy, label
   and schema files as UTF-8 within `TREETOP_MAX_REQUEST_SIZE` (10 MiB by default).
   Increasing it also permits larger incoming requests. Consult configuration for full
   source URLs and rotate credentials exposed through old metadata or logs.
6. Require a successful item and an Allow decision in both brief and detailed responses.
   HTTP 200 alone does not establish permission. The JSON shape is unchanged.

### HTTP testing

Use HTTPS for production credentials. Local HTTP remains available for
localhost and loopback IP addresses. For isolated tests with a non-loopback
server, explicitly opt in and use disposable credentials. The following
settings do not encrypt traffic.

| Client | Explicit test setting |
| --- | --- |
| CLI | `--danger-allow-insecure-uploads` |
| Python SDK | `danger_allow_insecure_uploads=True` |
| Rust SDK | `.danger_allow_insecure_uploads(true)` |
| Go SDK | `DangerouslyAllowInsecureUploads` for uploads and `DangerouslyAllowInsecureAccessToken` for access tokens |

Workbench requires HTTPS for authenticated non-loopback requests.

### Changes on main pending release

- Rust SDK and Workbench require nonblank version hashes, load timestamps and
  permit identifiers. Update fixtures and custom server responses.
- Use a Go SDK base URL with a hostname and return valid UTF-8 JSON.
  Rebuild with Go 1.26.12 or later on the 1.26 line, or 1.27.5 or later.
- Point Workbench profiles at the final endpoint. Authenticated requests
  reject redirects. Error details retain only numeric source locations.

## September 2026 declared label targets

Released 2026-09-06 after coordinated review and verification. This document is
the organization announcement, breaking migration guide, and upgrade order.

Early Treetop releases prioritize correctness over compatibility across every
repository. Breaking changes must be intentional, tested, announced, and supplied
with concrete migration steps. Remove obsolete aliases and defaults instead of
preserving ambiguous behavior behind compatibility layers.

## One owner per declared tuple

Label ownership is `(fully qualified Cedar resource type, attribute name)`.
`App::Host.labels` and `Other::Host.labels` are independent. Two rules cannot own
`App::Host.labels`; combine their patterns under one declaration or rename an
output. A root type such as `Host` is exact, not a wildcard or an alias for every
namespaced Host.

```json
{
  "target": {"resource_type": "App::Host", "attribute": "labels"},
  "field": "name",
  "patterns": [{"name": "prod", "regex": "^prod"}]
}
```

Replace old `kind` and `output` fields with this target. Labelers declare a
validated `LabelTarget` and implement read-only `derive`; `applies_to` and `output`
are removed. Receiver-style `LabelerApply::apply` owns mutation. Core freezes
ownership at registration, rejects duplicate tuples and reserved `id`, matches
exact resource types, and clears every owned attribute on that type before any
rule derives its output. Repeated applications replace or remove owned values.

Scoping includes sanitation. An `App::Host` owner does not clear attributes on
`Other::Host`. Policies must constrain the actual resource type before trusting a
derived attribute. Bundle delegates runtime application to Core; clients and the
workbench consume the server contract and do not implement policy evaluation.

## Required consumer updates

| Repository | Release | Review | Required update |
| --- | --- | --- | --- |
| Core | [0.1.0](https://crates.io/crates/treetop-core/0.1.0) | [PR #60](https://github.com/treetop-policy-engine/treetop-core/pull/60) | Implement `target` and `derive`, use validated targets, remove deprecated listing aliases |
| Bundle | [0.1.0](https://github.com/treetop-policy-engine/treetop-bundle/releases/tag/v0.1.0) | [PR #10](https://github.com/treetop-policy-engine/treetop-bundle/pull/10) | Declare targets, adopt format 2, rebuild and re-sign archives |
| REST | [0.1.0](https://github.com/treetop-policy-engine/treetop-rest/releases/tag/v0.1.0) | [PR #73](https://github.com/treetop-policy-engine/treetop-rest/pull/73) | Deploy new configurations and archives; adopt current endpoints and metadata |
| Rust SDK | [0.1.0](https://crates.io/crates/treetop-client/0.1.0) | [PR #15](https://github.com/treetop-policy-engine/treetop-client/pull/15) | Remove deprecated constructors/health alias; use required metadata and separate schema revisions |
| CLI | [0.1.0](https://github.com/treetop-policy-engine/treetop-cli/releases/tag/v0.1.0) | [PR #9](https://github.com/treetop-policy-engine/treetop-cli/pull/9) | Upgrade the SDK/server pair and remove legacy response assumptions |
| Python | [0.1.0](https://pypi.org/project/treetop-client/0.1.0/) | [PR #13](https://github.com/treetop-policy-engine/treetop-client-python/pull/13) | Use uniform batch methods, canonical decisions, required metadata, and complete response correspondence |
| Go | [0.3.0](https://pkg.go.dev/github.com/treetop-policy-engine/treetop-client-go@v0.3.0) | [PR #4](https://github.com/treetop-policy-engine/treetop-client-go/pull/4) | Use current metadata, `Live`/`Ready`, and distinct schema revision types |
| Frontend | [0.1.0](https://github.com/treetop-policy-engine/treetop-frontend/releases/tag/v0.1.0) | [PR #4](https://github.com/treetop-policy-engine/treetop-frontend/pull/4) | Use exact target fields and strict generated/current responses; rebuild demos |
| Bundle Action | [2.0.0 / v2](https://github.com/treetop-policy-engine/treetop-bundle-action/releases/tag/v2.0.0) | [PR #8](https://github.com/treetop-policy-engine/treetop-bundle-action/pull/8) | Require CLI 0.1.0, format 2, and exact checksum asset names |
| Organization | Documentation | This announcement | Adopt the shared early-release correctness policy and rollout guidance |

Bundle and module manifests now require `format_version = 2`. Old manifests,
archives, signatures over old archives, and old label syntax are not migrated
implicitly. Update sources, rebuild, review diagnostics, and re-sign new bytes.
Failed reloads leave the previous complete authorization generation active.

Use `/livez`, `/readyz`, and `/openapi.json`; the legacy health and OpenAPI aliases
are removed. Policy versions require `hash`, `loaded_at`, nullable `label_set`, and
unsigned 64-bit `generation`. Generation is local to an engine instance. Schema
revisions are separate hash/timestamp objects. Status includes schema metadata,
request limits, and context capabilities. An explicit zero limit never means
unlimited. JavaScript rejects integers it cannot represent exactly.

Use authorization evaluation as the source of truth. Candidate policy listings
do not execute Cedar conditions and can include forbids; they are never proof of
permission. Clients reject inconsistent batch counts, positions, IDs, versions,
and decision details. Parsing errors must never become allow decisions.

## Upgrade and release order

Every consumer uses published prerequisites. Bundle requires Core 0.1.0 from
crates.io; REST requires Core and Bundle 0.1.0; CLI requires Rust SDK 0.1.0.
Temporary Cargo Git patches are removed, with registry checksums in the application
and fuzz lockfiles. Rust SDK, Python, Go, and CLI integration checks pin the REST
release image by digest; the frontend pins its exact released source commit.
Action v2 checks both the released Bundle source and the actual published CLI
assets on every native platform.

Upgrade in this order:

1. Core 0.1.0 for embedded Rust applications and custom labeler implementations.
2. Bundle 0.1.0 and its `treetop-bundle` validation CLI, updated format 2 sources,
   and rebuilt/re-signed archives.
3. REST 0.1.0 with the new configuration and archive contract.
4. Rust SDK/Python 0.1.0 and Go 0.3.0 against the released REST contract.
5. `treetop-cli`/Workbench 0.1.0 and Bundle Action v2 after their prerequisites are
   available.

The coordinated PRs are squash-merged in dependency order. Release tags point to
verified main commits; package archives and runtime artifacts are checked before
downstream publication. Future releases must preserve substantive migration notes,
keep immutable tags fixed, and pass performance/security checks.

## Performance considerations

Declared Cedar types are parsed and validated during construction/reload, not
on each evaluation. Core's new cold target parsing cost is reported separately
from registration and evaluation; benchmark boundaries must stay explicit.
Go's required-field validation currently adds about 4–5% to local response-parse
medians while retaining allocation counts. Python reports no CodSpeed regressions,
but earlier comparisons included an environment warning, so the reported
improvement is not treated as a controlled performance measurement. Each implementation PR
contains its verification evidence and limitations.
