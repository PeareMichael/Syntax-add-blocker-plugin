# Imported SDK Reference — Ad Blocker-Eligible Surface

**Purpose:** Record only the imported SDK operations relevant to the standalone Ad Blocker design.  
**Status:** Source reference, not host-runtime acceptance or integration proof.  
**Repository boundary:** `PeareMichael/Syntax-add-blocker-plugin` only.

## 1. Provenance and authority

The JavaScript implementation and TypeScript declarations under `packages/sdk/` were imported from the SYNTAX plugin foundation. Their protocol and capability assumptions are draft inputs. The current SYNTAX host contract documents remain unaccepted drafts; this file does not select or accept a host contract snapshot.

The exact source-level bounds, allowlists and lifecycle behavior are audited in [MILESTONE_1_CONTRACT_AUDIT.md](MILESTONE_1_CONTRACT_AUDIT.md). The imported package is not proof that an Android host transport, broker, installer, updater or capability grant is implemented.

## 2. Relevant SDK surface

The Ad Blocker design may refer to these existing imported operations only as bounded plugin infrastructure:

| SDK operation | Purpose | Ad Blocker design constraint |
|---|---|---|
| `presentPanel({title, body, severity})` | Ask the host to display a bounded panel | Display-only; not an interactive settings surface or filtering hook. |
| `getStorage(key)` | Read plugin-private JSON data | Store only minimal plugin settings/rule metadata; no browsing history or page content. |
| `putStorage(key, value)` | Write plugin-private JSON data | Respect SDK key, depth, member and serialized-size limits. |
| `deleteStorage(key)` | Delete plugin-private data | Use only for plugin-owned state. |
| `getHealthSummary()` | Read bounded host subsystem status | Optional status context only; never treat as an updater or filtering API. |
| `onLifecycle(listener)` | Observe validated lifecycle events | Respect start/stop, permission revocation and host-state changes; do not assume background execution. |
| `dispose()` | Release client listeners and pending work | Call during plugin shutdown. |

A capability declaration is not a grant. The host remains authoritative for permission decisions and may reject any request. The plugin must request no capability it does not actually need.

## 3. Lifecycle and update boundary

The imported SDK exposes lifecycle notifications for session start/stop, permission changes, host-state changes and a pending-update notification. A pending-update notification is not an update mechanism.

No imported SDK method provides package download, publisher trust, signature verification, update staging, activation, rollback, request interception, page access or element hiding. These functions must not be inferred from lifecycle events, private storage, panel presentation or health summaries.

## 4. Runtime constraints

The SDK is intended to communicate through an injected host-controlled transport. It does not itself provide Android, browser, DOM, network or filesystem APIs. Its bounded request/message/storage constraints are recorded in the contract audit; the Ad Blocker must remain within those bounds.

The panel API currently represents display-only presentation. The plugin must not claim to provide clickable pause, allowlist or category controls through that API. Such controls require an explicitly documented and approved host capability.

## 5. Non-goals

This reference does not:
- define or amend a host API;
- grant permissions or select an accepted contract snapshot;
- provide browser request filtering or cosmetic element hiding;
- implement package installation or updates;
- establish publisher identity or trust;
- authorise use of any imported SDK operation outside the table above;
- establish device compatibility or real runtime behavior.

**Implementation rule:** Keep the rule engine host-independent. Use the imported SDK only for the limited host services listed above, and only after the applicable contract and runtime are formally accepted and verified.
