# The Desk - Active Specs Manifest v1.2.9

**Status:** INACTIVE SUCCESSOR DRAFT. FINAL LOCK v1.2.8 must be active first; it remains active until Mike merges the change that selects this manifest. This draft is not self-activating.
**Date:** December 4, 2026
**Purpose:** Carry every v1.2.8 selection unchanged and add one owner: the Morning Show Format Amendment v0.1, which records Mike's December 3-4, 2026 decisions that The Desk is a personal morning show assembled from shared team segments.

The table is the complete proposed selection on activation:

| Document | Version | Status | Required by | Owns |
|---|---:|---|---|---|
| Technical Architecture | v1.0 | ACCEPTED / FROZEN | All builds | System boundaries, durable artifacts, lifecycle, persistence/lineage |
| ADR-001 Coverage Commissioning | 001 | ACCEPTED AMENDMENT | Builds 3-5 | Commissioning, enrichment, internal context retrieval |
| ADR-002 Application Runtime | 002 | ACCEPTED AMENDMENT | Build 1+ | TypeScript, Node.js 24 LTS, strict mode |
| ADR-003 Autonomous Operation & Operator Repair | 003 | ACCEPTED AMENDMENT | Build 1+ / launch | Autonomous operating model, READY review socket, repair authority/boundaries |
| ADR-003A READY & Repair-Attempt Semantics | 003A | ACCEPTED ADDENDUM | Builds 1-2 / launch | Evaluation/READY separation, fixture READY proof, child-attempt repair semantics |
| Operator Repair | v0.1.1 | ACTIVE | Builds 1-2 / launch | Natural-language feedback -> typed repair plan; READY repair child-attempt rule |
| Coverage Commissioning & Knowledge Readiness | v0.1 | ACTIVE, NO BUILD 1-2 IMPLEMENTATION | Build 3 | Coverage readiness |
| Claims Policy | v0.1.2 | ACTIVE | Builds 2, 6 | Claims, usage, grounding, required-attribution semantics, silent non-leak |
| Evidence Package | v0.2.2 | ACTIVE | Builds 2, 5 | Frozen evidence contract and consumer-exposure profiles |
| Showrunner Planning | v0.1.3 | ACTIVE | Builds 2, 5 | Mode/template selection, brief-owned program blocks, comprehension targets, closing synthesis |
| Writing Craft & Invisible Comprehension | v0.1 | ACTIVE - LAUNCH FORMAT | Builds 2, 6 | Craft standard, Craft Critic, semantic reinforcement, comprehension resilience |
| Writing | v0.2.3 | ACTIVE | Builds 2, 6 | Spoken text, bounded craft revision, speech texture, spans/gates subject to hash/span contract |
| Writing Build 1-2 Fixture-Profile Addendum | v0.2 | ACTIVE since v1.2.7 (addendum to Writing v0.2.3; version id `writing-fixture-profile-addendum-0.2`) | Builds 2, 6 | New fixed sixteen-key exposure-safe writer-view/2; unchanged legacy prediction/writer-view/1 semantics and v0.1 source bindings |
| Performance & Render | v0.1.4 | ACTIVE | Builds 2, 7 | Direction/render/takes/assembly, mechanical reroll rule, provider-call ledger relationship |
| Character Bible | v0.1.4 | ACTIVE | Builds 2, 5 | Character identity, ensemble relationships, shared object of concern |
| Reporting-Origin Amendment | v0.1 | ACTIVE since v1.2.8 (policy id `reporting-origin-0.1`) | Builds 2, 5, 6 | Mike's Dec 3, 2026 rule that every host position comes from the reporting; `forecast` claim kind; closing forward look; Receipts retirement (Mike, Dec 4, 2026); show-notes credits |
| Morning Show Format Amendment | v0.1 | SELECT ON REVIEWED ACTIVATION (policy id `morning-show-format-0.1`; narrow override of the clauses in its §12) | Builds 3-6 | Mike's Dec 3-4, 2026 personal morning show format: one listener edition of shared team segments at tiered lengths with bookends that never address the listener (Mike, Dec 4, 2026); tier blend; package default per team and window; club anchor scoped to segments |
| Engineering Standards & Security | v0.1.3-skeleton | ACTIVE SKELETON | Builds 1-2 | Engineering/security floor, staging/error-tracking proof, provider-call accounting |
| Hashing, Fingerprints & Text Spans | v0.1.6 | ACTIVE since v1.2.7 (base contract) | Builds 1-2 | All v0.1.5 mechanics retained; adds explicit writer-view/2 and context-v2/raw identities and successor source bindings, no legacy migration |
| Walking-Skeleton Contract Trace | v0.5.5 | ACTIVE IMPLEMENTATION CONTRACT | Builds 1-2 | Conformance/failure drills; Layer B fixture decisions 1-9 |
| Frozen Walking-Skeleton Fixture | v0.4.6 | ACTIVE EXECUTABLE CONTRACT | Builds 1-2 | CONFIG-330 corrected synthetic conformance/config/review/repair vectors, 398-row load, fixture audio, authority-resolution vectors and identity transition |
| Walking-Skeleton Coding Handoff | v0.5.5 | ACTIVE IMPLEMENTATION HANDOFF | Builds 1-2 | Exact Build-1/2 scope and completion gates |
| Lore Pipeline | v0.1 | LEGACY ONLY WHERE NOT SUPERSEDED; BANNER REQUIRED | Until Build 3 revision | Narrow legacy lore behavior only |
| Ingest & Digest | v0.1 | LEGACY ONLY WHERE NOT SUPERSEDED; BANNER REQUIRED | Until Build 4 revision | Narrow legacy ingest behavior only |
| Render Test Kit | prototype | TEST FIXTURE | Build 2 experiments | Provider capability experiments only |
| Implementation Readiness Closure | v1.2.6 | RETAINED PRIOR ACTIVATION CLOSURE | Builds 1-2 | Activation closure record; not implementation completion |
| Episode Input Package | v0.1 | SUPERSEDED | None | Historical only |
| Script Spec | v0.1 | SUPERSEDED | None | Historical only |

## Exact proposed source identity

| Source | Exact repository path | UTF8 bytes | Raw SHA-256 |
|---|---|---:|---|
| MorningShowFormat0.1 | Lock/02_ACTIVE_SPECS/The_Desk_Morning_Show_Format_Amendment_v0.1.md | 22204 | 14b46bcce7f4f1a44a52caaadccd65d87f2b7681b3a642c3a5e6dc5dd5e9fd1e |

The hash identifies the complete file bytes (UTF8, no BOM, LF line endings, one final LF). The amendment contains neither its own hash nor this manifest's identity. The ReportingOrigin0.1 identity in the v1.2.8 manifest, and the identities it carries forward, are unchanged.

## Precedence

General precedence is unchanged from v1.2.8. The amendment sits with the active successor specifications. For the clauses listed in its §12 only, it supersedes the named clauses of Showrunner Planning v0.1.3, Writing v0.2.3, Writing Craft v0.1, Evidence Package v0.2.2, Coverage Commissioning v0.1 and Character Bible v0.1.4. Every other clause of those owners stands. It does not edit Technical Architecture v1.0, any ADR, any Builds 1-2 fixture, pin or identity, or the Product Thesis. Its §9 Thesis wording needs Mike's separate approval, and its §10.2 names ADR-004 as required before assembly is built.

If another conflict with an active owner is found, surface it rather than generalizing the amendment.

## Policy references

For listener editions and team segments written under this selection, `morning-show-format-0.1` joins the required policy references after `reporting-origin-0.1`. Builds 1-2 writer inputs are unchanged.

## Activation

Activation is one coherent change Mike merges, which:

- adds this manifest and its companion README at their paths, preserving every v1.2.8 file;
- adds an activation record for v1.2.9;
- changes the authority pointers in `AGENTS.md` and the root `README.md` from 1.2.8 to 1.2.9.

This draft makes none of those pointer changes. Until that merge, v1.2.8 governs.

## Unchanged

Every unresolved item listed in the v1.2.8 manifest stays unresolved, plus Mike's review of the third Thesis replacement (§9), the minimum-length question (§14) and ADR-004 (§10.2). No runtime, provider, schema, migration, deployment or merge permission comes with this selection.
