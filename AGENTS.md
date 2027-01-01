# Trip planner

Project details for every coding agent. The general working rules are in
`../AGENTS.md` and apply here too.

## Project

- Purpose: a web app for planning trips in three steps, always in this order: choose
  attractions on a map plus a few must-eat places, build a day-by-day itinerary around
  them, then find good local food near each day's stops for the other meals.
  See `docs/plans/itinerary-builder.md`, and check its status before building.
- Users: the owner and invited travel companions, on computer and phone.
- Stack: Next.js with TypeScript (see `docs/decisions/0001-nextjs-typescript.md`)
- Database: Neon Postgres, using standard Postgres features only.
- AI: the model must stay swappable. Never name a provider or model in feature code.
  See `docs/decisions/0004-ai-provider.md`.
- How companions get access (sign-in or private links) is undecided. Confirm
  before building either.

## Commands

None yet: the Next.js app has not been created. Once it has, record the exact
install, run, build, test, lint and typecheck commands here, after running each
one. Never guess a command that is not listed.

## Layout

- `src/`: application code, with Next.js routes in `src/app/`
- `tests/`: automated tests, mirroring the paths in `src/`
- `scripts/`: developer and maintenance scripts
- `docs/architecture.md`: how the system fits together
- `docs/plans/`: feature plans
- `docs/decisions/`: numbered records of significant decisions

## Secrets

Keep them in `.env.local`, which is gitignored. Never expose them through
`NEXT_PUBLIC_` variables.
