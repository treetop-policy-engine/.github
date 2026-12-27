# Coordinated releases

## REST 0.7.0 metric limits

The [migration guide](MIGRATION.md#rest-070-metric-limits) covers dashboards,
rollout and stricter inputs. Only REST has a new release in this review.
The remaining rows identify changes without a new versioned release.
The CLI also publishes a rolling `main-latest` build after successful main
checks. Pin the commit for a reproducible source build.

| Project | Availability | Review | Commit | What changed |
| --- | --- | --- | --- | --- |
| REST | [0.7.0](https://github.com/treetop-policy-engine/treetop-rest/releases/tag/v0.7.0) | [#135](https://github.com/treetop-policy-engine/treetop-rest/pull/135), [#136](https://github.com/treetop-policy-engine/treetop-rest/pull/136) | [`c21f48937198`](https://github.com/treetop-policy-engine/treetop-rest/commit/c21f489371980b5b2d4d56c44dbfc538e9fb8237) | Bound request metrics and restrict sensitive log fields |
| Core | main only | [#103](https://github.com/treetop-policy-engine/treetop-core/pull/103), [#104](https://github.com/treetop-policy-engine/treetop-core/pull/104) | [`0e1fd00ba1ff`](https://github.com/treetop-policy-engine/treetop-core/commit/0e1fd00ba1ffe198bd2bcb5617cc8554dd0a32ce) | Check multi-range operands and speed up policy listing and loading |
| Bundle | main only | [#18](https://github.com/treetop-policy-engine/treetop-bundle/pull/18), [#19](https://github.com/treetop-policy-engine/treetop-bundle/pull/19) | [`d7a9aea04294`](https://github.com/treetop-policy-engine/treetop-bundle/commit/d7a9aea04294a4d70acd5e24c6927150ddbb9086) | Check namespace ownership, imports and store placement in sources and archives |
| Bundle Action | main only | [#25](https://github.com/treetop-policy-engine/treetop-bundle-action/pull/25) | [`f85c7599adff`](https://github.com/treetop-policy-engine/treetop-bundle-action/commit/f85c7599adff1c7e77368226ebb3d5b281b77d33) | Require a final CLI result and withhold invalid outputs |
| Rust SDK | main only | [#29](https://github.com/treetop-policy-engine/treetop-client/pull/29) | [`f3a295386d81`](https://github.com/treetop-policy-engine/treetop-client/commit/f3a295386d810666ddf8f654245c4b792b75e3da) | Validate each outcome during decoding without buffering the flattened item |
| Go SDK | main only | [#14](https://github.com/treetop-policy-engine/treetop-client-go/pull/14) | [`425143063539`](https://github.com/treetop-policy-engine/treetop-client-go/commit/425143063539927d1757ff522f78b686cd8e66ef) | Reject null and duplicate outcomes and avoid decoding items twice |
| Python SDK | main only | [#32](https://github.com/treetop-policy-engine/treetop-client-python/pull/32) | [`bfe90c459845`](https://github.com/treetop-policy-engine/treetop-client-python/commit/bfe90c459845f5945ed3274c1e657f16a6cee564) | Reject contradictory results and check counts before constructing decisions |
| CLI | main only | [#30](https://github.com/treetop-policy-engine/treetop-cli/pull/30) | [`e4d5ce7048fc`](https://github.com/treetop-policy-engine/treetop-cli/commit/e4d5ce7048fccc6968a47d129b4948446a2c51c6) | Bound matrix expansion and separate timing from JSON output |
| Workbench | main only | [#14](https://github.com/treetop-policy-engine/treetop-frontend/pull/14) | [`3f038730754b`](https://github.com/treetop-policy-engine/treetop-frontend/commit/3f038730754bb87880b5b049531c88a3ee62868d) | Keep credentials out of public profiles and batch diagnostics |

REST 0.7.0 ships Linux x86-64 and ARM64 musl archives and a Linux AMD64
container. Pin the verified image by digest.

```text
ghcr.io/treetop-policy-engine/treetop-rest@sha256:50ab6c8ec738d564b259394fb2eeb10416dc2b6b00dc1f822ea809e8da61052e
```

The Go, Python and Rust SDK suites passed against that image on loopback.
These runs used the reviewed SDK sources and adjusted server version
expectations in isolated test copies or environment variables. The SDK
repositories keep their own CI pins.

### Measured performance

- On the REST CI fixtures, tracing middleware used 7.38% fewer instructions.
  Authorization with metrics for 128 items used 0.07% more. Neither result
  predicts end-to-end latency on a particular deployment.
- Bundle's stricter validation initially cost 7.37% more instructions.
  Reading both annotations in one pass then reduced the validation count
  by 12.36% from that intermediate result. It finished below the original
  baseline with all placement checks enabled.
- In a local Core Criterion run, listing 10,000 policies with no matches
  went from 621 to 241 microseconds with default features. The same listing
  with observability went from 652 to 242 microseconds. These figures
  measure candidate listing, which does not authorize a request.

### Dependency order for the remaining changes

1. Release Core before updating Bundle. Bundle still pins Core 0.5.0, which
   can miss cross-store references to explicitly imported modules inside
   multi-range conditions. Keep ordinary modules independent.
2. Update and release Bundle before changing the Bundle Action CLI pin or
   upgrading REST. REST 0.7.0 uses Core 0.5.0, Bundle 0.6.0 and Cedar 4.15.0.
   Its release does not include either project’s new source checks.
3. Release the Rust SDK before updating the CLI from SDK 0.2.2.
   Go, Python and Workbench can be updated independently.

## REST 0.6.0 and the project review

The [migration guide](MIGRATION.md#rest-060-and-the-project-review) covers the
startup fix, upgrade order and breaking changes. Only REST has a new release.
The remaining rows point to reviewed source commits on `main`.

| Project | Availability | Review | Commit | What changed |
| --- | --- | --- | --- | --- |
| REST | [0.6.0](https://github.com/treetop-policy-engine/treetop-rest/releases/tag/v0.6.0) | [#133](https://github.com/treetop-policy-engine/treetop-rest/pull/133), [#134](https://github.com/treetop-policy-engine/treetop-rest/pull/134) | [`475064072650`](https://github.com/treetop-policy-engine/treetop-rest/commit/47506407265088168ccdf71fb44ca85245c2545e) | Wait for all configured sources, reject duplicate upload tokens and treat unsolicited bundle 304s as refresh failures |
| Core | main only | [#102](https://github.com/treetop-policy-engine/treetop-core/pull/102) | [`85810a163e19`](https://github.com/treetop-policy-engine/treetop-core/commit/85810a163e1930cf6c44d036d37d9cbe883ba5c3) | Use a Cedar ID when the annotation is blank |
| Bundle | main only | [#17](https://github.com/treetop-policy-engine/treetop-bundle/pull/17) | [`ce41b1b6ab2a`](https://github.com/treetop-policy-engine/treetop-bundle/commit/ce41b1b6ab2a3f8dc73419e1754068c3d8b564b2) | Require nonblank policy IDs in sources and archives |
| Bundle Action | main only | [#24](https://github.com/treetop-policy-engine/treetop-bundle-action/pull/24) | [`0666992dc08d`](https://github.com/treetop-policy-engine/treetop-bundle-action/commit/0666992dc08d04fbd42753730c2c6638ae23d483) | Bound CLI output buffering and escape job summaries |
| Rust SDK | main only | [#28](https://github.com/treetop-policy-engine/treetop-client/pull/28) | [`175242c61dfb`](https://github.com/treetop-policy-engine/treetop-client/commit/175242c61dfb47af3f1667c3aa39df17a3270c5e) | Reject ambiguous upload credentials and add validated string parsing |
| Go SDK | main only | [#13](https://github.com/treetop-policy-engine/treetop-client-go/pull/13) | [`cfbffe4ff92d`](https://github.com/treetop-policy-engine/treetop-client-go/commit/cfbffe4ff92d849043dc1484abd04bbe005c05c3) | Reject ambiguous upload credentials and blank decision metadata |
| Python SDK | main only | [#31](https://github.com/treetop-policy-engine/treetop-client-python/pull/31) | [`6148e149de47`](https://github.com/treetop-policy-engine/treetop-client-python/commit/6148e149de4799f917bbf5eac605f2797d422243) | Validate user paths, explicit upload tokens and decision metadata |
| CLI | main only | [#29](https://github.com/treetop-policy-engine/treetop-cli/pull/29) | [`2319aeb9c9f1`](https://github.com/treetop-policy-engine/treetop-cli/commit/2319aeb9c9f12246d9b47917b59bd688682fed7e) | Check upload tokens before reading files or sending requests |
| Workbench | main only | [#13](https://github.com/treetop-policy-engine/treetop-frontend/pull/13) | [`be033fdbf67e`](https://github.com/treetop-policy-engine/treetop-frontend/commit/be033fdbf67ed8724b8a8c2f71e45cbd02230111) | Reject empty and dot segments before policy queries |

REST 0.6.0 keeps Core 0.5.0, Bundle 0.6.0 and Cedar 4.15.0. The server ships
as Linux x86-64 and ARM64 musl binaries and a Linux AMD64 container. Pin the
verified release image by digest.

```text
ghcr.io/treetop-policy-engine/treetop-rest@sha256:7e12a92cd6ac539541b164b08103e9faf28ee9c6aa3675b81dab7f957a777909
```

The Go, Python and Rust SDK suites passed against that image on loopback.
The Rust test harness expected REST 0.6.0 and Core 0.5.0. The repositories
retain their existing CI pins.

## December 2026 security updates

Follow the [migration guide](MIGRATION.md#december-2026-security-updates)
before upgrading. The table links the reviewed fixes to their squash commits.
Six signed release tags include these changes. The three projects marked
"main only" have unreleased changes available from source.

| Project | Availability | Review | Commit | What changed |
| --- | --- | --- | --- | --- |
| Core | [0.5.0](https://github.com/treetop-policy-engine/treetop-core/releases/tag/v0.5.0) | [#99](https://github.com/treetop-policy-engine/treetop-core/pull/99) | [`a2ebb92fb467`](https://github.com/treetop-policy-engine/treetop-core/commit/a2ebb92fb4676b1e5671b3cf7d9127dbdd88fcad) | Reject allows accompanied by evaluation errors |
| Bundle | [0.6.0](https://github.com/treetop-policy-engine/treetop-bundle/releases/tag/v0.6.0) | [#16](https://github.com/treetop-policy-engine/treetop-bundle/pull/16) | [`bb1f62da67ec`](https://github.com/treetop-policy-engine/treetop-bundle/commit/bb1f62da67ec7d7f16abf0d288a4d1b0fd32cca3) | Carry Core checks through prepared engines and sessions |
| Bundle Action | [6.0.0](https://github.com/treetop-policy-engine/treetop-bundle-action/releases/tag/v6.0.0) | [#23](https://github.com/treetop-policy-engine/treetop-bundle-action/pull/23) | [`d630387a7c48`](https://github.com/treetop-policy-engine/treetop-bundle-action/commit/d630387a7c48ad9c16c508aa7b3df9eb2eedd82f) | Isolate download credentials and use Bundle CLI 0.6.0 |
| REST | [0.5.0](https://github.com/treetop-policy-engine/treetop-rest/releases/tag/v0.5.0) | [#127](https://github.com/treetop-policy-engine/treetop-rest/pull/127), [#128](https://github.com/treetop-policy-engine/treetop-rest/pull/128), [#129](https://github.com/treetop-policy-engine/treetop-rest/pull/129) | [`1c9613f5a5b4`](https://github.com/treetop-policy-engine/treetop-rest/commit/1c9613f5a5b43f0a94d6e7036fe3b13f3e4cd82f) | Reject incomplete allows and validate remote refreshes before caching |
| CLI | [0.3.2](https://github.com/treetop-policy-engine/treetop-cli/releases/tag/v0.3.2) | [#27](https://github.com/treetop-policy-engine/treetop-cli/pull/27) | [`d356391663b1`](https://github.com/treetop-policy-engine/treetop-cli/commit/d356391663b1d3beaeb1c5f15376fea07807bd75) | Remove command arguments from correlation IDs and skip sensitive history |
| Python SDK | [0.2.0](https://github.com/treetop-policy-engine/treetop-client-python/releases/tag/v0.2.0) | [#29](https://github.com/treetop-policy-engine/treetop-client-python/pull/29) | [`441b8289f99b`](https://github.com/treetop-policy-engine/treetop-client-python/commit/441b8289f99bba0101fd2cb554e37bcec4fa58a3) | Restrict plaintext token uploads by default |
| Rust SDK | main only | [#27](https://github.com/treetop-policy-engine/treetop-client/pull/27) | [`053e5569b943`](https://github.com/treetop-policy-engine/treetop-client/commit/053e5569b943bfecd736447598c17fbc8d5a9d7e) | Reject incomplete version and permit metadata |
| Go SDK | main only | [#12](https://github.com/treetop-policy-engine/treetop-client-go/pull/12) | [`a9b4602f58ac`](https://github.com/treetop-policy-engine/treetop-client-go/commit/a9b4602f58ac57a6c27b996087b617f26f698dc8) | Reject invalid UTF-8 responses and redact URL errors |
| Workbench | main only | [#12](https://github.com/treetop-policy-engine/treetop-frontend/pull/12) | [`d8cdffc44be4`](https://github.com/treetop-policy-engine/treetop-frontend/commit/d8cdffc44be45fdf635e3515319f94d51f02c066) | Reject authenticated redirects and validate errors and decisions |

Pin Bundle Action to the commit above. Build and sign format 2 archives
with Bundle CLI 0.6.0, Core 0.5.0 and Cedar 4.15.0 before starting REST
0.5.0. The server compares all three versions exactly.

The Go, Python and Rust SDK integration tests passed against the REST 0.5.0
Linux AMD64 image below. The test harness used loopback ports and expected
REST 0.5.0 and Core 0.5.0. The repositories retain their previous CI pins.

```text
ghcr.io/treetop-policy-engine/treetop-rest@sha256:878093778e030a8e8a49b25e9cfbfa33fde840120b2aa6aec8c0c926283786da
```

## December 2026 release set

The signed tags below identify the releases for the REST 0.4.0 contract.

| Project | Release | Maintenance and release PRs | Release commit | Distribution |
| --- | --- | --- | --- | --- |
| Core | [0.4.1](https://github.com/treetop-policy-engine/treetop-core/releases/tag/v0.4.1) | [#98](https://github.com/treetop-policy-engine/treetop-core/pull/98) | [`18e7577285b2`](https://github.com/treetop-policy-engine/treetop-core/commit/18e7577285b211da7c84ef436bcfa8582be25837) | Rust crate with Cedar 4.15.0 |
| Bundle | [0.5.0](https://github.com/treetop-policy-engine/treetop-bundle/releases/tag/v0.5.0) | [#15](https://github.com/treetop-policy-engine/treetop-bundle/pull/15) | [`f0836a675799`](https://github.com/treetop-policy-engine/treetop-bundle/commit/f0836a675799256eb2358bd790a860a24998f4ec) | Rust crate and native CLI archives with checksums |
| Bundle Action | [5.0.0](https://github.com/treetop-policy-engine/treetop-bundle-action/releases/tag/v5.0.0) | [#21](https://github.com/treetop-policy-engine/treetop-bundle-action/pull/21), [#22](https://github.com/treetop-policy-engine/treetop-bundle-action/pull/22) | [`6a0bb2507d48`](https://github.com/treetop-policy-engine/treetop-bundle-action/commit/6a0bb2507d483551a40a69771277646edbd7f2cc) | Action v5 with Bundle CLI 0.5.0 |
| REST | [0.4.0](https://github.com/treetop-policy-engine/treetop-rest/releases/tag/v0.4.0) | [#125](https://github.com/treetop-policy-engine/treetop-rest/pull/125), [#126](https://github.com/treetop-policy-engine/treetop-rest/pull/126) | [`2d7e0ca54b76`](https://github.com/treetop-policy-engine/treetop-rest/commit/2d7e0ca54b76281b84313919b7d203ff92e3589c) | Linux server archives and GHCR image |
| Rust SDK | [0.2.2](https://github.com/treetop-policy-engine/treetop-client/releases/tag/v0.2.2) | [#23](https://github.com/treetop-policy-engine/treetop-client/pull/23), [#24](https://github.com/treetop-policy-engine/treetop-client/pull/24), [#26](https://github.com/treetop-policy-engine/treetop-client/pull/26), [#25](https://github.com/treetop-policy-engine/treetop-client/pull/25) | [`864d0af88873`](https://github.com/treetop-policy-engine/treetop-client/commit/864d0af88873f31b0d9a0578a2a7a45c4ad8de7c) | Rust crate for Rust 1.93.1 or later |
| Python SDK | [0.1.3](https://github.com/treetop-policy-engine/treetop-client-python/releases/tag/v0.1.3) | [#27](https://github.com/treetop-policy-engine/treetop-client-python/pull/27), [#28](https://github.com/treetop-policy-engine/treetop-client-python/pull/28) | [`5cb146a99157`](https://github.com/treetop-policy-engine/treetop-client-python/commit/5cb146a991573c7dbd60fa5e8f0d9606f63e75ef) | PyPI wheel and source distribution for Python 3.12 or later |
| Go SDK | [0.5.0](https://github.com/treetop-policy-engine/treetop-client-go/releases/tag/v0.5.0) | [#10](https://github.com/treetop-policy-engine/treetop-client-go/pull/10), [#11](https://github.com/treetop-policy-engine/treetop-client-go/pull/11) | [`b7633e9d776f`](https://github.com/treetop-policy-engine/treetop-client-go/commit/b7633e9d776f47236bda08881d87f140b82ff3c5) | Go module with updated standard library requirements |
| CLI | [0.3.1](https://github.com/treetop-policy-engine/treetop-cli/releases/tag/v0.3.1) | [#24](https://github.com/treetop-policy-engine/treetop-cli/pull/24), [#25](https://github.com/treetop-policy-engine/treetop-cli/pull/25), [#26](https://github.com/treetop-policy-engine/treetop-cli/pull/26) | [`53c421ffe653`](https://github.com/treetop-policy-engine/treetop-cli/commit/53c421ffe6536d2935d62dd65bd430f6679d1cc9) | Native archives with checksums, using Rust SDK 0.2.2 |
| Workbench | [0.2.2](https://github.com/treetop-policy-engine/treetop-frontend/releases/tag/v0.2.2) | [#11](https://github.com/treetop-policy-engine/treetop-frontend/pull/11) | [`3b5de0803fd5`](https://github.com/treetop-policy-engine/treetop-frontend/commit/3b5de0803fd5b1730363737c033782d4d50f2011) | Static distribution and container |

### Upgrade to REST 0.4.0

1. Upgrade to Core 0.4.1 and Bundle 0.5.0. Keep Cedar pinned to 4.15.0.
2. Rebuild archives from format 2 source manifests with Bundle CLI 0.5.0
   and re-sign them. Bundle Action v5 uses that CLI. Pin workflows to
   `6a0bb2507d483551a40a69771277646edbd7f2cc`. Existing v4 tags retain the
   CLI 0.4.0 default.
3. Deploy REST 0.4.0. It checks the exact generator versions. Label syntax,
   HTTP request and decision formats are unchanged.
4. Upgrade the SDKs and Workbench. The CLI uses Rust SDK 0.2.2 and requires
   Rust 1.95.0 or later for source builds.

The SDKs and CLI verify the server image by digest. Workbench pins the same
release commit for API generation, live tests and demos.

```text
ghcr.io/treetop-policy-engine/treetop-rest@sha256:108f8628ea56de9f37ccc740251af358fcc4b4d32f55898630d83380fdff8f17
```

### Dependency notes

- Build the Go module with Go 1.26.12 or later on the 1.26 line, or Go
  1.27.5 or later. Rebuild applications for the December standard library fixes.
- Python supports HTTPX 0.29 for live requests. Mock tests use HTTPX 0.28.1
  for pytest-httpx 0.36.2.
- Workbench retains TypeScript 5.9.3 to satisfy openapi-typescript 7.13.0.
  The updated npm lockfile resolves the cross-spawn and minimatch advisories.
- Cedar 4.15.0 still depends on Chrono. The existing maintenance notice
  exception remains scoped to RUSTSEC-2026-0543.
- Bundle keeps its Zlib license exception limited to foldhash 0.2.0.
  The cargo-deny update changes how the version is written in the policy.
- REST measures the disabled admission check on a borrowed configuration.
  [Benchmark notes](https://github.com/treetop-policy-engine/treetop-rest/blob/v0.4.0/docs/performance.md#disabled-access-control-benchmark)
  explain the new baseline. The regression threshold remains 8%.

## November 2026 release set

The published versions below share the REST 0.3.0 contract. Each signed tag identifies
the green main commit used to build its release.

| Project | Release | Maintenance and release PRs | Release commit | Distribution |
| --- | --- | --- | --- | --- |
| Core | [0.4.0](https://github.com/treetop-policy-engine/treetop-core/releases/tag/v0.4.0) | [#88](https://github.com/treetop-policy-engine/treetop-core/pull/88), [#89](https://github.com/treetop-policy-engine/treetop-core/pull/89) | [`2887b618ed52`](https://github.com/treetop-policy-engine/treetop-core/commit/2887b618ed52a495774dd54d5c7b107d505e094b) | Rust crate with Cedar 4.15.0 |
| Bundle | [0.4.0](https://github.com/treetop-policy-engine/treetop-bundle/releases/tag/v0.4.0) | [#14](https://github.com/treetop-policy-engine/treetop-bundle/pull/14) | [`ade0f9484b32`](https://github.com/treetop-policy-engine/treetop-bundle/commit/ade0f9484b32cf61fb2d70c23bbf18ac24ae6453) | Rust crate, four native CLI archives and checksums |
| Bundle Action | [4.0.0](https://github.com/treetop-policy-engine/treetop-bundle-action/releases/tag/v4.0.0) | [#17](https://github.com/treetop-policy-engine/treetop-bundle-action/pull/17), [#18](https://github.com/treetop-policy-engine/treetop-bundle-action/pull/18) | [`145b69752ed7`](https://github.com/treetop-policy-engine/treetop-bundle-action/commit/145b69752ed7daaf4fe1071f0fc6e5c6e2899e0d) | Action v4 with Bundle CLI 0.4.0 |
| REST | [0.3.0](https://github.com/treetop-policy-engine/treetop-rest/releases/tag/v0.3.0) | [#114](https://github.com/treetop-policy-engine/treetop-rest/pull/114), [#115](https://github.com/treetop-policy-engine/treetop-rest/pull/115) | [`e80f966472d6`](https://github.com/treetop-policy-engine/treetop-rest/commit/e80f966472d68af3faf17ef2b645ce5aa35d1d0e) | Server archives for Linux x86-64 and ARM64, plus the GHCR image |
| Rust SDK | [0.2.1](https://github.com/treetop-policy-engine/treetop-client/releases/tag/v0.2.1) | [#20](https://github.com/treetop-policy-engine/treetop-client/pull/20), [#21](https://github.com/treetop-policy-engine/treetop-client/pull/21), [#22](https://github.com/treetop-policy-engine/treetop-client/pull/22) | [`0642a1ee70c3`](https://github.com/treetop-policy-engine/treetop-client/commit/0642a1ee70c3046d776cb4558a2c2b819000e6b8) | Rust crate for Rust 1.93.1 and newer |
| Python SDK | [0.1.2](https://github.com/treetop-policy-engine/treetop-client-python/releases/tag/v0.1.2) | [#24](https://github.com/treetop-policy-engine/treetop-client-python/pull/24), [#25](https://github.com/treetop-policy-engine/treetop-client-python/pull/25) | [`4a1a450107d6`](https://github.com/treetop-policy-engine/treetop-client-python/commit/4a1a450107d651fa32e730d25786cba098234fd7) | PyPI wheel and source distribution for Python 3.12 and newer |
| Go SDK | [0.4.0](https://github.com/treetop-policy-engine/treetop-client-go/releases/tag/v0.4.0) | [#8](https://github.com/treetop-policy-engine/treetop-client-go/pull/8), [#9](https://github.com/treetop-policy-engine/treetop-client-go/pull/9) | [`3e06b95f0eb9`](https://github.com/treetop-policy-engine/treetop-client-go/commit/3e06b95f0eb93cc77bcaa66746e461b76443c8c3) | Go module with the patched standard library requirement |
| CLI | [0.3.0](https://github.com/treetop-policy-engine/treetop-cli/releases/tag/v0.3.0) | [#20](https://github.com/treetop-policy-engine/treetop-cli/pull/20), [#21](https://github.com/treetop-policy-engine/treetop-cli/pull/21), [#22](https://github.com/treetop-policy-engine/treetop-cli/pull/22) | [`3ff56021b5d1`](https://github.com/treetop-policy-engine/treetop-cli/commit/3ff56021b5d1c241f909c1a5319a2607dade4df1) | Four native archives with checksums, built against Rust SDK 0.2.1 |
| Workbench | [0.2.1](https://github.com/treetop-policy-engine/treetop-frontend/releases/tag/v0.2.1) | [#9](https://github.com/treetop-policy-engine/treetop-frontend/pull/9), [#10](https://github.com/treetop-policy-engine/treetop-frontend/pull/10) | [`932800754f5a`](https://github.com/treetop-policy-engine/treetop-frontend/commit/932800754f5abf5b1ada41f6f08b5224b51e22a8) | Static distribution and container built against the REST release contract |

### Upgrade order and compatibility

1. Adopt Core and Bundle 0.4.0 together. Align direct Cedar pins to 4.15.0.
2. Rebuild archives from format 2 source manifests with Bundle CLI 0.4.0 and
   re-sign them. Workflows using Bundle Action can use the verified v4 release
   commit `145b69752ed7daaf4fe1071f0fc6e5c6e2899e0d`.
3. Deploy REST 0.3.0. Applications constructing server metadata in Rust should
   use `jiff::Timestamp` for `Metadata.timestamp` and `BundleMetadata.loaded_at`.
   The HTTP fields use RFC 3339.
4. Upgrade SDKs and Workbench. Build the Go module with Go 1.26.11+ on the
   1.26 line or 1.27.4+ on the 1.27 line. Source builds of the CLI require Rust
   1.95.0 or later and the published Rust SDK 0.2.1.

The SDKs and CLI verify the released server image by digest. Workbench pins its
source commit for API generation, live tests, and demos.

```text
ghcr.io/treetop-policy-engine/treetop-rest@sha256:69d8cde73510f0219a0359f5baa5cf049f98b8eab87148540e72ac385725c772
```

### Security and dependency policy

REST updates Rustls and Zip in the server and fuzz lockfiles and removes unused
Actix cookie support. Bundle updates ctutils and rustix. Bundle Action enforces
the 128 MiB download limit during streaming. Workbench updates its nginx runtime
to 1.30.8. Go users must rebuild with a patched toolchain for GO-2026-6859.

Core, Bundle, and REST temporarily allow the Chrono maintenance notice
`RUSTSEC-2026-0543` from Cedar’s datetime dependency. Remove the exception
when Cedar publishes its replacement. All other audit warnings and vulnerability
checks continue to block. [Upstream Cedar change](https://github.com/cedar-policy/cedar/pull/2728).

Bundle’s license policy allows Zlib only for `foldhash` 0.2.0, used by the
ordered maps in serde_json 1.0.154. Review this exception on any version change.

Workbench uses TypeScript 5.9.3 to satisfy the TypeScript 5 peer dependency in
openapi-typescript 7.13.0.

## October 2026 release set

| Repository | Version | Distribution and contract |
| --- | --- | --- |
| Core | 0.3.0 | [Rust crate](https://crates.io/crates/treetop-core/0.3.0); Utoipa 6 and compact immutable permit JSON |
| Bundle | 0.3.0 | [Library and native CLI](https://github.com/treetop-policy-engine/treetop-bundle/releases/tag/v0.3.0); exact Core 0.3.0 generator metadata |
| REST | 0.2.0 | [Server archives and container](https://github.com/treetop-policy-engine/treetop-rest/releases/tag/v0.2.0); exact published Core/Bundle 0.3.0 dependencies |
| Rust client | 0.2.0 | [Rust crate](https://crates.io/crates/treetop-client/0.2.0); Rust 1.93.1 minimum and immutable REST 0.2.0 integration |
| Python client | 0.1.1 | [PyPI](https://pypi.org/project/treetop-client/0.1.1/); Python 3.12 minimum and immutable REST 0.2.0 integration |
| Go client | 0.3.1 | [Go module](https://pkg.go.dev/github.com/treetop-policy-engine/treetop-client-go@v0.3.1); Go 1.25.13 minimum and immutable REST 0.2.0 integration |
| CLI | 0.2.0 | [Native archives and checksums](https://github.com/treetop-policy-engine/treetop-cli/releases/tag/v0.2.0); exact Rust client 0.2.0 dependency and Rust 1.93.1 minimum |
| Frontend | 0.2.0 | [Workbench archive and container](https://github.com/treetop-policy-engine/treetop-frontend/releases/tag/v0.2.0); generated API, demos, and live tests use the REST release commit |
| Bundle Action | 3.0.0 / v3 | [GitHub Action](https://github.com/treetop-policy-engine/treetop-bundle-action/releases/tag/v3.0.0); published Bundle CLI 0.3.0 by default |

## Migration to Core and Bundle 0.3.0

1. Rust applications composing Core OpenAPI schemas must upgrade to Utoipa 6
   and compatible integrations. `PermitPolicy.json` now uses `Arc<PolicyJson>`;
   use `to_value()` to inspect or edit a JSON tree and `Arc::new(value.into())`
   in struct literals. `PermitPolicy::new` still accepts `serde_json::Value`.
2. Rebuild and re-sign policy archives with Bundle CLI 0.3.0 before deploying
   REST 0.2.0. The exact generator tuple is Bundle 0.3.0, Core 0.3.0, and Cedar
   4.13.0. Do not edit signed archives. Manifest/signature format 2 and exact
   declared label targets are unchanged.
3. Deploy the REST 0.2.0 container or native archive. The application and fuzz
   lockfiles use published crates with registry checksums. Client CI pins the
   released container by digest; frontend generation and demos pin its source
   commit.
4. Upgrade the Rust SDK and CLI to 0.2.0 using Rust 1.93.1 or newer. Python
   0.1.1 and Go 0.3.1 retain their existing API and minimum toolchains. HTTP
   request and decision JSON are unchanged across this refresh.
5. Use Workbench 0.2.0. Development requires Node.js 22.22.2+, 24.15.0+, or 26+;
   Node.js 23 and 25 are unsupported. TypeScript remains at 5.9.3 to satisfy the
   API generator and lint tooling peer contracts.
6. Upgrade policy workflows to Bundle Action v3, preferably pinning the reviewed
   release commit `129eb4612dff4903e33cddb3cc9e0db131c3dfb6`. It downloads Bundle
   CLI 0.3.0 and verifies its checksum. Existing v2/v2.0.0 tags retain their
   original CLI 0.1.0 default.

When upgrading from Core 0.1, also handle array-valued `attr` in Cedar JSON for
nested `has` expressions. Invalid action applications remain validation errors.
For label syntax, required response metadata, and endpoint migrations, see the
[original coordinated migration](MIGRATION.md).

## October release verification and immutable pins

Core 0.3.0 was released from `ac5a2a60c726ff399a18c6072f9641851be23145`;
Bundle 0.3.0 was released from `d46c2502e2e71b91b4eaa23bef43f36b27e8800b`.
REST 0.2.0 is signed at commit `33e46cd397f460c4c91a6e34fffc793e89c2e308`.
Consumer integration workflows use this published container:

```text
ghcr.io/treetop-policy-engine/treetop-rest@sha256:e29baeb5b498f21c72dccd9d08ab43198fa4705cecb40643d0ee97b63cc1c932
```

The frontend generates its API declarations and runs browser/demo checks against
that same REST source commit. Core and Bundle crates are registry dependencies
with committed lockfile checksums. Every release tag is signed and immutable.

| Repository | Release review |
| --- | --- |
| treetop-core | [#73](https://github.com/treetop-policy-engine/treetop-core/pull/73) |
| treetop-bundle | [#13](https://github.com/treetop-policy-engine/treetop-bundle/pull/13) |
| treetop-rest | [Core update #89](https://github.com/treetop-policy-engine/treetop-rest/pull/89), [dependencies #90](https://github.com/treetop-policy-engine/treetop-rest/pull/90), [release #91](https://github.com/treetop-policy-engine/treetop-rest/pull/91) |
| treetop-client | [Dependencies #17](https://github.com/treetop-policy-engine/treetop-client/pull/17), [release #18](https://github.com/treetop-policy-engine/treetop-client/pull/18) |
| treetop-client-python | [#18](https://github.com/treetop-policy-engine/treetop-client-python/pull/18) |
| treetop-client-go | [#6](https://github.com/treetop-policy-engine/treetop-client-go/pull/6) |
| treetop-cli | [Dependencies #11](https://github.com/treetop-policy-engine/treetop-cli/pull/11), [release #12](https://github.com/treetop-policy-engine/treetop-cli/pull/12) |
| treetop-frontend | [#7](https://github.com/treetop-policy-engine/treetop-frontend/pull/7) |
| treetop-bundle-action | [#11](https://github.com/treetop-policy-engine/treetop-bundle-action/pull/11) |

REST retains Gungraun 0.19.4 for reliable instruction counts: 0.20 produced
repeatable zero-count schema measurements on the CI Valgrind version and changed
the disabled-access wrapper count. All 37 final benchmark comparisons have
positive measurements and remain within the existing 8% gate. Runtime dependency
updates are included. CLI uses Gungraun 0.20 with benchmark symbols preserved;
all three matrix benchmarks produce positive counts.

## September 2026 dependency refresh history

This refresh covers all ten repositories in `treetop-policy-engine`. Package
registries, upstream releases, and action commits were checked on 2026-09-19.
The implementation updates were squash-merged in dependency order on 2026-09-19.
At that point, Core and Bundle 0.2.0 were published; the other updates were on
`main` and awaited the versioned releases recorded above.

### September repository status

| Repository | Review | Scope and publication status |
| --- | --- | --- |
| Core | [#66](https://github.com/treetop-policy-engine/treetop-core/pull/66) | Merged; [Core 0.2.0 published](https://crates.io/crates/treetop-core/0.2.0), with Cedar 4.13.0 and refreshed dependencies/actions |
| Bundle | [#12](https://github.com/treetop-policy-engine/treetop-bundle/pull/12) | Merged; [Bundle 0.2.0 and native CLI published](https://github.com/treetop-policy-engine/treetop-bundle/releases/tag/v0.2.0) |
| REST | [#82](https://github.com/treetop-policy-engine/treetop-rest/pull/82) | Merged; published Core/Bundle 0.2.0 and Cedar 4.13.0; application/fuzz lockfiles and action updates |
| Rust client | [#16](https://github.com/treetop-policy-engine/treetop-client/pull/16) | Merged; dependencies, fuzz lockfile, actions, and Rust 1.93.1 minimum |
| Python client | [#16](https://github.com/treetop-policy-engine/treetop-client-python/pull/16) | Merged; build/type-check tools, lockfile, and actions |
| Go client | [#5](https://github.com/treetop-policy-engine/treetop-client-go/pull/5) | Merged; security and Markdown tools; no external module dependencies; actions already current |
| CLI | [#10](https://github.com/treetop-policy-engine/treetop-cli/pull/10) | Merged; dependencies, lockfile, actions, and pinned Rust builder image |
| Frontend | [#5](https://github.com/treetop-policy-engine/treetop-frontend/pull/5) | Merged; npm dependencies, lockfile, supported Node versions, and actions |
| Bundle Action | [#9](https://github.com/treetop-policy-engine/treetop-bundle-action/pull/9) | Merged; Bundle CLI 0.2.0 default, immutable release source, action pins, and artifact upload example |
| Organization | [#4](https://github.com/treetop-policy-engine/.github/pull/4) | Documentation and action dependencies checked; existing pins already current |

These September implementation merges did not themselves create versioned
releases. The October releases above supersede their publication status. The
[original coordinated release](MIGRATION.md) records the earlier API migrations.

### September Core, Bundle, and REST rollout

1. Completed: Core 0.2.0 is published from verified main commit
   `6ebef45b46b1b725e48ab5704a64cf266da25860`.
2. Completed: Bundle 0.2.0 uses the published Core crate and is released from
   verified main commit `20c4661296cc23381bbce1d86a94949311823a11`. All four
   native CLI archives and `SHA256SUMS` are published.
3. Completed: REST's merged update resolves both published crates, with registry
   checksums in its application and fuzz lockfiles. Server release preparation
   remained a separate step at that time.
4. Completed: Bundle Action's merged update defaults to published CLI 0.2.0 and
   verifies its exact release source. That archive-compatibility change required
   the subsequent major Action release. Existing v2/v2.0.0 contracts remain fixed; users can
   explicitly select `binary-version: 0.2.0` with the published action.

Rebuild and re-sign policy archives with Bundle CLI 0.2.0 before deploying the
updated REST server. Archive generator metadata must match Bundle/Core 0.2.0
and Cedar 4.13.0 exactly; editing a signed archive is not a migration. Manifest
and signature format 2 and declared label targets remain unchanged. Cedar JSON
consumers must support array-valued `attr` for nested `has` expressions.

Cedar 4.13 classifies invalid action applications as warnings. Core and Bundle
preserve Treetop's strict validation contract by rejecting these diagnostics as
errors. Other Bundle warnings retain their existing `deny_warnings` behavior.

### September merge order

Core and Bundle were merged and released first. The remaining implementation PRs
were then squash-merged as REST, Rust/Python/Go clients, CLI, frontend, and Bundle
Action, followed by this organization record. Each merge used the verified PR
head and retained substantive rationale and migration notes in its squash body.
Published REST/client integration pins remain intentional prerequisites for
consumer checks; merging a newer implementation does not move those releases.

### Toolchain and compatibility constraints

- The September Rust client update raised the minimum to Rust 1.93.1 because
  its test and transitive dependencies could no longer support Rust 1.85. The
  then-published CLI retained Rust 1.89 against client 0.1.0; CLI 0.2.0 above
  now requires Rust 1.93.1.
- The frontend requires Node `^22.22.2 || ^24.15.0 || >=26` for its updated tools.
  TypeScript stays at 5.9.3: current `openapi-typescript` 7.13.0 requires TypeScript
  5.x, and `typescript-eslint` 8.70.0 excludes TypeScript 6.1 and later. Installing
  TypeScript 7.0.2 would violate those peer contracts. Revisit this holdback when
  both tools support it.
- Third-party actions and reusable workflows use immutable reviewed commits.
  Rust toolchain actions tracking upstream `master` explicitly select `stable`.
- Existing released REST images/source and client versions remain valid pinned
  integration prerequisites. An unpublished branch is not a new release.

Each implementation PR records its own verification. Dependency updates retain
formatting, lint, test, documentation, audit, package, and performance gates;
local environmental limitations are documented rather than treated as passes.
