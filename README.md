# SYNTAX Ad Blocker Plugin

A standalone, independently managed external plugin for SYNTAX. It is not built into the SYNTAX host application and is maintained in this repository.

## Foundation

This repository reuses the general-purpose SYNTAX Plugin Foundation SDK, manifest schema, package tooling, starter template, and security documentation. The source snapshot used is:

- Repository: `PeareMichael/Syntax-plugin-foundation`
- Source tree: `6e538ba529c82d43329ad592287beb252ab02a0e`

Universal Diagnostics code and diagnostics-specific documents/tests are intentionally excluded.

## Current status

**Foundation scaffold imported; Ad Blocker functionality is not implemented or installable yet.** The copied contract/tooling is a draft development foundation, not proof of compatibility with the current SYNTAX host.

## Host capability boundary

The foundation capability catalogue explicitly excludes page-DOM access and network interception. Therefore this plugin must not claim to block page elements, requests, trackers, or ads until SYNTAX provides and verifies a narrow, user-controlled host API for that purpose. It must not attempt to bypass the host sandbox or permissions.

## Local development

Install dependencies, then run:

```sh
npm install
npm test
```

Package creation and inspection are local tooling checks only. They do not establish publisher trust, host installation eligibility, or runtime execution.
