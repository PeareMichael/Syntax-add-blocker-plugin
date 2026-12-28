# Ad Blocker — Milestone 1

**Name:** Foundation and Filtering Design  
**Tracking issue:** https://github.com/PeareMichael/Syntax-add-blocker-plugin/issues/1  
**Status:** In progress — contract and tooling audits documented; owner approval gates remain  
**Repository:** `PeareMichael/Syntax-add-blocker-plugin` (`main`)

## Objective

Prepare a complete, security-conscious foundation for the standalone SYNTAX Ad Blocker plugin. This milestone defines what can be built safely and what host capability is required; it does not claim to deliver active ad blocking.

## Work packages

1. **Contract audit** — Read the imported SDK, manifest schema, capability catalogue, and lifecycle contracts. Record exact supported fields and APIs; do not invent permissions or interfaces.
2. **Plugin definition** — Specify plugin identity, manifest, minimum permissions, configuration, lifecycle, and compatibility requirements using verified contracts only.
3. **Filtering design** — Define deterministic rule syntax, parsing, matching, exceptions/allowlisting, precedence, and fail-safe behaviour.
4. **Filter-list security** — Define trusted provenance, integrity/authenticity checks, versioning, rollback protection, update limits, and malformed-input handling.
5. **Privacy and controls** — Define user-visible enable/disable controls, allowlisting, transparency, and a no-browsing-data-collection default.
6. **Host capability proposal** — Specify the narrow host-owned request-filtering and/or page-element filtering capability required. If no suitable API exists, prepare a proposal for explicit owner review.
7. **Validation** — Add feasible pure-logic tests/fixtures for parsing, matching, false positives, exceptions, malformed rules, and resource limits without simulating unavailable host integration.
8. **Evidence and closeout** — Run the relevant checks, record exact results, read back changed files, and report remaining gates.

## Security boundaries

- This remains a separately installed external plugin, not a built-in SYNTAX feature.
- All work stays in this repository unless the owner separately approves a host-repository change.
- No Universal Diagnostics code or diagnostics-specific material.
- No remote proxying, cookie access, browser-history access, arbitrary scripts, shell/native code, or sandbox escape.
- Do not collect or transmit browsing data by default.
- Do not claim blocking, installability, publisher trust, or runtime compatibility until each is independently verified.


## Quality improvements to design for

These are product-quality goals, not claims that the current host SDK already supports them. Each must be checked against the real host contract before implementation.

- **Layered protection:** support network/request rules first where a reviewed host API permits it; consider cosmetic element hiding only through a separately scoped, host-approved API.
- **Tracker protection:** distinguish advertising, tracking, analytics, and malware/phishing threat categories so users can choose protection levels.
- **First-party safety:** include conservative exceptions and clear per-site allowlisting; make it easy to see why a rule matched and undo a breakage.
- **Breakage explanations:** provide a local, privacy-preserving explanation of blocked/allowed decisions without collecting browsing history or sending page data.
- **Performance:** compile/index rules efficiently, bound list size and matching time, avoid unbounded regular expressions, and measure memory/CPU impact.
- **Reliable lists:** use curated, attributable sources; validate format and signatures/checksums as appropriate; stage updates, reject rollback/corruption, and retain a last-known-good list.
- **User control:** global pause/resume, per-site pause/allowlist, category toggles, clear status, and an accessible settings surface.
- **Safe defaults:** fail open for uncertain or malformed rules rather than breaking ordinary browsing; never weaken the host sandbox.
- **Test quality:** add positive and negative fixtures, false-positive regressions, adversarial malformed inputs, performance ceilings, and deterministic repeatable tests.
- **Maintainability:** version the rule format and configuration, document migration behaviour, and keep filter engine logic independent from host adapters.

### Suggested staged feature priorities

1. **Core:** reliable request filtering through approved host API, curated lists, allowlisting, pause/resume, safe updates.
2. **Trust and usability:** explainable decisions, category controls, local breakage explanations, easy recovery.
3. **Advanced protection:** cosmetic filtering and additional threat categories only when supported by separate reviewed host capabilities and measurable performance.
4. **Optional enhancements:** user-managed custom lists and import/export, only after validation and security boundaries are established.

## Additional safeguards

The design must also cover privacy-by-default operation, transparent filter-list provenance/licensing, staged updates and last-known-good recovery, local breakage recovery, malicious-list rejection, and accessible user controls. Further requirements include least privilege, explainable decisions, measurable performance budgets, deterministic/versioned rules, dependency and supply-chain hygiene, no undisclosed data sharing or monetisation, clear compatibility/limitations, and evidence-based product claims. These are design requirements, not implemented features.

The full phased completion plan and the first host-independent test deliverable are defined in [COMPLETION_ROADMAP.md](COMPLETION_ROADMAP.md).

## Acceptance criteria

- [x] Imported SDK, manifest, and capability contracts audited and cited in the design.
- [x] Design records plugin architecture, proposed rule semantics, user controls, privacy, security, and provisional resource limits; contract-dependent details remain gated.
- [x] Missing host capability documented; narrow proposal prepared for owner review.
- [ ] Feasible pure-logic tests/fixtures cover important valid and invalid inputs.
- [ ] Relevant checks executed and results recorded accurately.
- [x] Documentation changes read back and verified; no host repository changed.

## Dependency gate

Host-dependent filtering implementation cannot begin until the owner explicitly approves the proposed host API and the host contract exposes the approved capability.

## Contract audit record

The repository-level SDK, manifest schema, lifecycle, packaging-script, and updater-surface findings are recorded in [MILESTONE_1_CONTRACT_AUDIT.md](MILESTONE_1_CONTRACT_AUDIT.md). The detailed CLI, packaging, fixtures and validator dependency audit is recorded in [MILESTONE_1_PACKAGING_TOOLING_AUDIT.md](MILESTONE_1_PACKAGING_TOOLING_AUDIT.md); the current package workflow is not runnable because required contract assets and helper modules are missing. The read-only host contract review confirmed that the current host documents are drafts and do not define filtering. The narrow [host filtering API proposal](HOST_FILTERING_API_PROPOSAL.md) is prepared for owner review; no host integration is authorised. The diagnostics-free [Ad Blocker-owned validation design](AD_BLOCKER_CONTRACT_VALIDATION_DESIGN.md) records a safe validator boundary without selecting an unaccepted host contract snapshot.

## Current verified baseline

- Foundation import commit: `f6993e602a70404d677d02ad00384006e300d3c8`.
- Existing scope document says page-DOM access and network interception are absent from the imported capability catalogue.
- No active ad-filtering behaviour or installable package is currently claimed.
