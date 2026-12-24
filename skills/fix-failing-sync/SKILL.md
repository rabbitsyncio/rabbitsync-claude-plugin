---
name: fix-failing-sync
description: Find out why a RabbitSync AI-powered sync is failing, stuck, incomplete or not running, and what to do about it. Use when the person asks which syncs are failing, why a sync or a run failed, why records are missing or out of date, or whether their syncs are healthy.
---

# Fix a failing sync

Find the cause before you suggest anything. Looking changes nothing. Ask before anything that does.

## 1. Find the sync

Call `list_syncs`, and read every page before you say that all is well. `status.health` sums each one up:

- `ERROR`: the latest run failed. `status.failing_since` says since when.
- `WARNING`: the latest run was canceled, or left something that needs attention.
- `NO_RUNS`: no run has finished yet.

If the person named a sync, go straight to it. If several are failing, list them and look for one cause they share: an app
that needs reconnecting fails every sync that uses it.

If a sync is healthy but isn't running, check whether it is turned off (`enabled` is false), whether its schedule is
paused, and whether it has a schedule at all.

## 2. Find the cause

- `list_issues` gives the apps to reconnect, the failed syncs, the values that can't be converted and the conflicts.
- `list_runs` gives the sync's history. Compare the last run that worked with the first that failed.
- `get_run` gives one run's `error_message`, `error_details`, `missing_fields` and `warnings`.
- `list_connected_accounts` says whether RabbitSync can still use each app.
- `describe_resource` says which fields exist now. Compare them with the sync's field mappings.

| What you find | What it means | What to do |
| --- | --- | --- |
| An account with the status `REFRESH_FAILED` | The app stopped accepting RabbitSync's access | An admin reconnects it in the RabbitSync console, under **Apps** (https://app.rabbitsync.io). That fixes every sync that uses it. |
| Something the sync uses wasn't found | A database or sheet was deleted, or is no longer shared with RabbitSync | Restore it or share it again. If it's gone for good, it takes a new sync. |
| `missing_fields` isn't empty | A mapped field was renamed or deleted in its app | Restore the name, or change the field mappings. |
| The app kept limiting requests | The app was busy | Usually nothing: the next run starts again. If it happens every time, run the sync less often. |
| `PARTIAL_FAILURE` | The run finished, but some records failed | Explain each entry in `error_details`, with how many records it covers. |
| `COMPLETED_WITH_CONFLICTS` | Some records changed on both sides | It isn't a failure. The conflicts wait for a person's decision. |
| `COMPLETED_WITH_WARNINGS` | Some records or values were left out | `warnings` says why, such as the plan's limit on records. |
| `ACCOUNT_READ_ONLY`, `RUN_QUOTA_EXHAUSTED` or another limit | The account's plan stops the run | Pass on what `detail` says. |

If none of these fits, say what you checked and what you don't know. Don't guess. Point to
https://docs.rabbitsync.io/help/support, and give the sync's and the run's ids to send along.

## 3. Explain it

Say, in this order and in plain words: what happened and since when, whether anything was written before it stopped, and
the next step. Give the counts as they are. Say that nothing was written or lost only if the run shows it.

## 4. Fix what you can

Offer the change that fixes the cause, and make it only after a yes.

- **Field mappings:** `update_sync` replaces the whole list. Get it from `get_sync`, change only what is needed, show the
  new list, and send all of it with the sync's `etag`.
- **A schedule:** `update_sync` changes it, and `resume_sync` resumes one that is paused.

Then ask whether to run the sync. Don't run it before the cause is fixed: it would fail again, and each run counts toward
the plan's monthly runs. After `run_sync`, follow it with `get_run`, waiting `poll_after_seconds` each time, and say
whether it completed.

Dismissing an issue fixes nothing. Do it only when the person asks.
