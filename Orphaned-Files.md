# Orphaned (`_`-Prefixed) Files — Explanation

When a path+method that used to exist in `openapi.yaml` is removed from the spec, `frogs generate` doesn't delete its files — it renames both the stub and its reference file with a leading underscore in place: `endpoint.delete.json` → `_endpoint.delete.json`, `endpoint.delete.reference.json` → `_endpoint.delete.reference.json`. Their `_backups/` history stays exactly where it is, untouched.

## What the underscore actually does

It's what marks a file **inactive** — excluded from routing (no route is registered for it), excluded from `frogs generate`'s validation/migration passes. The file itself, and everything you wrote into it, is left completely alone on disk. Nothing about frogs ever deletes an orphaned file automatically, ever — cleanup is entirely a human decision.

## Restoration is automatic, and treated as an update — not a fresh start

If a later `openapi.yaml` change reintroduces that same path+method, `frogs generate` finds the matching underscore-prefixed file, strips the prefix, and reactivates it — no manual step needed. Restoration runs through the **exact same backup-and-migrate flow** as ordinary schema drift (see [Backups](Backups)): the old mapping is preserved and structurally reconciled against whatever the schema looks like now, exactly as if the endpoint had never left, and a fresh backup is taken at the moment of restoration regardless of whether the schema actually changed while it was gone.

## You'll never see this in an editable-file walkthrough because it's not something you interact with directly

There's no command to orphan or restore a file by hand — it's purely a side effect of what's present in `openapi.yaml` at `frogs generate` time. If you want to permanently retire an endpoint's config rather than leave it around as a dormant, underscore-prefixed file, delete it (and its `_backups/`) yourself.
