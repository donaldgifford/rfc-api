---
id: DESIGN-0004
title: "RFC status sync via PR labels and docz CLI"
status: Draft
author: Donald Gifford
created: 2026-05-31
---
<!-- markdownlint-disable-file MD025 MD041 -->

# DESIGN 0004: RFC status sync via PR labels and docz CLI

**Status:** Draft
**Author:** Donald Gifford
**Date:** 2026-05-31

<!--toc:start-->
- [Overview](#overview)
- [Goals and Non-Goals](#goals-and-non-goals)
  - [Goals](#goals)
  - [Non-Goals](#non-goals)
- [Background](#background)
- [Detailed Design](#detailed-design)
  - [Source of truth: frontmatter](#source-of-truth-frontmatter)
  - [Label scheme](#label-scheme)
  - [Sync direction and the `docz status` primitive](#sync-direction-and-the-docz-status-primitive)
  - [GH Action workflow shape](#gh-action-workflow-shape)
  - [Merge-blocking required check](#merge-blocking-required-check)
  - [What rfc-api does not change](#what-rfc-api-does-not-change)
- [Failure modes and stance](#failure-modes-and-stance)
- [Open Questions](#open-questions)
- [References](#references)
<!--toc:end-->

## Overview

Today, an RFC's `status:` lives only in the file's YAML frontmatter
and is changed by editing the file, opening a PR, and merging. The
PR-driven feedback loop has labels for everything *but* status, which
is the one piece reviewers most want to flip with a click. This design
keeps frontmatter as the single source of truth while exposing status
transitions as PR labels, by adding a small `docz` CLI primitive plus
a GitHub Actions workflow that round-trips between the two.

## Goals and Non-Goals

### Goals

- Status changes are driven by PR labels (one-click reviewer UX).
- Frontmatter remains the durable source of truth — a `cat` on the
  file, a GitHub UI render, and rfc-api's ingest all see the same
  status.
- Zero changes to rfc-api. Ingest keeps reading `fm.Status` exactly as
  it does today; this design is upstream of the API.
- The mutation primitive (`docz status set`) is reusable for any
  docz-managed type, not just RFCs.
- The GH Actions workflow is a copyable template for any docs-bearing
  repo (rfc-api, rfc-site's own RFC tree if it grows one, etc.).

### Non-Goals

- Persisting label history or transition audit logs in rfc-api.
- Driving status from any signal other than PR labels (Slack
  reactions, /command issue comments, etc.).
- Changing how non-RFC types work — same shape is available for ADRs
  / IMPLs / etc. if they grow PR-driven status changes, but this
  design ships the RFC path first.
- Replacing the docz-driven docs lifecycle with a different schema.
  The lifecycle list in `.docz.yaml` stays authoritative.

## Background

**Current state.** `internal/parser/doczmarkdown/parser.go:122` reads
`Status: fm.Status` from frontmatter and validates against the
type's `lifecycle:` list configured via `document_types` (config.yaml
or the binary defaults). PR labels are inert — our `pull_request`
webhook handler subscribes to `labeled` / `unlabeled` actions but
just enqueues a `discussion_fetch` job; the label set is discarded.

**Reference architecture.** [INV-0001][inv-0001] (the Oxide RFD
case study) documents an alternative where labels are the authoritative
status surface (`prediscussion`, `discussion`, `published`,
`committed`, `abandoned`). That model trades file-as-truth for
one-click UX, plus accepts that webhook delivery is then load-bearing
for correctness. RFC-0001's "Departs from Oxide" section accepted
PR-discussion persistence as a departure but did not consciously
decide status-source — frontmatter-as-truth fell out of docz being
the source-of-truth tool.

**The fork.** Three coherent shapes were considered:

1. **Frontmatter wins (today).** Single source, simple ingest, ugly
   UX for status changes.
2. **Labels win (Oxide).** Great UX, two sources of truth, webhook
   reliability becomes load-bearing, drift detection becomes
   non-trivial.
3. **Hybrid: frontmatter wins, labels are a transition trigger.**
   This design. Reviewer clicks a label → a workflow commits a
   frontmatter edit → next ingest picks it up. Same single-source
   property as (1) with the UX of (2).

We pick (3) and put the work upstream of rfc-api so the API stays
schema-stable.

## Detailed Design

### Source of truth: frontmatter

The `status:` field in each `.md` file remains authoritative. Anything
that wants to know an RFC's status reads frontmatter, whether that's
rfc-api's parser, rfc-site's SSR render, a `cat` on the file, or
GitHub's blob view. **The label is a derived display surface, not a
source.**

This is the load-bearing decision. It means:

- We can author RFCs offline.
- A misconfigured GH Action can be removed without orphaning state.
- Git history records every status change as a commit.
- rfc-api's schema stays exactly as it is — no new table, no new
  column.

### Label scheme

Per type, with explicit `status/` namespacing so a status label is
distinguishable from any other label (`bug/`, `chore/`, etc.):

| Type | Labels (in lifecycle order) |
|---|---|
| RFC | `status/draft`, `status/proposed`, `status/accepted`, `status/rejected`, `status/superseded` |
| ADR | `status/proposed`, `status/accepted`, `status/deprecated`, `status/superseded` |
| (others) | follow the type's `.docz.yaml` `statuses:` list, kebab-cased |

Mandatory invariants enforced by the GH Action:

- **Exactly one** `status/*` label per PR. Two simultaneously is an
  error, not a "last write wins" race.
- A status value not in the type's lifecycle is rejected at PR
  comment time with a clear error.
- Removing the sole `status/*` label leaves the frontmatter unchanged
  (no implicit revert), but the merge-blocking check below will fail
  the PR until exactly one is restored.

Label bootstrapping (a one-time setup): a `scripts/labels.sh` analog
seeds the per-type labels into the source repo when this design lands.

### Sync direction and the `docz status` primitive

We sync **label → frontmatter**, not the reverse. Reasoning:

- Labels are mutable in the GitHub UI (one click). Frontmatter is
  mutable via commits. If both can write, we get a write-write race.
- Frontmatter is authoritative, so it has to win. The cleanest way
  to keep it winning is to never let the label be the side-effect of
  a frontmatter edit — instead let the frontmatter edit be the
  side-effect of a label change.

The "label → frontmatter" edit goes through a new `docz` CLI:

```sh
docz status set rfc 0001 Accepted
```

Behavior:

- Validates `<new-status>` against the type's `statuses:` list in
  `.docz.yaml`. Exit 1 if not allowed.
- Atomically rewrites the file's `status:` field in-place. Preserves
  YAML key order, surrounding whitespace, and quoting style.
- Optionally bumps a terminal-state date field if one is conventional
  for the type (e.g. `accepted: 2026-05-31` when transitioning to
  Accepted on RFCs — mirrors what RFC-0001 already does).
- Idempotent — running it twice with the same value is a no-op exit 0.
- Emits a one-line summary to stdout suitable for a commit body
  (`RFC-0001: Draft → Accepted`).

This is the missing primitive in docz today. Without it, the GH
Action would do manual YAML surgery, which is fragile across
formatting variants (`status:Accepted` vs `status: "Accepted"` vs
`status: |- ...`).

### GH Action workflow shape

In each docs-bearing source repo:

```yaml
# .github/workflows/rfc-status.yml
name: RFC status sync

on:
  pull_request:
    types: [opened, labeled, unlabeled, synchronize]
    paths:
      - 'docs/rfc/**'
      - 'docs/adr/**'
      # ...one entry per type that opts in

permissions:
  contents: write       # commit frontmatter edits to PR branch
  pull-requests: write  # post status comment, set required-check

jobs:
  sync:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
        with:
          ref: ${{ github.event.pull_request.head.ref }}
          fetch-depth: 0
      - uses: jdx/mise-action@v2     # picks up docz from mise.toml
      - id: detect
        run: |
          # find docs/<type>/<id>-*.md files changed in this PR
          # determine (type, id) for each
      - id: read-label
        run: |
          # extract the one `status/*` label from the PR
          # error if zero or >1
      - id: sync
        run: |
          for file in <changed RFCs>; do
            current=$(docz status get "$file")
            wanted=$(label-to-status "$LABEL")
            if [ "$current" != "$wanted" ]; then
              docz status set rfc "$id" "$wanted"
            fi
          done
      - id: commit
        run: |
          git config user.name 'docz-bot'
          git config user.email 'docz-bot@users.noreply.github.com'
          if ! git diff --quiet; then
            git commit -am "chore: sync RFC status to label [skip ci]"
            git push
          fi
```

Notes:

- `[skip ci]` in the commit message prevents this push from
  re-running the same workflow on the synthetic commit. The pattern
  matters because `actions/checkout@v6` does push with `GITHUB_TOKEN`,
  which respects the standard skip directives.
- Workflow runs as the `github-actions` bot — no PAT needed for
  same-repo work. For cross-repo (e.g. if labels live on one repo
  and content on another), an App with `Contents: write` per the
  IMPL-0007 docz-loop pattern would be the right escape hatch.
- The `label-to-status` mapping is a 5-line shell function or a
  small CLI: `status/accepted` → `Accepted`, with capitalization
  driven by the type's lifecycle list (case-insensitive lookup so we
  don't bake in title-case assumptions).

### Merge-blocking required check

A required status check called `rfc-status: frontmatter matches label`
that:

- Runs on every PR push.
- For each changed docs file, asserts `fm.Status == label-to-status(<status/* label>)`.
- Fails loudly if the PR has zero or >1 `status/*` label.

This is the safety net for "someone force-pushed weird state to the
branch" — the sync action might not have run yet, or might have been
canceled, but no PR merges with inconsistent state.

Configured via repo branch protection: PRs touching `docs/` must
pass this check. Other PRs skip it via the `paths:` filter.

### What rfc-api does not change

Worth being explicit because it's the cleanest property of this
design:

- **No new webhook handler.** We already subscribe to
  `pull_request` events but ignore labels; that stays. The
  label-driven flow lands as a `push` event (the sync action's
  commit), and our existing ingest picks up the new frontmatter
  exactly the way it picks up any other content change.
- **No schema change.** `documents.status` keeps coming from
  `fm.Status` via the parser.
- **No new config in rfc-api.** The label scheme is configured in
  the source repo, not in rfc-api.
- **No drift-reconciliation work.** Frontmatter-as-truth means
  drift between label and frontmatter is the source repo's problem
  (caught by the required check), not ours.

## Failure modes and stance

- **Race: two reviewers click two labels in rapid succession.**
  GitHub fires two `labeled` webhooks; the action runs twice. The
  second commit wins. Acceptable for status — humans don't actually
  race on this in practice. The required-check guards the merge
  state regardless.
- **Force-push hostile branch.** Someone rebases the PR after the
  sync action's commit; frontmatter reverts to the old state, label
  still reflects the new one. The required check catches this before
  merge.
- **Direct push to `main`.** Bypasses the action entirely. The user
  acknowledges this is fine — RFC status changes via direct push to
  main are vanishingly rare and branch protection should require PRs
  for `docs/` anyway. We don't try to enforce the label invariant on
  direct pushes.
- **Webhook delivery loss.** Unlike the labels-as-truth model, a
  missed delivery here is not a correctness issue — the next PR push
  re-runs the sync action and reconciles. Frontmatter eventually
  catches up.
- **Multi-RFC PR.** One PR touches RFC-0001 and RFC-0002 with
  different intended statuses. Action handles per-file but the label
  model only allows one `status/*` label. Convention: one PR per RFC
  for status changes. The required check will fail multi-RFC PRs
  whose statuses don't all match the single label. Documented as a
  workflow norm.
- **Misconfigured action gets removed mid-PR.** Frontmatter is
  unaffected — it's a real commit in git history. The PR continues
  working with manual edits. No corruption.

## Open Questions

OQ1 — **Terminal-state date fields**: should `docz status set rfc
0001 Accepted` also write `accepted: 2026-05-31` when transitioning
to a terminal state? RFC-0001's frontmatter already has this shape;
ADRs may want the same with `decided:`. Trade-off: more useful
metadata vs. another schema-knowledge surface inside docz. **My
lean: yes, but driven by a `.docz.yaml` per-type config
(`terminal_date_fields:`) rather than hardcoded.**

OQ2 — **Label seeding**: should the GH Action self-seed missing
status labels on first run, or should a one-time `scripts/labels.sh`
analog handle it? **My lean: separate seeding script (matches
existing `pr-labels.yml` precedent in rfc-api).**

OQ3 — **`docz status get`** companion command: do we ship one, or
let the action `grep` the frontmatter directly? **My lean: ship it —
makes the action 5 lines shorter and gives us a stable parsing seam
for future YAML format changes.**

OQ4 — **Action target repo for the v1 ship**: do we ship the
workflow in rfc-api first, or pilot it on rfc-site (which has an
RFCs/ tree of its own)? **My lean: rfc-api — it's the repo where
this conversation started, the lifecycle is most active here, and
rfc-site can copy the workflow once it's proven.**

OQ5 — **Bot commit visibility in `documents.last_activity`**: the
sync commit will be the most-recent commit on the file when the PR
merges, so the three-tier-timestamp fallback in `parser.go` would
attribute `updated_at` to the bot. Reasonable or annoying? **My
lean: reasonable — the status transition is a real change to the
doc, and the next human commit immediately overwrites it.**

OQ6 — **Cross-type label sharing**: `status/accepted` for both RFCs
and ADRs sounds clean, but means a PR touching one of each can't
have both at different statuses. **My lean: yes, share — the
multi-type-mixed PR is rare enough to be a workflow norm. Revisit if
it becomes a real friction point.**

OQ7 — **Reverse-sync (commit-then-set-label)**: do we also want the
action to set the label when someone commits a frontmatter edit
directly (no label change)? Without this, labels can be stale until
a reviewer clicks. **My lean: yes — add a second branch in the
action that on `synchronize` events checks frontmatter vs label and
sets the label if it's missing or wrong. Idempotent, cheap.**

OQ8 — **docz CLI exit codes**: what does `docz status set rfc 0001
Invalid` exit with — 1 (generic), 2 (validation), 64 (EX_USAGE)?
Affects how the GH Action surfaces the error to the PR. **My lean:
2 for validation failures, 1 for "file not found" / runtime
errors. Matches docz's existing conventions if those are set;
otherwise this becomes a tiny ADR on docz's side.**

## References

- [RFC-0001][rfc-0001] — backend scope; the parent for status
  semantics.
- [INV-0001][inv-0001] — Oxide RFD case study; reference for the
  labels-as-truth alternative.
- [`internal/parser/doczmarkdown/parser.go`][parser-src] — the
  `Status: fm.Status` read site that this design works around
  rather than replaces.
- [`internal/server/handler/webhook.go`][webhook-src] — existing
  `pull_request` webhook subscription that intentionally ignores
  labels under this design.
- [GitHub Apps: pull_request webhook event][pr-event-docs] — for
  the `labeled` / `unlabeled` / `synchronize` action values.

[rfc-0001]: ../rfc/0001-rfc-api-backend-api-for-the-markdown-portal.md
[inv-0001]: ../investigation/0001-oxide-rfd-system-architecture-case-study.md
[parser-src]: ../../internal/parser/doczmarkdown/parser.go
[webhook-src]: ../../internal/server/handler/webhook.go
[pr-event-docs]: https://docs.github.com/en/webhooks/webhook-events-and-payloads#pull_request
