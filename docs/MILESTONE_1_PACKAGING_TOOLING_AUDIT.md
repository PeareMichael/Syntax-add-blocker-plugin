# Milestone 1 — Packaging CLI, fixtures and validation tooling audit

**Repository:** `PeareMichael/Syntax-add-blocker-plugin`  
**Branch:** `main`  
**Audit baseline:** `2ae1faf707922a832cbe25aa6329706ec8458681`  
**Status:** Source audit complete; package/CLI workflow is not runnable from this repository as committed.  
**Scope:** Standalone Ad Blocker only. No Universal Diagnostics implementation or diagnostics-specific feature work is included.

## 1. Executive result

The repository contains a substantial copied CLI and Python package-builder source, but its required contract validator, capability catalogue, fixture index, compatibility-report helper and Python dependency lock/list are absent. The root npm scripts do not wire the CLI smoke tests or package checks. Therefore the documented package workflow is currently incomplete and must not be described as working.

The missing validator cannot safely be copied unchanged from the source foundation: it imports diagnostics-specific protocol fixtures and asserts a capability catalogue containing `diagnostics.report.present`. This project explicitly excludes Universal Diagnostics. A minimal Ad Blocker-owned validator and fixture subset would need to be prepared against an owner-selected, immutable host-contract snapshot, with diagnostics-specific material excluded.

No source implementation was changed by this audit. No package was built, inspected, installed or signed, and no CLI test was run.

## 2. Files present in the Ad Blocker repository

The following paths were fetched from `main` and inspected:

| Path | Blob SHA | Audit finding |
|---|---|---|
| `tools/syntax-plugin.mjs` | `af813f480d650729b3ad7b124f9681232d16dea8` | CLI dispatcher exposes create, validate, package, inspect and report commands. |
| `tools/package_plugin.py` | `7ec40d24bdc5cbb5918112026a1f9124d17d9aca` | Deterministic local ZIP builder and non-extracting inspector; requires Python modules and missing local contract assets. |
| `tools/validate_manifest.py` | `821c6bbdb8ccf7d9e51595f30f4e461f21acbcb2` | Imports absent `validate_contracts.py`; loads absent `contracts/plugin-capabilities.json`. |
| `tools/smoke-package.mjs` | `268aa3a2c60e18bcf457aeca3dd08a3665f16029` | Expects an absent `foundation-demo` template and absent compatibility-report helper. |
| `tools/smoke-starter.mjs` | `27709e8ee460a80e70f03634b19880ab2bea3649` | Exercises starter creation and validation, but validation dependency is missing. |
| `docs/PACKAGING_AND_INSPECTION.md` | `f7355e60cc7b26eebdaf6c18454837c23b804446` | Documents a local placeholder-signature workflow, not production admission. |
| `docs/contracts/PLUGIN_PACKAGE_SPECIFICATION.md` | `b303e15d68973fdad138a969632daa814d510599` | Draft package format `syntax-plugin-zip/1`; not an accepted host contract. |
| `docs/contracts/PUBLISHER_TRUST_AND_UPDATE_SECURITY.md` | `7e64aaa9ad64197961f5941c3c34fd26a5f1d7ed` | Publisher trust, key lifecycle and anti-rollback remain draft design. |
| `schemas/plugin-manifest.schema.json` | `b840bf6d00a87a78e21b5163f8fd1096f1254233` | Local copied schema limits inventory to 61 entries. |

The existing template tree contains only `templates/minimal/README.md` and `templates/minimal/plugin/main.js`. The CLI generates `manifest.json` during `create`; it does not use a checked-in template manifest.

## 3. CLI command flow and dependency gaps

### `create`

The Node CLI reads the minimal template's README and plugin entry source, generates a starter directory and writes a manifest with a single `plugin/main.js` inventory entry. It reports that the result is unsigned development source and that no package, publisher trust or host installation has been created.

This command is source-present. Its smoke test also invokes `validate`, which is blocked by the missing validator dependency described below.

### `validate`

The Node CLI launches `tools/validate_manifest.py`. That script imports `validate_contracts` and loads:

- `schemas/plugin-manifest.schema.json` (present);
- `contracts/plugin-capabilities.json` (absent).

The imported module `tools/validate_contracts.py` is absent. Therefore manifest validation cannot complete in this repository as currently committed.

### `package` and `inspect`

The Node CLI launches `tools/package_plugin.py`. The Python source imports:

- `rfc8785`;
- `jsonschema`;
- local `validate_contracts`.

It also reads:

- `contracts/plugin-capabilities.json`;
- `contracts/fixtures/fixture-set.json`;
- the local manifest schema;
- the local project payload and manifest.

The first two contract assets and the imported validator are absent. Python dependencies are not declared in a repository requirements file or npm script. As a result, the package and inspection commands are not runnable from this repository in a reproducible, self-contained way.

The builder refuses ordinary signing and only permits an explicit `--test-only-placeholder-signature` path. That path writes 64 zero bytes, uses `keyId=test-only-no-key`, and reports the result as `TEST_PLACEHOLDER_NOT_A_SIGNATURE`, `NOT_EVALUATED` publisher trust and `hostInstallable=false`. It does not sign, verify publisher identity, install or execute plugin code. This is an important safety boundary and must be preserved.

### `report`

The Node CLI delegates to `tools/compatibility_report.py`, which is absent from the destination repository tree. The package smoke test also requires this helper. The command therefore has a missing implementation dependency.

## 4. Test and fixture audit

The destination repository tree has no `contracts/` directory and no `tools/test/` directory. Its only test file is `packages/sdk/test/sdk.test.js`. The root `package.json` contains only:

- `npm run typecheck:sdk`;
- `npm run test:sdk`;
- `npm test`, which runs those two SDK checks.

Neither `tools/smoke-starter.mjs` nor `tools/smoke-package.mjs` is included in any npm script. No package CLI, manifest CLI, fixture conformance, hostile ZIP or deterministic-build suite is wired into the repository's default test command.

The package smoke test expects:
- `templates/foundation-demo` (absent);
- `tools/compatibility_report.py` (absent);
- contract source commit `293baa3555d3292b93427fbc203b01d3415c805f`;
- fixture-set blob `6cd090451842b570551f11acedbfa0e1605712de`.

The last two values are hard-coded provenance expectations in the smoke test, not proof that the corresponding contract files are available in this repository.

The source foundation's shared fixture set is draft and includes diagnostics report protocol fixtures and diagnostics lifecycle events. Its validator imports a catalogue that includes `diagnostics.report.present`. Importing that validator and fixture index wholesale would violate the Ad Blocker project's explicit diagnostics exclusion. Do not copy that validator or the whole fixture set unchanged.

## 5. Package-format and trust findings

The local package specification describes `syntax-plugin-zip/1` as a draft. Its relevant proposed limits include 25 MiB compressed package, 61 payload files, 5 MiB per payload file, 25 MiB total expanded payload, 100:1 expansion ratio, 64 KiB manifest and 16 KiB publisher statement. These are design ceilings, not proven device/security guarantees.

The Python builder has corresponding constants, a non-extracting inspector, canonical payload path checks, exact inventory/hash checks, ZIP local-header/central-directory consistency checks and rejection of several unsafe ZIP features. This is source-level design evidence only. The missing dependencies and absence of a runnable adversarial suite mean the implementation has not been validated in this repository.

The publisher trust design explicitly states that no production publisher key is enrolled or used. Placeholder signatures are not publisher authentication. Production signing, trust-anchor distribution, key rotation, revocation, compromise recovery and anti-rollback require separate implementation and owner approval.

## 6. Contract pin and schema drift

The copied packaging documentation refers to `syntax.plugin-host 0.2.0-draft` at host commit `293baa3555d3292b93427fbc203b01d3415c805f`. The package tool imports `PIN` and `HOST_API` from the missing validator; the source-foundation validator associated with this tooling pins that same commit and host API `1.1.0`.

The copied manifest schema allows at most 61 inventory records. The current host schema read during the earlier read-only contract audit allows 200. The package specification and builder currently retain the 61-file draft profile. This is a material compatibility decision, not a cosmetic difference. Do not silently raise the local schema or builder limit: first select and accept the exact host contract snapshot, then update schema, builder, fixtures and tests together.

The current host contracts remain drafts. A version string or copied schema does not establish runtime support, accepted package compatibility or installability.

## 7. Safe next implementation sequence

1. Obtain owner selection/acceptance of the immutable host contract snapshot to target. Do not change the host repository.
2. Create an Ad Blocker-only contract subset in this repository: only the manifest schema and capability catalogue actually needed by the plugin, with no diagnostics capability or diagnostics fixture references.
3. Implement a small strict validator owned by this repository. It should validate strict UTF-8/duplicate-key rejection, schema, capability allowlist, SemVer range, canonical payload paths, exact inventory and hashes. It must not import diagnostics-specific modules or test data.
4. Decide whether to retain the 61-file package profile or adopt a later accepted profile; align schema, package builder constants and tests in one reviewed change.
5. Add only relevant language-neutral manifest/package fixtures for this plugin. Keep hostile ZIP corpus generation separate from production trust claims.
6. Add pinned Python dependency declarations and a deterministic setup/test command.
7. Repair the report helper or remove the report command from the documented CLI until a standalone evidence-report design is accepted.
8. Add CLI smoke tests and package-inspector adversarial tests to the repository's test scripts. Verify deterministic output across two independent builds.
9. Keep real signing, publisher enrolment, host installation, update delivery and browser filtering blocked behind their own approval and host/device evidence gates.

## 8. Execution result

- Repository source audit: complete for the paths listed above.
- CLI/package build: not run; required modules and contract assets are absent.
- Manifest validation: not run; imported validator and capability catalogue are absent.
- Package inspection: not run; package command dependencies are absent.
- Smoke tests: not run; their dependency chain is incomplete.
- SDK tests/typecheck: not run during this packaging audit.
- No host repository files were changed.
- No Universal Diagnostics source, fixtures or functionality were added to the Ad Blocker repository.

This document records source and repository-tree evidence only. It does not claim a working CLI, valid package, trusted signature, host compatibility, installability or browser filtering.
