# `_backups/` — Explanation

`api/datasources/endpoints/<path>/_backups/endpoint.<method>.<timestamp>.json` — automatic snapshots, never something you create or need to edit. Safe to delete individually if you're sure you'll never want to recover that version; frogs never deletes them for you.

## When a backup gets written

Whenever `frogs generate` detects that an **existing** endpoint's response schema (or a component it references) has drifted since the last run, it copies the current stub here — timestamped, named `endpoint.<method>.<YYYY-MM-DDTHH-MM-SSZ>.json` — **before** attempting to structurally migrate the stub onto the new schema. This happens unconditionally, every time drift is detected, regardless of whether the automatic migration that follows fully succeeds. A bad automatic migration is always trivially reversible by hand from here.

Restoring an orphaned endpoint (see [Orphaned Files](Orphaned-Files)) also takes a fresh backup at the moment of restoration, on top of whatever backup history already exists from before it was orphaned.

## Why per-path, not one shared folder

Each `_backups/` folder lives inside its own path's directory (`cars/{vin}/_backups/`, not one top-level `_backups/` for the whole project) — a resource's history stays with it, easy to browse, easy to delete for one path without touching any other. The method is part of the filename (not the folder) so multiple methods on the same path (`GET` and `PUT /cars/{vin}`) never collide when they happen to drift around the same time.

## Nothing here is ever read automatically

Backups are purely for human recovery — copy an old version back over the real stub by hand if you need to undo a migration. `frogs generate`/`frogs run` never look inside `_backups/` for anything.
