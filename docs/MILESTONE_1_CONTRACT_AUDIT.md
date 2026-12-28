# Milestone 1 — Contract audit and evidence-backed design

**Repository:** `PeareMichael/Syntax-add-blocker-plugin`  
**Branch:** `main`  
**Status:** Audit findings recorded; host integration remains blocked pending an approved capability.  
**Scope:** This document covers only the standalone Ad Blocker plugin. It does not authorise or describe changes to the SYNTAX host repository. Universal Diagnostics and diagnostics-specific functionality are excluded.

## 1. Audit method and evidence boundary

The audit reads the imported SDK implementation and declarations, the imported manifest schema, the repository package configuration, and the current Ad Blocker scope/roadmap documents. A file that is referenced by a schema but is not present in this repository is treated as an unresolved external dependency, not as verified contract evidence.

Primary evidence:

- [`packages/sdk/src/index.d.ts`](../packages/sdk/src/index.d.ts) — public TypeScript contract.
- [`packages/sdk/src/index.js`](../packages/sdk/src/index.js) — runtime allowlists, protocol validation, limits, lifecycle and methods.
- [`packages/sdk/package.json`](../packages/sdk/package.json) — SDK package entry points.
- [`schemas/plugin-manifest.schema.json`](../schemas/plugin-manifest.schema.json) — structural manifest schema.
- [`package.json`](../package.json) and [`tsconfig.sdk.json`](../tsconfig.sdk.json) — currently wired scripts/workspaces and SDK typecheck scope.
- [`docs/AD_BLOCKER_SCOPE.md`](AD_BLOCKER_SCOPE.md) and [`docs/MILESTONE_1.md`](MILESTONE_1.md) — existing scope and approval gates.

The manifest schema refers to `docs/contracts/PLUGIN_HOST_CONTRACT.md` in the SYNTAX host repository for semantic archive checks. That authoritative host document and its companion catalogue/package/protocol specifications were read from `PeareMichael/Syntax` in read-only mode. They are not copied into this standalone repository, and no host-repository files were changed. Their current status is draft, not accepted implementation approval.

## 2. SDK and capability audit

### 2.1 Protocol and methods actually exposed

The SDK declares protocol `syntax.plugin/1`. The public client exposes:

- `presentPanel(...)` through `ui.panel.present`.
- `getStorage(...)`, `putStorage(...)`, and `deleteStorage(...)` through `storage.private`.
- `getHealthSummary()` through `health.summary.read`.
- Lifecycle subscription and disposal.

The declarations and runtime also contain a diagnostics-report capability/method. It is explicitly outside this plugin's scope and must not be used or copied into the Ad Blocker implementation.

The runtime's capability allowlist is exact and version-pinned at v1:

- `ui.panel.present` — version 1.
- `storage.private` — version 1.
- `health.summary.read` — version 1.
- `diagnostics.report.present` — version 1 (excluded from this project).

There is no declared `page-dom`, request interception, network filtering, browser scripting, tab access, cookie access, history access, or content-script capability in the SDK's capability union or runtime capability map. This is direct evidence that the imported SDK cannot authorise those operations. It is not a substitute for a fresh audit of the host's current capability catalogue; that host-owned catalogue must be reviewed before any integration proposal is finalised.

### 2.2 Transport and safety behaviour

The SDK expects a host-controlled `PluginTransport` with `send(message)` and `subscribe(listener)`. The SDK itself does not create or own a host transport. Its source comments explicitly describe mapping the proposal to the actual host-controlled transport before integration.

Observed SDK limits include:

- 16 outstanding requests per client.
- 64 queued inbound messages during re-entrant delivery.
- 64 lifecycle listeners.
- 64 KiB maximum inbound message size.
- 2,048 inbound message nodes and depth 20.
- Private storage values are strict JSON, limited to 16 KiB serialized UTF-8, nesting depth 16, and at most 256 members/items at each object/array level.
- Storage keys are 1–128 lowercase ASCII characters matching the SDK's key pattern.
- Panel titles are at most 80 characters; panel bodies at most 8,192 characters.

The runtime validates response shapes, capability grants, protocol versions, and lifecycle events. Permission revocation removes the grant and rejects affected pending requests. Session stop/disposal closes the client and rejects pending work. These are SDK-client guarantees only; they do not establish host-side enforcement or browser filtering.

## 3. Manifest schema audit

The imported `schemas/plugin-manifest.schema.json` is titled “SYNTAX Plugin Manifest v1” and identifies the archive format as `syntax-plugin-zip/1`. It is a structural JSON Schema, not a complete package validator.

Required top-level fields are:

- `manifestVersion` (constant 1)
- `id`, `version`, `name`, `description`
- `publisher` with `id` and `displayName`
- `entry`
- `runtime` (fixed to `syntax-js-sandbox`, version `1`)
- `hostApi` with `minimum` and `maximumExclusive`
- `requestedCapabilities`
- `dependencies`
- `files`
- `dataSchemaVersion`

Structural bounds include at most 16 requested capabilities, no declared dependencies (`maxItems: 0`), 1–61 file inventory entries, a maximum declared file size of 5,242,880 bytes per entry, and SHA-256 strings for inventory entries. The schema disallows unknown object properties.

The schema description explicitly delegates semantic checks to the host contract, including strict UTF-8 and duplicate-key handling, SemVer range ordering, identifier equality, capability uniqueness, canonical paths, exact inventory and archive checks. Because that semantic contract and a verified packager are not available here, schema validity alone must not be reported as package validity or installability.

### Ad Blocker manifest posture

No manifest is being created in this audit. When a manifest is later prepared, it must request only capabilities that are both present in the verified host contract and strictly necessary. At present, neither `page-dom` nor network filtering is an SDK capability, so adding either string to `requestedCapabilities` would not make the feature available and must not be done as a workaround.

## 4. Lifecycle and updater audit

The SDK accepts these lifecycle events:

- `lifecycle.start`: host API version, plugin version, granted capability IDs/versions, and session context.
- `lifecycle.stop`: enumerated stop reason, including disable, permission revocation, host shutdown, update, uninstall, runtime failure, or resource limit.
- `lifecycle.permission_changed`: capability ID/version and grant state.
- `lifecycle.host_state_changed`: ready/degraded/offline/recovering.
- `lifecycle.update_pending`: target version.

The SDK has no public method to check for, download, verify, stage, activate, roll back, or install an update. `lifecycle.update_pending` is a notification event only; it is not an updater API or proof of update integrity. No updater contract, signing trust root, list-download API, or rollback mechanism is established by the inspected SDK files.

**Consequence:** filter-list updates and plugin self-updates cannot be implemented by assuming this lifecycle event provides those capabilities. A future list-update design must remain host-independent/local until a reviewed network/update contract exists. Plugin package update behaviour remains subject to the actual host contract and explicit owner review.

## 5. Packaging audit

The root `package.json` currently wires only:

- `npm run typecheck:sdk`
- `npm run test:sdk`
- `npm test`, which runs those two checks.

The only declared npm workspace is `packages/sdk`. The SDK package exposes `src/index.js` and `src/index.d.ts`, and its package file allowlist is `src`. The repository's README notes that broader CLI/package-tool source is incomplete/not fully wired; the root scripts do not provide a verified package-build, archive-inspection, signature, or installation workflow.

**Consequence:** no package creation, package verification, publisher trust, host compatibility, or installability claim is justified by the current scripts. The missing semantic host contract and complete pinned packaging/fixture workflow are blockers to package acceptance.

## 6. Evidence-backed architecture proposal

The eventual implementation should be separated into four layers:

1. **Pure rule core:** deterministic data-only parser, validator, normaliser, and matcher. No browser APIs, host transport, network calls, filesystem access, or dynamic code execution.
2. **Policy/configuration:** explicit enable state, category preferences, and site allowlist. Store only small settings through the documented private-storage API if host-side storage semantics are confirmed. Do not store browsing history or page contents.
3. **Presentation:** use only the documented panel presentation capability for concise status/explanations if and when the host UI contract confirms it. Do not assume it provides a persistent settings screen or interactive controls.
4. **Host adapter:** not implemented. It may be designed only against a separately reviewed and approved host-owned filtering contract. It must not emulate interception through unsupported APIs.

The pure core must remain independently testable and must not import the host adapter. This enables the first test deliverable without claiming real traffic filtering.

## 7. Proposed rule format and deterministic semantics

This is a proposed host-independent test format for the later isolated rule-engine milestone. It is not a host API, permission request, or production filter-list compatibility promise.

### 7.1 Data-only v1 shape

A rule set has a `schemaVersion: 1` and a bounded array of rules. Each rule contains:

- `id`: stable, unique ASCII identifier.
- `action`: `block` or `allow`.
- `category`: initially `ads` or `trackers`.
- `domains`: one or more canonical hostnames.
- `resourceTypes`: a finite enum supplied by synthetic test inputs (for example `document`, `script`, `image`, `stylesheet`, `font`, `media`, `xhr`, `other`).

The synthetic test request descriptor contains a normalised destination hostname, a normalised top-level site hostname, a finite resource type, and a boolean third-party classification. The top-level site hostname is required to evaluate the user-owned site allowlist without retaining a full URL or browsing history. Both hostnames must be canonicalised by a separately specified and tested routine (including IDNs, trailing dots, case folding, IP literals, localhost and invalid input) before rules are evaluated. The descriptor contains no page body, cookies, user identity, path, query, fragment, or browsing-history record. The pure-engine proof uses synthetic descriptors only; it does not establish that the current host can supply these fields.

No executable expressions, JavaScript, arbitrary regular expressions, wildcard URL patterns, path scripts, or remote rule evaluation are allowed in v1. Domain matching uses exact host equality or a dot-boundary subdomain match; string suffix tricks such as matching `notexample.com` for `example.com` are invalid.

### 7.2 Precedence and result

For the pure-engine proof:

1. If the synthetic request's `topLevelSiteHostname` matches the user's explicit site allowlist (exact host or dot-boundary subdomain), return `allow` before evaluating filter rules. This allowlist is distinct from a rule-level `allow` action.
2. Otherwise evaluate only validated rules matching hostname, resource type, and any declared third-party condition.
3. A matching explicit `allow` rule overrides matching `block` rules.
4. If no allow rule matches and one or more block rules match, return `block`.
5. If nothing matches, return `no_match` (the host adapter, if ever approved, must define how that maps to host behaviour).

For stable explanations, return the selected action, category, rule ID, and reason code. A user-allowlist result uses a dedicated reason code and no filter-rule ID. A rule-level `allow` overrides matching `block` rules; a user-allowlisted site takes precedence over all plugin rules. If multiple same-action rules match, select a stable winner by a documented ordering (category priority, then rule ID lexical order); tests must assert the ordering. Identical input and ruleset versions must always produce identical output.

Malformed, unknown-version, duplicate-ID, unsupported, oversized, or over-complex input must be rejected before evaluation. The engine must never partially execute data as code.

## 8. Privacy, threat model, and fail-safe design

### Privacy defaults

- All rule parsing and matching is local and deterministic.
- No telemetry, remote reporting, browsing-history collection, page-content collection, cookie access, or hidden network requests.
- Do not persist full request URLs or per-site browsing logs.
- Explanations expose only the minimum local rule/category information needed to help the user understand a decision.
- Any future list retrieval requires a separately reviewed network/update contract, attributable sources, and explicit privacy/security review.

### Threats and mitigations

| Threat | Required mitigation |
|---|---|
| Malicious or malformed filter list | Strict data-only parser, schema/version checks, duplicate rejection, bounded input, adversarial fixtures. |
| Pathological matching cost | No arbitrary regex in v1; bounded rule count and domain/resource matching; worst-case benchmarks. |
| Corrupt or rolled-back list update | No activation until validated; retain last-known-good snapshot once a trusted update mechanism exists. |
| False positives/site breakage | Explicit allow rules, user allowlist, local explanation, pause/undo controls once host UI supports them. |
| Capability escalation | Request no unsupported capabilities; host-owned adapter remains gated by explicit approval. |
| Privacy leakage | No URL/history logging, telemetry, page-content collection, or remote evaluation by default. |
| Host/session failure | Pure core returns a deterministic result; adapter must fail open on timeout, invalid state, or uncertain evaluation. |
| Supply-chain compromise | Minimise/pin dependencies, review licences, verify integrity metadata, and document provenance. |

### Fail-open boundary

The pure engine reports its decision; it does not control browser behaviour. If a future approved host adapter cannot obtain a valid decision within its budget, receives malformed input, or loses its session/permission, it must not disrupt browsing. The exact host-level fail-open behaviour requires host-contract review and tests before implementation.

## 9. Provisional performance budgets for the pure proof

These are proposed engineering targets, not measured results or host guarantees. They must be measured and adjusted with recorded hardware/runtime details during the isolated engine milestone:

- Maximum test ruleset: 10,000 rules.
- Maximum encoded ruleset input: 1 MiB.
- Maximum individual domain token: 253 ASCII characters.
- No unbounded regex or recursive user-controlled evaluation.
- Target p95 pure match latency: at most 5 ms for the 10,000-rule benchmark fixture.
- Target incremental engine memory: at most 16 MiB for the benchmark fixture.
- Parsing/validation must complete within a bounded test deadline; timeout is a failed validation, never permission to activate a partial ruleset.

These targets do not override the manifest's separate archive/file-size limits or the SDK's inbound message/storage limits.

## 10. Milestone 1 blockers and next actions

1. The current host-owned capability catalogue, host contract, protocol and package specification have been read from `PeareMichael/Syntax` in read-only mode. They are draft documents pending owner acceptance, threat review and Android runtime proof.
2. The host draft defines no request-filtering or page-element-filtering capability. No host API is currently available for this plugin.
3. The narrow request-filtering proposal is recorded in [HOST_FILTERING_API_PROPOSAL.md](HOST_FILTERING_API_PROPOSAL.md). It is awaiting explicit owner review; do not edit the host repository or implement an adapter.
4. Resolve the copied manifest-schema drift (61 versus 200 file entries) only after the owner selects/accepts the contract snapshot. Audit any remaining package CLI source and fixtures before claiming package validation.
5. Keep plugin self-update and remote filter-list download blocked; the SDK event is notification-only and the host updater remains a draft specification, not verified runtime functionality.
6. After the design and host proposal are reviewed, proceed with the host-independent rule-engine proof and automated tests. Do not begin host integration without explicit approval.

## 11. Test and verification status

No source code or runtime behaviour was changed by this document. No test command was executed as part of this documentation-only audit. The configured `npm test` command is known from `package.json`, but its result remains unverified in this turn.

This audit is evidence of repository contents only. It is not evidence of a working blocker, package validity, host API availability, installability, or browser-level filtering.


## 12. Read-only cross-check against the current SYNTAX host contracts

The host-owned documents were read directly from `PeareMichael/Syntax` (branch `main`). This is read-only evidence; no host files were changed.

- [`docs/contracts/PLUGIN_HOST_CONTRACT.md`](https://github.com/PeareMichael/Syntax/blob/main/docs/contracts/PLUGIN_HOST_CONTRACT.md), blob `e4442b50ce3bb82914d82b1185fcd47a2fc88952`: contract `0.1.0-draft`, explicitly pending owner acceptance, threat review and Android runtime proof. It says the documents are authoritative for host behaviour, but also says the draft does not claim an implemented runtime/API/installer.
- [`docs/contracts/PLUGIN_CAPABILITY_CATALOGUE.md`](https://github.com/PeareMichael/Syntax/blob/main/docs/contracts/PLUGIN_CAPABILITY_CATALOGUE.md), blob `3975c395f16e9177cc5d0bf4e0c3b440ead0eccb`: closed draft allowlist of exactly three capabilities: `ui.panel.present`, `storage.private`, and `health.summary.read`. It explicitly says no general network, filesystem, downloads, tabs, browsing history, cookies, page DOM, clipboard, background execution, shell or native-code capability is defined. This confirms that request interception and cosmetic page filtering are unavailable in the current draft contract.
- [`docs/contracts/PLUGIN_PACKAGE_SPECIFICATION.md`](https://github.com/PeareMichael/Syntax/blob/main/docs/contracts/PLUGIN_PACKAGE_SPECIFICATION.md), blob `4981dbd19a8843ad4f44fc05f0da230c112d0785`: draft `syntax-plugin-zip/1` package profile, including ZIP admission rules, exact inventory, publisher statement, detached Ed25519 signature proposal, staging/activation transaction and rollback. It explicitly says publisher trust enrolment, key distribution, rotation, revocation and recovery remain to be specified. Its initial proposed ceilings are 25 MiB compressed package, 200 payload files, 5 MiB per file, 50 MiB expanded payload and 100:1 expansion ratio.
- [`docs/contracts/PLUGIN_PROTOCOL.md`](https://github.com/PeareMichael/Syntax/blob/main/docs/contracts/PLUGIN_PROTOCOL.md), blob `0d78adc7923827e0ce3002c09487d01af06aeafd`: protocol `syntax.plugin/1`, draft host-mediated structured JSON transport, with ordering, bounded framing, cancellation and session isolation requirements.
- [`schemas/plugin-manifest.schema.json`](https://github.com/PeareMichael/Syntax/blob/main/schemas/plugin-manifest.schema.json), blob `4be4bcb9272d2075a752eaebd40ebccddaac428e`: current host schema allows up to 200 file inventory entries.

### 12.1 Important copied-schema drift

The standalone imported copy at `schemas/plugin-manifest.schema.json` (blob `b840bf6d00a87a78e21b5163f8fd1096f1254233`) allows at most 61 file entries, while the current host schema allows 200. The rest of the imported copy must not be assumed to be byte-for-byte or semantically current merely because the filenames match. This discrepancy is recorded, not silently changed: the host contract is still draft and owner acceptance is pending. Before package implementation, the owner must decide whether to pin the plugin to a specific accepted contract snapshot or deliberately update the copied schema and fixtures.

The host contract also defines the plugin UI panel as display-only in v1: its `actions` array must be empty. Therefore the current SDK panel method cannot be treated as an interactive settings/control surface.

### 12.2 Lifecycle and updater conclusion

The host draft describes a host-owned installation/update transaction: stage and validate the new package, require renewed consent for capability expansion, retain the old version/data until activation checks pass, and roll back on startup/health failure. This is a specification, not proof that an updater exists on a supported device. The SDK exposes only `lifecycle.update_pending` with a target version; it does not expose update checking, downloads, signature verification, staging, activation or rollback methods.

### 12.3 Capability and implementation gate

The capability catalogue's explicit absence list means the Ad Blocker cannot currently implement effective network/request blocking or page-element hiding through the documented v1 plugin contract. The host contract and catalogue are themselves draft and unaccepted. The next safe path is a narrow host API proposal for owner review; it is not permission to modify the host repository or to add an invented capability to this plugin manifest.

The imported SDK contains an extra diagnostics-report capability that is not in the current three-item host catalogue. That capability is outside this project and must not be used. The Ad Blocker must not rely on it or carry diagnostics-specific functionality into its implementation.
