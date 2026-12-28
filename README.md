# SYNTAX Ad Blocker Plugin

A standalone, independently managed external plugin for SYNTAX. It is not built into the SYNTAX host application and is maintained in this repository.

## Foundation

This repository reuses the general-purpose SYNTAX Plugin Foundation SDK, manifest schema, package tooling, starter template, and selected security documentation. The source snapshot used is:

- Repository: `PeareMichael/Syntax-plugin-foundation`
- Source tree: `6e538ba529c82d43329ad592287beb252ab02a0e`

Universal Diagnostics code and diagnostics-specific documents/tests are intentionally excluded.

## Current status

**Foundation scaffold imported; Ad Blocker functionality is not implemented or installable yet.** The SDK source and focused SDK test suite are imported. The broader CLI/package tools are present as source, but their complete pinned-contract/fixture support has not yet been imported or wired into this repository. The [packaging/tooling audit](docs/MILESTONE_1_PACKAGING_TOOLING_AUDIT.md) records the missing dependencies; the [Ad Blocker-owned validation design](docs/AD_BLOCKER_CONTRACT_VALIDATION_DESIGN.md) describes a diagnostics-free repair path that remains gated on owner selection of an immutable host contract snapshot. Do not treat package creation as verified.

## Host capability boundary

The foundation capability catalogue explicitly excludes page-DOM access and network interception. Therefore this plugin must not claim to block page elements, requests, trackers, or ads until SYNTAX provides and verifies a narrow, user-controlled host API for that purpose. It must not attempt to bypass the host sandbox or permissions.

## Local development

Install dependencies, then run the focused SDK checks:

```sh
npm install
npm test
```

These checks cover the SDK type declarations and SDK unit tests only. They do not establish publisher trust, host installation eligibility, or runtime execution.
