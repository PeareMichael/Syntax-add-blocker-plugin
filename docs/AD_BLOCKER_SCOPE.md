# Ad Blocker scope and implementation gate

## Product boundary

- Standalone external plugin, separately installed and managed by SYNTAX Plugin Management System.
- No built-in SYNTAX feature or host-repository changes.
- Keep plugin code and data isolated to this repository and the plugin's host-managed namespace.

## Required capability before implementation

The imported foundation catalogue explicitly lists `page-dom` and `network` as absent capabilities. An effective content blocker requires a host-owned, privacy-reviewed mechanism for filtering page requests and/or hiding page elements. The plugin cannot safely implement those behaviours using the currently documented capabilities.

Do not use remote proxying, cookie access, browser history, arbitrary scripts, shell/native code, or sandbox escapes as workarounds.

## Next engineering gate

1. Reconcile the exact current SYNTAX host contract and supported capability catalogue.
2. If no suitable filtering capability exists, prepare a narrowly scoped host API proposal for explicit owner review; do not modify the host repository.
3. Define filter-list provenance, update integrity, privacy, resource limits, allowlisting, and user controls.
4. Implement only after the host capability is approved and available.
5. Add tests for matching correctness, false positives, malformed rules, resource limits, update integrity, and fail-safe behaviour.
6. Verify package compatibility against the pinned host contract before claiming installability.

## Status

Foundation import only. No ad-filtering behaviour, host compatibility, installability, or runtime execution is claimed.
