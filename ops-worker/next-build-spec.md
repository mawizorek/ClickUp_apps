# ops-worker · next build spec

Status: Scratch (v0, 2026-12-20). Steward: Mainstage Milo (plans) + Dev Dexter (build). Spec conducted by Maestro Mira; fold-in verdict by Frank on the session task.

## Why

The Brain merge tool needs one human click per destination, and each approval expires after 15 minutes. A 47-scan sweep becomes ~20 cards. Michael ruled (2026-12-20): build a better tool on his own API key.

## Where it lives, and why here

Source in `ClickUp_apps/ops-worker/`, next to `agentglass/server/`. Same pattern: a Cloudflare Worker holding `CLICKUP_TOKEN` as a wrangler secret. Code in a public repo is fine (public-repo-schema-ok); the token never touches git.

What must NEVER be committed: merge plans and receipts. They carry task titles, and SCANS titles carry student names. Plans travel at runtime only (POST body or KV), receipts land as ClickUp comments.

## Route 1: merge runner (build first)

- `POST /merge/plan` takes a plan: array of `{ destination_id, source_ids[], evidence }`. Stores it in KV under a plan id, returns a dry-run report (resolved names for every task, KEEP vs DELETE).
- `POST /merge/apply/{plan_id}` with the approval secret: re-reads every task, refuses any group whose tasks changed or vanished since the plan, then calls `POST /api/v2/task/{destination_id}/merge` with `source_task_ids` per group.
- Receipt: one comment per destination naming what merged in, plus one run report on the Agent Activity Board.
- One approval per plan, not per group. No expiry shorter than 24h.

## Guardrails

- Auth: the worker merges and deletes tasks, so every write route needs a shared secret header (or Cloudflare Access). No anonymous writes, ever.
- Newer-into-older and transcription-before-destruction rules from Email Merge Cleanup still apply; the plan writer (Milo) owns them, the worker only executes.
- Dry run is the default. Apply refuses a plan it has not dry-run.
- Custom task IDs are not supported by the merge endpoint; plans use native ids.

## Later routes (same worker, same token)

1. Attachment push: sandbox-normalized PDFs into a task's Attachments panel (closes the scan-intake known limit).
2. Nightly date snapshot: start/due per open task into KV, diffed each morning for slide detection (activity reads truncate).
3. Intake webhook: taskCreated in Production Calls / Production Reports queues work for the morning pre-pass.
4. Bulk linker: apply a linkage report's outward links in one pass.
5. Close batcher: apply a reviewed close/library plan.

## Open rulings for Michael

- Approval surface: a one-page confirm screen, or a CLI call from his machine.
- Which Cloudflare account (same as the inciardi-market workers?).
