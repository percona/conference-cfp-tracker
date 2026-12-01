# Agent instructions

This repo imports open CFPs from [developers.events](https://developers.events/) into Jira project SPEAK and aligns Talk dates. The user writes in Russian; answer in Russian.

Read this file and `README.md` before changing the sync or closing conferences. The behavior that matters is in `scripts/sync_jira.py` and `scripts/sync_talk_dates.py`. `README.md` is the human description of the same rules.

Publishing talks to percona.community, and one-off Jira edits, belong in `speak-toolkit` (`scripts/speak.py`). Do not do that work from this repo.

## What the daily job does

`.github/workflows/daily-update.yml` runs at 04:00 UTC on `main`, in this order:

1. `python -m scripts.main` refreshes `data/events.json`.
2. `python -m scripts.sync_jira --apply` creates and updates Conferences, then reconciles. It does not pass `--filter`.
3. `python -m scripts.sync_talk_dates --apply` aligns Due date with Start date on every SPEAK Talk that has a Start date or a Time.
4. If `data/events.json` changed, the job commits it to `main` as `github-actions[bot]`.

A local edit does not affect the Action until it is merged to `main`. Do not force-push `main`.

## Rules

- Never print `JIRA_TOKEN` or copy it into the chat, a commit, or a log. Credentials stay in the environment or in GitHub Actions secrets.
- Default is a dry run. Do not pass `--apply` unless the user asks. `--apply` also creates and updates cards from the live feed. It is not a way to close a known list of keys.
- Do not mass-close imported conferences by skipping the 14-day wait or the live-talk check.
- Do not turn on `--filter` in the daily job. With `--filter`, an owned card whose URL is still in the feed but outside `scripts/filters.py` is deleted.
- Do not commit `data/events.json` from a local experiment unless the user asks. The daily job owns that file.
- Never commit or push unless the user asks.

## Who the sync may touch

| Action | Which cards |
| --- | --- |
| Create, update CFP fields, update dates | Label `cfp-sync` only |
| CFP Status `Closed` when the URL leaves the open feed | Label `cfp-sync` only |
| Jira status `Closed` 14 days after the event | Label `developers-events` or `cfp-sync` |
| Talk Due date / Start date | Every SPEAK Talk with a Start date or a Time |

A conference with neither label was added by hand. Leave it.

## Create and update

New card: issue type Conference, CFP Status `Open`, CFP Source `developers.events`, labels `developers-events` and `cfp-sync`. Summary, Conf URL, CFP Link, CFP Deadline, Start, Finish, Due (same as Finish), City, Country, Offline-Online, Technology, and a short description that says the card was imported.

Match an existing card by URL: lowercase host, no `www`, no query string, no trailing slash. Same name and start date already in Jira skips the create. A changed URL creates a new card; the old `cfp-sync` card then drops out of the feed.

On an owned card, later runs update CFP Deadline, CFP Link, and Technology. Technology labels are merged, not replaced. CFP Status `Closed` returns to `Open` when the URL is back in the feed. `Slacked` and `Manual` are not reopened.

Start, Finish, and Due change when developers.events reschedules the event, unless the Jira changelog already has an edit this sync did not make.

## When a card closes

Two clocks. Do not collapse them into one.

1. The URL leaves the open feed. Set CFP Status to `Closed`. Leave the Jira status. If the start date is still today or later, the log says the status is left as-is.
2. Fourteen days after the event ends, close the workflow. The end date is Finish, else Due, else Start. Compare with today's UTC date: close when `today >= end + 14 days`. No end date means do not close.

Close only when the status is still `Open`, `In Progress`, `Pending`, or `Speakers Recruitment`, and there is no live talk. `Slacked` and `Manual` do not keep the card. `Done`, `Closed`, and `Reports and Debriefs` stay as they are.

A live talk is a Conf & Talk link to a Talk whose status is not `Closed` or `Rejected`. `Submitted`, `Accepted`, `Done`, and `Open` count. A `Template:` issue that is still Submitted counts. Do not Reject a template that is also linked to a future conference; unlink it from the past one instead.

If the start date is still ahead and a live talk is linked, do not close the card. Move `Open`, `Closed`, or `In Progress` to `Speakers Recruitment`. Leave any other status. `In Progress` is not a column on board 743, whose filter is `Start date >= now()`, so a card left in `In Progress` disappears from the board.

The Closed transition sets Resolution to Declined. Say that when you report a close. Do not keep calling clear-resolution: `PUT` of `resolution: null` returns 400 when the field is not on the edit screen. The sync attempts that clear only while moving a future card with talks back to `Speakers Recruitment`.

## Talk dates

`sync_talk_dates.py` is not limited to imported conferences.

- Due date follows Start date.
- Time set and Start date empty: Start date becomes the date part of Time, then Due date follows.
- Neither field set: leave the Talk alone.

## Commands

```bash
python -m scripts.sync_jira                 # dry-run
python -m scripts.sync_jira --apply         # only when the user asks
python -m scripts.sync_jira --no-reconcile  # skip the close pass
python -m scripts.sync_talk_dates           # dry-run of Talk dates
python -m scripts.main --limit 10           # refresh data/events.json only
```

Python 3.11 or newer. `JIRA_URL`, `JIRA_USER`, and `JIRA_TOKEN` must be set. Do not invent them.
