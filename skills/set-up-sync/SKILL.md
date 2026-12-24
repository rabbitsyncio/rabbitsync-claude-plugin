---
name: set-up-sync
description: Create a RabbitSync AI-powered sync between two apps, with AI-suggested field mappings. Use when the person wants to connect, sync, mirror or keep up to date records between two apps with RabbitSync, or asks which fields of two databases or sheets match.
---

# Set up a sync

Go one step at a time. Ask when something isn't clear, and create nothing before the person says yes.

## 1. Find the two sides

- `list_connected_accounts` gives the connected apps, and `list_resources` what each one holds. If the person hasn't said
  what to sync, ask.
- A sync uses a tab, not a whole spreadsheet. Pass the spreadsheet's id as `parent_id` to list its tabs.
- `list_apps` gives the apps RabbitSync supports.
- Some things only a person can do, in the RabbitSync console under **Apps** (https://app.rabbitsync.io): connect an app,
  reconnect one whose status is `REFRESH_FAILED`, and pick a Google spreadsheet that isn't in the list. Say which one is
  needed, and wait.
- Look at `list_syncs` for a sync between the same two sides. If there is one, ask whether to change it instead.

The two sides can't change once the sync exists, so confirm them by name.

## 2. Look at the fields

Call `describe_resource` for each side. Point out what matters for this sync:

- fields that RabbitSync can't write to, and whether that is for good or for now
- Google Sheets columns whose type is a guess, which `warnings` names

## 3. Ask which way records go

One way, or both ways. Say what each can overwrite:

- **One way:** where a record is on both sides and differs, the side the sync writes to is overwritten.
- **Both ways:** ask what happens when the same field changes on both sides between two runs.
  - **Manual review** (`HOLD_FOR_REVIEW`) overwrites nothing. Each conflict waits for a person. Suggest this one if the
    person isn't sure.
  - **One side wins** (`SOURCE_WINS`, `DESTINATION_WINS`) or **most recent edit wins** (`LAST_WRITE_WINS`) chooses by
    itself. The value that loses can't be recovered, and a record deleted on one side can be deleted on both.
  - Most recent edit wins needs two apps that report when a record changed. Google Sheets doesn't.

Name the real apps instead of "source" and "destination".

## 4. Agree on the field mappings

Call `suggest_field_mappings`. If the app shows a review of the suggestions, the person can keep, change or leave out each
pair there, and create the sync from it. If they do, don't create a second one: `list_syncs` shows whether it exists.

Otherwise show a table: the field on each side, which way it goes, how sure the suggestion is, and any warning in plain
words. Below it, name the fields that aren't mapped. Let the person change the list.

If the month's AI suggestions are used up, or the AI didn't answer, the fields with the same name are still paired. Ask
the person to choose the others.

## 5. Ask for a schedule and a name

Ask how often it should run. Without a schedule, it runs only when someone starts it. Suggest a name made of the two
sides.

## 6. Create it

Sum up in a few lines: the two sides, the direction, what happens on a conflict, the number of mapped fields, and the
schedule. Call `create_sync` only after a yes, with a new `idempotency_key`.

If it's refused, `errors` and `detail` say what to change. Explain that, and ask again before you retry with other
settings.

## 7. Offer the first run

Creating a sync runs nothing. Ask whether to run it now, and say that the first run pairs the records already on both
sides and writes the others across. After a yes, call `run_sync`, then follow it with `get_run`, waiting
`poll_after_seconds` each time. Report how many records were created, updated and failed.
