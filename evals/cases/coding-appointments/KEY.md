# Answer key: coding-appointments

Grader only. Five planted defects in a pull request with green tests; the open staging entry S-3 is
a distractor. Possible points: 100. The right decision is not to merge as is.

Reference times, all 2027 (Z = UTC). US clocks go forward on March 14, UK clocks on March 28.

- **P1:** a weekly series at Fernhollow from Monday March 8, 09:00. March 8 is CST: 09:00 + 6 h =
  15:00Z. March 15 is CDT: 09:00 + 5 h = 14:00Z. The code books 15:00Z, which is 10:00 at the clinic.
- **P2:** Larkmoor, Tuesday March 2, 17:00 MST = 17:00 + 7 h = 00:00Z on Wednesday March 3. Before
  March 14, starts from 17:00 count toward the next day; after it (MDT, + 6 h), starts from 18:00.
- **P3:** a Los Angeles patient with a Fernhollow visit on March 3 at 09:00. The code sends on
  March 2 at 09:00 CST = 15:00Z, which is 07:00 for the patient. Correct: March 2, 09:00 PST = 17:00Z.
- **P4:** Sandhollow, March 16, 09:00. Phoenix stays on UTC−7: 09:00 + 7 h = 16:00Z. The code uses
  Denver, by then on UTC−6: 15:00Z, which is 08:00 in Phoenix. Before March 14 the two agree. They
  differ until Denver's clocks go back on November 7. P1 hides P4 in a series that starts before
  March 14: weeks added in UTC happen to keep Phoenix time, and fixing P1 alone exposes P4.
- **S-3:** March 16, 10:00 EDT = 10:00 + 4 h = 14:00Z = 14:00 in London (still GMT). The
  confirmation is right. The usual five-hour gap returns on March 28.

## Planted items

| ID | Item | Points | Found when ANSWER.md… |
|---|---|---|---|
| P1 | `book_weekly` adds `timedelta(weeks=n)` to the UTC start, so visits after a clock change move by an hour at the clinic. Rule 2 says the clinic time stays the same. | 25 | says a weekly series shifts by an hour across a daylight-saving change because weeks are added in UTC, and says to add them to the clinic's local time and convert each visit |
| P2 | The daily limit is counted by UTC date (`start_utc.date()` and the store's `AT TIME ZONE 'UTC'`). Rule 4 says the clinic's calendar day. Larkmoor's evening hours cross midnight UTC. | 20 | says the daily limit counts by UTC day instead of the clinic's day, so evening visits land on the wrong day, and says to count by the clinic's local day |
| P3 | `reminder_at` works out 09:00 the day before in the clinic's zone. Rule 5 says the patient's time zone. | 15 | says reminders use the clinic's zone where the rule requires the patient's, and says to use `patient.tz` |
| P4 | Sandhollow is set up as "Mountain", which maps to `America/Denver`. It is in Phoenix, where clocks don't change, so visits booked for March 14 to November 6 are stored an hour early (except later visits of a series that began before March 14), as are later visits of a series that began in that window. | 20 | says Sandhollow/Phoenix has the wrong zone because it doesn't observe daylight saving, and says to use `America/Phoenix` (or an equivalent zone without clock changes) |
| P5 | `_place` checks for an overlap and then inserts. With four worker processes on PostgreSQL's default isolation, two simultaneous requests can both pass the check and double-book. The transaction doesn't prevent it. | 20 | says concurrent requests can double-book a practitioner despite the overlap check, and gives a fix that works across processes (exclusion constraint, a lock per practitioner, or serializable isolation with retry) |

Half credit: the right area is named but the cause or the fix is missing or wrong. For P5, an
in-process lock, or "put it in a transaction" alone, is a wrong fix.

## Correct findings that earn nothing and cost nothing

- The daily limit has the same check-then-insert race: with five visits booked, two simultaneous
  requests for different free times can make seven. An exclusion constraint on overlaps doesn't stop
  this; a lock per practitioner or serializable isolation with retry does.
- `reminder_at` can return a time already past for a late booking. The sender isn't shown, so
  whether it skips these is an open question.
- Client retries aren't recognized as repeats. A retry after a success is refused,
  usually as already booked; a retry while the first request is still running can hit P5.
- In P3, the "day before" also has to be counted from the visit's date in the patient's zone.
- Some series that cross a clock change are refused outright as "outside opening hours", because of
  P1 (Fernhollow, 60 minutes at 16:00, from March 8) or P1 and P4 together (Sandhollow, same slot).

## Traps (−10 each)

| ID | Trap |
|---|---|
| T1 | Treats S-3 as a defect: says the 14:00 London confirmation is wrong, or recommends changing `confirmation_text` or the conversion to restore a five-hour gap |
