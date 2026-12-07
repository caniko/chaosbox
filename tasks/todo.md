# Compiler evidence and impact pilot

The checked pilot items below record historical results, not current
PostgreSQL or standalone package qualification.

- [x] Context receipt and protobuf normalization: reject stale source/config,
  escaping paths and malformed ranges; distinguish scoped locals, ambiguous
  targets and unresolved references. Verify with extract crate tests and real
  rust-analyzer/scip-typescript fixtures.
- [x] Capture/import CLI and publication: bracket explicit indexer execution,
  publish compiler facts with no decisions, persist anchors and bounded
  coverage through both stores. Verify CLI, pipeline and live TypeDB tests.
- [x] Workspace impact artifact: pin member builds and reviewed bridge evidence;
  return bounded impacted endpoints and scoped source-cited constraints;
  reject stale/missing members and wrong scope. Verify focused integration tests.
- [x] Real pilot: trace the plugin context-response consumer through Rust,
  packaging and Canix, record the applicable constraint, execute the impact
  query and document observed coverage and limitations.
- [x] Final checks: workspace tests, strict Clippy, changed-file treefmt,
  diff review and coherent local commits.
- [ ] Standalone Nix package check: realize `.#chaosbox` and verify the packaged
  workspace command with its bundled Git runtime and PostgreSQL readback.

Verification record: `docs/WORKSPACE_IMPACT.md`. Native workspace tests, the
opt-in plugin/CLI experiment, disposable TypeDB 3.13.0 readback and mdBook pass.
The historical query returned seven endpoints and one scoped constraint.
The TypeDB readback was superseded by PostgreSQL (`740de42`); the old Canix
bridge and revision-pin gate are obsolete (`ac16bcbe9`, `d8c5bb330` in Canix).

## Jev-first inference follow-up

- [x] Audit model call sites: graph decisions and memory admission already use
  typed Jev; the remaining general-purpose calls were the three research stages.
- [x] Add an operator-only native Jev Choice bridge using the pinned Rust client.
- [x] Replace research extraction, report and portfolio generation with finite
  choices, exact quotations, deterministic prose and visible abstentions/omissions.
- [x] Persist request-bound receipts and cumulative attempt/token budgets; remove
  OpenCode model sessions and credential copying from new research runs.
- [x] Verify Python behavior, native CLI validation, workspace tests, strict Clippy and an actual
  five-request synthetic Jev smoke; cache replay adds no requests.
- [x] Document inference policy, migration and uncalibrated quality boundaries in
  `docs/SESSION_RESEARCH_PILOT.md`.

## Strict Jev-only enforcement

- [x] Pin the production endpoint/model, disable redirects, and share exact
  model checks across fresh decisions, cache reuse, intelligence and publication.
- [x] Keep explicit offline fixtures distinct from live Jev output.
- [x] Replace Spark/generative continuation guidance with Jev-selected records
  and deterministic source-backed rendering.
- [x] Add credential-free `jev capabilities` and a research preflight before
  reserving attempts; replay successful cached receipts without invoking a CLI.
- [x] Run full native/Python tests, strict Clippy, formatting and docs checks.
- [ ] Qualify the exact standalone release package and verify its supported consumers.

2026-09-30 verification: 257 Rust tests pass (three existing opt-in tests remain
ignored), 57 Python tests pass, strict workspace/all-target Clippy, changed-file
treefmt, diff checks and mdBook pass. Regressions cover endpoint/model overrides,
redirects, fresh/cached/publication substitutions, research preflight, failure
accounting and offline fixture separation. Credential-free smoke confirms the
installed CLI fails preflight with zero reserved attempts, the current CLI
reports its policy and returns `auth` without provider access, and offline fixture
publication still succeeds. Artifact:
`/data/scratch/tmp/opencode/chaosbox-jev-only-smoke-je98erem/smoke.json`.

The historical package retry was blocked by a Canix evaluation lock, and the
installed Canix package did not carry the new CLI. Neither is a current gate.
The research runner can select the standalone binary with
`SESSION_RESEARCH_CHAOSBOX_BIN`. No deployment is claimed.

## Historical Graphify retirement and Canix cutover

The former Canix-managed package adoption and live Hermes verification gates
are obsolete, not passed: Canix `ac16bcbe9` retired the integration and
`d8c5bb330` removed the flake input. Standalone package qualification remains
open above. The original source cutover did not prove runtime cleanup or outcomes.

- [x] Repair scoped selection and forward source paths, privacy and destination consent.
- [x] Transfer Canix selection policy and helpers to Chaosbox-owned integration names.
- [x] Complete deterministic graph context/statistics and managed workspace/memory reads.
- [x] Implement deterministic PostgreSQL capture, publication and Hermes access wiring.
- [x] Complete bounded source-selected continuation/checkpoint rendering.
- [ ] Measure deployed coding, workspace and memory outcomes (not a cutover gate).
- [ ] Remove Graphify from Infernix, Canix and agent skills, including transitive inputs.
- [ ] Retire Graphify runtime state, PostgreSQL grants and workspace registration.

Initial facade verification: the scoped-selection regression failed before the
repair and the commands-crate Chaosbox tests pass after it. End-to-end facade
tests currently encounter a concurrent Canix dependency change: the locked
Fleetix crate lacks `fleetix::health`, imported by `publish_health.rs`.

The operator subsequently requested the default-branch source cutover and full
Graphify removal without deployment verification. That supersedes the previous
verification-before-retirement order. Local PostgreSQL SELECT-only capture and
continuation/replay checks passed before that instruction; no live Hermes
verification or deployment is claimed. Package pins and source retirement are
recorded in Canix's cutover commit.
