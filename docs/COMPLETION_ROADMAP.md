# SYNTAX Ad Blocker — Completion Roadmap

**Repository:** `PeareMichael/Syntax-add-blocker-plugin`  
**Branch:** `main`  
**Roadmap status:** Planned; Milestone 1 contract/design audits in progress; functional implementation not started  
**Scope:** Standalone external Ad Blocker plugin. No host-repository changes are included.

## Product completion definition

The plugin is complete only when it can be installed through an approved SYNTAX plugin workflow, apply clearly documented ad/tracker rules through an explicitly approved host capability, expose safe user controls, update trusted lists safely, recover from failures, and pass reproducible functional, security, performance, privacy, and compatibility tests. A design document or pure-logic test harness alone is not a completed blocker.

## Final product principles and safeguards

1. **Privacy by default:** no browsing-history collection, page-content collection, telemetry, or remote reporting by default. Any future opt-in must be specific, understandable, minimal, and separately reviewed.
2. **Transparent filter lists:** identify source, maintainer, licence, categories, version, update time, and integrity status. Do not silently install unknown lists.
3. **Safe update and recovery:** stage updates, validate before activation, retain a last-known-good snapshot, reject corrupt or rollback versions, and support recovery.
4. **Breakage recovery:** explain decisions locally where possible, provide per-site allowlisting and temporary pause, and make undo easy.
5. **Malicious-list defence:** parse data-only rule formats; reject executable content, unsafe constructs, malformed inputs, oversized lists, and pathological patterns.
6. **Accessible controls:** readable status, keyboard/screen-reader-friendly controls, clear labels, sensible defaults, and understandable category settings.
7. **Least privilege:** request only the minimum host capabilities; no broad page access, cookies, history, arbitrary scripts, shell/native execution, remote proxying, or sandbox weakening.
8. **Fail-safe behaviour:** uncertain, invalid, or timed-out rule evaluation must not break normal browsing; define and test a conservative fail-open policy.
9. **Explainable decisions:** show the category and rule/list responsible for a decision without exposing or transmitting sensitive page data.
10. **Performance budgets:** set measurable limits for rule count, parse time, match latency, memory, update size, and update frequency before implementation; test worst-case inputs.
11. **Deterministic and versioned rules:** version the rule schema and configuration, define precedence and migration, and keep the pure engine independent of host adapters.
12. **Supply-chain integrity:** pin dependencies, minimise dependencies, review licences, use reproducible builds where practical, and verify checksums/signatures where a trustworthy signing process exists.
13. **Safe defaults and user trust:** no hidden allowlist sales, paid exceptions, affiliate injection, or undisclosed network calls. No monetisation or external data sharing without separate explicit approval.
14. **Operational clarity:** document supported host/plugin versions, known limitations, list attribution, update behaviour, and how users disable/uninstall the plugin.
15. **No inflated claims:** distinguish tested rule-engine behaviour from actual host-level blocking. Do not advertise blocking, installability, compatibility, or security guarantees before evidence exists.

## Milestones and phases

### Milestone 1 — Contract audit and product design
**Phases 1A–1C**
- 1A: audit actual imported SDK, manifest schema, capability catalogue, lifecycle, packaging, and updater contracts.
- 1B: define plugin architecture, minimum permissions, rule schema/semantics, category model, precedence, allowlisting, controls, privacy, performance budgets, and threat model.
- 1C: document the exact missing host capability and prepare a narrow proposal if the existing contract cannot support filtering.
**Exit gate:** every API/permission is backed by repository evidence; design and threat model reviewed; no assumed host capability.

### Milestone 2 — First test deliverable: isolated rule-engine proof
**Phases 2A–2C**
- 2A: implement a small, host-independent, deterministic parser/validator for a deliberately limited data-only rule subset.
- 2B: implement pure matching and exception/allowlist precedence against synthetic request descriptors; no browser interception or page access.
- 2C: add fixtures and automated tests for block/allow matches, exceptions, category labels, malformed rules, duplicate/conflicting rules, size/complexity limits, and fail-open outcomes.
**First deliverable:** a runnable test suite and documented sample fixtures proving the pure rule logic behaves deterministically. It must not claim to block real traffic.
**Exit gate:** tests run in the repository and exact command/output are recorded; invalid/adversarial fixtures fail safely; performance ceilings are measured and recorded.

### Milestone 3 — Approved host integration and functional filtering
**Phases 3A–3C**
- 3A: owner reviews and explicitly approves the narrow host API proposal; host contract must expose the approved capability.
- 3B: implement a thin adapter from the tested pure engine to that exact documented host API, in this plugin repository only unless a separate host change is approved.
- 3C: verify real request filtering, allowlisting, pause/resume, category controls, and fail-open behaviour in a supported test environment.
**Hard gate:** if the host capability is unavailable or not approved, stop at the pure engine; do not invent or work around an API.

### Milestone 4 — Trusted lists, settings, and recovery
**Phases 4A–4C**
- 4A: integrate curated, attributable lists with explicit source/licence/version metadata and bounded updates.
- 4B: add staged validation, integrity checks, rollback rejection, last-known-good recovery, and offline/error handling.
- 4C: deliver accessible settings, global pause/resume, per-site allowlist, category toggles, local explanations, and breakage recovery.
**Exit gate:** update/recovery and user-control tests pass; privacy review confirms no undisclosed collection or transmission.

### Milestone 5 — Security, performance, compatibility, and release candidate
**Phases 5A–5D**
- 5A: adversarial parser/list tests, dependency and licence review, supply-chain checks, and privacy verification.
- 5B: benchmark normal and worst-case rule sets against the agreed CPU, memory, parsing, and matching budgets.
- 5C: verify supported SYNTAX/plugin versions, install/update/uninstall lifecycle, and regression behaviour in an approved test environment.
- 5D: prepare user documentation, limitations, attribution, release notes, and a release-candidate evidence report.
**Exit gate:** all required tests and compatibility checks have reproducible evidence; no critical/high unresolved security issues; release is still subject to separate owner approval.

## First test deliverable specification

**Name:** Ad Blocker Rule Engine Proof 0.1  
**Purpose:** establish that the core rule semantics can be tested independently before host integration exists.  
**Input:** synthetic request records and local, data-only rule fixtures.  
**Output:** deterministic match result with action, category, rule identifier, and reason code.  
**Required cases:**
- a matching advertising rule produces a block decision in the pure engine;
- a non-matching request produces no match;
- an explicit exception/allow rule takes precedence according to the documented ordering;
- category selection is deterministic;
- malformed, oversized, duplicate, unsupported, or adversarial rules are rejected or safely ignored;
- time/complexity limits are enforced;
- uncertainty or evaluator failure returns the documented fail-open result;
- identical inputs produce identical outputs.
**Not included:** network interception, page DOM access, cosmetic hiding, real browsing, host API calls, remote list downloads, or claims of effective blocking.
**Acceptance evidence:** source, fixtures, automated test output, typecheck/build output where applicable, and read-back verified commit SHA.

## Global completion gates

- Work remains in `PeareMichael/Syntax-add-blocker-plugin`; no host repository edits without separate explicit approval.
- Universal Diagnostics remains excluded.
- No release, publication, signing, deployment, installation, or external service activation without the required separate approval.
- Never report a phase complete without test evidence and repository read-back.
- Report progress by completed acceptance evidence, not by elapsed effort or documentation volume.
