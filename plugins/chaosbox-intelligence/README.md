# chaosbox-intelligence (OpenCode V2 plugin, first slice)

This read-only OpenCode adapter injects selected evidence from one validated,
operator-pinned chaosbox intelligence bundle. It supports evidence drill-down
and structured challenges for human review.

For synchronized intelligence, set `syncDirectory` to the operator-owned Chaosbox
sync directory instead of `bundle` and keep `scope` and `repo` explicit.
On each request, `chaosbox sync context` and `chaosbox sync evidence` read the
newest local PostgreSQL replica snapshot. For `sync context`, the adapter pins
the returned content digest (not filesystem metadata) and, on refresh failure,
retains the last-good packet for that exact query and marks it degraded (if none
exists, the session continues). `sync evidence` reads the current snapshot
directly and reports failure with no cache fallback. See
[peer synchronization](../../docs/PEER_SYNC.md) for enrollment
and the background worker. The read-only CLI process resolves PostgreSQL
connection settings via `CHAOSBOX_DATABASE_URL`; the adapter does not open
device or model keys.

## What it does

- **Selective injection:** a `context` hook derives bounded lexical terms from
  the latest user message and shells out to the configured mode's context
  command (`chaosbox intelligence context`, `chaosbox sync context`, or
  `chaosbox federation --config ... context`). The adapter invokes read-only
  commands and does not manage credentials; sync uses the configured PostgreSQL
  connection, and federation peers authenticate through SSH. It appends
  non-empty packets to the model call, marked as historical evidence. In
  bundle and sync modes, a failed refresh can still inject a degraded last-good
  packet for that exact request; the hook skips injection silently only when no
  usable packet is available.
- **Evidence drill-down:** `chaosbox_evidence` invokes the configured mode's
  evidence command (`chaosbox intelligence evidence`, `chaosbox sync evidence`,
  or `chaosbox federation --config ... evidence`) for source occurrences,
  contradictions, supersession, and typed receipts (federation returns
  permission-filtered relationships and receipt projections, not full receipts).
- **Challenges:** `chaosbox_challenge` validates and stores structured proposals
   (`incorrect` | `inapplicable` | `needs-scope-exception`). Humans resolve them
   (uphold, amend, supersede, scoped exception); challenges never change the bundle.
- **Shadow-mode capture:** when `shadowDir` is set, the adapter appends
   decision-moment excerpts to `<shadowDir>/sessions/<session>.jsonl` for later
   explicit `chaosbox intelligence extract|assess` runs. It skips excerpts
   quoting injected intelligence so plugin output never corroborates itself.
- **Status:** `chaosbox_status` reports the pinned bundle version, degraded
  state, and capture counts for pilot measurement.

## What it does not do

- No Jev calls, no credentials in the plugin, no writes to knowledge bundles,
  no TypeDB publication, no session-archive access.
- No injection into title/compaction/transient-generate requests.
- No automatic admission: shadow candidates are proposals only.

## Configure

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "plugins": [
    {
      "package": "./plugins/chaosbox-intelligence",
      "options": {
        "bundle": "/private/path/knowledge-1.json",
        "scope": "private:can",
        "repo": "canix",
        "limit": 5,
        "maxChars": 12000,
        "inject": true,
        "shadowDir": "/private/path/chaosbox-shadow"
      }
    }
  ]
}
```

See `opencode.example.jsonc`. Expose bundles only to callers authorized for
their scope. Scope labels are a visibility boundary, not an ACL.

## Operator workflow

1. Curate a bundle with the existing CLI (`extract` → `assess --live-jev`).
2. Pin it here; use `/chaosbox-context <terms>` for on-demand lookup.
3. The agent disputes records with `chaosbox_challenge`. Explicitly resolve
   its proposal under `<shadowDir>/challenges/`.
4. Promote shadow excerpts with the normal CLI. Before widening automatic
   injection, measure unsupported admissions, stale injections, challenge
   outcomes, latency, and spend.

## Verify

Run the adapter runtime tests with Node 24+. Nix CI runs the suite through
the `intelligence-plugin` check.

```sh
node --test test/*.test.mjs
```

## Project federation

Set `federationConfig` to an operator-owned federation client JSON and `repo`
to the shared project key. Select exactly one of `bundle`, `syncDirectory`,
or `federationConfig`. Federation needs no plugin-wide `scope`: each record
retains its provider/owner/scope and exact snapshot in its evidence handle.

Context reads use `chaosbox federation --config ... context`. Evidence uses
the exact `handle` object context returns. Injected text includes source statuses
and shared-origin groups. Federation has no last-good packet cache;
denied or offline peers cannot replay previously shared content.

See [the federation contract](../../docs/src/federation.md) for reciprocal
all-project grants between `can` and `dejana`, provider-only SSH endpoints,
backend provisioning, CLI/MCP use, and evidence disclosure boundaries.
