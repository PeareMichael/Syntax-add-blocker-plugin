# Ad Blocker — Milestone 1

**Name:** Foundation and Filtering Design  
**Tracking issue:** https://github.com/PeareMichael/Syntax-add-blocker-plugin/issues/1  
**Status:** Not started  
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

## Acceptance criteria

- [ ] Imported SDK, manifest, and capability contracts audited and cited in the design.
- [ ] Versioned design covers plugin identity, architecture, rule semantics, user controls, privacy, security, and resource limits.
- [ ] Missing host capability precisely documented; proposal prepared if required.
- [ ] Feasible pure-logic tests/fixtures cover important valid and invalid inputs.
- [ ] Relevant checks executed and results recorded accurately.
- [ ] Repository changes read back and verified; no host repository changed.

## Dependency gate

Host-dependent filtering implementation cannot begin until the owner explicitly approves the proposed host API and the host contract exposes the approved capability.

## Current verified baseline

- Foundation import commit: `f6993e602a70404d677d02ad00384006e300d3c8`.
- Existing scope document says page-DOM access and network interception are absent from the imported capability catalogue.
- No active ad-filtering behaviour or installable package is currently claimed.
