# 0001: Use Next.js with TypeScript

- Status: accepted
- Date: 2026-12-30

## Context

The project is a tool or dashboard web app that needs a database and AI features
from the start. Both need server code.

## Decision

Build it as one Next.js app written in TypeScript.

## Alternatives

These were offered and not chosen. No specific reasons were given.

- React with Vite: frontend only, so it would need a separate backend.
- Python with FastAPI and React: two codebases to run and maintain.
- Plain HTML, CSS and JavaScript: best suited to small, simple sites.

## Consequences

- Frontend and server code live in one project and one language.
- Development requires Node.js.
- The database, AI provider and hosting still need to be decided.
