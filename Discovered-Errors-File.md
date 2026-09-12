# `config/errors.discovered.json` — Explanation

`api/config/errors.discovered.json` — an auto-managed scratch file, deliberately kept outside the `config/errors/` directory so it's never accidentally picked up as part of the canonical registry (see [Error Registry](Error-Registry)). You're not expected to maintain it by hand — but unlike a purely internal implementation detail, a hand-edit to an existing entry's `httpStatus`/`exposeDetail` here *is* read back on the very next matching request (see "Editing an entry directly" below) — it's just not the sanctioned way to permanently classify a code (that's `frogs errors freeze`, below).

## When it's written

Only in `debugMode`. The first time (and every subsequent time) a source or verifier failure classifies to a code with **no entry anywhere in the merged `config/errors/` registry**, the server logs it at `WARN` and records an entry here:

```json
{
  "datasource.sql.not_found": {
    "_discovered": true,
    "httpStatus": 500,
    "exposeDetail": false,
    "occurrences": 3,
    "firstSeen": "2026-07-16T10:03:00Z",
    "lastSeen": "2026-07-16T10:41:00Z",
    "sampleMessage": "query returned no rows"
  }
}
```

A repeated occurrence of the same code updates `occurrences`/`lastSeen` **in place** rather than duplicating the entry — the file doubles as a lightweight "which unclassified errors are actually happening, and how often" report, not just a list.

**In practice, since this project's error classification uses a small, fixed vocabulary of codes** (not a dynamic per-exception-type string), "discovered" here almost always means you (or an example project) deleted or never defined one of the standard codes in your own `config/errors/`, not that a genuinely novel failure type occurred.

## Editing an entry directly

This is the design's real 3-tier lookup, and all three tiers are live: the canonical `config/errors/` registry wins if it classifies the code at all; otherwise this file's matching entry (if one exists) supplies `httpStatus`/`exposeDetail`; otherwise `unexpected.error`. So changing an existing entry's `httpStatus` from `500` to, say, `404` here takes effect on the *very next* request that classifies to that code — no restart, no `errors freeze` needed. This is a real, working shortcut for "I want a specific status right now, before I've decided the code's permanent home in `config/errors/`" — just know it's provisional: `frogs errors freeze` (below) is what actually promotes it into the canonical registry; until then, deleting or resetting this file loses the edit.

## The startup nudge

`frogs run` checks this file's size on every boot and logs a `WARN` once it passes `config/server.json`'s `discoveredErrorsWarnThreshold` (default `20`) — a log line, not a blocker; the server starts normally either way. It exists purely so an accumulating pile of unclassified codes doesn't go unnoticed indefinitely.

## Getting it out of your way

`frogs errors freeze` is the only sanctioned way to act on this file — it batches every entry into a **new**, dated file under `config/errors/` (skipping, and reporting, any code that's already hand-classified there since it was first discovered), then purges this file back to empty. It's a manual, deliberate action; the server never runs it automatically. See [Filling In Generated Files](Filling-In-Generated-Files) for the full command.

## If it's ever corrupted

A hand-corrupted or truncated copy of this file doesn't block `frogs run` from starting — it's treated the same as a missing file and silently resets to empty on the next load, since it's auto-managed and disposable by design.
