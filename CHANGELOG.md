# Changelog

All notable changes to this marketplace and its plugins are documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and
plugin versions follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.2] — 2026-12-02

Add cribl-troubleshoot; deployment-context checks in cribl-product-skills

### Changed

- `cribl-product-skills` — SKILL.md updated, references/DEPLOYMENT-CONTEXTS.md added
- `cribl-troubleshoot` — SKILL.md added, references/FURTHER-READING.md added, references/context/CONTEXT-CLOUD.md added, references/context/CONTEXT-CONFIG.md added, references/context/CONTEXT-CORE.md added, references/context/CONTEXT-DISTRIBUTED.md added, references/context/CONTEXT-EDGE.md added, references/context/CONTEXT-PIPELINE.md added, references/context/CONTEXT-PROTOCOLS.md added, references/context/CONTEXT-SEARCH-LAKE.md added, references/examples/example-backpressure.md added, references/examples/example-pq-drain.md added, references/examples/example-worker-oom.md added, references/troubleshooting/COMMON-ERRORS.md added, references/troubleshooting/LOG-ANATOMY.md added, references/troubleshooting/METRICS-REFERENCE.md added, references/troubleshooting/PLAYBOOK-BACKPRESSURE.md added, references/troubleshooting/PLAYBOOK-CONNECTIVITY.md added, references/troubleshooting/PLAYBOOK-DATA-LOSS.md added, references/troubleshooting/PLAYBOOK-EDGE.md added, references/troubleshooting/PLAYBOOK-PERFORMANCE.md added, references/troubleshooting/PLAYBOOK-SEARCH-LAKE.md added, references/troubleshooting/PLAYBOOK-WORKER-HEALTH.md added, references/troubleshooting/TRIAGE-DECISION-TREE.md added

## [1.0.1] — 2026-12-01

Datadog + LogScale dashboard migration; skill credit in generated descriptions

### Changed

- `cribl-dashboard-builder` — SKILL.md updated
- `cribl-rest-collector-builder` — SKILL.md updated
- `cribl-search-packs` — SKILL.md updated
- `cribl-stream-packs` — SKILL.md updated

## [marketplace 1.1.0] — 2026-12-01

### Added

- `app-creation` — the Cribl App authoring plugin (`app-questions`, `app-brief`,
  `app-validate`, `app-implement`) is now installable from this marketplace:
  `claude plugin install app-creation@claude-cribl-core-plugins`. It is linked,
  not copied — the source stays in
  [claude-cribl-app-plugins](https://github.com/Cribl-Community/claude-cribl-app-plugins)
  and tracks its `main` branch.

## [1.0.0] — 2026-10-16

First public release of the `cribl-core` plugin.

### Added

- `cribl-product-skills` — answers Cribl product questions from the live official
  documentation index (`docs.cribl.io/llms.txt`), with a one-week local cache
  (`fetch_doc.py`), a Cribl Search KQL quick reference, and production gotchas.
- `cribl-dashboard-builder` — builds, tests, and deploys Cribl Search dashboards
  (native and Viz-Lab schemas), and migrates dashboards in from Splunk,
  Sumo Logic, Elastic/Kibana, and Grafana — including Splunk SimpleXML
  tokens, drilldowns, `depends` gating and geo maps
  (`references/splunk-xml-advanced.md`).
- `cribl-stream-packs` — authors and modifies Cribl Stream Packs, with helper
  scripts for offline validation (`pack-validate.py`), `.crbl` packaging
  (`pack-build.sh`), and JSON⇄YAML conversion.
- `cribl-search-packs` — authors and modifies Cribl Search Packs, including
  Dispensary publication standards.
- `cribl-rest-collector-builder` — generates Cribl Stream REST collector and
  event-breaker configs from vendor API documentation.

### Notes

This plugin's skills were developed and used internally before being packaged
for public release; `1.0.0` marks the start of this repository's version
lineage rather than the skills' first version.
