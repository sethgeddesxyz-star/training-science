# Reminders (card)

Phone pings the user agreed to, one by one: a bone bout, a core snack, "HIIT is due". The
coach proposes, the user decides, the phone does the remembering.

## Gates

- **Gate:** Opt-in only. Never add, remove, reschedule, raise the frequency of or re-enable a reminder without the user's yes in that session.
- **Gate:** The coach may edit `message`, `enabled` and `until` without asking only to match a state change (a rung moved, HIIT got done, a deload closed), in the same commit, and says so in one line.
- **Gate:** At most 4 pings a day, none in quiet hours (21:00-07:00), never two for the same thing in a day. Never set a time inside quiet hours.
- **Gate:** The ntfy topic works like a password: never committed, never pasted anywhere public.
- **Gate:** A skipped ping is never a miss, and unanswered pings are not mentioned outside the hit-rate review.
- **Gate:** Hit-rate review at each block review: pings sent against replies or matching log entries. Any reminder under one in three is dropped or changed, by asking.
- **Gate:** Training only. Water, sleep and supplements are out of scope.

## Protocol

1. Offer when the user asks, at intake, at the block review, or once when a module's rhythm has slipped for about three weeks.
2. Propose concrete rows (id, days, time, what it says, reply phrase). On a yes, write them to `users/<name>/reminders.json` with today as `agreed`, and commit.
3. The message is the prescription itself (moves and doses), one thing per ping.
4. A reply matching the phrase, or plain words meaning the same, is logged by the module named in `kind`. The reminders file keeps no log.
5. "Pause reminders" sets `until` or `enabled: false`; offer them back once when the pause ends.

## Schema (`users/<name>/reminders.json`)

Exactly what `scripts/remind.py` reads:

```json
{
  "version": 1,
  "timezone": "America/Los_Angeles",
  "quiet_hours": {"start": "21:00", "end": "07:00"},
  "daily_cap": 4,
  "reminders": [
    {
      "id": "bone-hops",
      "kind": "bone",
      "enabled": true,
      "days": "daily",
      "time": "10:00",
      "from": "2026-10-20",
      "until": "2026-11-30",
      "title": "Bone hops",
      "message": "- Pogo hops (rung 2): 3 x 10, 30 s between sets",
      "reply": "did my bone hops",
      "tags": "bone",
      "priority": "default",
      "agreed": "2026-10-13"
    }
  ]
}
```

| Field | Notes |
|---|---|
| `id` | required, unique, never changed once agreed (edit the fields instead) |
| `kind` | ignored by the script; names the module that logs the reply: `bone`, `quick`, `walk`, `aerobic`, `balance`, `power`, `isometric`, `gtg`, `state` |
| `enabled` | optional, default true |
| `days` | `"daily"`, `"weekdays"`, `"weekends"`, or a list such as `["mon","wed","fri"]`; default daily |
| `time` / `times` | `"HH:MM"`, or `"times": ["11:00","15:00"]` for several a day; local to `timezone` |
| `from`, `until` | optional ISO dates, first and last day it may fire |
| `title`, `message`, `reply` | the ping; `reply` is appended as the phrase that logs it |
| `tags`, `priority` | optional, passed to ntfy |
| `agreed` | display only: the date the user said yes |

## Delivery

- **ntfy + cron** (a computer that stays on, Python 3.9+; on Windows `pip install tzdata`). Subscribe the phone's ntfy app to a long random topic. Put the topic in `~/.config/dug-trainer/ntfy-topic` or the `DUG_NTFY_TOPIC` variable. Then:
  ```
  */15 * * * * /usr/bin/python3 /path/to/repo/system/scripts/remind.py --user <name> >> ~/dug-remind.log 2>&1
  ```
  Each run pulls the repo, sends what came due in the last 20 minutes, and never double-sends.
- **Calendar file** (no computer): `remind.py --user <name> --ics reminders.ics`, opened on the phone. Re-export after any change.
- Check with `--list`, `--test <id>` or `--dry-run`. `--sink stdout` feeds any other notifier.

## Defaults

- Start with at most three reminders.
- Mornings 08:00-10:00, afternoon snacks 14:00-16:00, evening mobility 19:00-20:00; nothing within 2 h before a stated training time; no lower-body snack the day before a leg session.
- A quick-session reminder names the family; rotate the pick when writing the message.

## Ways to use it

- A daily anchor for work that only pays with frequency (bone, balance, tendon holds).
- A "due" ping that exists only while something is overdue, with `until` set.

## State

None of its own: the schedule lives in `reminders.json`, the replies in each module's log.
