# Conference CFP Tracker

Automatically discover open Call for Papers (CFPs), keep a local JSON database, and sync them every day.

Edith built the original tracker to sync those CFPs into Notion. This fork keeps her pipeline and points the same steps at Jira project **SPEAK** instead. The Notion script is still in `scripts/sync_notion.py`. The daily job runs `scripts/sync_jira.py`.

---

## How it works

Edith's Notion flow:

```
developers.events (public API)
        ↓
  Fetch & filter open CFPs daily
        ↓
  Local JSON database (data/events.json)
        ↓
  Sync to Notion (create / update / close)
        ↓
  Team reviews → sets status to "Slacked"
```

The same flow, now in Jira:

```
developers.events (public API)
        ↓
  Fetch & filter open CFPs daily
        ↓
  Local JSON database (data/events.json)
        ↓
  Sync to Jira SPEAK (create / update / close)
        ↓
  Team reviews on the Conference card
```

The pipeline runs every day via GitHub Actions. developers.events already lists only public, community tech conferences that have a CFP. Closed CFPs are not imported. An optional `--filter` flag can further limit events by technology and country (`scripts/filters.py`). It is off by default, so the daily run imports every open CFP, the same way the Notion sync did.

### What the sync does

SPEAK already has conferences the team added by hand. Creating and updating fields is limited to cards this job created (label `cfp-sync`, **CFP Source** = `developers.events`). The 14-day workflow close also covers older imports that only have `developers-events`. A card with neither label is left alone.

- **Create**: a new open CFP becomes a Conference with **CFP Status** `Open`, **CFP Source** `developers.events`, and labels `developers-events` and `cfp-sync`.
- **Update**: only source-owned fields are touched: **CFP Deadline**, **CFP Link**, and **Technology**. **Start date**, **Finish Date**, and **Due date** are updated when the event is rescheduled, unless a manager has already edited the card. Manual triage (`Slacked`, `Manual`, notes, assignee) is kept.
- **Reconcile**: see [When a card closes](#when-a-card-closes). Field updates and the workflow close are different steps.

Matching is URL-based (lowercase host, no `www`, no query string, no trailing slash). If a conference changes its URL, a new issue is created and the old `cfp-sync` card drops out of the feed. Two CFPs that share one URL become one card; the later deadline is kept. The same name and start date already in Jira skips the create, even when the URL is new.

---

## Data source

CFP data comes from [**developers.events**](https://developers.events/), an open-source project created by [**Aurélie Vache**](https://www.linkedin.com/in/aurelievache/) and maintained by her and the community. Thank you Aurélie for making this data publicly available.

The project consumes two public JSON feeds:

- `https://developers.events/all-events.json`
- `https://developers.events/all-cfps.json`

---

## What lands in Jira

New conferences are created in project **SPEAK**, issue type **Conference**.

| Jira field | Source |
|---|---|
| Summary | Conference name |
| Conf URL | Event URL |
| CFP Link / CFP Deadline | Open CFP |
| Start date / Finish Date / Due date | Event dates. Due date matches Finish, or Start for a one-day event |
| City / Country / Offline-Online | Location |
| Technology | `tech` and `topic` tags |
| CFP Source | `developers.events` |
| CFP Status | `Open` while the CFP is in the feed, `Closed` when it drops out |
| Labels | `developers-events`, `cfp-sync` |

`cfp-sync` marks cards this job created. Conferences already in SPEAK are not overwritten, and their dates and CFP fields are not updated. Older imports that only have `developers-events` are still eligible for the workflow close below.

On later runs, for `cfp-sync` cards only:

- **CFP Deadline**, **CFP Link**, and **Technology** are updated from the feed. Technology labels are merged with what is already on the card, not replaced. If CFP Status is `Closed` and the URL is back in the open feed, CFP Status returns to `Open`. `Slacked` and `Manual` are not reopened.
- **Start date**, **Finish Date**, and **Due date** are updated when the event is rescheduled, unless the Jira changelog already has an edit this sync did not make.

### When a card closes

Two different clocks:

1. **CFP leaves the open feed.** Only `cfp-sync` cards. **CFP Status** becomes `Closed`. The Jira status stays. The log says the status waits 14 days, or that it is left as-is when the start date is still today or later.
2. **14 days after the event ends.** End date is Finish, else Due, else Start, compared with today's UTC date. Imported cards (`developers-events` or `cfp-sync`) move to Jira status `Closed` when they are still `Open`, `In Progress`, `Pending`, or `Speakers Recruitment` and have no live talk. `Slacked` and `Manual` do not keep the card. `Done`, `Closed`, and `Reports and Debriefs` are not auto-closed. A card with no end date is not closed.

A live talk is a **Conf & Talk** link whose other issue is a Talk and whose status is not `Closed` or `Rejected`. `Submitted`, `Accepted`, `Done`, and `Open` all count, including a `Template:` submission. That keeps the conference open.

If the start date is still ahead and a live talk is linked, the card is not closed. `Open`, `Closed`, or `In Progress` moves to `Speakers Recruitment`. Any other status a person already set stays. `In Progress` is not a column on conference board 743 (filter: start date is today or later), so a card left there is hidden.

The Closed transition sets Resolution to **Declined**. That is the workflow, not a separate choice. Moving the card later does not clear it, and `resolution: null` is rejected when the field is not on the edit screen. The sync tries to clear resolution only when it moves a future card with talks back to `Speakers Recruitment`.

`--filter` is off in the daily job. With `--filter`, an owned card whose URL is still in the feed but outside `scripts/filters.py` is **deleted**, not closed.

This job does not create Talks, does not publish percona.community, and does not close a conference someone added by hand unless it carries `developers-events` or `cfp-sync`.

### Talk dates

`scripts/sync_talk_dates.py` runs on every SPEAK Talk that has a Start date or a Time, not only on imported conferences.

- Due date is set to the Start date.
- When Time is set and Start date is empty, Start date becomes the calendar date of Time, and Due date follows that day.
- A Talk with neither is left alone.

---

## Setup

**Requirements:** Python 3.11+

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

```bash
export JIRA_URL='https://percona.atlassian.net'
export JIRA_USER='you@percona.com'
export JIRA_TOKEN='...'
```

For GitHub Actions, add `JIRA_URL`, `JIRA_USER`, and `JIRA_TOKEN` as repository secrets.

---

## Testing locally

Preview without writing:

```bash
python -m scripts.sync_jira --limit 10
```

Write to Jira:

```bash
python -m scripts.sync_jira --apply --limit 10
python -m scripts.sync_jira --apply
```

Talk calendar dates (dry-run, then write). Due date follows Start date. When a Talk has Time and no Start date, Start date is filled from Time:

```bash
python -m scripts.sync_talk_dates
python -m scripts.sync_talk_dates --apply
```

Refresh the JSON database on its own:

```bash
python -m scripts.main --limit 10
```

To try the technology and country filter:

```bash
python -m scripts.sync_jira --filter
```

---

## Automated daily run

`.github/workflows/daily-update.yml` runs every day at 04:00 UTC:

1. Refreshes `data/events.json` (`python -m scripts.main`)
2. Syncs open CFPs to Jira (`python -m scripts.sync_jira --apply`, no `--filter`)
3. Aligns Talk dates (`python -m scripts.sync_talk_dates --apply`)
4. Commits `data/events.json` back to `main` as `github-actions[bot]` when the file changed

The checkout on `main` is what runs. A local edit of `scripts/sync_jira.py` does nothing until it is merged.

Trigger it manually: **Actions → Daily CFP Update → Run workflow**.

---

## Repo layout

```
data/                 # Local JSON database (events.json)
scripts/
  main.py             # Fetch + merge pipeline
  fetch_data.py       # Pulls from developers.events for the JSON database
  merge_diff.py       # Compares and saves to the local DB
  open_cfps.py        # Open-CFP fetch used by the Jira sync
  sync_jira.py        # Syncs to Jira SPEAK
  sync_talk_dates.py  # Due date follows Start date on every SPEAK Talk
  filters.py          # Optional technology and country lists
  sync_notion.py      # Original Notion sync
.github/workflows/
  daily-update.yml    # Scheduled GitHub Action
AGENTS.md             # Rules for an agent editing this repo
```

---

## Credits

- [**Aurélie Vache**](https://www.linkedin.com/in/aurelievache/), creator of [developers.events](https://developers.events/), the open-source platform that makes this project possible.
- The [developers.events community](https://github.com/scraly/developers-conferences-agenda) for maintaining the conference data.
- Edith, who built the original Notion sync this fork is based on.
