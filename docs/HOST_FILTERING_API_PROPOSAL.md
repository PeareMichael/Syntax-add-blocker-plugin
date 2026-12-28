# SYNTAX Ad Blocker — narrow host filtering API proposal

**Status:** Proposal for owner review only; not an accepted host contract.  
**Owning plugin repository:** `PeareMichael/Syntax-add-blocker-plugin`  
**Host repository:** `PeareMichael/Syntax` (read-only during this work).  
**Related draft:** SYNTAX Plugin Host Contract `0.1.0-draft` and Capability Catalogue `1.0.0-draft`.

This document proposes the minimum host-owned capability needed for an external Ad Blocker plugin to filter network requests safely. It does not create or grant a capability, change the host contract, or authorise host-repository implementation.

## 1. Why a host change is required

The current draft capability catalogue explicitly excludes general network access, page DOM access and request filtering. The imported SDK exposes only UI panel presentation, private plugin storage, and a limited health summary as non-diagnostics capabilities. Its transport is host-mediated and does not expose a browser request hook.

A plugin cannot reliably or safely block requests by polling pages, injecting arbitrary scripts, proxying traffic, reading cookies/history, using shell/native code, or weakening the sandbox. Those approaches are prohibited.

## 2. Proposed capability

Tentative ID (not registered): `browser.request_filter.manage`, version `1`.

**Purpose:** allow one explicitly consented plugin to submit a bounded, declarative request-filter ruleset to a host-owned browser filtering engine.

The capability must not grant:
- general outbound network access;
- access to arbitrary request/response bodies;
- cookies, credentials, browsing history, tab contents or full page URLs;
- page DOM access or script injection;
- arbitrary code execution, regular-expression execution, proxying or native APIs.

The browser host, not plugin JavaScript, performs matching inside its own request pipeline. The plugin only supplies validated data and receives a bounded status result.

## 3. Minimal broker methods

The following method names are proposals only.

### `browser.request_filter.replace`

Atomically replace the active ruleset for the authenticated plugin session.

Input:
- `schemaVersion: 1`
- `rulesetVersion`: bounded monotonic version/string
- `enabled`: boolean
- `rules`: bounded array of data-only rules

Each rule contains:
- stable unique `id`;
- `action`: `block` or `allow`;
- `category`: initially `ads` or `trackers`;
- canonical `domains`;
- finite `resourceTypes`;
- optional `thirdParty` boolean.

The host validates the entire payload, enforces limits, compiles it safely, and activates it atomically only after successful validation. Invalid input leaves the previously active ruleset unchanged and returns a structured error. The host must not partially activate a ruleset.

Success result:
- `accepted: true`
- `activeRulesetVersion`
- `acceptedRuleCount`
- `rejectedRuleCount: 0`

### `browser.request_filter.clear`

Remove the plugin's active ruleset and restore ordinary host request handling. The host must also clear rules automatically when the plugin is disabled, uninstalled, loses the capability, or its owning session ends. The plugin cannot keep filtering after stop acknowledgement or revocation.

### Status

A separate read-only status method may be added only if the host needs it for reliable UI feedback. Do not add broad diagnostics or request-history retrieval. Aggregate counts, if exposed, must be local, coarse and privacy-reviewed.

## 4. Host-owned matching semantics

The host receives its own internal request metadata and evaluates the active declarative ruleset before the request is dispatched. The plugin does not receive a per-request callback.

Minimum normalized matching inputs:
- destination hostname, canonicalized by the host;
- resource type from a fixed host enum;
- first-party/third-party classification derived by the host.

The host should not expose path, query, fragment, headers, body, cookies, credentials or full URL to the plugin. Domain matching is exact hostname or dot-boundary subdomain matching; arbitrary regex and executable predicates are prohibited.

Precedence:
1. Host-level user allowlist / site exception.
2. Matching plugin `allow` rule.
3. Matching plugin `block` rule.
4. No match means normal host request handling.

The host must document interaction with built-in browser protections and other future filtering providers. A plugin must not be able to override host security policy, mandatory browser protections, or user allowlists.

## 5. Safety, performance and lifecycle requirements

- **Fail open:** if the ruleset is missing, invalid, stale, unavailable, or exceeds its evaluation budget, allow normal browsing and record only a bounded local status reason.
- **No runtime callback per request:** compile rules once and evaluate inside a host-owned bounded engine to avoid plugin scheduling and IPC latency on every request.
- **Bounded input:** initial proposal limits: at most 10,000 rules and 1 MiB encoded ruleset; each domain token at most 253 ASCII characters; finite resource-type enum; no regex.
- **Bounded evaluation:** host must benchmark worst-case sets on supported devices and define enforceable CPU/memory limits before accepting the capability.
- **Atomicity:** new ruleset becomes active as one transaction; malformed or failed replacement preserves the last-known-good set.
- **Isolation:** rulesets are keyed by immutable plugin ID; one plugin cannot inspect or change another plugin's rules.
- **Consent:** capability is not pre-granted. First use requires explicit user consent; capability expansion requires renewed consent.
- **Revocation:** stop applying the rules before the next request after revocation; clear plugin rules and terminate pending management operations.
- **Recovery:** host exposes a user-owned pause/disable/clear action independent of plugin runtime.
- **Auditability:** report only aggregate local counts and a bounded reason/category; do not persist full URLs or browsing logs.

## 6. User controls and presentation

Protocol v1 panels are display-only and require an empty `actions` array. They cannot implement pause/resume or settings controls.

The minimum user controls should therefore be host-owned Plugin Management UI:
- global enable/disable;
- immediate pause/clear;
- per-site allowlist;
- clear status showing whether the plugin is active and the installed ruleset version.

The plugin may use the existing panel capability only for non-interactive status/explanations. Any richer settings API requires a separate proposal and review; it must not be smuggled into this filtering capability.

## 7. Security and privacy review questions

Before acceptance, the host owner/security reviewer must decide:
- exact browser request lifecycle point and whether all relevant request types pass through it;
- canonical hostname and third-party classification rules, including redirects, IDNs, localhost and private-network addresses;
- interaction with built-in protections, downloads, service workers, cache and browser navigation;
- how multiple filtering plugins are ordered or whether only one is permitted;
- hard CPU/memory/evaluation limits and device test coverage;
- whether per-site controls are host settings or part of a future versioned capability;
- local status retention and data deletion behaviour.

## 8. Required host acceptance evidence

Do not implement an adapter or claim blocking until all of the following exist in the host repository and are explicitly accepted:

- [ ] Owner approval of this exact capability proposal.
- [ ] Threat-model review and privacy review.
- [ ] Versioned capability catalogue entry and matching protocol method schemas.
- [ ] Host-owned broker enforcement and consent/revocation tests.
- [ ] Browser request-pipeline integration tests for block, allow, precedence and redirect cases.
- [ ] Fail-open tests for timeout, malformed rules, runtime stop, permission revocation and resource exhaustion.
- [ ] Performance benchmarks against supported Android devices and worst-case rule sets.
- [ ] Host UI for pause/disable/allowlist and recovery.
- [ ] Device evidence that the filtering hook covers the intended request classes without breaking normal browsing.

Until those gates pass, this remains a proposal. No host-repository change, capability request, runtime adapter, or real traffic filtering is authorised by this document.
