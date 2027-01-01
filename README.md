# CAIN-42 Open-Core Roadmap (Public)

## Current technical status — January 1, 2027

CAIN-42 is an AGI research and development platform by FIRME AI CORPORATION.
**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · Sustained second-order RSI: NOT ESTABLISHED.**

Roadmap items are not assertions of release or pilot readiness. The checkpoint fixture did not deploy an independent witness, open a customer pilot, or publish the private MCPGate runtime.

Grokbot's owner-commissioned Scan 23 passed 7/7 on December 30, 2026, on the public-evidence scope only. It is not a security or release certification or scientific replication. Private engines were not tested. Class E independent scientific replication remains open; the signed external KSR-81R frozen-engine rerun is Class D.

Directive 004 reached **Level 3 witness-observed completion** for one harmless MCPGate operation using scoped permits, authenticated witness communication, signed receipts and offline verification. The witness and evaluator shared one administrator. Directive 005 added local checkpoint, trust revision, revocation and replay checks. Neither established independent administration, cross-host trust, Level 4, or a customer production deployment. Compromised-executor and out-of-band execution risks remain unresolved.

[Dated evidence, benchmark conditions, limitations and reproduction commands](https://github.com/cainstudio/cain-42-public-evidence/blob/488458870c2714f6744527b417150028716df292/evidence/2027-01-01-research-and-engineering.md).

**Status:** active execution. This roadmap is public evidence of planned work; items move only when released/verified.

## Released (current)
See https://github.com/cainstudio (open-core repos). Flagships: FALSEWORK, PROOFLOOP, KEYSTONE. Plus MCPGate, AETHER-33, Quorum Audit, SJC cores, agent-safety cores, governance/evidence cores, runtime guards.

## Cross-cutting (do first)
- [ ] Unify on `cain42-evidence-core` receipt schema (signed Ed25519, hash-chain, JSONL/SIEM/OTel export).
- [ ] Ship `cain-gate` CLI + shared policy schema package (one config model across gates).
- [ ] Add conformance tests: every product emits verifiable decision receipts + stable JSON schema.

## Per-product upgrades
- [ ] FALSEWORK: more rules (mock misuse depth, unreachable asserts, snapshot abuse), Python+JS/TS parsers, SARIF output, baseline suppression.
- [ ] PROOFLOOP: signed bundles, CI PR comment action, artifact upload, multi-command cases.
- [ ] KEYSTONE: fix CI flake, stronger sandboxed command runner, FALSEWORK integration, signed attestations.
- [ ] MCPGate/ActionGate/Containment: real enforcement adapters (stdio MCP proxy, bwrap/seccomp), policy simulation, dry-run, signed decisions.
- [ ] AETHER-33: encryption-at-rest, key rotation/KMS hooks, semantic index optional, signed import/export provenance.
- [ ] LeakGuard/PII/Context Guard: rule packs, entropy detectors, file/git diff mode, red-team corpus, false-positive tuning.
- [ ] DriftGuard/ToolDef Review: signed pin registry, watcher mode, CI action, schema-semantic diff.
- [ ] Quorum/Approval/Lease/Mandate: persistent store, signed approvals, expiry/notification hooks, audit export.
- [ ] Receipts/Provenance/Passport: Ed25519 signatures, verification CLI, cross-product linking.
- [ ] All: Python 3.10–3.14 CI green, fuzz/property tests, SDKs (TS/Go), SBOM, threat model per product.

## Next products to release (20)
- [ ] Prompt Firewall Core
- [ ] Agent Session Audit Core
- [ ] Tool Allowlist/Registry Core
- [ ] Data Residency/Boundary Core
- [ ] Output Redaction Core
- [ ] Change Freeze/Deploy Guard Core
- [ ] Human Approval Slack/CLI Bridge Core
- [ ] Eval Regression Gate Core
- [ ] Model Routing Policy Core
- [ ] Incident Evidence Bundle Core
- [ ] SBOM/License Gate Core
- [ ] Secret Rotation Receipt Core
- [ ] Agent Kill-Switch Core
- [ ] Sandbox Profile Core
- [ ] MCP Proxy Core
- [ ] Signed Prompt Pack Core
- [ ] Dataset Lineage Core
- [ ] Canary Rollout Guard Core
- [ ] SLO/Health Gate Core
- [ ] Access Review Core

*CAIN-42 STATUS: AGI NOT ESTABLISHED · RSI EXPERIMENTAL.*
