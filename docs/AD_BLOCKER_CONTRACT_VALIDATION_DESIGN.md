# Ad Blocker-Owned Contract Validation — Design and Approval Gates

**Status:** Design proposal only; no host contract snapshot selected or accepted.  
**Scope:** Standalone `PeareMichael/Syntax-add-blocker-plugin` repository.  
**Explicit exclusion:** Universal Diagnostics and all diagnostics-specific capabilities, fixtures, protocol messages and tests.

## 1. Decision

The Ad Blocker repository should own a small validation boundary rather than importing the source foundation's complete contract-validation module. The existing source-foundation validator is not an appropriate drop-in dependency: its fixture/catalogue graph includes diagnostics-specific capability and protocol cases, which are outside this project's scope.

Do not implement a validator against an assumed host version. The destination repository's copied schema and package tooling contain a 61-payload-file profile, while the host schema read during the read-only audit allows 200. The host documentation remains draft. The owner must first select the exact immutable contract commit and resolve this profile mismatch.

This document defines the shape and safety properties of a future validator without claiming that a particular draft is accepted.

## 2. Inputs and trust boundaries

A future validator must receive an explicit, immutable contract bundle selected by the project owner. It must not silently fetch `main`, follow a mutable branch, infer the current host version, or treat a copied schema URL as proof of acceptance.

The selected bundle should contain only the materials required by this plugin:
1. the selected manifest JSON Schema;
2. the selected host API compatibility/version rules;
3. the selected capability allowlist and capability-version definitions;
4. the selected package-format profile and resource ceilings;
5. a small Ad Blocker-specific fixture index and provenance record.

The bundle's provenance record must state the host repository, full commit SHA, relevant blob SHAs, contract version, package format, selection date, and owner-acceptance reference. Until these fields are approved and pinned, the validator remains blocked at contract selection.

No validator input may grant a plugin capability. The validator only checks declarations against the selected allowlist. The host remains the authority that grants permissions at runtime.

## 3. Layered validation model

Validation should be split into explicit stages with stable error codes. Each stage consumes bounded input and fails closed for package admission. This is local development/package validation only; it does not replace host-side validation.

### Stage A — Raw bytes and strict JSON

- Enforce the selected byte-size limit before parsing.
- Require UTF-8 without BOM.
- Reject invalid UTF-8 and duplicate object keys.
- Reject non-finite numbers and values outside JSON.
- Do not normalize or rewrite source bytes before computing the raw manifest digest.
- Bound nesting depth and object/array member counts according to the selected contract.

### Stage B — Schema structure

- Validate against the exact selected manifest schema.
- Reject unknown fields where the selected schema says they are forbidden.
- Do not patch the schema at runtime or relax limits to make a package pass.
- Record schema identity/provenance with validation output.

### Stage C — Semantic contract checks

Only checks actually specified by the selected contract may be enforced. Candidate checks, subject to that contract, include:
- canonical plugin and publisher identifiers;
- valid version syntax and ordered host API compatibility bounds;
- uniqueness of capability identifiers and capability/version pairs;
- every requested capability exists in the selected allowlist at the requested version;
- no dependencies where the selected v1 package profile prohibits them;
- entry path exists exactly once in the declared inventory;
- canonical relative payload paths and no path collisions;
- sorted, unique inventory entries;
- file count, per-file size and total payload ceilings;
- exact inventory-to-archive equality;
- exact byte length and SHA-256 for each payload.

Do not invent additional manifest fields, permissions, lifecycle hooks or capability names. If a rule is not present in the selected accepted contract, report it as unresolved rather than silently inventing a local host requirement.

### Stage D — Archive structure and binding

The package inspector must independently check ZIP metadata and package binding. It must not extract untrusted input to the filesystem as part of inspection. At minimum, it should reject unsafe or ambiguous paths, duplicate names, unsupported compression/flags, encrypted or special-file entries, undeclared/missing entries, metadata disagreement, oversized entries and malformed/truncated archives, in accordance with the selected package specification.

The inspector must distinguish:
- structural validity;
- manifest/schema validity;
- payload integrity;
- publisher-statement consistency;
- cryptographic signature validity;
- publisher trust;
- host installability.

These are separate results. A valid checksum is not publisher authentication. A present signature is not a verified signature. A verified signature from an unknown or revoked key is not trusted.

### Stage E — Publisher trust

The local development tool must not claim production trust. Until a separately approved publisher trust implementation exists, placeholder artifacts must remain visibly untrusted and non-installable. No private keys, signing secrets or recovery material belong in this repository or local validator configuration.

## 4. Ad Blocker-only fixture strategy

Do not copy the source foundation fixture index or validator unchanged. First create a minimal fixture set whose provenance is the selected contract bundle and whose subject matter is strictly plugin packaging/manifest validation.

Proposed fixture categories:
- one minimal valid manifest that requests no capabilities;
- one valid manifest requesting only a capability explicitly present in the selected accepted catalogue, if any is required by the example;
- unknown capability;
- unsupported capability version;
- duplicate capability declaration;
- unknown manifest property;
- invalid host API range;
- entry absent from inventory;
- duplicate inventory path;
- unsafe path/traversal;
- incorrect size or SHA-256;
- inventory/archive mismatch;
- dependency declaration when prohibited;
- invalid UTF-8, BOM and duplicate JSON key;
- archive duplicate entry, unsupported feature, truncation and limit overflow.

Every fixture should include a short rationale and expected stable error code. Fixtures must not include diagnostics report messages, diagnostics lifecycle events, diagnostics capabilities or unrelated sample plugins. Synthetic test data only; no real browsing data.

## 5. CLI integration

After contract selection and validator implementation are approved:
- `validate` should invoke the Ad Blocker-owned validator with an explicit pinned contract bundle.
- `package` should call the same validator before writing an archive.
- `inspect` should remain non-extracting and should report structural/integrity/trust statuses separately.
- `report` should either have a real, independently tested implementation with clear evidence provenance or be removed from the supported CLI surface until then. It must never accept a host pass assertion from local tooling.
- CLI smoke tests should cover success, stable failures, unknown options, missing inputs, output path containment and cleanup on failure.
- Python dependencies must be declared with reproducible versions/hashes or an approved lock strategy.
- The default test command should include the CLI and package suites only after their dependencies and fixture provenance are complete.

## 6. Error model

Use stable machine-readable error identifiers grouped by stage, for example:
- `E_JSON_ENCODING`, `E_JSON_DUPLICATE_KEY`, `E_JSON_LIMIT`;
- `E_SCHEMA_INVALID`;
- `E_CONTRACT_UNPINNED`, `E_CONTRACT_PROVENANCE`;
- `E_CAPABILITY_UNKNOWN`, `E_CAPABILITY_VERSION`;
- `E_MANIFEST_SEMANTIC`, `E_INVENTORY_MISMATCH`;
- `E_ARCHIVE_STRUCTURE`, `E_ARCHIVE_LIMIT`;
- `E_SIGNATURE_UNVERIFIED`, `E_PUBLISHER_UNTRUSTED`.

These are proposed local tool error labels, not host protocol codes or host API additions. User-facing messages should be concise; detailed local diagnostics must not include secrets or sensitive browsing data.

## 7. Non-goals and hard gates

This validator design does not:
- provide browser request interception or page-DOM access;
- install, activate, update or execute a plugin;
- establish publisher identity or trust;
- sign packages or create keys;
- change the host contract or capability catalogue;
- resolve the 61-versus-200 inventory limit without owner selection;
- import or test Universal Diagnostics;
- assert device compatibility or runtime behavior.

**Required owner decision before implementation:** select and accept the immutable host contract/package snapshot and explicitly resolve its manifest inventory ceiling. Once that decision exists, implementation can proceed entirely within this standalone repository, using only the selected Ad Blocker-relevant contract subset.
