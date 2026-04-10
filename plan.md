# Plan: Tree Conversations for Codex (pi-mono-inspired)

Port pi-mono's branching/navigation/summarization **UX** into codex while keeping codex's storage/replay architecture. Goal: `/tree`, `/fork`, non-destructive navigation from historical points, optional summarize-on-navigate, labels/aliases. No merges.

This plan targets **pi-like UX parity**, not byte-for-byte storage/runtime parity with pi.

## Current state (reference)

- **Architecture**: `codex-rs/` workspace. TUI (ratatui) ↔ `app-server` (JSON-RPC, in-process) ↔ `core` (agent loop, LLM client) ↔ `rollout` (JSONL + SQLite state DB).
- **History**: linear `Vec<ResponseItem>` in `ContextManager` (`core/src/context_manager/history.rs:34`), append-only.
- **Already exists**:
  - `ThreadFork` — `app-server/src/codex_message_processor.rs:4271`, snapshots at Nth user message, writes new rollout file with `forked_from_id`.
  - `ThreadRollback` — `:3198`, truncates N turns logically.
  - `ThreadCompactStart` + `core/src/compact.rs` — LLM-driven in-place compaction.
- **Missing**: in-memory tree, branch switcher UI, branch labels, branch-scoped summaries, fork granularity below "Nth user message".

## Design decision: keep fork-per-file

Do **not** adopt pi-mono's single-file-with-parentId layout. Keep codex's one-rollout-per-thread model. Union branches via `forked_from_id` + state DB queries. Rationale: avoids a wholesale storage rewrite, keeps append-only guarantees, and reuses existing resume plumbing.

The "tree" is therefore a DAG of rollout files linked by `forked_from_id`, with fork points recorded as `(parent_thread_id, parent_entry_id)` where `parent_entry_id` names a **durable boundary in the parent's effective history**.

That fork-point provenance must be persisted in the child rollout itself, with SQLite/state DB acting as an index/cache rather than the sole source of truth.

### Explicit non-goal: pi storage/runtime parity

This design intentionally does **not** try to reproduce pi's internals:
- no single session file with `id` / `parentId` tree nodes
- no cheap in-place leaf switching inside one persisted history
- no assumption that labels/summaries are just more entries in one shared session log

Instead, codex should emulate the important UX semantics on top of its native thread/rollout model.

## Intentional semantic differences from pi

These differences are expected and acceptable unless they block the UX goal:

- **Branches remain separate persisted threads/files.** Pi switches a leaf inside one session tree; codex switches between related rollout-backed threads.
- **Historical navigation usually means fork + resume.** Pi can move a leaf pointer in place; codex usually must resolve a fork point, possibly create a child thread, and reload session state.
- **Persistence stays codex-native.** The UX should feel like pi, but storage can differ as long as provenance is explicit and behavior is predictable.
- **Parity means visible behavior parity first.** Choices, outcomes, and safety guarantees matter more than matching pi's exact internal data model.

## Hard constraints

- **Legacy rollouts stay readable.** Adding `entry_id` must not make pre-upgrade JSONL unreadable. Readers need a read-compatible format, plus an explicit read-side upgrade/backfill path before any entry-addressed mutation on a legacy thread.
- **Legacy `entry_id` backfill must be deterministic and persisted.** Once a legacy thread is upgraded/backfilled, the same historical entries must keep the same ids across reloads/restarts before child fork provenance can rely on them.
- **Fork targets come from effective history, not raw append-only storage.** Rollback markers must be applied before surfacing or resolving branch targets.
- **Compacted effective history must remain addressable.** If `effective_history()` can surface reconstructed items from compaction outputs, those surfaced boundaries need stable ids too; otherwise compacted spans must be explicitly non-navigable.
- **Initial fork points stay at durable boundaries already modeled by storage/reconstruction.** No mid-assistant or mid-tool forks until explicit persisted boundary metadata exists.
- **`summarize: true` is all-or-nothing.** No visible child thread until summary generation and branch creation both succeed.
- **Navigate/fork summarization must not mutate the source thread.** Cancelable branch summarization requires an isolated, non-persisting summarization path.
- **History-derived navigation and existing-branch checkout must be unambiguous.** Public RPCs must not infer a destination branch from an ambiguous fork point.
- **Public navigation APIs must enforce server/core turn safety.** Public RPC callers must not be able to navigate/fork from an actively mutating thread unless the server itself has serialized that transition safely.
- **Navigate/checkout must preserve atomic attach semantics.** Snapshot delivery and event-stream attachment must provide the same no-missed-events guarantee as existing atomic resume flows.
- **Labels/aliases must be durably persisted outside SQLite.** Rollout metadata is the source of truth; DB/indexes are derived caches.
- **Cache/index recovery must be explicit.** If SQLite lags rollout metadata, reads must have a defined repair path instead of silently hiding durable labels/aliases.
- **Public v2 list RPCs should be paginated with stable ordering.** New tree/branch/fork-point list methods should use explicit keyset-style ordering/cursor semantics so concurrent mutations do not silently skip or duplicate entries.

## Implementation approach

Make the changes in the most upstream-friendly way possible so the branch stays reviewable and minimizes conflict risk with future upstream work:

- prefer **small additive changes** over broad rewrites
- prefer **new RPCs / new metadata fields / new helper modules** over changing existing semantics of `thread/fork`, `thread/resume`, `thread/rollback`, or compaction paths
- keep rollout changes **read-compatible and append-only** where possible
- for **mutable metadata** (for example labels / aliases), prefer append-only persisted updates over in-place file rewrites; use the existing thread-name persistence pattern as the model for how durable metadata changes should flow
- treat SQLite/state DB as a **derived index**, never the only durable store for new tree metadata
- isolate compatibility/backfill logic into dedicated helpers instead of sprinkling legacy conditionals through hot paths
- keep high-churn files (`codex_message_processor.rs`, `thread_manager.rs`, TUI app/session adapters) as thin orchestration layers where possible; push new logic into focused helper modules
- isolate new TUI behavior in new modules/widgets instead of growing central orchestration code more than necessary
- reuse existing abstractions (`ThreadFork`, rollout reconstruction, thread summaries, listener/resubscribe plumbing, existing thread response/session-state shapes) rather than plumbing new state through many layers
- preserve existing request/response contracts unless there is a correctness reason to introduce a new explicit API; when semantics differ, make that difference **explicit in API shape** instead of hiding it behind overloaded parameters
- prefer fail-fast server behavior over clever fallback when correctness is uncertain (active turn guard, unknown legacy fork point, non-forkable compacted spans, alias conflicts)
- stage the work so each phase can land independently with tests, keeping long-lived divergence from upstream as small as possible
- do the implementation work on a branch pushed to a GitHub fork under `dvic`, not directly on upstream, so review/iteration can happen with minimal coordination and minimal upstream branch churn

## Phases

### Phase 1 — Effective history + compat + tree RPCs

Files:
- `codex-rs/protocol/src/*`
  - Add `entry_id` to newly written rollout items.
  - Preserve stable ids through compaction-derived/reconstructed history too (including any persisted replacement history used by `effective_history()`).
  - Make old records deserialize without it.
  - Add an explicit read-side compatibility/backfill path before any entry-addressed mutation.
  - Make legacy backfill deterministic and persistent before any child stores `parent_entry_id` provenance.
- `codex-rs/core/src/codex/rollout_reconstruction.rs`
  - Add a rollback-aware `effective_history()` / `forkable_boundaries()` helper.
  - Reuse it from rollback, truncation, and navigation paths so fork semantics stay aligned.
- `codex-rs/app-server-protocol/src/*` — new RPCs:
  - `ThreadTreeListParams { root_thread_id, cursor, limit } -> ThreadTreeListResponse { data, next_cursor }`
    - define stable ordering/cursor semantics explicitly (keyset pagination over a deterministic sort)
  - `ThreadForkPointListParams { thread_id, cursor, limit } -> ThreadForkPointListResponse { data, next_cursor }`
    - define stable ordering/cursor semantics explicitly (keyset pagination over a deterministic sort)
  - `ThreadNavigateParams { thread_id, entry_id, navigation_mode, cancellation_token? } -> ThreadNavigateResponse`
    - `navigation_mode`:
      - `fork_without_summary`
      - `fork_with_summary`
      - `fork_with_custom_summary { instructions }`
    - `ThreadNavigate` is for **history-derived non-destructive navigation** only; it always returns the authoritative post-navigation session snapshot for the resulting thread
    - `ThreadNavigateResponse` should include enough to rebuild `ThreadSessionState` in one round trip. It should likely mirror `thread/resume` / `thread/fork` response data plus navigate-specific fields:
      - `result_thread_id`
      - `root_thread_id`
      - `created_new_thread`
      - `fork_point_entry_id`
      - thread/session config needed for re-subscription + rehydrate (`model`, `model_provider`, `service_tier`, `cwd`, `approval_policy`, `approvals_reviewer`, `sandbox`, `reasoning_effort`, rollout path if applicable)
      - thread summary / turns payload needed for immediate UI rebuild
      - optional `editor_seed_text` when navigation targets an editable user entry
      - any summary/provenance fields needed for resume + re-subscription
    - if `cancellation_token` is provided, the server must offer a real cancellation path for in-flight summarize-on-navigate work (for example same-token replacement or a dedicated cancel operation), so TUI abort is not merely client-local
  - `ThreadCheckoutParams { target_thread_id } -> ThreadCheckoutResponse`
    - destination-keyed switch to an already materialized branch/thread
    - response should use the same authoritative session snapshot shape as `ThreadNavigateResponse`
    - delivery must reuse the same atomic snapshot+attach mechanism as existing no-missed-events resume flows
  - `ThreadBranchListParams { thread_id, cursor, limit } -> ThreadBranchListResponse { data, next_cursor }`
    - define stable ordering/cursor semantics explicitly (keyset pagination over a deterministic sort)
    - include enough branch identity/provenance for clients to choose among multiple children of the same fork point
  - `ThreadLabelParams { thread_id, target, label } -> ThreadLabelResponse`
  - `ThreadAliasSetParams { thread_id, alias } -> ThreadAliasSetResponse`
- `codex-rs/app-server/src/codex_message_processor.rs`
  - Add handlers.
  - Reuse `ThreadFork` internals where possible.
  - Reject `entry_id`s that are not present in `forkable_boundaries()`.
  - Enforce a server/core invariant for `ThreadNavigate`: reject (or explicitly serialize) navigation/fork while a turn is active.
  - Serialize the full summarize+fork operation against the source thread so no turns can be appended between validation, summarization, provenance capture, and child creation.
  - Reuse the existing atomic resume/attach machinery for snapshot delivery + listener attachment rather than inventing a weaker navigate/checkout flow.
  - Prefer fail-fast semantics so callers interrupt first and retry, rather than racing unstable history.
- `codex-rs/rollout/src/state_db.rs`
  - Index `forked_from_id` + `fork_point_entry_id`.
  - Mirror child-rollout provenance metadata.
  - Index branch/thread aliases separately from node labels.
  - Backfill durable rollout-owned labels/aliases into indexes.
  - Define cache recovery explicitly: startup reindex/backfill, plus targeted read-through repair/fallback for alias checkout / label lookup misses.
  - Query `children_of(thread_id)`.

Deliverable: `codex tree list <thread>` CLI subcommand prints an ASCII tree. No UI yet.

### Phase 2 — Durable fork points + labels

- Extend `ForkSnapshot` beyond `TruncateBeforeNthUserMessage` to `ForkAtEntryId`, but **only** for entry IDs surfaced by `forkable_boundaries()`.
- Persist exact fork provenance in the child rollout metadata as well as the DB index: parent thread id, parent entry id, and any source/target summary provenance needed for reconstruction.
- Add a compatibility path for legacy forks that only have `forked_from_id`: derive `parent_entry_id` when safely possible, otherwise represent the fork point explicitly as unknown rather than inventing lineage.
- Initial support stays limited to currently durable turn boundaries.
- If assistant-level branching is still desired later, first persist explicit boundary markers, then expose only those markers as fork targets.
- Keep two related but distinct concepts:
  - **node labels** for visible tree nodes / fork points (`thread_id` + target), supporting inline labels, labeled-only filtering, and label timestamps
  - **branch/thread aliases** for unique checkout targets, keyed by resulting thread identity
- Branch/thread aliases should be unique within a root-thread tree (and alias set should fail fast on conflict) so `/branch checkout <alias>` resolves unambiguously.
- Persist node labels and branch/thread aliases as durable rollout metadata on the owning thread, then mirror them into indexes.
- Define an explicit root label target for node labels (e.g. `entry_id: null` or `LabelTarget::ThreadRoot`).
- `/branch checkout <alias>` should resolve via unique branch/thread alias, not via fork-point label alone.
- Add lookup/indexes for both node labels and branch/thread aliases.

### Phase 3 — Atomic summarize-on-navigate (isolated branch summarizer)

- Add `summarize_range(from_entry, to_entry, options) -> SummaryItem`.
- Implement this as an isolated, non-persisting branch-summarization path that can reuse compaction prompts/helpers, but must **not** emit compaction events, persist compaction artifacts, or otherwise mutate the source thread.
- Summary options support:
  - default prompt
  - additional custom focus instructions
  - future API room for full prompt replacement if needed by hooks/integrations
- `ThreadNavigate` path:
  1. Resolve and lock/serialize against the source thread's effective history.
  2. Summarize the abandoned path first when requested, using the isolated summarizer.
  3. Create the child thread with the summary and fork provenance metadata already attached.
  4. Finalize the new thread only after rollout writes + state DB writes succeed.
  5. Return the authoritative post-navigation session snapshot using the same atomic attach semantics as resume flows.
  6. On failure, clean up temp rollout/state and return an error; no partial branch remains visible.
- Prompt lives alongside existing compact prompt; add a variant for "summarize abandoned branch".
- Branch summarization should mirror pi semantics more closely:
  - summarize the path being abandoned, not generic "skipped tail"
  - respect a branch-summary token budget / reserve tokens setting
  - carry forward summary metadata needed for cumulative file/context tracking
  - persist explicit source/target fork-point metadata so summary provenance is unambiguous
  - define compaction interaction explicitly: either preserve stable ids through compacted replacement history or mark compacted spans as intentionally non-forkable

### Phase 4 — TUI

Files: `codex-rs/tui/src/`

1. **Tree widget** — new `tree_selector.rs`. ASCII tree of the current thread DAG (root = earliest ancestor via `forked_from_id` chain). Arrow nav, collapse/expand, search, filters closer to pi (`default` / `no-tools` / `user-only` / `labeled-only` / `all`).
2. **Keybindings** — `/tree` command, double-Escape shortcut, `Shift+L` to label selected node/branch target, optional timestamp toggle for labels.
3. **Branch indicator** — header shows current thread ID + short label + fork lineage (`main > exp-1 > exp-1a`).
4. **Switch flow**
   - Abort in-flight turn cleanly (reuse `TurnInterrupt`).
   - If navigating to a prior point, offer pi-style choices:
     - continue here, no summary
     - continue here, summarize abandoned branch
     - continue here, summarize abandoned branch with custom instructions
   - Honor a `branchSummary.skipPrompt`-style setting to default to no-summary without prompting.
   - When a fork point has multiple child branches, show an explicit branch-selection step keyed by branch/thread identity instead of inferring a single existing branch from the historical entry.
   - Make branch summarization cancelable; abort should return the user to the tree selector without switching threads, using the server-supported navigate cancellation path rather than only dropping the client future.
   - Call `ThreadNavigate` for history-derived navigation or `ThreadCheckout` for an already materialized branch.
   - Use the response from that call as the single authoritative rehydrate payload.
   - Rely on the server's atomic snapshot+attach behavior; do not introduce a separate client-side replay-then-subscribe race window.
   - Surface summarize/fork/checkout failures cleanly; do not leave UI half-switched.
5. **Fork on edit / navigate-to-user-entry** — selecting a past user entry should preserve pi's core behavior: fork from the boundary before that user message and seed the composer with that message text for editing/resubmission. Non-user durable targets switch via `ThreadCheckout` only when they already correspond to an existing materialized branch/thread; otherwise historical targets use `ThreadNavigate` and fork non-destructively.
   - Initial scope: plain user-text turns only, unless/until codex can also restore any turn-local context bundle/settings that materially affect replay semantics.

### Phase 5 — Polish

- `/branch list`, `/branch checkout <alias>`.
- `--fork <thread_id>` CLI flag on startup.
- Auto-assign an alias to the root/current branch on first fork so the main line is distinguishable.

## Testing / validation

Use existing repo testing patterns; do not treat this as "implement first, manually poke later" work.

- **Protocol / schema tests (`codex-rs/app-server-protocol`)**
  - Add request/response coverage for new RPC shapes in the same style as existing protocol tests.
  - Regenerate and verify app-server schema fixtures with `just write-app-server-schema`.
  - Run `cargo test -p codex-app-server-protocol`.
  - Ensure new v2 APIs follow existing conventions: paginated list methods, explicit response types, TS exports, and wire-shape compatibility.

- **App-server end-to-end tests (`codex-rs/app-server/tests/suite/v2/`)**
  - Add focused v2 suite tests adjacent to existing `thread_fork`, `thread_read`, `thread_resume`, `thread_rollback`, and `compaction` coverage.
  - Cover at least:
    - `ThreadNavigate` history-derived fork behavior
    - `ThreadCheckout` existing-branch switching behavior
    - active-turn rejection / fail-fast behavior
    - summarize-on-navigate success, failure, and cancellation
    - paginated tree / branch / fork-point list behavior
    - alias conflict handling and checkout-by-alias
    - legacy/unknown fork-point representation where applicable
  - Prefer the existing app-server test harness and helpers in `tests/common/` and the v2 suite pattern already used throughout the crate.

- **Core / rollout tests (`codex-rs/core`, `codex-rs/rollout`)**
  - Add reconstruction and compatibility tests near existing rollback/compaction/fork coverage (for example the `compact_resume_fork` suite and rollout reconstruction tests).
  - Cover at least:
    - deterministic legacy `entry_id` backfill
    - rollback-aware `forkable_boundaries()`
    - compacted history id behavior (stable ids or explicit non-forkable spans)
    - isolated summarize-on-navigate not mutating the source thread
    - atomic fork + summary finalization / cleanup on failure
    - legacy forks with only `forked_from_id`
    - cache rebuild / read-through repair from durable rollout metadata
  - Add rollout metadata/index tests alongside existing rollout metadata and session-index style tests.

- **TUI tests (`codex-rs/tui`)**
  - Add TUI coverage for tree navigation, branch checkout, cancellation, labels/aliases, and error states.
  - Any user-visible tree UI change should include `insta` snapshot coverage in the codex-tui style already used by the repo.
  - Run:
    - `cargo test -p codex-tui`
    - `cargo insta pending-snapshots -p codex-tui`
    - review and accept intended snapshots with `cargo insta accept -p codex-tui`

- **Docs / contract validation**
  - Update `codex-rs/app-server/README.md` when RPC behavior or payloads change.
  - Keep plan/API/docs terminology aligned (`navigate` vs `checkout`, label vs alias, unknown fork point behavior, cancellation semantics).

- **Implementation sequencing expectation**
  - Each phase should land with its own tests before moving on.
  - Compatibility/migration behavior should be tested before UI polish work depends on it.

## Risks

1. **Mid-turn switch safety** — turns can be long-running with tool calls in flight. Need deterministic interrupt + rehydrate, a server-side active-turn guard, and full summarize+fork serialization.
2. **Atomic attach correctness** — navigate/checkout must not weaken the no-missed-events guarantees already expected from resume-style flows.
3. **Legacy rollout upgrade path** — existing JSONL must remain readable, and entry-addressed mutations must fail fast unless the thread has been upgraded/backfilled.
4. **Cross-resource atomicity** — summarize-on-navigate spans JSONL writes + state DB writes; temp/finalize flow must not leak partial branches.
5. **Legacy lineage gaps** — older forks may only have `forked_from_id`; unknown fork points must stay representable without inventing incorrect provenance.
6. **Public RPC/schema churn** — new thread RPCs and new rollout fields need docs/tests/schema updates and backward-compat review.
7. **UX/API drift from pi semantics** — if navigation modes, label targeting, or tree filters diverge unnecessarily, users will get a feature that looks similar but behaves differently.
8. **TUI re-render storms** — batch history reload on branch switch; do not stream historical items one by one.

## Out of scope

- Merging branches.
- Converting codex to pi's single-file tree storage model.
- Full storage/runtime parity with pi internals.
- Arbitrary mid-assistant or mid-tool fork points until explicit persisted boundaries exist.
- Cross-session tree visualization beyond one root thread's descendants.
