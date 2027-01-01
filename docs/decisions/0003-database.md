# 0003: Use Neon Postgres for the database

- Status: accepted
- Date: 2026-12-31 (prices and limits checked on this date)

## Context

The app first runs on the owner's Mac, then goes online so invited companions can
use it. The amount of data is small. Moving to a different database partway through
would be avoidable work.

## Decision

Use Neon's free plan from the start, both on the Mac and later online. The owner chose
it "for now", so use standard Postgres features and avoid Neon-only ones. That keeps a
move to another Postgres service simple.

## Alternatives

| Option | Free plan | Idle behavior | Sign-in included | First paid plan |
| --- | --- | --- | --- | --- |
| Neon (Postgres) | 1 GB per project, no card | Sleeps after 5 minutes, wakes on the next request | Yes | Pay for use, no minimum |
| Supabase (Postgres) | 500 MB, 2 projects | Paused after 1 week without use | Yes | From $25 a month |
| Turso (SQLite) | 5 GB, no card | Not stated | Not checked | $4.99 a month, billed yearly |
| SQLite file on the Mac | Free, no account | None | No | None |

- Supabase is the closest alternative, but trips are planned in bursts, so the
  one-week pause would be a regular nuisance.
- A SQLite file is the simplest start, but companions could not reach it, so it would
  have to be replaced in stage 5.

## Consequences

- Trip data is stored online from the first day, even while the app runs on the Mac.
- The free plan can restore only the last 6 hours, so the app needs its own export
  before real trips depend on it.
- If the monthly free limits are used up, the database stops until the next month or
  an upgrade. Data is kept.
- The owner needs to create a Neon account.

## Not confirmed

- Whether Neon's sign-in supports invite-only email access. Check before stage 5.

## Sources

- https://neon.com/pricing
- https://supabase.com/pricing
- https://turso.tech/pricing
- https://www.sqlite.org/whentouse.html
